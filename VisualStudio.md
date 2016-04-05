There are ready-to-use project and solution files in the build/vs2008 directory. Those might need conversion if you're using a more recent version. To enable Debug capabilities, select 'Project->Properties->Configuration Properties->Debugging' and set 'Working Directory' to `$(ProjectDir)..\..\` if you're using VS 2008 or earlier or to `..\..\` if you're using VS 2010 or later for both mangband and mangclient projects.

You might also experience an "unresolved external symbol winmain@16" error when compiling mangclient. In that case, try changing the project from 'Application' to 'Console Application' in 'Project->Properties'.

If you're preparing a release build, take care: /MD switch stands for dynamic linking, meaning a correct version of MSVC dll should be redistributed with the binary. /MT switch links everything statically which would bloat the filesize. Choose wisely.

## SDL

To build SDL client, you would ideally create new project configurations "Debug-SDL" and "Release-SDL". Then, add missing sources by clicking 'Project->Add Existing Item...' and selecting `main-sdl.c`, `maim-sdl.c` files. You also have to add Preprocessor Definition `USE_SDL`, by going into 'Project->Properties->C/C++->Preprocessor'. Note: those are separated by `;` symbol. For including and linking actual SDL, please see [this guide](sdlvc).

 [sdlvc]: https://www.libsdl.org/tmp/SDL/VisualC.html