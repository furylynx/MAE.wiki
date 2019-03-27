[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]]
***
[[Home|Home]] > [[Getting Started|Getting-Started]] > [[Build Instructions|Build-Instructions]]


## Build v0.10.5 on Windows using VCPKG


**Tool Requirements**
The following tools are required in order to build the Movement Analysis Engine.

* git
* visual studio compiler
* vcpkg
* cmake
* java
* groovy
* gradle
* maven
* swig

**Library Requirements**
The following libraries are required for building the Movement Analysis Engine.

* opencv2
* xml++
* sdl2 (+ sdl2-image, sdl2-ttf)
* boost

### Building the Movement Analysis Engine

Clone the repository

`git clone -b 'v0.10.5' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and build each project beginning with the libmae project (it is required for all other libmae_* projects). Cmake will check for required libraries (see dependencies for each libmae* project). See the README files in each directory.


### Example: Building the Movement Analysis Engine on Windows 10 using VCPKG

#### Preparations: Install Required Tools

We use [Chocolatey](https://chocolatey.org/) to install required tools. Follow the [instructions](https://chocolatey.org/install) to install it.

Install git, java, groovy, gradle, maven, swig and visualstudio2017buildtools:

`choco install git jdk8 groovy gradle maven swig visualstudio2017buildtools`


Install CMake:

`choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'`

### Install Required SDKs

Run the Visual Studio Installer and modify the Visual Studio Build Tools to install:

* C++ Build Tools (Visual C++ build tools)
* Windows SDK (Universal Windows platform build tools)
* A specific SDK version (e.g. Windows 10 SDK (10.0.17763.0) or Microsoft.VisualStudio.Component.Windows10SDK.1713)
* Nuget package manager (see individual components tab)
* Nuget targets and build tasks (see individual components tab)
* English language pack (Language Packs)

#### Preparations: Install Required Libraries with VCPKG

First, you need to clone, bootstrap and integrate [VCPKG](https://github.com/Microsoft/vcpkg):

```
git clone https://github.com/Microsoft/vcpkg.git C:\tools\
cd C:\tools\vcpkg\
.\bootstrap-vcpkg.bat
.\vcpkg integrate install
```

Set the target architecture (feel free to add VCPKG_DEFAULT_TRIPLET to your system environment variables):

`set VCPKG_DEFAULT_TRIPLET=x64-windows`

Now, you can install required packages:

```
cd C:\tools\vcpkg
.\vcpkg install opencv libxmlpp sdl2 sdl2-image sdl2-ttf boost
```

Go back to home:
`cd %HOMEPATH%`

#### Build the Engine

Clone the repository

`git clone -b 'v0.10.5' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and build libmae (**NOTE** `cmake --build . --target install --config Release` may require administrative privileges and hence, may require to be run in an elevated command prompt):

```
cd MAE/libmae/
cmake . -DCMAKE_TOOLCHAIN_FILE=C:\tools\vcpkg\scripts\buildsystems\vcpkg.cmake -DMAE_STATIC=true -G "Visual Studio 15 2017 Win64" -DWRAP_CSHARP=true
cmake --build . --target install --config Release
```

Build libmae-java-wrapper (will be installed into the local maven repository)

```
cd ../libmae-java-wrapper/
gradle install
```

Build libmae_demo (**NOTE** `cmake --build . --target install --config Release` may require administrative privileges and hence, may require to be run in an elevated command prompt):

```
cd ../libmae_demo/
cmake . -DCMAKE_TOOLCHAIN_FILE=C:\tools\vcpkg\scripts\buildsystems\vcpkg.cmake -DMAE_STATIC=true -G "Visual Studio 15 2017 Win64"
cmake --build . --target install --config Release
```

Build libmae_eventing (**NOTE** `cmake --build . --target install --config Release` may require administrative privileges and hence, may require to be run in an elevated command prompt):

```
cd ../libmae_eventing/
cmake . -DCMAKE_TOOLCHAIN_FILE=C:\tools\vcpkg\scripts\buildsystems\vcpkg.cmake -DMAE_STATIC=true -G "Visual Studio 15 2017 Win64"
cmake --build . --target install --config Release
```

Go back to home:

`cd %HOMEPATH%`

#### Build Some Examples

Build and run minimal libmae sample:

```
cd %HOMEPATH%/MAE/samples/minimal-libmae/
cmake . -DCMAKE_TOOLCHAIN_FILE=C:\tools\vcpkg\scripts\buildsystems\vcpkg.cmake -G "Visual Studio 15 2017 Win64"
cmake --build . --config Release
Release\minimal-libmae.exe
```

Build and run minimal libmae java sample (edit librarypath according to your system). You may need to add "C:\Program Files\mae\bin" and "C:\tools\vcpkg\installed\x64-windows\bin" to your PATH environment variable:

```
cd %HOMEPATH%/MAE/samples/minimal-libmae-java/
gradle run -Plibrarypath="C:/Program Files/mae/lib/jni/"
```

Build and run laban-sequence-converter:

```
cd %HOMEPATH%/MAE/samples/laban-sequence-converter/
cmake . -DCMAKE_TOOLCHAIN_FILE=C:\tools\vcpkg\scripts\buildsystems\vcpkg.cmake -G "Visual Studio 15 2017 Win64"
cmake --build . --config Release
Release\laban-sequence-converter.exe
```

Build and run minimal libmae csharp example. You may need to add "C:\Program Files\mae\bin" and "C:\tools\vcpkg\installed\x64-windows\bin" to your PATH environment variable:

```
cd %HOMEPATH%/MAE/samples/minimal-libmae-csharp/
cmake . -G "Visual Studio 15 2017 Win64"
cmake --build . --config Release
Release\minimal-libmae-csharp.exe
```

___
