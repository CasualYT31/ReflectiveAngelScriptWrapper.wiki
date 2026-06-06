This library also supports rendering AngelScript template types and any of their specializations that you might need. Since the subtypes of template types in AngelScript are only known at runtime, though, they are handled slightly differently.

You need to call the `SubTypeList()` template function to generate a list of subtypes at compile time. Using `CScriptArray` as an example:

```cpp
static_assert(as::TmplTypeDecl<CScriptArray, as::SubTypeList<int>()> == "array<int>");
static_assert(as::TmplTypeDecl<CScriptArray, as::SubTypeList<const std::string>()> == "array<const string>");
static_assert(as::TmplTypeDecl<CScriptArray, as::SubTypeList<as::Tmpl<CScriptArray*, float>>()> == "array<array<float>@>");
static_assert(as::TmplTypeDecl<CScriptArray, as::SubTypeList<as::Tmpl<CScriptArray*, as::Tmpl<CScriptArray*, float>>>()> == "array<array<array<float>@>@>");
```

Notice how the `Tmpl` template struct can be used to nest template types as subtypes of other template types.