# MinGW/MSYS guide.

## Download MinGW and MSYS.

http://sourceforge.net/projects/mingw/files/latest/download?source=files

When the installer prompts you to select components, remember to check the box for "MinGW Developer ToolKit" (_which should automatically include MSYS_).

Note: The installer is a "live" installer, and requires connection to the internet.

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