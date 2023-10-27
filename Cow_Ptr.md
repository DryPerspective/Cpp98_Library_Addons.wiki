`dp::cow_ptr` is a reference counted, copy-on-write smart pointer. Multiple instances of a `cow_ptr` may all point to the same object, and the stored object will not be changed by another pointer to the same resource - if any pointer to a resource attempts to change the value of the managed object, a copy is made and the changes are applied to the copy only. This means that any given `cow_ptr` will maintain the same value of its underlying resource unless the user modifies that pointer specifically.

`cow_ptr` supports custom deleters and custom allocators, and has an interface very similar to that of `dp::shared_ptr`. While stateful deleters and allocators are supported, it is recommended to use stateless alternatives. As a `cow_ptr` may create implicit copies of its resource, including deleter and allocator, under the hood; and because that may result in deletion and deallocation using those tools if copying should fail; stateful deleters and allocators may not behave as the programmer expects. It is unspecified how many times a deleter will be copied in the construction and processing of this class.



## Features

|                                                                                |                                                                           |
|--------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| swap                                                                           | Swaps the contents of two pointers                                        |
| reset                                                                          | Resets the pointer to null or to a specified pointer                      |
| get                                                                            | Gets the held pointer                                                     |
| operator*<br>operator->                                                        | Single values only: Dereferences the held pointer                         |
| operator[]                                                                     | Array only: Provides indexed access                                       |
| operator bool                                                                  | Returns whether the object holds a value.                                 |
| use_count                                                                      | Returns the number of pointers managing the current instance              |
| unique                                                                         | Returns whether the pointer is the only one managing the current instance |
| owner_before                                                                   | Provides ownership-based ordering of pointers                             |
| make_cow                                                                       | Create a `cow_ptr` in an operation which is atomic to the caller          |
| operator==<br>operator!=<br>operator<<br>operator<=<br>operator><br>operator>= | Provides comparison of held values                                        |
| operator<<                                                                     | Outputs the value of the held pointer to an output stream                 |

## Sample code

```cpp
#include "cpp98/cow_ptr.h"

dp::cow_ptr<int> change_value(dp::cow_ptr<int> in){ //No copy of resource made on copying of pointer
    *in = 5; //A copy of the resource is made here
    return in;
}

int main(){
    dp::cow_ptr<int> cp = dp::make_cow<int>(500); 
    dp::cow_ptr<int> copy = change_value(cp);

    Print(*cp);    //Prints 500 even though the function dereferenced and changed the value
    Print(*copy);  //Prints 5.
}
```