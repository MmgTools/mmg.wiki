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
