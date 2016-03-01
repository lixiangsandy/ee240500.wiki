# Lab 3 Kernel Recompilation and Root Filesystem Modification

## Topics
1.Cross-compiler tool chains 

2.CMake 

## Cross-compiler tool chains 

### Introduction
A cross-compilation toolchain, which is the most interesting toolchain type for embedded development, is typically compiled on x86, runs on x86 and generates code for the target architecture (be it ARM, MIPS, PowerPC or any other architecture supported by the different toolchain components)

### Related parts of our lab
In this lab，we will learn how to install a cross-compiler tool chain on Ubuntu Linux.First,we will create directories to store tools, program sources and built binaries.Then,we install a cross-compiler from Codesourcery.
Next,we will learn how to recompile the kernel to add/change functionalities and drivers.Finally,we mount the ext3 image file and compile/install OpenCV into the extracted rootfs directory .

## CMake
## Introduction
CMake is an open-source, cross-platform family of tools designed to build, test and package software. CMake is used to control the software compilation process using simple platform and compiler independent configuration files, and generate native makefiles and workspaces that can be used in the compiler environment of your choice. The suite of CMake tools were created by Kitware in response to the need for a powerful, cross-platform build environment for open-source projects such as ITK and VTK.

CMake is part of Kitware’s collection of commercially supported open-source platforms for software development.

## Related parts of our lab
In this lab.We Use cmake as a tool to set auto cross-compile for OpenCV.

## Questions about the topic or our lab
What is openCV?And why we use CMake to set auto cross-compile for it?


