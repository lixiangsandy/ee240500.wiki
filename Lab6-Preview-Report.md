# **Lab 6 Building a Root File System**

## Topics

* Root file system build tools (do not limited to Linux or Yocto)

## Root file system build tools

* **Introduction**
 
The Yocto Project is an open source collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture.As an open source project, the Yocto Project operates with a hierarchical governance structure based on meritocracy and managed by its chief architect, Richard Purdie, a Linux Foundation fellow. This enables the project to remain independent of any one of its member organizations, who participate in various ways and provide resources to the project.

* **Related parts of our lab**

In this lab,we will build a new root filesystem from sources with Yocto.The proceduces include 7 parts:Get source codes--Setup the build system--Build an image--Get Yocto-built images--Prepare to use the new kernel and the new rootfs--Add packages to new image--Create a custom layer.

* **Questions about the topic or our lab** *

Why we built a new rfs? And what's the difference with the old one?