[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]]
***
[[Home|Home]] > [[Getting Started|Getting-Started]] > [[Build Instructions|Build-Instructions]]


## Build v0.10.5 on Windows using MSYS2


**Tool Requirements**
The following tools are required in order to build the Movement Analysis Engine.

* git
* mingw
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


### Example: Building the Movement Analysis Engine on Windows 10 using MSYS2

#### Preparations: Install Required Tools

We use [Chocolatey](https://chocolatey.org/) to install required tools. Follow the [instructions](https://chocolatey.org/install) to install it.

Install git, java, groovy, gradle, maven, swig and msys2:

`choco install git jdk8 groovy gradle maven swig msys2`


Install CMake:

`choco install cmake --installargs 'ADD_CMAKE_TO_PATH=System'`

#### Preparations: Install Required Libraries with MSYS2

First, you need to allow the MSYS2 shell to use the full path making it possible to use packages installed in the system (not specifically for MSYS2). To do so, edit both, the msys2.ini and the mingw64.ini in the MSYS2 install directory (typically `C:\tools\msys64\`). In both files, you should find a line 

`#MSYS2_PATH_TYPE=inherit`

Uncomment the line (remove the # from the line) and save the file.

Next, you may start the mingw64 shell by starting `mingw64.exe` (typically `C:\tools\msys64\mingw64.exe`) and install make, build toolchain, as well as opencv, libxml++, boost and sdl2 by typing:

`pacman -Sy git make ming-w64-x86_64-cmake ming-w64-x86_64-toolchain mingw-w64-x86_64-libxml++2.6 mingw-w64-x86_64-opencv mingw-w64-x86_64-boost mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-SDL2_ttf`

When asked which to install, hit enter (installs default, namely all listed packages).

#### Build the Engine

Clone the repository

`git clone -b 'v0.10.5' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and build libmae:

```
cd MAE/libmae/
cmake . -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/mingw64/
make
make install
```

Build libmae-java-wrapper (will be installed into the local maven repository)

```
cd ../libmae-java-wrapper/
gradle install
```

Build libmae_demo:

```
cd ../libmae_demo/
cmake . -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/mingw64/
make
make install
```

Build libmae_eventing:

```
cd ../libmae_eventing/
cmake . -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/mingw64/
make
make install
```

Go back to home:

`cd`

#### Build Some Examples

Build and run minimal libmae sample:

```
cd ~/MAE/samples/minimal-libmae/
cmake . -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/mingw64/
make
./minimal-libmae.exe
```

Build and run minimal libmae java sample (edit librarypath according to your system):

```
cd ~/MAE/samples/minimal-libmae-java/
gradle run -Plibrarypath=C:/tools/msys64/mingw64/lib/jni/
```

Build and run laban-sequence-converter:

```
cd ~/MAE/samples/laban-sequence-converter/
cmake . -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=/mingw64/
make
./laban-sequence-converter.exe
```

___
