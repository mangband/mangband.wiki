## Windows

You have to compile both Win32 and SDL clients. You're allowed to use different compilers to do so.

Get and install [NSIS](nsis). Not sure if upcoming `v3` is backwards-compatible, so stick to `v2.X` version for now.

You need to put `SDL.dll` into the top dir, get Runtime Library [here](sdl).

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

 [nsis]: http://nsis.sourceforge.net
 [sdl]: http://libsdl.org/download-1.2.php