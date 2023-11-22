Header `defer.h` contains a macro `DEFER` which allows particular expression to be deferred and automatically executed at scope exit, regardless of whether the scope exits by return or exception. This can be useful in cases where some cleanup function must be called and the programmer does not wish to try to manually catch every possible error to call it and rethrow.

Note that due to the limitations of C++98, `DEFER` cannot capture any function-local variables. It can only be used to execute stateless or globally available code. In the event that some function local object must be cleaned up, a RAII object such as a smart pointer is likely the superior choice. However, there is still a wide area of use for `DEFER`, especially when writing code which interfaces with C and which uses globally-available functions to perform cleanup.

The C++17 version of defer does not have this restriction. It can safely and accurately capture local variables (by reference), meaning that tasks can be flexibly deferred. For error-handling purposes, the C++17 version also treats all deferred code as non-throwing, as the purpose of defer is to execute this code in the case that there is an active exception. If an exception is thrown when executing deferred code, the program will terminate. The C++17 version also includes a class `defer` which can accept a callable directly.

## Sample Code

```cpp
#include <Windows.h>
#include "cpp98/defer.h"

int initialize_COM_object(){
    CoInitialize(NULL);
    DEFER(CoUninitialize()); //CoUninitialize will be performed on all paths

    CLSID clsid;
    HRESULT result = CLSIDFromProgID(L"some_library",&clsid);
    if(FAILED(result)){
        throw std::runtime_error("Could not get CLSID"); //CoUninitialize automatically called
    }
    
    IClassFactory* factory;
    result = CoGetClassObject(clsid, CLSCTX_INPROC_SERVER ,NULL,IID_IClassFactory, reinterpret_cast<void**>(&factory));
    if(FAILED(result)){
        throw std::runtime_error("Could not get factory object"); //Again, automatically called.
    }
    
    //...
    
    //Several more rounds of such loading later
    int result my_COM_object->GetResult();
    my_COM_object->Release();       //We cannot DEFER this release in C++98 as it depends on a function-local variable
    return result;                  //CoUninitialize() called
}
```
    