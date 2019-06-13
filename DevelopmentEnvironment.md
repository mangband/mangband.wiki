## Bootstrap

```sh
./autogen.sh -d
./configure
make
```

## Linux/FreeBSD

Depends on regular C build chain and `autotools`. If you have them, you're good.  Optional dependencies are `ncurses` for GCU client, `X11 headers` for X11 client, `SDL1.2` for SDL client, and `SDL2` for SDL2 client. All of those *do* exist in your package repositories.

## Windows

Your best bet, right now, is compiling with [[VisualStudio]]. We also support [[MSYS2]] out of the box. If you're a masochist, try [[MinGW]], but this method is deprecated.

## OSX

Our build chain (autotools) is capable of completely compiling mangband and even packaging it as an App Bundle. However, getting needed tools on OSX is a PITA. See [[OSX]] for hints on how to do that. 

Alternatively, you can try to build with [[XCode]].

## Supported client frontends

| OS      | WinApi | ncurses | X11 | SDL1.2 | SDL2 | Carbon |
|---------|:------:|:-------:|:---:|:------:|:----:|:------:|
| Windows |   X    |         |     |   X    |  X   |        |
| OSX     |        |    ?    |  X  |   X    |  X   |    X   |
| Linux   |        |    X    |  X  |   X    |  X   |        |
| FreeBSD |        |    X    |  X  |   X    |  X   |        |

`./configure --help` lists available options. Then, you can enable/disable specific clients, with, say `./configure --without-sdl --with-x11`.
