# Troubleshooting

## The server cannot be found

Check that `px-lsp` is beside `PxToolkit.dll` and that the complete release archive was extracted. If a custom launcher is configured, check its path. The release already contains Node.

## A file has no language features

Check that the file belongs to a recognized mod and has a supported extension and folder location. See [Installation](Installation#open-a-recognized-mod-file). Convert non-ASCII text to UTF-8, confirm the selected game and paths, and allow indexing to finish.

The Problems panel contains diagnostics reported by the server. No rows does not establish that every file in the mod has been checked.

## A preview cannot be applied

A target may have changed, become read-only, closed, or moved to a different document version. A file to be created may now exist. Resolve the reported condition and request a fresh preview. The plugin rejects edits outside the active mod and unsupported resource operations.

An unversioned `documentChanges` edit can require a saved target. Follow the panel message, save that target, and request the fix again.

## Completion disappears after movement

In development builds containing the reliability fixes, old completion responses are discarded when the document, caret, or server session changes. Request completion again at the desired position. The old range is not extended across intervening text.

## The server stopped or reported an error

Choose **Show server log** from the plugin menu. After resolving the cause, choose **Restart server**. For released 0.2.0, save inactive mod tabs before restarting, or activate them again after restart so that their unsaved contents reach the server.

Development builds contain pipe-write cancellation and bounded message queues. A server that stops reading can no longer hold the editor inside a pipe write. A full queue or malformed frame ends the server session and produces a log message. Malformed JSON messages or feature payloads are contained at dispatch and reported through the same log.

These fixes are unreleased. They do not change the behavior of an installed 0.2.0 archive.

## An LSP update failed

Read `%LOCALAPPDATA%\PxToolkit\servers\update.log`. A failed or offline check should leave the previous server available. A custom launcher has no managed updates.

## Reporting a problem

Include the plugin, LSP, and Notepad++ versions; game; file type; exact reproduction steps; and relevant log messages. State whether the file had unsaved edits, whether another mod was open, and whether restart or a caret movement was involved. Attach a small reproducible mod fragment when possible. Remove private paths or file contents that are not needed to reproduce the issue.
