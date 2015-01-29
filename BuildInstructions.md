[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|GettingStarted]]


## Build Instructions

Detailed build instructions for different platforms are provided in here.


## Build On Windows

**Requirements**
The following tools are required in order to build the Movement Analysis Engine from source on a windows machine.

* GIT (e.g. [[MSYSGIT|https://msysgit.github.io/]])
* [[Eclipse-CDT|https://eclipse.org/cdt/]]
* [[MinGW|http://www.mingw.org/]]
* [[JDK|http://www.oracle.com/technetwork/articles/javase/index-jsp-138363.html]]

Please note that MinGW has an error on string conversions that is currently not fixed. For details [stackoverflow](http://stackoverflow.com/questions/8542221/stdstoi-doesnt-exist-in-g-4-6-1-on-mingw#) and [GCC Bugzilla](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=37522). A description on how to handle this issue is given [[here|MinGWStringConversionIssue]].

### Building libmae

**Dependencies**
* [[OpenCV|http://opencv.org/]]
* [[libxml++|http://libxmlplusplus.sourceforge.net/]] (which provides C++ bindings for [[libxml2|http://xmlsoft.org/]])

For both libraries, MinGW binaries can be downloaded. libxml++ is included in the [http://www.gtkmm.org/en/](gtkmm) windows package and can be installed with it. 

**Build Steps**

1. Install the required tools and libraries mentioned above
2. Clone the Git repository
3. Open the libmae project in eclipse
4. Setup eclipse to use MinGW
5. Modify Include/library directories
6. Compile the project

More information will be added here soon.



### Building libmae_eventing

**Dependencies**
* libmae (see above)
* [[Boost|http://www.boost.org/]]

**Build Steps**

1. (Install the required tools and libraries mentioned above)
2. (Clone the Git repository)
3. Open the libmae_eventing project in eclipse
4. Setup eclipse to use MinGW
5. Modify Include/library directories
6. Compile the project

### Building libmae_demo

**Dependencies**
* libmae (see above)
* [[SDL 2.0|http://www.libsdl.org/]]

MinGW binaries for SDL can be downloaded.

**Build Steps**

1. (Install the required tools and libraries mentioned above)
2. (Clone the Git repository)
3. Open the libmae_demo project in eclipse
4. Setup eclipse to use MinGW
5. Modify Include/library directories
6. Compile the project

### Building libmae_nite

**Dependencies**
* libmae (see above)
* [[OpenNI/NiTE|http://structure.io/openni]]

Since the OpenNI project site was closed, OpenNI/NiTE binaries are harder to find. Typically they are shipped with depth sensors depending on OpenNI. Additionally, they can be found on different websites (search for "openni nite download"). However, libmae does not dependend on the NiTE skeleton. Not using NiTE requires you to implement your own skeleton generator from the raw sensor data (image+depth). An interesting project to be mentioned here is the [https://github.com/joaquimrocha/Skeltrack](Skeltrack) library.

**Build Steps**

1. (Install the required tools and libraries mentioned above)
2. (Clone the Git repository)
3. Open the libmae_nite project in eclipse
4. Setup eclipse to use MinGW
5. Modify Include/library directories
6. Compile the project


## Build On Linux

**Requirements**
The following tools are required in order to build the Movement Analysis Engine from source on a linux machine.

* GIT
* [[Eclipse-CDT|https://eclipse.org/cdt/]] for compiling the eclipse project / autotools configure-make-install is also provided
* GCC


### Building the Movement Analysis Engine using Autotools Scripts

Do

1. ./configure --prefix=/usr/lib/
2. make
3. sudo make install

for each project beginning with the libmae project (it is required for all other libmae_* projects). Configure will check for the required libraries (see dependencies for each libmae* project).

! Please note that the configure scripts are not available, yet.

### Building the Movement Analysis Engine using Eclipse

Instructions will be provided soon.