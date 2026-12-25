# Character: SCANALYZER.Launcher

The launcher that stepped aside for the application.

## What it cares about
- **No path into another repository's build.** The old redirect broke that rule and was removed.
- **Kept, never deleted.** The repository stays as a submodule, with the last content at a named commit.

## Its story
It and `CONFIG.MENU` were byte-for-byte alike except for the title. `SCANALYZER.Like.audio/display.json`
(id `SCAN`) is now the single entry, and it says which page to open.
