## Bootstrap

```sh
./autogen.sh -d
./configure
make
```

## Linux/FreeBSD

Depends on regular C build chain and `autotools`. If you have them, you're good.  Optional dependencies are `ncurses` for GCU client, `X11 headers` for X11 client and `SDL1.2` for SDL client. All of those *do* exist in your package repositories.

## Windows

We support [[MinGW]] out of the box. You can also try your luck with [[VisualStudio]].

## OSX

Our build chain (autotools) is capable of completely compiling mangband and even packaging it as an App Bundle. However, getting needed tools on OSX is a PITA. You do need to install XCode and also XCode command-line tools. There is a Carbon client, but it is known to be broken. So you would probably try the X11 or the SDL1.2 client. For X11, headers should be present after installing XCode, for SDL, you'll need to also get that. Homebrew & MacPorts seem to have it. Regular `curl`, `tar xzvf`, `./configure` step are known to work too. SDL1.2 has no dependencies.

*SORRY FOR NOT PROVIDING STEP-BY-STEP INSTRUCTIONS. WE LACK MAC DEVELOPERS.*

## Supported client frontends

| OS      | WinApi | ncurses | X11 | SDL1.2 | Carbon |
|---------|:------:|:-------:|:---:|:------:|:------:|
| Windows |   X    |         |     |   X    |        |
| OSX     |        |    ?    |  X  |   X    |    X   |
| Linux   |        |    X    |  X  |   X    |        |
| FreeBSD |        |    X    |  X  |   X    |        |

`./configure --help` lists available options. Then, you can enable/disable specific clients, with, say `./configure --disable-sdl --enable-x11`.
