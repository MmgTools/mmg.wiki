del CMakeCache.txt

cls

cmake -G "Visual Studio 15 2017 Win64"      ^
-DCMAKE_BUILD_TYPE=Release                  ^
-DCMAKE_CXX_FLAGS="-O3"                     ^
-DCMAKE_C_FLAGS="-O3"                       ^
-DUSE_SCOTCH=OFF                            ^
..
