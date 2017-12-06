[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|Getting-Started]] > [[Build Instructions|Build-Instructions]]


## Build v0.9.0 on Linux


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

___