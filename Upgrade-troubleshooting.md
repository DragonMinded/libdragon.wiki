This guide lists a few common hurdles when upgrading an application to the latest version of libdragon stable (`trunk`).

## Stable vs unstable

This guide refers to the stable version of libdragon (branch `trunk`). We strive as much as possible (within the limits of a hobby project) not to break backward compatibility. This means that all existing libdragon applications that were developed against libdragon stable should be able to upgrade libdragon version and "just recompile and run".

The [unstable version](https://github.com/DragonMinded/libdragon/tree/opengl) of libdragon (branch `opengl`) is, as the name implies, unstable. The API is subject to change without notice breaking compatibility. If you develop against the unstable version, you must be aware that an application might be impossible to recompile without changes in a few months or years, and you as the author might not be interested in that application anymore. If possible, develop against the stable branch to leave a stable legacy for future N64 enthusiasts.

## Build system

The compatibility promise of libdragon **assumes that the applications are using `n64.mk`**. 





