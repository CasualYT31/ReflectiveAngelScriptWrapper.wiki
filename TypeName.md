The fundamental building block of this wrapper is the `TypeName` template variable and its specializations. `Engine` uses this template variable to deduce what the AngelScript equivalent typename is for a given C++ typename, in `constexpr std::string_view` form. This library defines specializations for all of the primitive types, and also all of the types registered by add ons. It can also detect const qualifiers and whether or not a typename is a pointer, and include "const" and "@" symbols where required. If a C++ typename doesn't have a specialization for this function, `std::meta` will be used to deduce the typename's identifier and stringize it directly. See [TypeDecl.tpp](../../blob/master/include/AngelScriptWrapper/TypeDecl.tpp) for `TypeName` specialization examples.

You can of course access `TypeName` yourself, but usually the `Engine` wrapper will deal with accessing it for you.

```cpp
static_assert(as::TypeDecl<void> == "void");
static_assert(as::TypeDecl<bool> == "bool");
static_assert(as::TypeDecl<int> == "int32");
static_assert(as::TypeDecl<std::uint64_t> == "uint64");
static_assert(as::TypeDecl<std::string> == "string");
static_assert(as::TypeDecl<MyCustomType> == "MyCustomType");
```