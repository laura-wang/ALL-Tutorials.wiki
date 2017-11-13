# 1. Overview

> The following picture gives the overall workflow of cmake and make (https://www.zhihu.com/question/27455963)

`cmake` use CMakeLists.txt to generate Makefile; `make` use Makefile to generate exe.

Therefore, usually we will see the command `cmake.` and then `make`. A more detailed description will be given    in the following.
![](https://pic4.zhimg.com/f57298cefba18fca5f31b8762f01d933_r.jpg)

# 2. The most simple hello word
## 2.1 Implementation 

1. create a new folder to store all the files.

```
$ cd ~
$ mkdir Tutorial
$ cd Tutorial
$ mkdir cmake_tutorial
$ cd cmake_tutorial
$ mkdir demo1
$ cd demo1
```
2. Create two files under demo1 folder. One is CMakeLists.txt, the other is main.cpp.
Code in each file is given in the following. 

> CMakeLists.txt
```
cmake_minimum_required (VERSION 2.8)
project (Demo1)
add_executable(Demo main.cpp)
```
> main.cpp
```
#include <iostream>

using namespace std;

int main(int argc, char *argv[])
{
    cout << "Hello World!" << endl;
    return 0;
}
```
3. Under the demo1 folder, run the following command one by the one. The last command will execute the Demo.exe, and we will see "Hello Word" on the terminal screen.

```
$ cmake .
$ make
$ ./Demo
```

## 2.2 Illustration 
### 2.2.1 CMakeLists scripting 
set a variable ---  `set (xxx value)`

read a variable --- ${xxx}

comments --- #

IF ELSE ENDIF  sections
```
IF (WIN32)
     inclue (CmakeWIn cmake)
ENDIF (WIN32)
```
 
Code `add_executable(demo1 main.cpp)`  will let make use **main.cpp** to generate a **demo1.exe** 

### 2.2.2 output illustration

Before we use command cmake and make, the current folder only contains two files
```
jlang@jlwang-pc:~/Tutorial/cmake_tutorial/demo1 $ ls
CMakeLists.txt  main.cpp

```
After we use command cmake ., it will search the current folder for CMakeLists.txt, and then base it, generate the Makefile. 

```
$ cmake .
-- The C compiler identification is GNU 5.4.0
-- The CXX compiler identification is GNU 5.4.0
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Detecting C compile features
-- Detecting C compile features - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done
-- Generating done
-- Build files have been written to: /home/jlwang/Tutorial/cmake_tutorial/demo1

```
Pay attention to the last output, we can see that we can generate **build files** into current folder, but what build files are? ``ls`` will give us the answer.

```
$ ls
CMakeCache.txt  cmake_install.cmake  main.cpp
CMakeFiles      CMakeLists.txt       Makefile
```

Four new files are generated, and Makefile will be used for make to generate .exe

```
$ make
$ ls 
CMakeCache.txt  cmake_install.cmake  demo1     Makefile
CMakeFiles      CMakeLists.txt       main.cpp
$ ./demo1
Hello World!
```
A more detailed illustration of build files will be given in the next section.


Under the Makefile, we can see that 
```
// The top-level source directory on which CMake was run.
CMAKE_SOURCE_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo1

// The top-level build directory on which CMake was run.
CMAKE_BINARY_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo1
```

Under the CMakeCache.txt, we can see that 
```
# The top-level source directory on which CMake was run.
CMAKE_SOURCE_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo1

# The top-level build directory on which CMake was run.
CMAKE_BINARY_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo1
```



 

