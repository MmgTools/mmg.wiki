# Setup guide
The **Mmg** project uses the **CMake** build system. It requires at least the **CMake-3.0.0** release. In the following, we assume that you've clone or forked the **mmg** repository  in the **_mmg/_** directory.

## Configuration
First, you need to create a directory for the temporary files of CMake:  
  `cd mmg`  
  `mkdir build`  
  `cd build`

Then, configure the project:  
    `cmake ..`  

## Compilation
Just run the `make` command with suitable arguments in the **_mmg/build/_** directory:
  * to build both the **mmgs** and the **mmg3d** applications:  
    `make`
  * to build only the **mmgs** application:  
    `make mmgs`
  * to build only the **mmg3d** application:  
    `make mmg3d`

## Installation
The **mmg** applications, libraries and headers are installed onto the directory indicated in the **CMAKE_INSTALL_PREFIX** CMake's variable. This variable defaults to **_/usr/local_**.

Thus, root access may be required for the installation operation:
  * first, try to install with default permissions:  
    `make install` 
  * if errors occurs:  
    * if you are root, try to use the root permissions:  
      `sudo make install`
    * if you have no root access, change the installation location. It requires to modify the project configuration.  
    For example, to set the installation location to the **_~/myappli/_** folder:  
      `cmake -D CMAKE_INSTALL_PREFIX=~/myappli`  
      `make install`  

  * you will find the **mmgs** and **mmg3d** applications in the **_$CMAKE_INSTALL_PREFIX/bin_** folder;
  * the **mmg3d** libraries in the **_$CMAKE_INSTALL_PREFIX/lib_** folder;
  * and the **mmg** header files in the **_$CMAKE_INSTALL_PREFIX/include_** folder.

Note that the **_$CMAKE_INSTALL_PREFIX/bin_** directory must be available in your PATH. If not, you need to add it:  
  `export PATH=$CMAKE_INSTALL_PREFIX/bin:$PATH`  
If you have multiple installations of **mmg** in various directories, remember that your system uses the first executable that he find. Thus, after the previous export, the **mmg** applications of the **_$CMAKE_INSTALL_PREFIX/bin_** folder are used before the **mmg** applications found in the /usr/local/bin directory.

## Outputs
