There are ready-to-use project and solution files in the build/vs2008 directory. Those might need conversion if you're using a more recent version. To enable Debug capabilities, select 'Project->Properties->Configuration Properties->Debugging' and set 'Working Directory' to `$(ProjectDir)..\..\` if you're using VS 2008 or earlier or to `..\..\` if you're using VS 2010 or later for both mangband and mangclient projects.

You might also experience an "unresolved external symbol winmain@16" error when compiling mangclient. <s>In that case, try changing the project from 'Application' to 'Console Application' in 'Project->Properties'. In some versions of VS, this is called 'Project->Properties->Linker->System->Subsystem'.</s> This probably means `main-win.c` is not being compiled. Make sure you have `USE_WIN` defined (in 'Project->Properties->C/C++->Preprocessor').

If you're preparing a release build, take care: /MD switch stands for dynamic linking, meaning a correct version of MSVC dll should be redistributed with the binary. /MT switch links everything statically which would bloat the filesize. Traditionally, mangclient/server builds do not require MSVC redist, so for Release builds, use /MT. For SDL builds, use /MD, see below.

## SDL

First, you have to download and extract [VC-devel version of SDL1.2](https://www.libsdl.org/release/SDL-devel-1.2.15-VC.zip). In there, you'll see `include` folder. Create an `SDL` subfolder there, and move all the `.h` files to it. (So that you have `include\SDL\SDL.h` and similar).

Now, edit Project Configurations "Debug-SDL" and "Release-SDL": replace `C:\SDL-1.2.15` with the path you have extracted SDL into. ('Project->Properties->C/C++->Additional Include Directories' and 'Project->Properties->Linker->Additional Library Directories').

That should do it! If you're having problems, or trying to re-create this process, keep in mind:
`/MD /U"USE_WIN" /D"USE_SDL" SDL.lib SDLmain.lib`.

### SDL_ttf

Download [VC-devel version of SDL_ttf](https://www.libsdl.org/projects/SDL_ttf/release/SDL_ttf-devel-2.0.11-VC.zip). Extract it into the same directory you have extracted SDL2 into, e.g. `C:\SDL-1.2.15`, merging the folders. In the end, `SDL.h` and `SDL_ttf.h` should be in the `include` folder, and the various `.lib` and `.dll` files in the appropriate `lib` directories. Don't forget to also copy x86 dlls into the project folder.

Edit Project Configurations "Debug-SDLttf" and "Release-SDLttf" as above.

Hint: `/MD /U"USE_WIN" /D"USE_SDL" /D"USE_SDL_TTF" SDL.lib SDLmain.lib SDL_ttf.lib`.

"Release-SDLttf" is currently the best possible version of the SDL client.

## SDL2

If you're trying to build `master-sdl2`, you have to download and extract [VC-devel version of SDL2](http://libsdl.org/release/SDL2-devel-2.0.9-VC.zip).

Now, edit Project Configurations "Debug-SDL2" and "Release-SDL2": replace `C:\SDL2-2.0.9` with the path you have extracted SDL2 into. ('Project->Properties->C/C++->Additional Include Directories' and 'Project->Properties->Linker->Additional Library Directories').

That should do it! If you're having problems, or trying to re-create this process, keep in mind:
`/MD /U"USE_WIN" /D"USE_SDL2" SDL2.lib SDL2main.lib`.

### SDL2_ttf

Download [VC-devel version of SDL2_ttf](https://www.libsdl.org/projects/SDL_ttf/release/SDL2_ttf-devel-2.0.15-VC.zip). Extract it into the same directory you have extracted SDL2 into, e.g. `C:\SDL2-2.0.9`, merging the folders. In the end, `SDL.h` and `SDL_ttf.h` should be in the `include` folder, and the various `.lib` and `.dll` files in the appropriate `lib` directories. Don't forget to also copy x86 dlls into the project folder.

Edit Project Configurations "Debug-SDL2ttf" and "Release-SDL2ttf" as above.

Hint: `/MD /U"USE_WIN" /D"USE_SDL2" /D"USE_SDL2_TTF" SDL2.lib SDL2main.lib SDL2_ttf.lib`

"Release-SDL2ttf" is currently the best possible version of the SDL2 client.
