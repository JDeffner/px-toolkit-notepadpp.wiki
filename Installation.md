# Installation

Use 64-bit Notepad++ on Windows 10 or later. Plugin 0.2.0 was tested with Notepad++ 8.9.8. The release includes Node and LSP 0.3.4; a separate Node installation is not required.

1. Download the Windows x64 plugin archive from [Releases](https://github.com/JDeffner/px-toolkit-notepadpp/releases).
2. Close Notepad++.
3. Extract the complete `PxToolkit` folder into the Notepad++ `plugins` folder.
4. Start Notepad++ and open a supported file inside a mod.

The resulting layout includes:

```text
Notepad++/
  plugins/
    PxToolkit/
      PxToolkit.dll
      px-lsp/
        px-lsp.cmd
        node.exe
        dist/
        data/
      update-server.ps1
      server-version.txt
```

Keep the license and notice files from the archive. Copying only the DLL leaves the bundled server unavailable. Replacing the plugin files retains settings stored in the plugin configuration folder.

## Open a recognized mod file

An ancestor directory must contain `descriptor.mod` or a `.metadata` folder. The plugin recognizes `.gui` files, localization `.yml` files, and script `.txt` files in folders such as `common` and `events`. Ordinary text files outside a recognized mod do not start language features.

Use UTF-8 for non-ASCII text. The plugin refuses language features when the buffer contains invalid UTF-8.

One language-server session serves the active mod. Activating a file in another mod starts a session for that mod. Game data can take time to index. The status bar reports the connection and indexing state.

If game data is missing, open **Plugins > Paradox Modding Toolkit > Options** and check the game, game installation path, and logs path. See [Settings and updates](Settings-and-updates).
