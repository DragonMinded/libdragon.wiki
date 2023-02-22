# Changelog of the stable branch.

This pages lists all main features that have been merge to the stable branch (`trunk`), and is updated quarterly. If you want to see the upcoming features, have a look at the [unstable branch](https://github.com/DragonMinded/libdragon/wiki/Unstable-branch) which is where features are developed and stabilized.

## 2023 Q1

### Support for usage of `fatfs`

Years ago, libdragon started linking with fatfs, and this prevented software (such as flashcart menus) to bring their own copies of fatfs because of duplicated symbols failure. Now libdragon exports `fatfs.h`, so basically applications can rely on fatfs directly if they need to. Remember that for SD card access, you can use the [libdragon debug library](https://libdragon.dev/ref/group__debug.html), without needing to use fatfs directly.

The change also allowed files on the SD card to be generated using the correct time whenever a RTC is present. Simply call `rtc_init()` to initialize the RTC, and then create a file via `fopen("sd:/test.txt", "wb")`: you will see it with the correct timestamp.
