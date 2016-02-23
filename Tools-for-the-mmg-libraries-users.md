# Tools for library users
## I/ Find the mmg libraries using CMake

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

### **_FindMmg2d.cmake_** package

The **_FindMmg2d.cmake_** package defines the **MMG2D_INCLUDE_DIR** and the **MMG2D_LIBRARY** variables. <br/>
To link a program named **YOUR_TARGET** with the mmg2d library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmg2d.cmake)
 INCLUDE_DIRECTORIES(${MMG2D_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG2D_LIBRARY})
 ```

### **_FindMmgs.cmake_** package

The **_FindMmgs.cmake_** package defines the **MMGS_INCLUDE_DIR** and the **MMGS_LIBRARY** variables. <br/>
To link a program named **YOUR_TARGET** with the mmgs library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmgs.cmake)
 INCLUDE_DIRECTORIES(${MMGS_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMGS_LIBRARY})
 ```

### **_FindMmg3d.cmake_** package

The **_FindMmg3d.cmake_** package defines the **MMG3D_INCLUDE_DIR** and the **MMG3D_LIBRARY** variables.<br/>
To link a program named **YOUR_TARGET** with the mmg3d library using CMake, just add the following lines in your CMakeLists.txt:
 ```
 INCLUDE(FindMmg3d.cmake)
 INCLUDE_DIRECTORIES(${MMG3D_INCLUDE_DIR})
 TARGET_LINK_LIBRARIES( ${YOUR_TARGET} ${MMG3D_LIBRARY})
 ```

## II/ Usage examples
You can find examples of the use of the **mmg** libraries in the [**_libexamples_**][libexamples] subfolder (see the [projects source tree](https://github.com/MmgTools/mmg/wiki/Developers-wiki#projects-source-tree) section of the wiki for the description of the **_libexamples_** directory).