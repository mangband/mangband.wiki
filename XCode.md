XCode projects are available in the git repository.

## macOS X/SDL2 setup.

- Navigate to `build/xcode` in mangband source tree.
- Download SDL2 development library for Mac OS X ([SDL2-2.0.10.dmg](http://libsdl.org/download-2.0.php))
- Mount the .dmg and copy `SDL2.framework` into `build/xcode`.
- Download SDL2_ttf development library for Mac OS X ([SDL2_ttf-2.0.15.dmg](https://www.libsdl.org/tmp/SDL_ttf/
))
- Mount the .dmg and copy `SDL2_ttf.framework` into `build/xcode`.

Your final layout should be similar to this:
```
mangband
|__ build
    |__ xcode
        |__ mangclient.xcodeproj
        |__ SDL2.framework
        |__ SDL2_ttf.framework
```

Now open mangclient.xcodeproj project from `build/xcode` and hit build!

## iOS setup.

Everything should placed into a top-level directory one level above mangband. Let's call this directory `~/my_projects`.

- Download [SDL2 source code](http://libsdl.org/download-2.0.php).
- Extract it to the top-level directory (resulting in something like `~/my_projects/SDL2-2.0.10`).
- **Important!** Rename (or symlink) `SDL2-2.0.10` into `SDL`.
- Download [SDL2_ttf source code](https://libsdl.org/tmp/SDL_ttf).
- Extract it into the same top-level directory (resulting in something like `~/my_projects/SDL2_ttf-2.0.15`).
- **Important!** Rename (or symlink) `SDL2_ttf-2.0.15` into `SDL2_ttf`.

Your final layout should be similar to this:
```
my_projects
|__ SDL
|__ SDL2_ttf
|__ mangband
    |__ build
        |__ xcode-ios
            |__ mangclient-ios.xcodeproj
```

Now open the xcode mangband project from `build/xcode-ios` and hit build!

### iOS setup (automated).

The above instructions could be performed by this shell script:

```sh
# Set desired version numbers
SDL_VERSION="2.0.10"
SDL_TTF_VERSION="2.0.15"

# Run this script from one directory above mangband, e.g.
# after `git clone https://github.com/mangband/mangband`
# DO NOT `cd` into mangband, stay where you are

# Download
curl -O https://libsdl.org/release/SDL2-${SDL_VERSION}.tar.gz
#wget -O https://libsdl.org/release/SDL2-${SDL_VERSION}.tar.gz
# Extract
tar -xzf SDL2-${SDL_VERSION}.tar.gz
# Rename
mv SDL2-${SDL_VERSION} SDL

# Download
curl -O https://libsdl.org/tmp/SDL_ttf/release/SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
#wget curl -O https://libsdl.org/tmp/SDL_ttf/release/SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
# Extract
tar -xzf SDL2_ttf-${SDL_TTF_VERSION}.tar.gz
# Rename
mv SDL2_ttf-${SDL_TTF_VERSION} SDL2_ttf
```

### iOS project troubleshooting.

- Take a look at Sources tab, if the reference to the `SDL.xcodeproj` is broken, delete it, and re-add (it's located inside SDL2 source distribution, e.g. `~/my_projects/SDL/Xcode-iOS`).
- Same goes for the `SDL2_ttf.xcodeproj` reference. If it's broken, delete and re-add (it's similarly located inside SDL2_ttf source distribution, e.g. `~/my_projects/SDL2_ttf/Xcode-iOS`).
- Check out the "System Headers Search Path" setting of the mangband project (located in `Build Settings -> Search Paths` pane). It should point to "../../../SDL/include" and "../../../SDL2_ttf".
- Check out the "Preprocessor Macros" setting (located in `Build Settings -> Apple Clang - Preprocessing`), it should have `USE_SDL2` and `USE_SDL2_TTF`.
- Go to `General -> Linked Frameworks and Libraries` pane of mangband project, and check out `libSDL2.a` and `libSDL2_ttf.a` files. If those are greyed-out, with a generic white icon, remove them (click on the "minus" button) and re-add (click on the "plus", and add the from the "Workspace" list). If they have a "library" icon, all is good! If you don't have the files, build the "libSDL" and "libSDL_ttf" targets of the project.
