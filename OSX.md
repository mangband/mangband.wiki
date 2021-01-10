## Intro

The general idea for OSX cli-based build is to make your system more GNU'ish, by installing all the needed tools.

Sadly, the availability and packaging of those tools differ from one OSX version to another and from one XCode version to another. Therefore it's very hard to provide a catch-all step-by-step guide, however it's possible to offer some guidelines.

NOTE: This document will provide complete build instructions alongside relevant [MacPorts] / [Homebrew] alternatives. Pick what you need.

NOTE: I've also heard OSX 10.9 Maveriks contains some magic, which makes typing "gcc -v" download and install gcc automatically. I don't know if there's any truth to those rumors, but it's something worth trying.

[MacPorts]: https://www.macports.org/
[Homebrew]: https://brew.sh/

## Install XCode

Whatever happens, you **do** need XCode. Apple tends to package some command-line tools, along with some headers directly with it, so getting the full IDE is a must. Don't worry, it won't be necessary to startup XCode even once, just to install it.

## Check what you have

### autotools

Those were part of XCode distribution sometime ago, but not anymore. See if you have them by running:

```
autoconf -v
automake -v
libtool -v
```

If you don't have them, you can install them using this handy script: https://gist.github.com/flambard-took/dd871f9248a665a3f677ff73986bc057

MacPorts: `port install autoconf automake libtool`

Homebrew: `brew install autoconf automake libtool`

### buildtools (gcc, ld, make)

```
gcc -v
ld -v
make -v
```

If you don't have them, install the "Command line tools for XCode" package found on http://developer.apple.com or in XCode Preferences menu.

For 10.8, this package should work: http://devimages.apple.com/downloads/xcode/command_line_tools_for_xcode_10_8_late_july_2012.dmg

See also this question: http://stackoverflow.com/questions/9353444/how-to-use-install-gcc-on-mac-os-x-10-8-xcode-4-4

## Libraries

### SDL

For SDL client, you need to install SDL library:

```
cd build
curl -O https://www.libsdl.org/release/SDL-1.2.15.tar.gz
curl -o QuartzVideo.patch http://hg.libsdl.org/SDL/raw-rev/e9466ead70e5
tar xzf SDL-1.2.15.tar.gz
cd SDL-1.2.15
patch -p1 < ../QuartzVideo.patch
./configure --disable-video-x11
make
sudo make install
```

Homebrew: `brew install sdl`

MacPorts: `port install libsdl`

#### SDL_ttf

For truetype support, install SDL_ttf library.

```
cd build
curl -O https://www.libsdl.org/projects/SDL_ttf/release/SDL_ttf-2.0.11.tar.gz
tar xzf SDL_ttf-2.0.11.tar.gz
cd SDL_ttf-2.0.11
./configure
make
sudo make install
```

Homebrew: `brew install sdl_ttf`

MacPorts: `port install libsdl_ttf`

### SDL2

For SDL2 client, install SDL2 library:

```
cd build
curl -O https://www.libsdl.org/release/SDL2-2.0.9.tar.gz
tar xzf SDL2-2.0.9.tar.gz
cd SDL2-2.0.9
CC=build-scripts/gcc-fat.sh ./configure ; make
sudo make install
```

Homebrew: `brew install sdl2`

MacPorts: `port install libsdl2`

#### SDL2_ttf

For truetype support, install SDL2_ttf library.
```
cd build
curl -O https://www.libsdl.org/tmp/SDL_ttf/release/SDL2_ttf-2.0.15.tar.gz
tar xzf SDL2_ttf-2.0.15.tar.gz
cd SDL2_ttf-2.0.15
./configure
make
sudo make install
```

Homebrew: `brew install sdl2_ttf`

MacPorts: `port install libsdl2_ttf`

### freetype2

This library is a prerequisite for SDL_ttf/SDL2_ttf. OSX/XCode used to ship this, but it appears to be missing on newer releases.

```
cd build
curl -LO https://download.savannah.gnu.org/releases/freetype/freetype-2.10.4.tar.gz
tar xfz freetype-2.10.4.tar.gz
cd freetype-2.10.4
./configure --prefix=/usr/local --enable-freetype-config
make
sudo make install
```

Homebrew: `brew install freetype`

MacPorts: `port install freetype`