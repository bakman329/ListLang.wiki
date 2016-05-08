# Installation
This project can be easily installed using CMake.

The CMake website has [binary downloads](https://cmake.org/download/) for Windows, Linux, and Mac OSX.

## Windows
Coming Soon

## Unix(Max OSX and Linux)
On Linux and Mac OSX, once CMake is installed, one can do the following:

1. Open the terminal (OSX: `/Applications/Utilities/Terminal.app`, Linux: Depends on Distro)
2. Change directory to the ListLang root directory `cd {directory}`
3. Run `cmake .` to compile the project. This will create a folder `Release`, in which you will find the compiled binary.

If step 3 returns an error telling you that a compiler is not set:

#### OSX:
```
$ export CC=/usr/bin/clang
$ export CXX=/usr/bin/clang++
```

#### Linux:
```
$ export CC=/usr/bin/gcc
$ export CXX=/usr/bin/g++
```