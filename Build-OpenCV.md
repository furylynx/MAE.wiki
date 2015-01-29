[[ https://raw.githubusercontent.com/furylynx/MAE/master/mae_droid_large.png | alt=MAE Logo | height = 100px ]] 
***
[[Home|Home]] > [[Getting Started|GettingStarted]]  > [[Build Instructions|BuildInstructions]]


## Build OpenCV from sources

**Requirements**
The following tools are required in order to build OpenCV from sources.

* [[MinGW|http://www.mingw.org/]]
* [[CMake|http://www.cmake.org/]]

### Build Steps

1. Download OpenCV and extract it
2. Create a new folder in the opencv folder named 'build-mingw'
2. Run cmake-gui and select the 'sources' folder for input and the 'build-mingw' folder for output
3. Click Configure in cmake-gui
4. Click Generate in cmake-gui
5. Open terminal and navigate to the 'build-mingw' folder
6. Run `make` (or `mingw32-make`)
7. Run `make install` (or `mingw32-make install`)

## Possible Issues

* The linker can't find libvfw32.a when building highgui: Copy `libmsvfw32.a` in MinGW's lib folder to `libvfw32.a`.