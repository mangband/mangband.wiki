## Datafiles

For some unreasonable reason, each time we bump server version, we have to also bump `V:` in edit files.

## Windows

You have to compile both Win32 and SDL clients. You're allowed to use different compilers to do so. The SDL clients shall be compiled with SDL_ttf addon library, we now rely on this to read Windows fonts.

Download and install [Inno installer][INNO].

You need to put `SDL.dll`, `SDL_ttf.dll`, `zlib1.dll` and `libfreetype-6.dll` into the top dir. (Get the Runtime Libraries from [here][sdl] and [here][sdl_ttf]).

For SDL2, same applies for `SDL2.dll` and `SDL2_ttf.dll`. (Runtime Libraries could be obtained from [here][sdl2] and [here][sdl2_ttf]).

Don't forget to bump the versions in the `.iss` files.

```
#define VERSION "1.5.0a"
DefaultDirName={localappdata}\MAngband1.5
DefaultDirName={localappdata}\MAngbandServer1.5
```

and in Angband.rc:

```
    LTEXT           "MAngband 1.1.3",IDC_STATIC,38,15,76,8
```

Make sure Mangclient.INI is clean (doesn't include your local changes)! `git checkout -p mangclient.ini`

 [INNO]: http://www.jrsoftware.org/isinfo.php
 [sdl]: http://libsdl.org/download-1.2.php
 [sdl_ttf]: https://www.libsdl.org/projects/SDL_ttf/release-1.2.html
 [sdl2]: http://libsdl.org/download-2.0.php
 [sdl2_ttf]: https://www.libsdl.org/projects/SDL_ttf/

## OSX

Our current OSX situation is very sad. <s>It's up to you to select which version you should ship, depending on which builds/works the best. Your choices are Carbon, SDL, X11.</s> <i>From 1.5.0 onward, we ship SDL client on OSX. This is what builds/works, and even has special patches to make things less miserable. We shall eventually switch to SDL2.</i>

Client should be packaged as App Bundle (.app) and then onto the .dmg. Server just lives as a directory on the .dmg.

Our CFBundleIdentifier is `org.mangband.mangclient` (lowercase). Don't forget to bump the version in `src/client/osx/Info.plist`:

```
  <key>CFBundleGetInfoString</key>
  <string>MAngclient 1.1.3</string>
  <key>CFBundleShortVersionString</key>
  <string>1.1.3</string>
```

## iOS

Version bump `src/client/ios/Info.plist`:

```
    <key>CFBundleShortVersionString</key>
    <string>1.5.3</string>
```
## Android

Increment versionCode by 1 and update versionName in `build/asgradle/mangclient/build.gradle`:
```
        versionCode 1
        versionName "1.5.3"
```

## Linux

To build linux binaries, an oldest possible distro should be found. Or just make sure to use old libc in your build chain.

We *do not* ship stand-alone binaries, only complete packages.

Please **do not** submit those packages to the repositories, there are unresolved issues that has to be addressed.

Version bumping happens in `configure.ac`:

```
AC_INIT(mangband, 1.5.2, team@mangband.org)
AM_INIT_AUTOMAKE(mangband, 1.5.2)
```

### Debian

Debian packaging is not easy. See [this guide](https://www.debian.org/doc/manuals/maint-guide/) for all the details.

You'll have to generate 3 packages for each GCU, X11, SDL variation. Test your packages with `dpkg -i mangband...` and make sure each client is running correct display module.

### RedHat

RPM packaging is supposed to be easy, but there are many caveats.  See [here](http://www.rpm.org/wiki/Docs#PackagerDocumentation) and [here](https://fedoraproject.org/wiki/How_to_create_an_RPM_package) for all the info you might need.

Don't forget that you need build tools, at least on bare Fedora install:

    yum install make gcc automake autoconf

On Fedora23 it's `dnf install @development-tools` (much better!)

The deps are `libX11-devel SDL-devel ncurses-devel`. Also, generate the `~/.rpmmacros` file as our script suggests (and edit it). In theory, our script creates "subpackages" for each GCU, X11, SDL variation, **but it doesn't work** like that. You'll have to edit the `.spec` file and tinker with the `./configure` flags for each variation. Hopefully, this will be improved one day.