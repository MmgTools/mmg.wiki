# Advanced configuration

build_testing=on
mmgs_tests=on
mmg3d_tests=on

make doc 
make mmgs_doc
make mmg3d_doc

# Project's tree
The **mmg** project is organized as follows:

  * the [**_cmake_**][cmake] folder contains customization files for **CMake** and **CTest**:

 | **_subfolder_**     | **_Contents_** |
 |---------------------|----------------|
 | **_cmake/config_**  | configuration files for **CTest** |
 | **_cmake/modules_** | module files for **CMake** |
 | **_cmake/supp_**    | file to suppress _libSystem_ **Valgrind** errors on MacOs |
 | **_cmake/testing_** | files listing the continuous integration tests used by **CTest** |

[cmake]: https://github.com/MmgTools/mmg/tree/master/cmake

  * the [**_doc_**][doc] folder contains files related to the project documentation:

 | **_subfolder_**     | **_Contents_** |
 |---------------------|----------------|
 | **_doc/Doxygen/mmg3d_** | **Doxygen** documentation for **mmg3d** |
 | **_doc/Doxygen/mmgs_**  | **Doxygen** documentation for **mmgs**  |
 
[doc]: https://github.com/MmgTools/mmg/tree/master/doc

  * the [**_libexamples_**][libexamples] directory contains examples to use the **mmg** libraries. For now, only the **mmg3d** API functions are implemented so all examples are related to **mmg3d**. They are available under the **_libexamples/mmg3d_** subfolder:

 | **_subfolder_**     | **_Contents_** | **_Additional informations_** |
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

  * the [**_src_**][src] folder contains the project sources:

 | **_subfolder_**     | **_Contents_** |
 |---------------------|----------------|
 | **_src/common_**    | files used by both **mmgs** and **mmg3d** |
 | **_src/mmgs_**      | files dedicated to the **mmgs** application |
 | **_src/mmg3d_**     | files dedicated to the **mmg3d** application |

[src]: https://github.com/MmgTools/mmg/tree/master/src
# Pull requests