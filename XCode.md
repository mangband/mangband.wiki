XCode projects are available in the git repository.

## SDL2 setup.

0. Navigate to `build/xcode` in mangband source tree.
1. Download SDL2, development library for Mac OS X ([SDL2-2.0.10.dmg](http://libsdl.org/download-2.0.php))
2. Mount the .dmg and copy `SDL2.framework` into `build/xcode`.
3. Download SDL2_ttf, development library for Mac OS X ([SDL2_ttf-2.0.15.dmg](https://www.libsdl.org/tmp/SDL_ttf/
))
4. Mount the .dmg and copy `SDL2_ttf.framework` into `build/xcode`.
5. Open mangband xcode project from `build/xcode`.

That's it! Click build and see if you get any errors.

## iOS setup.

1. Download SDL2 source distribution.
2. Extract it to the same directory you have your mangband source tree (but not *into* the source tree).
Meaning, if you have `~/my_projects` directory, SDL2 should be at `~/my_projects/SDL2-2.0.10` and mangband at `~/my_projects/mangband` (actual paths may be different).
3. Open the xcode mangband project from `build/xcode-ios`.
4. Take a look at Sources tab, if the reference to the `SDL.xcodeproj` is broken, delete it, and re-add (it's located inside SDL2 source distribution, e.g. `~/my_projects/SDL2-2.0.10/xcode`).
5. Check out the "System Headers Search Path" setting of the mangband project (located in `Build Settings -> Search Paths` pane). It should point to "../../../SDL2-2.0.10/include`, but you might use absolute path too.
6. Check out the "Preprocessor Macros" setting (located in `Build Settings -> Apple Clang - Preprocessing`), it should have `USE_SDL2`.
7. Build the SDL2 sub-project. 
8. Go to `General -> Linked Frameworks and Libraries` pane of mangband project, and check out `libSDL2.a` file. If it's greyed-out, with a generic white icon, remove it (click on the "minus" button) and re-add (click on the "plus", and add it from the "Workspace" list). If it has a "library" icon, all is good!

Now, you can actually build the mangband project!

Note: this guide uses `SDL2-2.0.10`, but you should actually use the latest version you have downloaded.