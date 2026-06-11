The following commands can be used to build and run unit tests on platforms with appropriate tools:

```
mkdir build
cd build
cmake -G Ninja ..
ninja
ninja unit-tests
```

You may use the 'junit' target instead of the 'unit-tests' if you wish test results to be produced in the JUNIT format.

CMake can produce build files for other build systems which may or may not work (we generally only test Ninja builds). For instance, CMake can produce MS Visual Studio project files for [building with Visual C++](./Building%20on%20Windows%20using%20Microsoft%20Visual%20C++).