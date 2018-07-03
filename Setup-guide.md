# Setup guide
The **Mmg** project uses the **CMake** build system. It requires at least the **CMake-3.0.0** release. In the following, we assume that you've clone or forked the **mmg** repository  in the **_mmg/_** directory.

First of all, you need to create a directory for the temporary files of CMake:  
```Shell
cd mmg    
mkdir build
```  
In the following, we will work in this folder:  
```Shell
cd build
```

## I/ Configuration
### Basic configuration
To configure the project you must run the `cmake` command followed by the path toward the project's CMakeLists.txt file:  
```CMake
cmake ..
```  

### Advanced configuration: main options
You can customize the project configuration by passing arguments to the `cmake` command. The most useful variables that can be set are detailed here.

| **_Variable name_**  | **_Object_**                      | **_Authorized values and effects_**      |
|----------------------|-----------------------------------|-------------------------|----------------|
| **CMAKE_BUILD_TYPE** | allow to choose the compiler flags | <table><tr><td>`Release`</td><td>compilation in release mode (add `-O3` flag): fast executable</td></tr><tr><td>`RelWithDebInfo`</td><td>release mode with debug informations (`-O3 -g` flags): a little slower executable</td></tr><tr><td>`Debug`</td><td>debug mode with (`-g` flag): very slow executable</td></tr><tr><td>`MinSizeRel`</td><td>minimum size mode (`-Os` flag): executable of small size</td></tr><tr><td>` `</td><td>empty mode (no flag): slow executable</td></tr></table> |
| **LIBMMG3D_STATIC** | enable or disable the static **mmg3d** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMG3D_SHARED** | enable or disable the shared **mmg3d** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMG2D_STATIC** | enable or disable the static **mmg2d** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMG2D_SHARED** | enable or disable the shared **mmg2d** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMGS_STATIC** | enable or disable the static **mmgs** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMGS_SHARED** | enable or disable the shared **mmgs** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMG_STATIC** | enable or disable the static **mmg** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **LIBMMG_SHARED** | enable or disable the shared **mmg** library compilation | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **USE_SCOTCH**       | enable or disable the **SCOTCH** library link              | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **TEST_LIBMMG3D**    | enable or disable the compilation of examples of the **mmg3d** library usage | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **TEST_LIBMMG2D**    | enable or disable the compilation of examples of the **mmg2d** library usage | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **TEST_LIBMMGS**    | enable or disable the compilation of examples of the **mmgs** library usage | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| **TEST_LIBMMG**    | enable or disable the compilation of examples of the **mmg** library usage | <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |

For example, the following command turns the project in debug mode, enables the compilation of the shared **mmg3d** library and disables the use of the **SCOTCH** library:  
```CMake
cmake -D CMAKE_BUILD_TYPE=Debug -D LIBMMG3D_SHARED=ON -D USE__SCOTCH=OFF ..
```

### Default configuration options
By default:
  * the project is configured in release mode;
  * it uses **SCOTCH** library if it is found;
  * it builds the static **mmg3d** library (but not the shared one and the examples). 

### Examples of configuration scripts
You can use configure scripts to make the configuration step easier. You will find here examples of configure scripts for UNIX-like OS and Windows OS:  
* [configure script for UNIX-like OS](https://github.com/MmgTools/mmg/wiki/Configure-script-for-CMake-(UNIX-like-OS))  
* [configure script for Windows OS](https://github.com/MmgTools/mmg/wiki/Configure-script-for-CMake-(Windows-OS))

## II/ Compilation
Just run the `make` command with suitable arguments in the **_mmg/build/_** directory:
  * to build both the **mmg2d**, **mmgs** and the **mmg3d** applications:  
```CMake
make
```
  * to build only the **mmgs** application:  
```CMake
make mmgs
```
  * ...

## III/ Installation
The **mmg** applications, libraries and headers are installed onto the directory indicated in the **CMAKE_INSTALL_PREFIX** CMake's variable. This variable defaults to **_/usr/local_**.

Thus, root access may be required for the installation operation:
  * first, try to install with default permissions:  
```CMake
make install
``` 
  * if errors occurs:  
    * if you are root, try to use the root permissions:  
`
sudo make install
` 

    * if you have no root access, change the installation location. It requires to modify the project configuration.  

> **Example:**  
> For example, to set the installation location to the **_~/myappli/_** folder:  
> ```CMake  
> cmake -D CMAKE_INSTALL_PREFIX=~/myappli ..
> make install
> ```

## Outputs
### Produced outputs
#### Default outputs
The **mmg** project compilation produce the following ouptuts:
  * the **mmgs_O3** application;
  * the **mmg3d_O3** application;
  * the **libmmg3d.a** static library;

#### Outputs for customized configuration
The **mmg**'s executables are postfixed by the compiler flag used to build it, thus you will obtain:
  * the **mmgs_O3** and **mmg3d_O3** applications in Release mode;
  * the **mmgs_O3d** and **mmg3d_O3d** applications in RelWithDebInfo mode;
  * the **mmgs_Os** and **mmg3d_Os** applications in MinSizeRel mode; 
  * the **mmgs** and **mmg3d** applications in empty mode.

Depending on your configuration options, the **mmg** project compilation may produce some additional outputs:
  * the **libmmg3d.a** static library;
  * the **libmmg3d.so** or **libmmg3d.dylib** shared library;
  * the **libmmg3d_example0_a**, **libmmg3d_example0_b**, **libmmg3d_example1**, **libmmg3d_example2**, **libmmg3d_example3**, **libmmg3d_fortran_a** and **libmmg3d_fortran_b** applications.

### Outputs locations
In this section we denote by **$CMAKE_INSTALL_PREFIX** the value of the **CMAKE_INSTALL_PREFIX** CMake's variable (so in our previous example, $CMAKE_INSTALL_PREFIX refers to the **_~/myappli_** folder).

| **_Output_**                   | **_Location_**                        |
|--------------------------------|---------------------------------------|
| applications (**mmgs**, **mmg3d**, **libmmg3d_example0_a**…) | **_$CMAKE_INSTALL_PREFIX/bin_** |
| libraries (**libmmg3d.a**…) | **_$CMAKE_INSTALL_PREFIX/lib_** |
| header files (**libmmg3d.h**…)| **_$CMAKE_INSTALL_PREFIX/include_** |

Note that the **_$CMAKE_INSTALL_PREFIX/bin_** directory must be available in your PATH. If not, you need to add it:  
```bash
export PATH=$CMAKE_INSTALL_PREFIX/bin:$PATH
```  

If you have multiple installations of **mmg** in various directories, remember that your system uses the first executable that he find. Thus, after the previous export, the **mmg** applications of the **_$CMAKE_INSTALL_PREFIX/bin_** folder are used before the **mmg** applications found in the /usr/local/bin directory.
