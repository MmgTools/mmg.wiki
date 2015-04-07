# Setup guide
The **Mmg** project uses the **CMake** build system. It requires at least the **CMake-3.0.0** release. In the following, we assume that you've clone or forked the **mmg** repository  in the **_mmg/_** directory.

First of all, you need to create a directory for the temporary files of CMake:  
    `cd mmg`  
    `mkdir build`  
In the following, we will work in this folder:  
    `cd build`

## Configuration
### Basic configuration
To configure the project you must run the `cmake` command followed by the path toward the project's CMakeLists.txt file:  
      `cmake ..`  

### Main configuration options
You can customize the project configuration by passing arguments to the `cmake` command:
  * you can choose the compiler flags through the **CMAKE_BUILD_TYPE** CMakes's variable:
    * use the **Release** mode for the _-O3_ flag (recommended);
    * the **RelWithDebInfo** mode for the _-O3 -g_ flags;
    * the **Debug** mode for the _-g_ flag;
    * the **MinSizeRel** mode for the _-Os_ flag;
    * use an empty value to compile without any flags.
  * you can enable or disable the compilation of the shared **mmg3d** library through the **LIBMMG3D5_SHARED** variable;
  * you can enable or disable the compilation of the static **mmg3d** library through the **LIBMMG3D5_STATIC** variable;
  * you can enable or disable the use of the **SCOTCH** library through the **USE_SCOTCH** variable.
  * you can enable or disable the compilation of some examples of the **mmg3d** library usage through the **TEST_LIBMMG3D** variable.

For example, the following command turns the project in debug mode, enables the compilation of the shared **mmg3d** library and disables the use of the **SCOTCH** library:  
    `cmake -D CMAKE_BUILD_TYPE=Debug -D LIBMMG3D5_SHARED=ON -D USE__SCOTCH=OFF ..`  

By default:
  * the project is configured in release mode;
  * it uses **SCOTCH** library if it is found;
  * it builds the static **mmg3d** library (but not the shared one and the examples). 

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
The **mmg**'s executables are postfixed by the compiler flag used to build it, thus you will obtain:
  * the **mmgs_O3** and **mmg3d_O3** applications in Release mode;
  * the **mmgs_O3d** and **mmg3d_O3d** applications in RelWithDebInfo mode;
  * the **mmgs_Os** and **mmg3d_Os** applications in MinSizeRel mode; 
  * the **mmgs** and **mmg3d** applications in empty mode.

Depending on your configuration options, the **mmg** project compilation may produce some additional outputs:
  * the **libmmg3d.a** static library;
  * the **libmmg3d.so** or **libmmg3d.dylib** shared library;
  * the **libmmg3d_example0_a**, **libmmg3d_example0_b**, **libmmg3d_example1**, **libmmg3d_example2**, **libmmg3d_example3**, **libmmg3d_fortran_a** and **libmmg3d_fortran_b** applications.