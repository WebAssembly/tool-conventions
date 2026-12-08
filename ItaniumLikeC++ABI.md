This document describes the "Itanium-like" C++ ABI for WebAssembly. As mentioned
in [README](README.md), it's not the only possible C++ ABI or even the only
possible Itanium-derived C++ ABI for WebAssembly. It is the ABI that the
clang/LLVM WebAssembly backend is currently using, and any other C++ compiler
wishing to be ABI-compatible with it.

Most details follow
[the base Itanium C++ ABI](https://itanium-cxx-abi.github.io/cxx-abi/abi.html).

The following is a brief summary of deviations from this base:

 - The least-significant bit of the `adj` field of a member-function pointer is
   used to indicate whether the indicated function is virtual.
 - Member functions are not specially aligned.
 - Constructors and destructors return `this`.
 - Guard variables are 32-bit on wasm32.
 - Unused bits of guard variables are reserved.
 - Inline functions are never key functions.
 - C++11 POD rules are used to determine tail padding.

## Function arguments and return values

The [Basic C ABI](BasicCABI.md#function-arguments-and-return-values) defines
the "C" calling convention and its classification rules. The following C++
rules modify how those rules apply.

A class type that is
[non-trivial for the purposes of calls](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#non-trivial)
is passed and returned indirectly, regardless of its classification under the
Basic C ABI. The Itanium C++ ABI also specifies construction and destruction
of the objects used for these calls.

Otherwise, C++ types are classified using these equivalent representations,
whether they are parameters, results, or fields of an aggregate:

* A reference is passed or returned as a pointer to its referent.
* A pointer to a data member is classified as `ptrdiff_t`.
* A pointer to a member function is classified as a struct containing its
  pointer and adjustment components in the representation described above.

For the "C" calling convention, an
[empty C++ class](https://itanium-cxx-abi.github.io/cxx-abi/abi.html#definitions)
or union passed or returned as a value is ignored, even though its size can
be nonzero. When determining whether a class is empty for classification or
has a single scalar field, empty base classes and empty `[[no_unique_address]]`
class-type fields are ignored, and non-empty base classes are treated like
fields. An ordinary class-type member is not ignored merely because its type
is empty.

For example, the following C++ function signatures have the indicated wasm32
signatures for the "C" calling convention:

```c++
struct Empty23 {};
// [] -> [] in the "C" convention, despite sizeof(Empty23) == 1
Empty23 f23(Empty23);

struct Member23 { Empty23 e; };
// [i32 i32] -> [] in the "C" convention (ordinary empty member)
Member23 f23_member(Member23);
```

The following are ideas for additional deviations that are being considered:

 - The Itanium C++ name mangling rules have special-case abbreviations for
   std::string, std::allocator, and a few others, however libc++ doesn’t get to
   take advantage of them because it uses a versioned namespace. It may be
   useful to add new special-cases to cover libc++’s mangled names for
   std::string et al.
 - There’s an interesting idea for a vtable optimization described
   [here](https://llvm.org/bugs/show_bug.cgi?id=26723) that’s worth thinking
   about.
 - Alternatively, the design of vtables may radically change to take better
   advantage of WebAssembly’s function table mechanisms.
 - Trivially copyable classes may be passed by value rather than by pointer.
   This would cover a lot of common C++ classes such as std::pair.

This is just an initial sketch of the kind of content we plan to have here.
Obviously it would be desirable to go into a lot more detail.
