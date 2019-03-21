MAngband server provides an admin console interface, which uses plain telnet connections.

To use it, you must first edit the `mangband.cfg` file and tune the following options:

```
CONSOLE_PASSWORD = "your secret password"
```

You MUST change this value!

The second config value you should take care of is

```
CONSOLE_LOCAL_ONLY = true
```

If set to `true`, the console will NOT be accessible from the outside world. This is the recommended default.

When the server starts, it will bind to `TCP_PORT+1`, so if you're running your server on port 18346, the console interface will be available on port 18347.

It supports both telnet (\r\n terminated strings) and netcat (\n terminated strings) connections.

```
telnet localhost 18347
Connected
```

The very first thing you must send it is your CONSOLE_PASSWORD as specified in the config file. It will then reply with "Authenticated", meaning you're good to go.

From then on, you can issue console commands like `shutdown` or `whois Playername`.

For the full list of commands use `help`. To get more information about a specific command, run help with its name, e.g. `help shutdown`.

### Common commands

- `shutdown [MINUTES]` - shutdown the server. If MINUTES is provided, the server will wait for a bit, giving players a chance to properly disconnect and/or recall to town.
- `who` - returns a list of active players.
- `whois Player` - returns interesting information about specified Player.