Class template `dp::poly_value_ptr` confers value semantics to a free-store allocated polymorphic type. A `poly_value_ptr` may be constructed with a base-class pointer but copies will automatically create copies of the full derived object. At the syntactic level, this is achieved by passing an instance of tag class `dp::poly_t` to the constructor of `dp::poly_value_ptr` which encodes in the correct type, i.e. `dp::poly_value_ptr<Base> ptr(dp::poly_t<Derived>(), new Derived);`

As with [`dp::value_ptr`](https://github.com/DryPerspective/Cpp98_Library_Addons/wiki/Value_Ptr), this class is intended to create easy rule-of-zero classes which contain dynamically allocated objects which "just work" and automatically make the correct copy of the composited object. I provide different classes for polymorphic and non-polymorphic objects as semantically they are different things which behave differently; and the type erasure used in `poly_value_ptr` has an unavoidable non-zero overhead which should not be present in the non-polymorphic version.

## Features

|                                                                                |                                                                                                                                               |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| get                                                                            | Returns the held pointer                                                                                                                      |
| swap                                                                           | Swaps the contents of two pointers                                                                                                            |
| release                                                                        | Releases ownership of the held pointer, and returns it                                                                                        |
| operator bool                                                                  | Returns whether the held pointer is null                                                                                                      |
| operator*<br>operator->                                                        | Non-arrays only: Provides pointer access to the held resource                                                                                 |
| operator[]                                                                     | Arrays only: Provides indexed access to the managed array.                                                                                    |
| operator==<br>operator!=<br>operator<<br>operator<=<br>operator><br>operator>= | Performs comparison of two held pointers.                                                                                                     |
| static_pointer_cast<br>dynamic_pointer_cast                                    | Free function casts which return a raw pointer result of the cast, pointing to the held object (or null in the case of a failed dynamic case) |

## Sample Code

```cpp
#include <iostream>
#include "cpp98/poly_value_ptr.h"

struct base {
    virtual void print() const {
        std::cout << "BASE\n";
    }
};

struct derived : base {
    virtual void print() const {
        std::cout << "DERIVED\n";
    }
};

struct holder {
    dp::poly_value_ptr<base> ptr;

    holder() : ptr(dp::poly_t<derived>(), new derived) {}
    
};

int main() {

    holder h;         //Holder statically holds a base-type pointer, but is constructed with a derived object
    h.ptr->print();  //Prints "derived"

    holder h2(h);    //Automatically copies the full derived object
    h2.ptr->print(); //Prints "derived"



}
```