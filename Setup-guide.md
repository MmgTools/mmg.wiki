# Setup guide
The **Mmg** project uses the **CMake** build system. It requires at least the **CMake-3.0.0** release. In the following, we assume that you've clone or forked the **Mmg** repository  in the **_Mmg/_** directory.

## Configuration
First, you need to create a directory for the temporary files of CMake:  
  `cd Mmg`  
  `mkdir build`  
  `cd build`

Then, choose the applications to build:
  * to build both the **mmgs** and **mmg3d** applications:   
    `cmake ..`  
    or  
    `cmake -D BUILD=MMG ..`  
  * to build only the **mmgs** application:  
    `cmake -D BUILD=MMGS ..`  
  * to build only the **mmg3d** application:  
    `cmake -D BUILD=MMG3D ..`

## Compilation
Just run the `make` command in the **_Mmg/build/_** directory.

## Installation
Run the `make install` command in the **_Mmg/build/_** directory.  
