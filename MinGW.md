# MinGW/Cygwin guide.

If you're using mingw with cygwin, make sure that you have `wget`, `autoconf`, `automake` and `make` packages from the cygwin setup/installer. Also, please note, that at the moment 64-bit mingw WILL NOT WORK, and our build script expects to find something called `gcc`, so you might want to do something like:

```
cd /usr/bin
ln -s i686-w64-mingw-gcc.exe gcc
ln -s i686-w64-mingw-windres.exe windres
ln -s i686-w64-mingw-ar.exe ar
```

# MinGW/MSYS guide.

**This method is no longer supported. Please use [[MSYS2]] instead.**

## Download MinGW and MSYS.

https://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download?source=files

When the installer prompts you to select components, you should at the very least select the following:

<img src="http://mangband.org/images/docs/mingw-get.png" style="float: left" />
<img src="http://mangband.org/images/docs/mingw-get2.png" style="float: left" />

Under **Basic Setup** pick `mingw-deverloper-toolkit`, `mingw32-base`, `msys-base`.

Under **All Packages** pick `msys-wget`.

Note: The installer is a "live" installer, and requires connection to the internet.

After you have installed everything, create or edit `C:/MinGW/msys/1.0/etc/fstab`, which should
contain something like this:

```
c:/mingw /mingw
```

(Assuming you have chosen C:/MinGW as your installation directory.)

You can consult the `msys/1.0/etc/fstab.example` file, and [this guide](http://www.mingw.org/wiki/getting_started) for more info.

Lastly, you may want to add a shortcut to `C:/MinGW/msys/1.0/msys.bat` to your Desktop. This
is how you startup your MSYS/MinGW environment.

## Download SDL and SDL-script.

Put them into a temporary folder (C:\temp)

- SDL - http://www.libsdl.org/release/SDL-devel-1.2.14-mingw32.tar.gz
- SDL-script - http://www.mangband.org/download/SDL-mingw.sh

Run MSYS, execute:

```sh
cd C:/temp/
./SDL-mingw.sh
```

You may then delete the temporary folder and proceed to the [[DevelopmentEnvironment]] guide.