# Overview

> The following picture gives the overall workflow of cmake and make (https://www.zhihu.com/question/27455963)

`cmake` use CMakeLists.txt to generate Makefile; `make` use Makefile to generate exe.

Therefore, usually we will see the command `cmake.` and then `make`. A more detailed description will be given    in the following.
![](https://pic4.zhimg.com/f57298cefba18fca5f31b8762f01d933_r.jpg)

# The most simple hello word
## Implementation 

1. create a new folder to store all the files.

```
cd ~
mkdir cmake_tutorial
cd cmake_tutorial
mkdir demo1
cd demo1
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
cmake .
make``
./Demo
```

## Illustration 


