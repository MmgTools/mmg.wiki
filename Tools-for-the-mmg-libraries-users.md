# I/ Link with the mmg libraries

By default, the `make install` command installs the libraries into the **_/usr/local/lib_** directory. The header files are located into the **_/usr/local/include_** directory.

## 1) Link with the mmg libraries using CMake

You can use:
  * the [**_FindMmg.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg.cmake) file to automatically find the **mmg library**;
  * the [**_FindMmg2d.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg2d.cmake) file to automatically find the **mmg2d library**;
  * the [**_FindMmgs.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmgs.cmake) file to automatically find the **mmgs library**;
  * the [**_FindMmg3d.cmake_**](https://github.com/MmgTools/mmg/blob/develop/cmake/tools/FindMmg3d.cmake) file to automatically find the **mmg3d library**. 

If the package fails, you can help it by:
  * setting the **_MMG\_DIR_** environment variable to your mmg directory path: 
```
export MMG_DIR=<your_mmg_directory_path>
```
  * or setting the **_MMG\_DIR_** CMake variable to your mmg directory path:
```
SET(MMG_DIR <your_mmg_directory_path>)
```

### **_FindMmg.cmake_** package

The **_FindMmg.cmake_** package defines the **MMG_INCLUDE_DIR** and the **MMG_LIBRARY** variables. <br/>
To link a program named **YOUR_TARGET** with the mmg library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmg.cmake)
 INCLUDE_DIRECTORIES(${MMG_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG_LIBRARY})
 ```

Don't forget to include the mmg library headers to your program:
```
#include "mmg/libmmg.h"
```

### **_FindMmg2d.cmake_** package

The **_FindMmg2d.cmake_** package defines the **MMG2D_INCLUDE_DIR** and the **MMG2D_LIBRARY** variables. <br/>
To link a program named **YOUR_TARGET** with the mmg2d library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmg2d.cmake)
 INCLUDE_DIRECTORIES(${MMG2D_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG2D_LIBRARY})
 ```

Don't forget to include the mmg2d library headers to your program:
```
#include "mmg/mmg2d/libmmg2d.h"
```

### **_FindMmgs.cmake_** package

The **_FindMmgs.cmake_** package defines the **MMGS_INCLUDE_DIR** and the **MMGS_LIBRARY** variables. <br/>
To link a program named **YOUR_TARGET** with the mmgs library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmgs.cmake)
 INCLUDE_DIRECTORIES(${MMGS_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMGS_LIBRARY})
 ```

Don't forget to include the mmgs library headers to your program:
```
#include "mmg/mmgs/libmmgs.h"
```

### **_FindMmg3d.cmake_** package

The **_FindMmg3d.cmake_** package defines the **MMG3D_INCLUDE_DIR** and the **MMG3D_LIBRARY** variables.<br/>
To link a program named **YOUR_TARGET** with the mmg3d library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmg3d.cmake)
 INCLUDE_DIRECTORIES(${MMG3D_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG3D_LIBRARY})
 ```

Don't forget to include the mmg3d library headers to your program:
```
#include "mmg/mmg3d/libmmg3d.h"
```

## 2) Link with the mmg libraries in command line
We supposed in the following that:
  * you want to compile a program with only one file, the **_main.c_** file;
  * the mmg libraries are installed in the **_usr/local/lib_** directory and the header files in the **_usr/local/include_** one (default configuration);
  * the scotch library is installed in the **_\<SCOTCH_PATH\>_** directory.

Here we use the example of the mmg3d library.  
You must compile specifying:
  * the **mmg3d** include directory with the **-I** option;
  * the **mmg3d** library location with the **-L** option;
  * the **mmg3d** library name with the **-l** option.

```Shell
 gcc main.c -I/usr/local/include/ -L/usr/local/lib -L<SCOTCH_PATH> -lmmg3d -lscotch -lscotcherr -lm
```
Note that mmg uses the math library thus, it may be needed to link with it (**-lm** option). If you have build mmg without scotch, just remove the variables related to it:
```Shell
 gcc main.c -I/usr/local/include/ -L/usr/local/lib -lmmg3d -lm
```
It may be needed to add the path toward the libraries directory to your **LD_LIBRARY_PATH** environment variable:
```
export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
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
To avoid trouble with the **rpath** under Mac OS X just add `-Wl,-rpath,/usr/local/lib` to your compilation command line:
```Shell
 gcc main.c -I/usr/local/include/ -L/usr/local/lib -lmmg3d -lm -Wl,-rpath,/usr/local/lib
```

Please refers to your compiler documentation for further informations.


# II/ Usage examples
You can find examples of the use of the **mmg** libraries in the [**_libexamples_**](https://github.com/MmgTools/mmg/tree/master/libexamples) subfolder (see the [projects source tree](https://github.com/MmgTools/mmg/wiki/Developers-wiki#projects-source-tree) section of the wiki for the description of the **_libexamples_** directory).