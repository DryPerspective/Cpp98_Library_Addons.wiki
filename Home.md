# C++98 Library Addons

A collection of tools for the C++98 library project, compatible with ISO C++98 but whose scope steps outside of the bounds of the modern standard library. These are tools with a common uses in code today, but which for one reason or another do not exist in the modern C++ standard library. On a code level, these tools should be compatible with ISO C++98 and I take the same care around Borland compilers as in the main C++98 Library project (information on the topic can be found [here](https://github.com/DryPerspective/Cpp98_Library/wiki#compatibility-with-borland)). A consequence of this and a desire to not need to reinvent the wheel means that this library depends on the [C++98 library](https://github.com/DryPerspective/Cpp98_Library) project, and requires the include path of that project to be visible to the headers in this repository.

## List of Features

* [`cow_ptr`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Cow_Ptr) - A reference-counted, copy-on-write smart pointer.
* [`DEFER`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Defer) - A macro to automatically execute code on scope exit.
* [`poly_value_ptr`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Poly_Value_Ptr) - A smart pointer to provide value semantics for a dynamically allocated polymorphic object.
* [`value_ptr`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Value_Ptr) - A smart pointer to provide value semantics for a dynamically allocated object.

**C++17 Updated Tools:**

* [`DEFER`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Defer) - A macro to automatically execute code on scope exit.
* [`expected`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/expected) - A C++17 compatible `std::expected`
