# Development ideas: SCANALYZER.Launcher

Not a plan; the root `roadmap.htm` holds the work.

- **The application owns its own launcher.** A manifest next to the code cannot drift as an alias can.
- **Snapshot plus manifest.** The Launch Pad reads a generated snapshot (`OS/system/project-apps.json`), so a retired tile disappears on regeneration.
- **Reversible by design.** The audit chose the option that one `git` command can undo.
