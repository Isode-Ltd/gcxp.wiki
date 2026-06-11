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

### Building on Windows using Microsoft Visual C++

This article discusses how to build and GCXP unit tests using Microsoft Visual Studio with Boost.Test built from source. There are many other ways to do accomplish the same ends.

Note: The GCXP Stream API is not available on Windows and hence neither are the consumer/producer example programs.

Install MS Visual C++
---------------------

Visual Studio 2019 should be installed with at least the following components (or, if newer versions are available, them):

* C++ core features
* MSVC v142 - VS 2019 C++ x64/x86 build tools (v14.20)
* Windows 10 SDK (10.0.17763.0)

It is recommend that only one version of Visual Studio be installed and that this be installed for only the latest C++ compiler toolkit and SDKs. This helps ensure everything is built consistently.

You may alternatively use the latest Visual C++ 2017 as provided by Visual Studio 2017. However, at the time of this writing, Microsoft was not providing an installer for the latest Visual Studio 2017. Instead one had to use a v15.0 installer and upgrade from there to 15.9. Once installed, the Windows SDK should be replaced with the latest.

Note: While the GCXP headers are believed to be compatible with Visual C++ 2014, GCXP unit tests will not compile due to Visual C++ 2014 not having sufficient C++14 support. If you still using Visual C++ 2014, we recommend you consider updating.

Installing CMake
----------------

For Visual C++ 2019 builds, you must have CMake 3.14.3 or better installed. The version provided by Visual Studio 2019 (and 2017) is too old. Install the latest from [cmake.org](https://cmake.org). CMake should be added to the system PATH for all users.

Installing Ninja
----------------

While Visual Studio can provide a copy of ninja, it is not the latest. It is recommend you download and install the latest from [ninja-build.org](https://ninja-build.org). The ninja.exe within the .zip should be placed in folder that is in the system PATH for all users.

Install Boost.Test
------------------

Download latest Boost source from [boost.org](https://www.boost.org) and extract the source into a folder. From the boost source folder, issue the following commands from a *x86 Native Tools Command Prompt for VS 2019* window:

```
cd <Boost-Source-Folder>
bootstrap.bat
b2 --build-type=complete architecture=x86 address-model=64 install
```

This will install Boost.Test and its Boost dependencies to C:\Boost. Add C:\Boost\lib to the system PATH to allow exe loader to find Boost DLLs.

Cloning GCXP
------------

Use your favorite [Git](https://git-scm.com) client to clone the GCXP repository <https://bitbucket.org/isode/gcxp.git> and submodules and checkout the `production` branch. Using the [git-clone(1)](https://git-scm.com/docs/git-clone) CLI, the command `git clone -b production --recurse-submodules https://bitbucket.org/isode/gcxp.git` accomplishes this.

Build and run GCXP Unit Tests
-----------------------------

In a *x86 Native Tools Command Prompt for VS 2019* window, run the following commands:

```
mkdir build
cd build
cmake -G Ninja ..
ninja
ninja unit-tests
```