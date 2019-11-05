# Compiling Hive_CPP

I highly recommend using Linux for development, but Windows should work as well. If you have any problems compiling you should inform me to get support.

### What you need for compilation:
* A code editor or IDE. I personally use VS_Code.
* A C++ compiler. I use gcc on Linux.
* CMake.
* The source folder of CPP_Hive.
* The Boost libraries.

### Compilation process on Linux. I really don't know about Windows:
1. Open a console in the ```CPP_Hive``` source folder.
2. (Optional, can be done from time to time) Run ```rm -rf build``` to clear the build directory.
3. (Optional, should be done once at least) Run ```cmake -H. -Bbuild```
4. Open a console in the ```CPP_Hive/build``` folder.
5. Run ```-DCMAKE_BUILD_TYPE=Debug .``` or ```-DCMAKE_BUILD_TYPE=Release .```, whichever applies. This sets the build type. 
6. Run ```cmake --build .``` to compile the client.

### Alternatively you could also use the VSCode tasks that are provided with the source.

### The build will produce an executable client which can be found in ```CPP_Hive/bin```.
