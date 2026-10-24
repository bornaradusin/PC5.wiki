Open an [[issue](https://github.com/bornaradusin/PC5/issues)](https://github.com/bornaradusin/PC5/issues) with:

1. **The PC5 version** (Options › About PC5).
2. **The game**, and what happened: where it stopped, what was on screen.
3. **The log**: from `/data/prospero-win/logs/`, the newest `issue-<when>_<game>.log` (or `log-<when>_<game>.log`) for that game. Attach the file itself rather than pasting parts of it.

When a session goes wrong (the game crashes, closes before showing anything, or has to be ended), PC5 keeps its log as `issue-…` and tells you the next time it opens. Logs are kept for seven days.

From PC5 1.3.0, when a game crashes its log also has a crash report: lines starting with `wine: crash report:` that give the module and offset it crashed at, its registers and the code addresses on its stack. That is what lets the cause be found, so a log from 1.3.0 or newer is the most useful one to attach.

Please test with the newest version before reporting: a log from an older version often shows a problem that is already fixed.