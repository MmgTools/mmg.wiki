# Developers tools
## **Doxygen** documentation
  1. We assume that you have **Doxygen** installed.

  2. Inside your build directory, run:
    * the `make doc` command to compile both the **mmg2d**, **mmg3d** and the **mmgs** documentations;
    * the `make mmg2d_doc`command to compile the **mmg2d** documentation;
    * the `make mmgs_doc` command to compile the **mmgs** documentation;
    * the `make mmg3d_doc`command to compile the **mmg3d** documentation.

  3. The developers documentation is now available:
    * open up the **_doc/Doxygen/mmg2d/html/index.html_** file to see the **mmg2d** documentation;
    * open up the **_doc/Doxygen/mmgs/html/index.html_** file to see the **mmgs** documentation;
    * open up the **_doc/Doxygen/mmg3d/html/index.html_** file to see the **mmg3d** documentation.
   
## Continuous integration tests
### Basic use
You can test your **mmg**'s applications by enabling and running the continuous integration tests (we suggest you to run the tests in debug mode, see the [Configuration](https://github.com/MmgTools/Mmg/wiki/Setup-guide#i-configuration) section of the [setup guide](https://github.com/MmgTools/Mmg/wiki/Setup-guide#setup-guide) for more informations on the compilation modes):

```Shell
cmake -D CMAKE_BUILD_TYPE=Debug -D BUILD_TESTING=ON ..
make
ctest
```

### Advanced use
You can enable or disable some tests using the following CMake's variables:

| **_Variable name_**  | **_Object_**                      | **_Authorized values and effects_**      |
|----------------------|-----------------------------------|-------------------------|----------------|
| MMG2D_CI              | enable or disable the **mmg2d** tests  |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| MMG3D_CI             | enable or disable the **mmg3d** tests |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| MMGS_CI              | enable or disable the **mmgs** tests  |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| TEST_LIBMMG3D        | enable or disable the tests for the mmg3d library  |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| TEST_LIBMMG2D        | enable or disable the tests for the mmg2d library  |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| TEST_LIBMMGS        | enable or disable the tests for the mmgs library   |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |

> Example:  
> The following command configure **CTest** to run only the **mmg3d** application and library tests:
> ```Shell
> cmake -D TEST_LIBMMG3D=ON ..
> ```

# Project's tree
## Project's source tree
The **mmg** project is organized as follows:

  * the [**_cmake_**][cmake] folder contains customization files for **CMake** and **CTest**:

 | **Subfolder**     | **Contents** |
 |---------------------|----------------|
 | **_cmake/config_**  | configuration files for **CTest** |
 | **_cmake/modules_** | module files for **CMake** |
 | **_cmake/supp_**    | file to suppress _libSystem_ **Valgrind** errors on MacOs |
 | **_cmake/testing_** | files listing the continuous integration tests used by **CTest** |

[cmake]: https://github.com/MmgTools/mmg/tree/master/cmake

  * the [**_doc_**][doc] folder contains files related to the project documentation:

 | **Subfolder**     | **Contents** |
 |---------------------|----------------|
 | **_doc/Doxygen/mmg3d_** | **Doxygen** documentation for **mmg3d** |
 | **_doc/Doxygen/mmgs_**  | **Doxygen** documentation for **mmgs**  |
 | **_doc/Doxygen/mmg2d_**  | **Doxygen** documentation for **mmg2d**  |
 
[doc]: https://github.com/MmgTools/mmg/tree/master/doc

  * the [**_libexamples_**][libexamples] directory contains examples to use the **mmg** libraries. The **_libexamples/mmg3d_** subfolder contains the examples related to the mmg3d library, the **_libexamples/mmg2d_** subfolder contains the examples related to the mmg2d library, the **_libexamples/mmgs_** subfolder contains the examples related to the mmgs library and the **_libexamples/mmg_** subfolder contains the examples related to the use of the mmg library (that gathers the three others libraries).

 | **Subfolder**     | **Contents** | **Additional informations** |
 |---------------------|----------------|------------------------------|
 | **_libexamples/mmg/example0/_**    | basic example of the use of the **mmg** library for 2d and 3d surface and volume adaptation test cases |  | 
 | **_libexamples/mmg/example0_fortran/_** | same basic example but for a **Fortran** developer |  |
 | **_libexamples/mmg2d/adaptation_example0/_**    | two basic examples of the use of the **mmg2d** library for an adaptation test case | [README.md][e5] | 
 | **_libexamples/mmg2d/adaptation_example0_fortran/_** | basic example of the use of the **mmg2d** library for a **Fortran** developer | [README.md][e5f] |
 | **_libexamples/mmg2d/adaptation_example1/_** | advanced used of the **mmg2d** library for an adaptation example | [README.md][e6] |
 | **_libexamples/mmg2d/squareGeneration_example2/_** | advanced used of the **mmg2d** library for a mesh generation test case | [README.md][e7] |
 | **_libexamples/mmgs/adaptation_example0/_**    | basic example of the use of the **mmgs** library for an adaptation test case | [README.md][e8] | 
 | **_libexamples/mmgs/adaptation_example0_fortran/_** | same basic example but for a **Fortran** developer | [README.md][e8f] |
 | **_libexamples/mmgs/adaptation_example1/_** | advanced used of the **mmgs** library for an adaptation example | [README.md][e9] |
 | **_libexamples/mmg3d/adaptation_example0/_**    | two basic examples of the use of the **mmg3d** library for an adaptation test case | [README.md][e0] | 
 | **_libexamples/mmg3d/adaptation_example0_fortran/_** | same basic examples but for a **Fortran** developer | [README.md][e0f] |
 | **_libexamples/mmg3d/adaptation_example1/_** | move quickly from a call to the **mmg3d4** library to a call to the new **mmg3d** library (release 5.x.x) | [README.md][e1] |
 | **_libexamples/mmg3d/adaptation_example2/_** | advanced used of the **mmg3d** library for an adaptation example | [README.md][e2] |
 | **_libexamples/mmg3d/IsosurfDiscretization_example0/_** | basic example of the use of the **mmg3d** library for a level-set discretization| [README.md][e3] |


[libexamples]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d
[d0]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/adaptation_example0
[e0]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/adaptation_example0/README.md
[d0f]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/adaptation_example0_fortran
[e0f]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/adaptation_example0_fortran/README.md
[d1]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/adaptation_example1
[e1]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/adaptation_example1/README.md
[d2]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/adaptation_example2
[e2]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/adaptation_example2/README.md
[d3]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/IsosurfDiscretization_example0
[e3]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/IsosurfDiscretization_example0/README.md
[d4]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg/example0
[e4]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg/example0/README.md
[d4f]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg/example0_fortran
[e4f]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg/example0_fortran/README.md
[d5]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg2d/adaptation_example0
[e5]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg2d/adaptation_example0/README.md
[d5f]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg2d/adaptation_example0_fortran
[e5f]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg2d/adaptation_example0_fortran/README.md
[d6]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg2d/adaptation_example1
[e6]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg2d/adaptation_example1/README.md
[d7]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg2d/squareGeneration_example2
[e7]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg2d/squareGeneration_example2/README.md
[d8]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmgs/adaptation_example0
[e8]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmgs/adaptation_example0/README.md
[d8f]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmgs/adaptation_example0_fortran
[e8f]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmgs/adaptation_example0_fortran/README.md
[d9]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmgs/adaptation_example1
[e9]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmgs/adaptation_example1/README.md


  * the [**_src_**][src] folder contains the applications sources:

 | **Subfolder**     | **Contents** |
 |---------------------|----------------|
 | **_src/common_**    | files used by both **mmg2d**, **mmgs** and **mmg3d** |
 | **_src/mmg_**       | header files for the **mmg** library |
 | **_src/mmg2d_**     | files dedicated to the **mmg2d** application |
 | **_src/mmgs_**      | files dedicated to the **mmgs** application |
 | **_src/mmg3d_**     | files dedicated to the **mmg3d** application |

[src]: https://github.com/MmgTools/mmg/tree/master/src

  * the [**_scripts_**][scripts] folder contains the project's scripts. 

[scripts]: https://github.com/MmgTools/mmg/tree/master/scripts

## Created directories
  * [Compiling](https://github.com/MmgTools/Mmg/wiki/Setup-guide#ii-compilation) the project creates some additional directories used to store the produced outputs:

 | **Folder**        | **Contents**         |
 |-------------------|----------------------|
 | **_bin_**         | created executables  |
 | **_include_**     | library header files |
 | **_lib_**         | created libraries    |

Note that the [installation step](https://github.com/MmgTools/Mmg/wiki/Setup-guide#iii-installation) copies the previous directories at the specified installation path.

  * Compiling the **Doxygen** documentation creates subfolders into the **_doc/doxygen/_** directory:

 | **Subfolder**                   | **Contents**             |
 |---------------------------------|--------------------------|
 |  **_doc/doxygen/mmg2d/html_**   | **mmg2d** documentation  |
 |  **_doc/doxygen/mmgs/html_**    | **mmgs** documentation   |
 |  **_doc/doxygen/mmg3d/html_**   | **mmg3d** documentation  |

# Pull requests
**mmg** is an open source project so your contributions are welcome. You can help us to improve the **mmg** applications through:
  * bug fixes;
  * features development.

The steps to contribute to the **mmg** project are detailed in the next paragraphs.

## I/ Read carefully and agree the following paragraph 
To see your work included in the project, please:
  * ask first before implementing any features;
  * do not perform code refactoring;
  * adopt our coding conventions:
    * use our indentation convention (2 spaces instead of tabulations);
    * write accurate **Doxygen** comments (see for example the documentation of the [mmg_API_functions.c](https://raw.githubusercontent.com/MmgTools/mmg/master/src/common/API_functions.c) file);
    * write accurate commit messages;
    * run the continuous integration test before opening any pull request.
  * agree to license your work under the [GNU Lesser General Public License](https://raw.githubusercontent.com/MmgTools/mmg/master/LICENSE).

## II/ Software contribution
To contribute to the **mmg** software:
  * 1. fork the project on [GitHub](github.com) and clone your fork:  
```Shell
git clone https://github/<username>/mmg
```
  * 2. checkout the **develop** branch and assign the original **mmg** repository to a remote named upstream:  
```Shell
git checkout develop  
git remote add upstream https://github.com/MmgTools/mmg
```
  * 3. get the last changes from branch develop of the upstream in your own develop branch:
```Shell
git checkout develop  
git pull upstream develop
```
  * 4. create a new branch to develop your feature:
```Shell
git checkout -b myFeature
```
  * 5. merge the upstream develop branch into your feature branch:
```Shell
git pull upstream develop
```
  * 6. if you want, you can push your feature branch up to your repository:  
```Shell
git push origin my feature
```
  * 7. contribute to the code. Don't forget to regularly merge the upstream develop branch into your feature branch:  
`git pull upstream develop`
 to avoid painful merge after huge modifications;
  * 8. open a [pull request](https://github.com/MmgTools/mmg/pulls) with title and detailed description.