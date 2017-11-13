# A more complicated hello world

NOTE: The build files will locate in where we use ``cmake`` command.
And the ``cmake`` command will generate a lot of build files, mixed with the original main.cpp and CMakeLists.txt.  
To solve this problem, we adopt a "out-of-source" build. Under a project, make three folders.

```
$ mkdir demo3
$ cd demo3
$ mkdir bin build src
```
folder bin is used to output executable target; folder build is used to generate build files; folder src is used to put source file.

Under demo3 folder, construct a new CMakeLists.txt. 

``` 
CMAKE_MINIMUM_REQUIRED(VERSION 2.6)
PROJECT (hello)
ADD_SUBDIRECTORY(src)
```

Under src folder, main.cpp and CMakeLists.txt are constructed.

main.cpp is the same as last demo.
For src\CMakeLists.txt,

```
SET (EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/bin)
AUX_SOURCE_DIRECTORY(. DIR_SRCS)
ADD_EXECUTABLE(hello ${DIR_SRCS})
```

Under Makefile, we could find that 

```
# The top-level source directory on which CMake was run.
CMAKE_SOURCE_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo3

# The top-level build directory on which CMake was run.
CMAKE_BINARY_DIR = /home/jlwang/Tutorial/cmake_tutorial/demo3/build
```

Under CMakeCache.txt,we could find that

```
//Value Computed by CMake
hello_BINARY_DIR:STATIC=/home/jlwang/Tutorial/cmake_tutorial/demo3/build

//Value Computed by CMake
hello_SOURCE_DIR:STATIC=/home/jlwang/Tutorial/cmake_tutorial/demo3
```



After preparation of all these files, we now can use cmake command.

```
cd build
cmake ..
make .
```

And fianlly the build files will be generated in build folder, and the hello.exe will be generated in bin folder.
  


 


   