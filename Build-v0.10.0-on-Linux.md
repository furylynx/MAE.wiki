[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|Getting-Started]] > [[Build Instructions|Build-Instructions]]


## Build v0.10.0 on Linux


**Tool Requirements**
The following tools are required in order to build the Movement Analysis Engine.

* git
* gcc (build essential)
* cmake
* java
* groovy
* gradle
* swig

**Library Requirements**
The following libraries are required for building the Movement Analysis Engine.

* opencv2
* xml++
* sdl2 (+ sdl2-image, sdl2-ttf)
* boost

### Building the Movement Analysis Engine

Clone the repository

`git clone -b 'v0.10.0' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and do

1. `cmake .`
2. `make`
3. `sudo make install`

for each project beginning with the libmae project (it is required for all other libmae_* projects). Cmake will check for required libraries (see dependencies for each libmae* project). See the README files in each directory.


### Example: Building the Movement Analysis Engine on Ubuntu 16.04

Note: Instead of exporting the environment variables, you may add them to your `/etc/environment` file or your profile (`~/.profile` or `~/.zprofile`).

#### Preparations: Install Required Tools

Install git,build-essential,java,groovy:

`sudo apt install build-essential git openjdk-8-jdk groovy`

Set JAVA_HOME environment variable, replace with your path to java (e.g. `/usr/lib/jvm/java-8-openjdk-amd64`):

`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"`

Install cmake (>= 3.8). Currently Ubuntu does not ship with a compatible cmake, hence we install it manually (here, we install cmake v3.10, feel free to use the latest version):

```
wget https://cmake.org/files/v3.10/cmake-3.10.0.tar.gz
tar xvf cmake-3.10.0.tar.gz
cd cmake-3.10.0
./bootstrap
make
sudo make install
cd
```

Install a recent version of gradle (here, we use sdk man for this):

```
curl -s "https://get.sdkman.io" | bash
source "~/.sdkman/bin/sdkman-init.sh"
sdk install gradle 4.3.1
```

Install SWIG3:

`sudo apt install swig3.0`

#### Preparations: Install Required Libraries

Install opencv,libxml++,boost and sdl2:

`sudo apt install libopencv-dev libxml++2.6-dev libboost-all-dev libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev`

#### Build the Engine

Clone the repository

`git clone -b 'v0.10.0' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and build libmae:

```
cd MAE/libmae/
cmake .
make
sudo make install
```

Build libmae-java-wrapper (will be installed into loval maven repository)

```
cd ../libmae-java-wrapper/
gradle install
```

Build libmae_demo:

```
cd ../libmae_demo/
cmake .
make
sudo make install
```

To use libmae_demo on the machine, a .pc file for boost will be required. Type (here, we use `vi`, you may want to use the editor of your choice)

`sudo vi /usr/local/share/pkgconfig/libboost-system.pc`

and paste the following content to the file (please check the paths and version, modify accordingly):

```
# Package Information for pkg-config

prefix=/usr/lib/
exec_prefix=/usr/lib/
libdir=/usr/lib/x86_64-linux-gnu/
includedir_old=/usr/include/boost
includedir_new=/usr/include/

Name: libboost-system
Description: Boost System Library
Version: 1.58.0

Libs: -L${exec_prefix}/lib -lboost_system
Cflags: -I${includedir_old} -I${includedir_new}
```

Build libmae_eventing:

```
cd ../libmae_eventing/
cmake .
make
sudo make install
```

Go back to home:

`cd`

#### Build Some Samples

Build and run minimal libmae sample:

```
cd ~/MAE/samples/minimal-libmae/
cmake .
make
./minimal-libmae
```

Build and run minimal libmae java sample:

```
cd ~/MAE/samples/minimal-libmae-java/
gradle run
```

Build and run laban-sequence-converter:

```
cd ~/MAE/samples/laban-sequence-converter/
cmake .
make
./laban-sequence-converter
```

#### Export LD_LIBRARY_PATH for Binaries

To run binaries, it might be required to point the LD_LIBRARY_PATH to the cmake install path (e.g. /usr/local/lib):

`export LD_LIBRARY_PATH=/usr/local/lib/`

___