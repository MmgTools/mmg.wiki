# I/ Link with the mmg libraries

By default, the `make install` command installs the libraries into the **_/usr/local/lib_** directory. The header files are located into the **_/usr/local/include_** directory.

## 1) Link with the mmg libraries using CMake

You can use:
  * the [**_FindMMG.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg.cmake) file to automatically find the **mmg library**;
  * the [**_FindMMG2D.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg2d.cmake) file to automatically find the **mmg2d library**;
  * the [**_FindMMGS.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmgs.cmake) file to automatically find the **mmgs library**;
  * the [**_FindMMG3D.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg3d.cmake) file to automatically find the **mmg3d library**. 

If the package fails, you can help it by:
  * setting the **_MMG\_DIR_** environment variable to your mmg directory path: 
```
export MMG_DIR=<your_mmg_directory_path>
```
  * or setting the **_MMG\_DIR_** CMake variable to your mmg directory path:
```
SET(MMG_DIR <your_mmg_directory_path>)
```

### **_FindMMG.cmake_** package

The **_FindMMG.cmake_** package defines the **MMG_INCLUDE_DIRS** and the **MMG_LIBRARIES** variables. <br/>
To link a program named **YOUR_TARGET** with the mmg library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 FIND_PACKAGE(MMG)
 INCLUDE_DIRECTORIES(${MMG_INCLUDE_DIRS})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG_LIBRARIES})
 ```

Don't forget to include the mmg library headers to your program:
```
#include "mmg/libmmg.h"
```

### **_FindMMG<X>.cmake_** package

The **_FindMMG<X>.cmake_** package, <X> being replace by 2D, S or 3D,  defines the **MMG<X>_INCLUDE_DIRS** and the **MMG<X>_LIBRARIES** variables. <br/>
To link a program named **YOUR_TARGET** with the mmg<X> library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMMG<X>.cmake)
 INCLUDE_DIRECTORIES(${MMG<X>_INCLUDE_DIRS})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG<X>_LIBRARIES})
 ```

Don't forget to include the mmg<X> library headers to your program:
```
#include "mmg/mmg<X>/libmmg<X>.h"
```

## 2) Link with the mmg libraries in command line
We supposed in the following that:
  * you want to compile a program with only one file, the **_main.c_** file;
  * the mmg libraries are installed in the **_\<LIB_PATH\>_** directory and the header files in the **_\<INCLUDE_PATH\>_** one (default configuration);
  * the scotch library is installed in the **_\<SCOTCH_PATH\>_** directory.

Here we use the example of the mmg3d library.  
You must compile specifying:
  * the **mmg3d** include directory with the **-I** option;
  * the **mmg3d** library location with the **-L** option;
  * the **mmg3d** library name with the **-l** option.

```Shell
 gcc main.c -I<INCLUDE_PATH> -L<LIB_PATH> -L<SCOTCH_PATH> -lmmg3d -lscotch -lscotcherr -lm
```
Note that mmg uses the math library thus, it may be needed to link with it (**-lm** option). If you have build mmg without scotch, just remove the variables related to it:
```Shell
 gcc main.c -I<INCLUDE_PATH> -L<LIB_PATH> -lmmg3d -lm
```
It may be needed to add the path toward the libraries directory to your **LD_LIBRARY_PATH** environment variable:
```
export LD_LIBRARY_PATH=<LIB_PATH>:$LD_LIBRARY_PATH
```

Don't forget to include the mmg3d library headers to your program:
```
#include "mmg/mmg3d/libmmg3d.h"
```
## Fortran users
Note that depending on the extension of your fortran's files (and on your compiler), you may need to enable the preprocessing step to link with the **Mmg** libraries.

For example, **gfortran** enables automatically the preprocessing for **.F90** files but not for **.f90** ones. 
Thus, to compile the **_main.f90_** file that use the **Mmg** API functions, you must add the **-cpp** option to **gfortran**:
```
gfortran -cpp main.f90 -lmmg3d -lscotch -lscotcherr -lm
```

## Linking with dynamic library under Mac OS X
To avoid trouble with the **rpath** under Mac OS X just add `-Wl,-rpath,<LIB_PATH>` to your compilation command line:
```Shell
 gcc main.c -I/usr/local/include/ -L/usr/local/lib -lmmg3d -lm -Wl,-rpath,<LIB_PATH>
```

Please refers to your compiler documentation for further informations.


# II/ Usage examples
You can find examples of the use of the **mmg** libraries in the [**_libexamples_**](https://github.com/MmgTools/mmg/tree/master/libexamples) subfolder (see the [projects source tree](https://github.com/MmgTools/mmg/wiki/Developers-wiki#projects-source-tree) section of the wiki for the description of the **_libexamples_** directory).

As the Mmg3d library and API have been developped first, you will find more examples in the **_libexamples/mmg3d_** folder than in the other ones. Note that the APIs of the 3 codes works in the same way except that:
  * you will have to use the suitable prefix : **MMG3D_** for mmg3d, **MMG2D_** for mmg2d or **MMGS_* for mmgs);
  * in 2D, the **MMG2D_Set_vertex** function takes 2D coordinates while the **MMGS_Set_vertex** and **MMG3D_Set_vertex** functions takes 3D coordinates.
  * ...

A short summary of the place to find the informations you need:
  * **_libexamples/mmg3d/adaptation_example0_** shows how to call the Mmg3d library with using default parameters;
    *  **_libexamples/mmg3d/adaptation_example0/example0_a_** simply call the mesh adaptation library. Inputs/outputs are done using the API functions that read/write .mesh/.sol files;
    *  **_libexamples/mmg3d/adaptation_example0/example0_b_** call the adaptation library but inputs/outputs are done using setters and getters to transfer a mesh and a size map already stored in arrays (in the solver structures for example) to Mmg entities by entities.
 * **_libexamples/mmg3d/adaptation_example0_fortran_** matches the previous examples but for fortran users;
 * **_libexamples/mmg3d/adaptation_example2_** shows how to customize some of the parameters of Mmg;
 * **_libexamples/mmg3d/IsosurfDiscretization_example0_** call the library of isovalue discretisation;
 * **_libexamples/mmg3d/LagrangianMotion_example0_** call the library that perform lagrangian motion.