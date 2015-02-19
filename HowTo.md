[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|Getting-Started]]


## How-to

Detailed instructions on how to use the Movement Analysis Engine are provided in here.

## Use C++ libmae* Libraries

The following two settings are required for all C++ libmae* libraries:

**Includes**
The paths where required headers reside.

**Library Paths**
The paths where required library binaries (e.g. *.so or *.dll) reside.

### Use libmae

**Includes**

* libmae

**Library Paths**

* libmae
* opencv_core
* libxml++

### Use libmae_demo

**Includes**

* libmae
* SDL

**Library Paths**

* libmae + dependencies (see above)
* SDL2
* SDL2_ttf
* SDL2_image

### Use libmae_eventing

**Includes**

* libmae
* boost
* libxml++

**Library Paths**

* libmae + dependencies (already includes libxml++)
* boost

### Use libmae_nite

**Includes**

* libmae
* OpenNI (1.x)

**Library Paths**

* libmae + dependencies (already includes libxml++)
* OpenNI (1.x)

## Use Java MAE*Java Libraries

Here, the usage of the MAE*Java Java wrappers is described.

### Use MAEJava

Include the MAEJava jar in your project (add it to the Java build path) and have the libmae binary and its dependencies available. This means that the folder in which the libmae binary resides must be in the search path of your system. This can be done by adding them to the environment variables (e.g. on Windows platforms added to the `PATH` or on linux systems added to the `LD_LIBRARY_PATH`) or having the binary present in the same folder as the compiled Java code. 

### Use MAENiteJava

Include the MAENiteJava and MAEJava jars in your project (add it to the Java build path) and have the libmae and libmae_nite binaries and their dependencies available. This means that the folders in which the libmae and libmae_nite binaries reside must be in the search path of your system. This can be done by adding them to the environment variables (e.g. on Windows platforms added to the `PATH` or on linux systems added to the `LD_LIBRARY_PATH`) or having the binaries present in the same folder as the compiled Java code. 