MAngband server allows a special "Dungeon Master" character to perform various game-wrecking operations on its world. Most of those action are performed from a special DM Menu, but you will have other special abilities beside that.

You MUST create this character when the instance starts! If you don't, someone else will be able to create new character with that name and wreck havoc on your instance.

The Dungeon Master name is specified in `mangband.cfg` file, via the `DUNGEON_MASTER_NAME` option.

### Important note

Usage of DM menu can a) crash the server unexpectedly b) corrupt your instance. Be careful!

### Accessing the menu

Press the '&' key and you shall see the DM menu.

It will show a list of available "pages" with self-explanatory interfaces.

### Player/DM flags

There is a set of various "[[DM_Flags]]" you can apply to your (or any other) character.

*Currently, those flags are not saved into savefiles, so they reset each time after reconnect. But this might change in the future, so you should be extra-careful with assigning DM powers to random players.*

### DM Hooks

At the bottom of the menu, you will see a list of "DM brushes" (or "hooks", those words are used interchangeably). This is important to understand.

```
RET) Set hook   | x: <something>
SPC) Next hook  | a: <something>
DEL) Clear hook | v: <something>
ESC) Exit menu  | z: <something>
```

The hooks are used to build stuff in the world and have similar, yet peculiar behavior.

You can cycle through hooks with the Space key, unset hooks with Del (or Backspace), and assign them using Return (Enter) key.

The 'x' hook is a classic (dating back to very early versions of MAngband), which will execute as you move your character around. That means, that if you set it to "Summon - Centipede", and then walk around the world, you will leave a trail of centipedes behind you.

This should be familiar to seasoned DMs.

Note, that this can be very dangerous, and sometimes inconvenient, so there are other hooks to aid you.

The 'a' hook overrides ALTER command. On most clients, altering is bound to Ctrl+Dir, so it should be easy to use.
You can use it to build stuff *around* you.

The rest of the hooks work with the "look" command. Press 'l' to start looking and then 'p' to enter grid mode. You should now have a usable cursor, which you can move around freely.

Looking-and-building command reference:

key | action
----|-------
x | Paint with brush 'x'
a | Paint with brush 'a'
v | Paint with brush 'v'
z | Toggle brush 'z'
move around | Paint with brush 'z' (if it's ON)
s | Begin region selection
k, Del, Backspace | Delete items/monsters over selected region
c | Copy selected region into brush 'v'

The 'z' brush is similar to 'x' brush, as it will execute when you move your cursor around. You can toggle it on/off.

As you can see, there are some Copy & Paste capabilities. Select a top-left corner of your desired region and press 's', move the cursor to the bottom-right corner of your desired region and press 'c'. You can now paste it using the 'v' key. You can also use Del/c/v keys without selecting a region, single grids will work too.

### Item Forge

The item forge will overwrite first object in your Inventory.

You should be able to set the base item, and then apply the Ego kind (by simply selecting it and pressing Return).

Use 'n' to change the number of items, and other options to set its To-Hit/To-Dam/To-AC, etc value. 'E' can be used to cycle through item random abilities (for items that support them).

You can't "paint" items using DM hooks, but you can simply issue the 'd'rop command while standing on the appropriate spot.

### Extra windows

If you have MINIMAP window enabled, it will be used to show you player "snapshots" when cycling over players, and "vault previews" when cycling over vaults.

If you have MONSTER RECALL window enabled, it will be used to show you information about selected monster.

### Macros

You can use macros to simplify some of the DM menu tasks. For example, to flip the "Monster Friend" flag, you can use `\e&@j\e` ('&' to enter DM menu, '@' to select self, 'j' to set/unset specific flag, '\e' to quit the menu).

One interesting macro you might want to define is '\e&\b\s\b\s\b\s\b\s\e`, which will execute 4 backspaces and 4 space actions, effectively cycling through all the DM hooks, clearing each one, and finally returning to the hook it started from.

Your imagination (and bugs in code) is your only limit here.