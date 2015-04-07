# Advanced configuration

build_testing=on
mmgs_tests=on
mmg3d_tests=on

make doc 
make mmgs_doc
make mmg3d_doc

# Project's tree
The **mmg** project is organized as follows:

  * the **_cmake_** folder contains customization files for **CMake** and **CTest**:
    * the **_cmake/config_** subdirectory contains configuration files for **CTest**;
    * the **_cmake/modules_** subdirectory contains module files for **CMake**;
    * the **_cmake/supp_** subdirectory contains a file to suppress **Valgrind** errors due to the libSystem on MacOS. It is used by **CTest** in **MemCheck** mode;
    * the **_cmake/testing_** subfolder contains the files that list the continuous integration tests used by **CTest**. 

  * the **_doc_** folder contains files related to the project documentation. More precisely, the **_doc/Doxygen/mmg3d_** and **_doc/Doxygen/mmgs_** subfolders are respectively used for the **Doxygen** documentation of the **mmg3d** and **mmgs** applications.  

  * the **_libexamples_** directory contains examples to use the **mmg** libraries. For now, only the **mmg3d** API functions are implemented so all examples are related to **mmg3d**. They are available under the **_libexamples/mmg3d_** subfolder.
    * the **_libexamples/mmg3d/example0/_** folder gives two basic examples of the use of the **mmg3d** library (see the [README.md] (https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example0/README.md) file);
    * the **_libexamples/mmg3d/example0_fortran/_** folder gives the same basic examples but for a **Fortran** developer (see the [README.md](https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example0_fortran/README.md) file);
    * the **_libexamples/mmg3d/example1/_** shows how to move quickly from a call to the **mmg3d4** library to a call to the new **mmg3d** library (release 5.x.x). More informations can be found in the [README.md](https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example1/README.md) file;
    * the **_libexamples/mmg3d/example2/_** gives an example of advanced used of the **mmg3d** library (see the [README.md](https://raw.githubusercontent.com/MmgTools/mmg/master/libexamples/mmg3d/example2/README.md) file).

  * the **_src_** folder contains the project sources:
    * the **_src/common_** subfolder contains files used by both the **mmgs** and the **mmg3d** applications;
    * the **_src/mmgs_** subdirectory contains files dedicated to the **mmgs** application;
    * the **_src/mmg3d_** subdirectory contains files dedicated to the **mmg3d** application.

# Pull requests