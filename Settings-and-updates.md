# Settings and updates

Open **Plugins > Paradox Modding Toolkit > Options**. **Save and apply** writes the settings and restarts the language server.

| Setting | Purpose |
|---|---|
| Game | Select CK3, Victoria 3, or Europa Universalis V. |
| Game path | Point to the game installation when automatic detection is insufficient. |
| Logs path | Point to the game's logs and generated documentation. |
| Localization language | Select the language used for localization lookups and fixes. |
| Custom server launcher | Path to an executable or `.cmd` launcher. Leave empty to use the managed server. |
| Automatic completion | Enable or disable requests while typing. Ctrl+Space remains available. |
| Automatic signature help | Enable or disable requests while typing. The manual command remains available. |
| Syntax colors | Enable lexical syntax colors. |
| Semantic colors | Enable server token colors. Requires syntax colors. |
| Code folding | Enable server fold ranges. |
| Completion inserts | Choose minimal, examples, or names. |
| Hover detail | Choose compact, standard, or full. |
| Automatically update the LSP | Enable or disable background server checks. |

For direct editing, choose **Open settings** from the plugin menu. Settings are stored in `px-toolkit.ini` in Notepad++'s plugin configuration directory. Use **Restart server** after changing that file.

## Plugin updates and server updates

The plugin DLL and language server have separate update paths. Download plugin releases from the repository's [Releases page](https://github.com/JDeffner/px-toolkit-notepadpp/releases). The server updater does not replace the plugin DLL.

With managed server updates enabled, the plugin checks in the background at most once per 24 hours. **Check LSP now** forces a check. Downloads are stored under `%LOCALAPPDATA%\PxToolkit\servers` and do not require administrator access.

The updater checks the download digest, required files, and reported server version before selecting a downloaded server. A running server stays in use until **Restart server** or the next Notepad++ launch. Offline checks and rejected downloads leave the existing server available.

A custom server launcher is managed separately and is not replaced by this updater.

## Unsaved tabs and restart

In released plugin 0.2.0, save open mod files before restarting the server or applying options. The audit found that inactive unsaved tabs are not reopened to the server until activated again.

The unreleased reliability fixes retain tracked buffer contents across server restarts. After initialization, the plugin resends open documents belonging to the active mod, including inactive tabs with unsaved edits. Tracked files belonging to another mod remain outside that server session and are resent when that mod becomes active.
