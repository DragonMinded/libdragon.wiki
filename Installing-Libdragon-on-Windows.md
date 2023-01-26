## Overview

Installing libdragon means two things:

 * Installing the toolchain (that is the C compiler that can generate MIPS binary)
 * Compiling libdragon itself (the library), its tools, and its examples

Installing the toolchain can be fast (if you get a binary version) or slow (if you decide to recompile it yourself), but you **only need to do this once**. There is never a real need to upgrade the toolchain. Once you install it once, it will be fine for years to come.

Viceversa, compiling libdragon and its tools takes a hundful of seconds, and you can do this as many times as you want, including upgrading libdragon every day (especially if you follow the [unstable branch](https://github.com/DragonMinded/libdragon/wiki/Unstable-branch)). You can upgrade libdragon freely and even have ten different versions on your computer. But you still just need one toolchain. 

### Using the libdragon CLI with Docker

### 