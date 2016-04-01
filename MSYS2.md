MSYS2 is a modern, maintained and very easy to use environment to make UNIX-like builds on Windows.

## Install it

Download the installer for your platform and follow those simple instructions: http://msys2.github.io/

Make sure to update it (final steps in the above manual). Our guide goes on from there.

NOTE: Scroll down for a one-line command that'll pull everything!

## Git (optional)

If you'd like to use git from bash, you can!

`pacman -S git`

Note: looks like HTTPS origins do not work properly, so you'll probably have to use SSH keys as described
[here](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/).

If you're using different git client, or are building from a source release, you can skip this step.

## wget

(this is stupid, we should allow curl! TODO!)

`pacman -S wget`

## Autotools

Autotools are used to generate the initial `./configure` script. If you're compiling from a source release, you can omit this step, as the file is already included.

`pacman -S automake autoconf`

## Build tools

You can safely have both 32-bit and 64-bit toolchains on the same MSYS2 installation.

Note: those toolchains *don't* have to match your own CPU architecture, `mingw` is a cross-compiler,
so you can build 64-bit binaries on a 32-bit machine and vice versa.

Note: `make` doesn't care about bits and works for both versions.

### i686 (32-bit toolchain)

```
pacman -S make
pacman -S mingw-w64-i686-gcc
pacman -S mingw-w64-i686-gdb # debugger, optional
```

### x86_64 (64-bit toolchain)

```
pacman -S make
pacman -S mingw-w64-x86_64-gcc
pacman -S mingw-w64-x86_64-gdb # debugger, optional
```

## Libraries (optional)

If you don't want to build SDL client, you can skip this step.

### SDL (for 32-bit toolchain)

```
pacman -S mingw-w64-i686-SDL
pacman -S mingw-w64-i686-SDL_ttf # for ttf fonts support, optional
```

### SDL (for 64-bit toolchain)

```
pacman -S mingw-w64-x86_64-SDL
pacman -S mingw-w64-x86_64-SDL_ttf # for ttf fonts support, optional
```

## TL;DR

### i686

`pacman -S automake autoconf wget make make mingw-w64-i686-gcc make mingw-w64-i686-gdb mingw-w64-i686-SDL mingw-w64-i686-SDL_ttf`

### x86_64

`pacman -S automake autoconf wget make mingw-w64-x86_64-gcc mingw-w64-x86_64-gdb mingw-w64-x86_64-SDL mingw-w64-x86_64-SDL_ttf`

## Build

In the folder you installed MSYS2 (i.e. `C:\msys64`) you have 2 bat files: `mingw32_shell.bat` and `mingw64_shell.bat`. Execute one, according to the version of the toolchain you're about to use.

That's it! Now you can follow the usual `./autogen.sh`, `./configure`, `make` steps. Read [[DevelopmentEnvironment]] for more info.

If you're building both targets from the same directory, don't forget to `make clean` in-between.