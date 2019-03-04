[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|Getting-Started]] > [[Build Instructions|Build-Instructions]]


## Build v0.10.4 on Linux


**Tool Requirements**
The following tools are required in order to build the Movement Analysis Engine.

* git
* gcc (build essential)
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

`git clone -b 'v0.10.4' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and do

1. `cmake .`
2. `make`
3. `sudo make install`

for each project beginning with the libmae project (it is required for all other libmae_* projects). Cmake will check for required libraries (see dependencies for each libmae* project). See the README files in each directory.


### Example: Building the Movement Analysis Engine on Ubuntu 18.04

Note: Instead of exporting the environment variables, you may add them to your `/etc/environment` file or your profile (`~/.profile` or `~/.zprofile`).

#### Preparations: Install Required Tools

Install git, build-essential, java, groovy, gradle, maven and cmake:

`sudo apt install build-essential git openjdk-8-jdk groovy gradle maven cmake`

Set JAVA_HOME environment variable, replace with your path to java (e.g. `/usr/lib/jvm/java-8-openjdk-amd64`):

`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"`


Install SWIG3:

`sudo apt install swig3.0`

#### Preparations: Install Required Libraries

Install opencv, libxml++, boost and sdl2:

`sudo apt install libopencv-dev libxml++2.6-dev libboost-all-dev libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev`

#### Build the Engine

Clone the repository

`git clone -b 'v0.10.4' --single-branch --depth 1 https://github.com/furylynx/MAE.git`

and build libmae:

```
cd MAE/libmae/
cmake .
make
sudo make install
```

Build libmae-java-wrapper (will be installed into local maven repository)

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

Build libmae_eventing:

```
cd ../libmae_eventing/
cmake .
make
sudo make install
```

Go back to home:

`cd`

#### Build Some Examples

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

___