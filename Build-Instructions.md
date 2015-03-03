[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|Getting-Started]]


## Build Instructions

Detailed build instructions for different platforms are provided in here.


## Build On Windows

**Requirements**
The following tools are required in order to build the Movement Analysis Engine from source on a windows machine.

* GIT (e.g. [[MSYSGIT|https://msysgit.github.io/]])
* [[Eclipse-CDT|https://eclipse.org/cdt/]]
* [[MinGW|http://win-builds.org/download.html]] ([[Install MinGW on Windows|Install-MinGW-On-Windows]])
* [[JDK|http://www.oracle.com/technetwork/articles/javase/index-jsp-138363.html]]


### Building libmae

**Dependencies**
MinGW Windows binaries for these dependencies are included in the libmae/lib folder. However, you can download these libraries on your own and link against them instead of the shipped ones.

* [[OpenCV|http://opencv.org/]]
* [[libxml++|http://libxmlplusplus.sourceforge.net/]] (which provides C++ bindings for [[libxml2|http://xmlsoft.org/]])

MinGW binaries for libxml++ are included in the [http://www.gtkmm.org/en/](gtkmm) windows package and can be installed with it. OpenCV is distributed with support for MinGW in some versions and might have to be build from sources. A description on how to compile OpenCV from sources can be found [[here|Build OpenCV]].

**Build Steps**

1) Install the required tools and libraries mentioned above

Libraries are not required when you use the shipped binaries for MinGW.

2) Clone the Git repository

Type `git clone -b master` (or use another branch, see [[branches|https://github.com/furylynx/MAE/branches]]) in terminal.

3) Open the libmae project in eclipse

`File > Import` then select `General > Existing projects into workspace` and choose the `MAE` root folder. Eclipse should find several projects including the libmae* ones. After the import is done, open the libmae project in your workspace.

4) Setup eclipse to use MinGW

MinGW is already chosen for build when selecting `Release-W64` build configuration (`Project > Build Configurations > Set Active > $RELEASE$`). MinGW must be installed as described [[here|Install-MinGW-On-Windows]], especially the PATH environment variable must be set and `make.exe` must be present.

5) Modify Include/library directories

Modify the `GNU C++` Includes `C:/Program Files/Java/jdk1.8.0_05/include/`, `C:/Program Files/Java/jdk1.8.0_05/include/win32/`, `C:/MinGW-W64/mingw64/include/` and `C:/MinGW-W64/mingw64/x86_64-w64-mingw32/include/c++` according to your MinGW and Java versions and paths. These settings are available on `Project settings > C/C++ General > Paths and Symbols` when selecting the Build configuration (e.g. `Release-W64`).

Further modification are required when using other paths for the required libraries (Includes and Library Paths).

6) Compile the project


### Building libmae_eventing

**Dependencies**
* libmae (see above)
* [[Boost|http://www.boost.org/]]

**Build Steps**

1) (Install the required tools and libraries mentioned above)

Libraries are not required when you use the shipped binaries for MinGW.

2) (Clone the Git repository)

Type `git clone -b master` (or use another branch, see [[branches|https://github.com/furylynx/MAE/branches]]) in terminal.

3) Open the libmae_eventing project in eclipse

(`File > Import` then select `General > Existing projects into workspace` and choose the `MAE` root folder. Eclipse should find several projects including the libmae* ones.)
Open the libmae_eventing project in your workspace.

4) Setup eclipse to use MinGW

MinGW is already chosen for build when selecting `Release-W64` build configuration (`Project > Build Configurations > Set Active > $RELEASE$`). MinGW must be installed as described [[here|Install-MinGW-On-Windows]], especially the PATH environment variable must be set and `make.exe` must be present.

5) Modify Include/library directories

Modify the `GNU C++` Includes `C:/MinGW-W64/mingw64/include/` and `C:/MinGW-W64/mingw64/x86_64-w64-mingw32/include/c++` according to your MinGW version and path. These settings are available on `Project settings > C/C++ General > Paths and Symbols` when selecting the Build configuration (e.g. `Release-W64`).

Further modification are required when using other paths for the required libraries (Includes and Library Paths).

6) Compile the project

### Building libmae_demo

**Dependencies**
* libmae (see above)
* [[SDL 2.0|http://www.libsdl.org/]]

MinGW binaries for SDL can be downloaded.

**Build Steps**

1) (Install the required tools and libraries mentioned above)

Libraries are not required when you use the shipped binaries for MinGW.

2) (Clone the Git repository)

Type `git clone -b master` (or use another branch, see [[branches|https://github.com/furylynx/MAE/branches]]) in terminal.

3) Open the libmae_demo project in eclipse

(`File > Import` then select `General > Existing projects into workspace` and choose the `MAE` root folder. Eclipse should find several projects including the libmae* ones.)
Open the libmae_demo project in your workspace.

4) Setup eclipse to use MinGW

MinGW is already chosen for build when selecting `Release-W64` build configuration (`Project > Build Configurations > Set Active > $RELEASE$`). MinGW must be installed as described [[here|Install-MinGW-On-Windows]], especially the PATH environment variable must be set and `make.exe` must be present.

5) Modify Include/library directories

Modify the `GNU C++` Includes `C:/MinGW-W64/mingw64/include/` and `C:/MinGW-W64/mingw64/x86_64-w64-mingw32/include/c++` according to your MinGW version and path. These settings are available on `Project settings > C/C++ General > Paths and Symbols` when selecting the Build configuration (e.g. `Release-W64`).

Further modification are required when using other paths for the required libraries (Includes and Library Paths).

6) Compile the project

### Building libmae_nite

**Dependencies**
* libmae (see above)
* [[OpenNI/NiTE|http://structure.io/openni]] (OpenNI 1.5.7, NiTE 1.5.2, Sensor 5.1.6.6)

Since the OpenNI project site was closed, OpenNI/NiTE binaries are harder to find. Typically they are shipped with depth sensors depending on OpenNI. Additionally, they can be found on different websites (search for "openni nite download"). However, libmae does not dependend on the NiTE skeleton. Not using NiTE requires you to implement your own skeleton generator from the raw sensor data (image+depth). An interesting project to be mentioned here is the [[Skeltrack|https://github.com/joaquimrocha/Skeltrack]] library.

**Build Steps**

1) (Install the required tools and libraries mentioned above)

Libraries are not required when you use the shipped binaries for MinGW.

2) (Clone the Git repository)

Type `git clone -b master` (or use another branch, see [[branches|https://github.com/furylynx/MAE/branches]]) in terminal.

3) Open the libmae_nite project in eclipse

(`File > Import` then select `General > Existing projects into workspace` and choose the `MAE` root folder. Eclipse should find several projects including the libmae* ones.)
Open the libmae_nite project in your workspace.

4) Setup eclipse to use MinGW

MinGW is already chosen for build when selecting `Release-W64` build configuration (`Project > Build Configurations > Set Active > $RELEASE$`). MinGW must be installed as described [[here|Install-MinGW-On-Windows]], especially the PATH environment variable must be set and `make.exe` must be present.

5) Modify Include/library directories

Modify the `GNU C++` Includes `C:/Program Files/Java/jdk1.8.0_05/include/`, `C:/Program Files/Java/jdk1.8.0_05/include/win32/`, `C:/MinGW-W64/mingw64/include/` and `C:/MinGW-W64/mingw64/x86_64-w64-mingw32/include/c++` according to your MinGW and Java versions and paths. These settings are available on `Project settings > C/C++ General > Paths and Symbols` when selecting the Build configuration (e.g. `Release-W64`).

Further modification are required when using other paths for the required libraries (Includes and Library Paths).

6) Compile the project


## Build On Linux

**Requirements**
The following tools are required in order to build the Movement Analysis Engine from source on a linux machine.

* GIT
* [[Eclipse-CDT|https://eclipse.org/cdt/]] for compiling the eclipse project
* GCC


### Building the Movement Analysis Engine using Autotools Scripts

Download the [[sources|MAE-Sources]]. Using the code from the git repository will require further steps (see below). Extract the archives and do:

1. `./configure --prefix=/usr/lib/`
2. `make`
3. `sudo make install`

for each project beginning with the libmae project (it is required for all other libmae_* projects). The configure script will check for the required libraries (see dependencies for each libmae* project). `libmae_eventing` might require the boost library path to be set for the configure script (e.g. `./configure --prefix=/usr/lib/ --with-boost-libdir=/usr/lib/x86_64-linux-gnu`).


**Prepare the GIT Code for Autotools Scripts**

Type

1. `./prepare_autotools.sh`
2. `./autogen.sh`

for each project to generate the configure scripts and makefiles. This requires autotools to be installed on your system (autoconf, automake, libtool, autoconf-archive).

### Building the Movement Analysis Engine using Eclipse

Instructions will be provided soon.