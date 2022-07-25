# CMake Support

It is possible to build z88dk projects with CMake. Use the following extra arguments to your CMake project when generating:

```
cmake -DZCCTARGET=<target eg zx> -DCMAKE_TOOLCHAIN_FILE=/usr/local/share/z88dk/cmake/Toolchain-zcc.cmake <project folder>
```