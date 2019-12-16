# Compiling Hive_CPP

I highly recommend using Linux for development, but Windows should work as well. If you have any problems compiling you should inform me to get support.

The compiled client will only run on the OS it was compiled on! So Linux is your only option to get a client to run on the system of the Software-Challenge Germany. After compilation the client is completely self sufficient.

To get the client running on the system of the SCG you need to upload a start.sh with the client. This file might look like this: 
``` 
#!/bin/sh
chmod +x CPP_Hive_Client
./CPP_Hive_Client "$@"
```

Note that you should only upload the optimized binary, which you will get by compiling in release mode.
You may also edit the compile options in the ```CMakeLists.txt```. See for yourself what works best.
Some options are there by default, those are options that should work on all machines. I would also recommend ```-march=<arch>``` for optimizations targeting a specified arch. ```-march=native``` will work on your machine, but should not work on the server of the SC, use it only for testing! For the server use ```-march=broadwell``` to archive maximum optimization, as the server runs on an Intel Xeon E5-2620 v4.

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
