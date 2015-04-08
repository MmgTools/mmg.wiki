# Developers tools
## **Doxygen** documentation
  1. We assume that you have **Doxygen** installed.

  2. Inside your build directory, run:
    * the `make doc` command to compile both the **mmg3d** and the **mmgs** documentations;
    * the `make mmgs_doc` command to compile the **mmgs** documentation;
    * the `make mmg3d_doc`command to compile the **mmg3d** documentation.

  3. The developers documentation is now available:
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
| MMG3D_CI             | enable or disable the **mmg3d** tests |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| MMGS_CI              | enable or disable the **mmgs** tests  |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |
| TEST_LIBMMG3D        | enable or disable the library tests   |  <table><tr><td>`ON`</td> <td>enabled</td></tr><tr><td> `OFF`</td><td> disabled </td></tr> </table> |

> Example:  
> The following command configure **CTest** to run only the **mmg3d** and the library tests:
> ```Shell
> cmake -D MMGS_CI=OFF -D TEST_LIBMMG3D=ON ..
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
 
[doc]: https://github.com/MmgTools/mmg/tree/master/doc

  * the [**_libexamples_**][libexamples] directory contains examples to use the **mmg** libraries. For now, only the **mmg3d** API functions are implemented so all examples are related to **mmg3d**. They are available under the **_libexamples/mmg3d_** subfolder:

 | **Subfolder**     | **Contents** | **Additional informations** |
 |---------------------|----------------|------------------------------|
 | **_libexamples/mmg3d/example0/_**    | two basic examples of the use of the **mmg3d** library | [README.md][e0] | 
 | **_libexamples/mmg3d/example0_fortran/_** | same basic examples but for a **Fortran** developer | [README.md][e0f] |
 | **_libexamples/mmg3d/example1/_** | move quickly from a call to the **mmg3d4** library to a call to the new **mmg3d** library (release 5.x.x) | [README.md][e1] |
 | **_libexamples/mmg3d/example2/_** | advanced used of the **mmg3d** library | [README.md][e2] |

[libexamples]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d
[d0]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/example0
[e0]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example0/README.md
[d0f]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/example0_fortran
[e0f]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example0_fortran/README.md
[d1]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/example1
[e1]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example1/README.md
[d2]: https://github.com/MmgTools/mmg/tree/master/libexamples/mmg3d/example2
[e2]: https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example2/README.md

  * the [**_src_**][src] folder contains the applications sources:

 | **Subfolder**     | **Contents** |
 |---------------------|----------------|
 | **_src/common_**    | files used by both **mmgs** and **mmg3d** |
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
 |  **_doc/doxygen/mmgs/html_**    | **mmgs** documentation   |
 |  **_doc/doxygen/mmg3d/html_**   | **mmg3d** documentation  |

# Pull requests
**mmg** is an open source project so your contributions are welcome. You can help us to improve:
  * the project wiki;
  * the **mmg** applications through:
    * bug fixes;
    * features development.

The steps to contribute to the **mmg** project are detailed in the next paragraphs.

## I/ Read carefully and agree the following paragraph 
To see your work included in the project, please:
  * ask first before implementing any features;
  * do not perform code refactoring;
  * adopt our coding conventions:
    * use our indentation convention (2 spaces instead of tabulations);
    * write accurate **Doxygen** comments (see for example the documentation of the [mmg_API_functions.c](https://raw.githubusercontent.com/MmgTools/mmg/master/src/common/mmg_API_functions.c) file);
    * write accurate commit messages;
    * run the continuous integration test before opening any pull request.
  * agree to license your work under the [GNU Lesser General Public License](https://raw.githubusercontent.com/MmgTools/mmg/master/LICENSE).

## II/ Contribute
### Documentation contribution
Coming soon…

### Software contribution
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