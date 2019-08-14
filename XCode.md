XCode projects are available in the git repository.

## SDL2 setup.

1. Download SDL2 source distribution.
2. Extract it to the same directory you have your mangband source tree (but not *into* the source tree).
Meaning, if you have `~/my_projects` directory, SDL2 should be at `~/my_projects/SDL2-2.0.10` and mangband at `~/my_projects/mangband` (actual paths may be different).
3. Open the xcode mangband project from `build/xcode`.
4. Take a look at Sources tab, if the reference to the `SDL.xcodeproj` is broken, delete it, and re-add (it's located inside SDL2 source distribution, e.g. `~/my_projects/SDL2-2.0.10/xcode`).
5. Check out the "System Headers Search Path" setting of the mangband project (located in `Build Settings -> Search Paths` pane). It should point to "../../../SDL2-2.0.10/include`, but you might use absolute path too.
6. Check out the "Preprocessor Macros" setting (located in `Build Settings -> Apple Clang - Preprocessing`), it should have `USE_SDL2`.
7. Build the SDL2 sub-project. 
8. Go to `General -> Linked Frameworks and Libraries` pane of mangband project, and check out `libSDL2.a` file. If it's greyed-out, with a generic white icon, remove it (click on the "minus" button) and re-add (click on the "plus", and add it from the "Workspace" list). If it has a "library" icon, all is good!

Now, you can actually build the mangband project!

Note: this guide uses `SDL2-2.0.10`, but you should actually use the latest version you have downloaded.