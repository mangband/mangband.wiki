## Windows

You have to compile both Win32 and SDL clients. You're allowed to use different compilers to do so.

Get and install [NSIS]. Not sure if upcoming `v3` is backwards-compatible, so stick to `v2.X` version for now.

You need to put `SDL.dll` into the top dir, get Runtime Library [here][sdl].

Don't forget to bump the versions.

```
!define PRODUCT_VERSION "1.1.3"
!define VER "113"
```

and in Angband.rc:

```
    LTEXT           "MAngband 1.1.3",IDC_STATIC,38,15,76,8
```

Make sure Mangclient.INI is clean (doesn't include your local changes)! `git checkout -p mangclient.ini`

 [NSIS]: http://nsis.sourceforge.net
 [sdl]: http://libsdl.org/download-1.2.php

## OSX

Our current OSX situation is very sad. It's up to you to select which version you should ship, depending on which builds/works the best. Your choices are Carbon, SDL, X11.

Client should be packaged as App Bundle (.app) and then onto the .dmg. Server just lives as a directory on the .dmg.

Generating icon: use GIMP or imagemagik to convert `Angband.ico` into `icon_32x32.png`, then use that to build the iconset.

Our CFBundleIdentifier is `org.mangband.mangclient` (lowercase). Don't forget to bump the version in Info.plist:

```
  <key>CFBundleGetInfoString</key>
  <string>MAngclient 1.1.3</string>
  <key>CFBundleShortVersionString</key>
  <string>1.1.3</string>
```

## Linux

To build linux binaries, an oldest possible distro should be found. Or just make sure to use old libc in your build chain.

We *do not* ship stand-alone binaries, only complete packages.

Please **do not** submit those packages to the repositories, there are unresolved issues that has to be addressed.

### Debian

Debian packaging is not easy. See [this guide](https://www.debian.org/doc/manuals/maint-guide/) for all the details.

You'll have to generate 3 packages for each GCU, X11, SDL variation. Test your packages with `dpkg -i mangband...` and make sure each client is running correct display module.

### RedHat

RPM packaging is supposed to be easy, but there are many caveats.  See [here](http://www.rpm.org/wiki/Docs#PackagerDocumentation) and [here](https://fedoraproject.org/wiki/How_to_create_an_RPM_package) for all the info you might need.

Don't forget that you need build tools, at least on bare Fedora install:

    yum install make gcc automake autoconf

On Fedora23 it's `dnf install @development-tools` (much better!)

The deps are `libX11-devel SDL-devel ncurses-devel`. Also, generate the `~/.rpmmacros` file as our script suggests (and edit it). In theory, our script creates "subpackages" for each GCU, X11, SDL variation, **but it doesn't work** like that. You'll have to edit the `.spec` file and tinker with the `./configure` flags for each variation. Hopefully, this will be improved one day.