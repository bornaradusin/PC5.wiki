From PC5 1.3.0 a game can have its own tile on the PS5's home screen: **△ › Home screen tile**.

- The tile shows the game's cover.
- Choosing it starts PC5 straight into the game.
- Leaving the game (touchpad + Options) goes back to the home screen.

## What it needs

PC5 writes the tile in `/data/homebrew` in the [[PS5 Forwarder Format](https://github.com/heydemoura/ps5-forwarder-format)](https://github.com/heydemoura/ps5-forwarder-format). For it to work on the console you need:

- **ShadowMountPlus** (or another homebrew mounter that registers the apps in `/data/homebrew`): the tile appears on the home screen once it has registered it;
- **elfldr**, the payload loader (port 9021): the tile's program uses it to start the format's launcher, which then starts PC5.

## Removing a tile

Turn the row off (**△ › Home screen tile**) or uninstall the game: PC5 deletes the tile's folder. If the tile is still on the home screen after that, delete it there.

The tile's picture is made when the tile is made: after changing a game's cover, turn the tile off and on again to update it.