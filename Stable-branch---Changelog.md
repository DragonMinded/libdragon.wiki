# Changelog of the stable branch.

This pages lists all main features that have been merge to the stable branch (`trunk`), and is updated quarterly. If you want to see the upcoming features, have a look at the [unstable branch](https://github.com/DragonMinded/libdragon/wiki/Unstable-branch) which is where features are developed and stabilized.

## 2023 Q1

### Support for usage of `fatfs`

Years ago, libdragon started linking with fatfs, and this prevented software (such as flashcart menus) to bring their own copies of fatfs because of duplicated symbols failure. Now libdragon exports `fatfs.h`, so basically applications can rely on fatfs directly if they need to. Remember that for SD card access, you can use the [libdragon debug library](https://libdragon.dev/ref/group__debug.html), without needing to use fatfs directly.

The change also allowed files on the SD card to be generated using the correct time whenever a RTC is present. Simply call `rtc_init()` to initialize the RTC, and then create a file via `fopen("sd:/test.txt", "wb")`: you will see it with the correct timestamp.

### Binary toolchain built via CI

Historically, libdragon has provided a script to build a toolchain on a Linux system, but the user had to build the toolchain on their own computer. The only alternative for a long time was the usage of a Docker container. Now, libdragon builds via CI an [updated toolchain](https://github.com/DragonMinded/libdragon/releases/tag/toolchain-continuous-prerelease) that is uploaded on GitHub, for Windows and Linux (deb/rpm). 

Please make sure to follow the [installation instructions](https://github.com/DragonMinded/libdragon/wiki/Installing-libdragon).

### FPU Exceptions activated by default

Libdragon now activates MIPS FPU exceptions by default. This allows the game to instantly crash whenever there is a division by zero, or uninitialized memory is accessed by the floating point unit, which in turns helps catching bugs much earlier and with fewer surprises. When the exception screen triggers, it shows the PC address where the exception triggered, that you can lookup in the map file to see the name of the function.


