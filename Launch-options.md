A file called `launch.txt` beside the game's `.exe` holds the options the game starts with: its first line that isn't a `#` comment. PC5 reads it each time the game starts.

The game's folder on the console is:

```
/data/prospero-win/prefixes/<game>/drive_c/Games/<folder>/
```

For example, to start a game with `-windowed -nointro`, `launch.txt` would hold:

```
-windowed -nointro
```

Which options a game accepts is up to the game: look for its PC launch options (the ones you would put in Steam's "Launch options").