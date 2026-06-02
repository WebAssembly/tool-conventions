This document describes the "Basic" C ABI for WebAssembly. As mentioned in
[README](README.md), it's not the only possible C ABI. The Basic C ABI covers
data representation, function calls, and other conventions. Its default
calling convention, called "C", is used by the clang/LLVM WebAssembly backend
and by other C or C++ compilers wishing to be ABI-compatible with it.

# Versioning and Machine interface

The current version of the Basic C ABI is *1*. This version covers the
shared ABI rules in this document and the default "C" calling convention.
It does not assign a version to other calling conventions, which may be
versioned separately.

The version 1 "C" calling convention is designed to work with Release 1.0 of
the WebAssembly [Specification](https://webassembly.github.io/spec/core/index.html). It does not require any
[features](https://github.com/WebAssembly/proposals)
that have not yet been implemented and standardized. Future versions will depend on
features such as threads and/or multi-value.

## Data Representation

**Scalar Types**

The ABI for the currently-specifed version of WebAssembly (also known as "wasm32") uses an "ILP32" data model,
where `int`, `long`, and pointer types are 32 bits. It is expected that the proposed extension to allow memories
larger than 4GB ("wasm64") will use an "LP64" data model, where `int` is 32 bits while `pointer` and `long` are
64 bits.

The following table shows the memory sizes and alignments of C and C++ scalar types, and their
correspondence to types used in the WebAssembly specification:


General type | C Type | `sizeof` | Alignment (bytes) | Wasm Value Type
-|-|-|-|-
 Integer | `_Bool`/`bool` | 1 | 1 | i32
 Integer | `char`, `signed char` | 1 | 1 | i32
 Integer | `unsigned char` | 1 | 1 | i32
 Integer | `short` / `signed short` | 2 | 2 | i32
 Integer | `unsigned short` | 2 | 2 | i32
 Integer | `int` / `signed int` | 4 | 4 | i32
 Integer | `unsigned int` | 4 | 4 | i32
 Integer | `enum` | underlying type | underlying type | underlying type
 Integer | `long` / `signed long` | 4 | 4 | i32
 Integer | `unsigned long` | 4 | 4 | i32
 Integer | `long long` / `signed long long` | 8 | 8 | i64
 Integer | `unsigned long long` | 8 | 8 | i64
 Integer | `__int128_t` | 16 | 16 | (none)
 Integer | `__uint128_t` | 16 | 16 | (none)
 Pointer | *`any-type *`* / *`any-type (*)()`* | 4 | 4 | i32
 Floating point | `float` | 4 | 4 | f32
 Floating point | `double` | 8 | 8 | f64
 Floating point | `long double` | 16 | 16 | (none)
 Floating point | `long double` (Emscripten) | 16 | 8 | (none)

 * `long double` values correspond to 128-bit IEEE-754 quad-precision binary128 values.
 Operations on these values are currently implemented as calls to
 compiler-rt library functions.
 * A null object or function pointer has the value zero. C++ pointers to
   members have distinct representations; in particular, a null pointer to
   a data member has the value `-1` (see the
   [Itanium-like C++ ABI](ItaniumLikeC++ABI.md)).
 * The `size_t` type is defined as `unsigned long`.
 * An `enum` uses the size, alignment, and Wasm value type of its underlying
   integer type. An enum without a fixed underlying type uses a 32-bit type
   if its values fit in `int` or `unsigned int`; otherwise, if the compiler
   supports such an enum, it uses a 64-bit type.
 * Emscripten uses 8 byte alignment for `long double`.
 * `__int128_t` and `__uint128_t` are passed as two `i64`s in little-endian
   order, and are otherwise represented in the ABI as a struct containing two
   `i64` fields, in little-endian order.
 * `_Complex` types are represented in the ABI as a struct containing two
   corresponding floating-point fields, real and imaginary.
 * `_BitInt(N)` types are supported up to width 128. Their Wasm value types
   match the smallest same-signedness integer type with at least *N* bits,
   but their memory size and alignment are as follows:

   Width *N* | Size (bytes) | Alignment (bytes)
   -|-|-
   1–8 | 1 | 1
   9–16 | 2 | 2
   17–32 | 4 | 4
   33–64 | 8 | 8
   65–128 | 16 | 8

   Bits in the storage beyond the declared width may be unspecified.

**Aggregates and Unions**

Structures and unions assume the alignment of their most strictly aligned component.
Each member is assigned to the lowest available offset with the appropriate
alignment. The size of any object is always a multiple of the object‘s alignment.
An array uses the same alignment as its elements, except that a local or global
array variable of length at least 16 bytes or a C99 variable-length array variable
always has alignment of at least 16 bytes.
Structure and union objects can require padding to meet size and alignment
constraints. The contents of any padding is undefined.

**Bit-fields**

C struct and union definitions may include bit-fields that define integral values of
a specified size.
The ABI does not permit bit-fields having the type __m64, __m128 or __m256.
(Programs using bit-fields of these types are not portable.)
Bit-fields that are neither signed nor unsigned always have non-negative values.
Although they may have type char, short, int, or long (which can have negative values),
these bit-fields have the same range as a bit-field of the same size
with the corresponding unsigned type. Bit-fields obey the same size and alignment
rules as other structure and union members.
Also:

* bit-fields are allocated from right to left
* bit-fields must be contained in a storage unit appropriate for its declared
type
* bit-fields may share a storage unit with other struct / union members
* Unnamed bit-fields’ types do not affect the alignment of a structure or union.

Bitfield type | Witdh *w* | Range
-|-|-
`signed char` | 1 to 8 | -2<sup>(w-1)</sup> to 2<sup>(w-1)</sup>-1
`char`, `unsigned char` | 1 to 8 | 0 to 2<sup>w</sup>-1
`signed short` | 1 to 16 | -2<sup>(w-1)</sup> to 2<sup>(w-1)</sup>-1
`short`, `unsigned short` | 1 to 16 | 0 to 2<sup>w</sup>-1
`signed int` | 1 to 32 | -2<sup>(w-1)</sup> to 2<sup>(w-1)</sup>-1
`int`, `unsigned int` | 1 to 32 | 0 to 2<sup>w</sup>-1
`signed long long` | 1 to 64 | -2<sup>(w-1)</sup> to 2<sup>(w-1)</sup>-1
`long long`, `unsigned long long` | 1 to 64 | 0 to 2<sup>w</sup>-1

**SIMD Vector types**

The ABI for vector types is not stable and may change as new optimization opportunities are
found.

# Function Calling Sequence
This section describes the standard function calling sequence, including stack frame
layout, Wasm argument and local value usage, and so on. These requirements apply
only to global functions (those reachable from other compilation units) . Local functions
may use different conventions; however this may reduce the ability of external tools
to understand them.


## Locals and the stack frame
WebAssembly does not have registers in the style of hardware architectures. Instead it has an
unlimited number of function arguments and local variables, which have wasm value types. These
local values are generally used as registers would be in a traditional architecture, but there
are some important differences. Because arguments are modeled explicitly and locals are local
to a function, there is no need for a concept of callee- or caller-saved locals.


### The linear stack
WebAssembly is a [Harvard](https://en.wikipedia.org/wiki/Harvard_architecture) architecture;
this means that code and data are not in the same memory space. No code or code addresses are
visible in the wasm linear memory space, the only "address" that a function has is its index
in the wasm function index space. Additionally the wasm implementation's runtime call stack
(including the return address and function arguments) is not visible in the linear memory either.
This means that address-taken local C variables need to be on a separate stack in the linear memory
(herafter called the "linear stack"). It also means that some functions may not need a frame in the
linear stack at all.

Instead of registers visible to all functions, WebAssembly has a table of global variables. One of these
acts as the stack pointer [TODO: describe how stack pointer is designated here, or in object file section]
[TODO: discuss mutable global requirement].

Each function may have a frame on the linear stack. This stack grows downward
[TODO: describe how start position is determined].
The stack pointer global (`SP`) points to the bottom of the stack frame and always has 16-byte alignment.
If there are dynamically-sized objects on the stack, a frame pointer (a local variable, `FP`) is used,
and it points to the bottom of the static-size objects (those whose sizes are known at compile time).
If objects in the current frame require alignment greater than 16, then a base pointer (another local, `BP`)
is used, which points to the bottom of the previous frame.
The stack also has a "red zone" which extends 128 bytes below the stack pointer. If a function
does not need a frame or base pointer, it may write data into the red zone which is not needed
across function calls. So a leaf function which needs less than 128 bytes of stack space
need not update the stack pointer in its prolog or epilog at all.

The frame organization is illustrated as follows (with higher memory addresses at the top):

Position                     | Contents                       | Frame
---------------------------- | -------------------------------| -----------
`BP`                         |  unspecified                   | Previous
 ...                         | unspecified (aligment padding) | Current
   `FP` + *s*<br>...<br>`FP` | static-size objects            | Current
 `SP` + *d*<br>...<br>`SP`   | dynamic-size objects           | Current
 ...<br>`SP`-128             | small static-size objects      | Current (red zone)

Note: in other ABIs the frame pointer typically points to a saved frame pointer (and return address)
at the top of the current frame. In this ABI the frame pointer points to the bottom of the current frame instead.
This is because the constant offset
field of Wasm load and store instructions are unsigned; addresses of the form `FP` + *n* can be folded
into a single insruction, e.g. `i32.load offset=n`. This is also why the stack grows downward (so `SP` + *n*
can also be folded). One consequence of of the lack of return addresses and frame pointer chains is that there
is no way to traverse the linear stack. There is also no currently-specified way to determine which wasm local
is used as the frame pointer or base pointer. This functionality is not needed for backtracing or unwinding (since the
wasm VM must do this in any case); however it may still be desirable to allow this functionality for debugging
or in-field crash reporting. Future ABIs may designate a convention for determining frame size and local usage.

### Function arguments and return values

Types can be passed directly via WebAssembly function parameters or indirectly
via a pointer parameter that points to the value in linear memory. The callee
is allowed to modify that memory, so the caller is responsible for making a
copy of any indirectly passed data that it should not modify. Similarly, types
can either be returned directly from WebAssembly functions or returned indirectly 
via a pointer parameter prepended to the parameter list.

Varargs are placed in a buffer by the caller and the last parameter to the
function is a pointer to that buffer. The callee is allowed to modify the
contents of the buffer, so the caller is responsible for making a copy of any
varargs data that the callee should not modify. Arguments are arranged in order
in the buffer, with each argument placed at the lowest appropriately aligned
address after the previous argument.

The "C" calling convention classifies each parameter and result as either
INDIRECT, in which case it is passed indirectly as described above, or as a
sequence of WebAssembly value types, in which case it is passed directly as
those values.

#### Classification of scalar types

Scalar types are classified as follows:

C type | Classification
-|-
`_Bool`/`bool`, 8-, 16-, and 32-bit integers, pointers | i32
64-bit integers | i64
`__int128_t` / `__uint128_t` | i64, i64 (low bits, then high bits)
`float` | f32
`double` | f64
`long double` | i64, i64 (low bits, then high bits)

An enum is classified as its underlying integer type. 

A `_BitInt(N)` is classified as i32 for widths up to 32, i64 for widths
33–64, and two i64 values (low bits, then high bits) for widths 65–128.
Its size and alignment are specified in
[Data Representation](#data-representation).

When passed or returned as an individual scalar i32 value, signed integers
narrower than 32 bits are sign-extended and unsigned integers narrower than 32
bits are zero-extended, including from the declared width of a `_BitInt(N)`.

#### Classification of aggregate types

The "C" calling convention classifies aggregate types as follows:

* A scalar type other than `_Complex` is classified as the sequence of value
  types given above.
* A `_Complex` type is classified INDIRECT.
* A struct or union that is zero-sized, or whose members are, recursively,
  only unnamed bit-fields and zero-sized members, is classified as the empty
  sequence. It is ignored and no values are passed for it, even though its
  size may be nonzero.
* A struct or union with a single scalar field is classified as the type of
  that field. A "scalar field" is one which recursively, through nested
  structs, unions, and arrays, contains just one scalar value and is not
  specified to have greater than natural alignment. Each enclosing record
  must have the same size as the scalar. Zero-sized fields and unnamed
  bit-fields do not contribute scalar values, but their storage still counts
  toward the record's size. C++ base classes and fields are handled as
  described in the C++ ABI.
* All other struct and union types are classified INDIRECT.

A parameter is passed directly whenever its classification is not INDIRECT.
In the "C" calling convention, a function may return at most one WebAssembly
value. A result whose classification is INDIRECT or contains more than one
value type is returned indirectly.

There are two calling conventions defined for use at this time. The default
calling convention is typically referred to as the "C" calling convention and
was created before [multivalue] was available, thus only
allows for a single result. The second calling is referred to as
"wasm-multivalue" and assumes [multivalue] is enabled and additionally applies
some small tweaks from the previous calling convention learned over time.

The following table shows how all types are passed in both calling conventions:

<table>
  <tr>
    <th>Type</type>
    <th colspan="2">Parameter</th>
    <th colspan="2">Result</th>
  </tr>
  <tr>
    <th></th>
    <th>"C"</th>
    <th>"wasm-multivalue"</th>
    <th>"C"</th>
    <th>"wasm-multivalue"</th>
  </tr>
  <tr>
    <td>8 to 64-bit scalars</td>
    <td>direct</td>
    <td>direct</td>
    <td>direct</td>
    <td>direct</td>
  </tr>
  <tr>
    <td>128-bit scalars</td>
    <td>direct</td>
    <td>direct</td>
    <td>indirect</td>
    <td>direct</td>
  </tr>
  <tr>
    <td>struct/union - 0 fields</td>
    <td>ignored</td>
    <td>ignored</td>
    <td>ignored</td>
    <td>ignored</td>
  </tr>
  <tr>
    <td>struct/union - 1 scalar field</td>
    <td>direct</td>
    <td>direct</td>
    <td>direct</td>
    <td>direct</td>
  </tr>
  <tr>
    <td>struct - 2 scalar fields</td>
    <td>indirect</td>
    <td>direct</td>
    <td>indirect</td>
    <td>direct</td>
  </tr>
  <tr>
    <td>struct - 3-100 scalar fields</td>
    <td>indirect</td>
    <td>indirect</td>
    <td>indirect</td>
    <td>direct</td>
  </tr>
  <tr>
    <td>struct/union - other</td>
    <td>indirect</td>
    <td>indirect</td>
    <td>indirect</td>
    <td>indirect</td>
  </tr>
</table>

For scalars, signed 8 and 16-bit scalars are sign-extended, and unsigned 8 and
16-bit scalars are zero-extended before passing or returning. Passing 128-bit
scalars directly, such as `long double` and `__int128`, is done with two `i64`
values.

A "scalar field" of a struct or union is a field which recursively, through
nested structs, unions, and arrays, contains just a single scalar value and is
not specified to have greater than natural alignment.

Some example C function signatures, and their corresponding WebAssembly function
signatures, are:

```c

// [] -> []
void f1(void);

// [f32 f64] -> [i32]
int f2(float, double);

// [i32 i64 i64] -> []
//    |   |   ^ high bits of parameter
//    |   ^ low bits of parameter
//    ^ return-pointer
__int128 f3(long double);

// [] -> []
struct Foo4 { }
union Bar4 { }
Bar4 f4(Foo4);

// [i32] -> [i32]
struct Foo5 { int a; }
union Bar5 { int a; }
Bar5 f5(Foo5);

// [i32 i32] -> []
//    |   ^ pointer to parameter
//    ^ return-pointer
struct Foo6 { int a; int b; }
Foo6 f6(Foo6);

// [i32 i32] -> [i32 i32]
struct Foo7 { int a; int b; }
__wasm_multivalue__
Foo7 f7(Foo7);

// [] -> [i64 i64]
__wasm_multivalue__
__int128 f8(void);
```

Note that the "C" ABI is the default ABI used in C, and using the
"wasm-multivalue" ABI requires an explicit opt-in. While the default calling
convention may change in the future that is not yet planned at this time.
Additionally note that programs can use either ABI to define functions, but the
caller and callee calling convention must match when a call is done.

To use the "wasm-multivalue" calling convention the [`multivalue` target
feature](./Linking.md#target-features-section) must be enabled. It is a complier
error to use this calling convention when the target feature is not enabled.
Additionally note that enabling the `multivalue` target feature does not change
the "C" calling convention, it only enables usage of "wasm-multivalue".

[multivalue]: https://github.com/WebAssembly/multi-value

## Program startup

### User entrypoint

The *user entrypoint* is the function which runs the bulk of the program.
It is called `main` in C, C++, and other languages. Note that this may
not be the first function in the program to be called, as programs may
also have global constructors which run before it.

At the wasm C ABI level, the following symbol names are used:

C ABI Symbol name            | C and C++ signature                |
---------------------------- | -----------------------------------|
`main`                       | `int main(void)` or `int main()`   |
`__main_argc_argv`           | `int main(int argc, char *argv[])` |

These symbol names only apply at the ABI level; C and C++ source should
continue to use the standard `main` name, and compilers will handle the
details of conforming to the ABI.

Also note that C symbol names are distinct from WebAssembly export
names, which are outside the scope of the C ABI. Toolchains which export
the user entrypoint may chose to export it as the name `main`, even when
the C ABI symbol name is `__main_argc_argv`.

A symbol name other than `main` is needed because the usual trick of
having implementations pass arguments to `main` even when they aren't
needed doesn't work in wasm, which requires caller and callee signatures
to exactly match.

For the same reason, the wasm C ABI doesn't support an `envp` parameter.
Fortunately, `envp` is not required by C, POSIX, or any other relevant
standards, and is generally considered obsolete in favor of `getenv`.

### Program entrypoint

The *program entrypoint* is the first function in the program to be called.
It is commonly called `_start` on other platforms, though this is a
low-level detail that most code doesn't interact with.

The program entrypoint is out of scope for the wasm C ABI. It may depend
on what environment the program will be run in.
