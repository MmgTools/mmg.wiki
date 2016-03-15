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


[libexamples]: https://github.com/MmgTools/mmg/tree/master/libexamples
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

