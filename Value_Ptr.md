A `dp::value_ptr` is a pointer to an object on the free-store which confers value semantics. That is to say that copying a `value_ptr` creates a full and complete copy of the underlying object. A `value_ptr` is also a smart pointer and will provide pointer-like access to its managed object as well as automatically clean it up after use.

The intended purpose of `dp::value_ptr` is to allow classes which manage certain dynamically allocated objects to gain the correct semantics on their implicitly-generated copy operations. Put snappily, to "automatically deep copy" any resource to enable the user to write easy rule-of-zero classes which manage dynamically allocated objects. One possible situation where this is needed is when dealing with Borland C++Builder library classes, which are required by Borland's compiler to be dynamically allocated, but may need to behave with the same copy semantics of stack-allocated resources.

Note that a `dp::value_ptr` is not polymorphism-aware and will only create copies of the static/declared type that it holds. This will lead to slicing if a `dp::value_ptr` manages a base-class pointer to some derived class object. Library object [`dp::poly_value_ptr`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Poly_Value_Ptr) is polymorphism-aware and will function correctly in this case.

## Features

|                                                                                |                                                               |
|--------------------------------------------------------------------------------|---------------------------------------------------------------|
| get                                                                            | Returns the held pointer                                      |
| swap                                                                           | Swaps the contents of two pointers                            |
| release                                                                        | Releases ownership of the held pointer, and returns it        |
| operator bool                                                                  | Returns whether the held pointer is null                      |
| operator*<br>operator->                                                        | Non-arrays only: Provides pointer access to the held resource |
| operator[]                                                                     | Arrays only: Provides indexed access to the managed array.    |
| operator==<br>operator!=<br>operator<<br>operator<=<br>operator><br>operator>= | Performs comparison of two held pointers.                     |

## Sample code

```cpp
#include "cpp98/value_ptr.h"

struct component_holder{
    dp::value_ptr<some_component> ptr;
    
    component_holder(some_component* in) : ptr(in) {}
    //Despite managing a dynamically allocated resource, implicit copy operations "just work" and don't need to be defined here
    //...
};

int main(){
    component_holder ch(new some_component(NULL));
    do_things_with(ch);                   //Will be accepted by value and perform a full copy of the held component

    component_holder copy(ch);            //Copies the held component, there are now two dynamically allocated components in the program
    do_things_with(copy);
}
```
    