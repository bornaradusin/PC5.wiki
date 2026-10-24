1. On a USB drive formatted as **exFAT**, put each game's installed folder (the one with its `.exe` in it) at the top of the drive, or in a `Games` folder there. The folder's name becomes the game's name in PC5.
2. In PC5 press **Options › Install games from USB**.
3. Press **✕** on a folder to install that one, after its review screen (the cover PC5 found, the program it will start). Or tick several with **□** and press **Options**: PC5 reads them all, finds their covers, shows them in a list (✕ reviews one) and installs them one after another.

PC5 copies each game once to `/data/prospero-win`, checks the copy against the USB drive, and writes nothing to the drive. Each game gets its own Windows (saves, settings, shader cache).

If PC5 picked the wrong program, use the game's menu (**△ › Change program**).

## Uninstalling

**△ › Uninstall** deletes the game and everything it made: its saves, its settings, its shader cache, its cover and its home screen tile's folder. There is no backup and no undo.

## What won't run

Games that need Steam, Epic, EA or Ubisoft's launcher running, online DRM or anti-cheat; .NET Framework games; programs that aren't Windows programs. Whether a game runs is only known by trying it.