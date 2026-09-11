# Development

## Build and test

Use Windows with Visual Studio 2022 Build Tools and the Desktop development with C++ workload. The project uses MSBuild and C++17.

```powershell
.\build.cmd
.\build\x64\Release\PxToolkitTests.exe
.\test\updater-tests.ps1
```

`package.cmd` builds the production DLL, runs the unit and transport tests, verifies the pinned server archive, and creates the distributable ZIP under `build`. The production DLL is `build/x64/Release/PxToolkit.dll`.

For native tests, put the official `npp.8.9.8.portable.x64.zip` archive in `build` and run `package.cmd` first. Then run:

```powershell
.\test\native-smoke.ps1
.\test\native-smoke.ps1 -Dark
```

The runner builds a separate test DLL and uses isolated portable Notepad++ instances with fixture mods. Results and screenshots go into `build/native-smoke-*`. Add `-KeepOpen` to inspect the fixture after a run. Do not install or ship `build/smoke-dll/PxToolkit.dll`.

## Reliability fixes in development

The September 11 audit fixes are unreleased. The existing 0.2.0 archive does not contain them.

An additional rendering fix keeps folding in Notepad++'s folding margin and preserves its change-history margin. This prevents unsaved-change markers from coloring entire lines orange. Native tests check fold controls and change markers after an edit. This fix is also unreleased.

| Boundary | Corrected behavior |
|---|---|
| Completion | Checks document revision, buffer, server generation, request identity, and caret before display and insertion. Server edit ranges use the shared validator. |
| Text positions | Indexes line starts once per snapshot and advances a cursor for ordered positions. Retains UTF-16 boundary and range checks. |
| Transport writes | Uses a worker and bounded queue; the UI thread does not perform pipe writes. Stopping the server cancels blocked I/O and ends the launcher and its child through a Windows job. |
| Document lifetime | Retains tracked buffer snapshots across restarts. Only documents belonging to the active mod are opened in the new server session. |
| Message dispatch | Validates envelopes and contains payload-decoding exceptions per message. Invalid responses and transport failure do not leave the affected request silently pending. |
| Framing | Rejects negative, signed, fractional, trailing-junk, duplicate, overflowing, and oversized lengths. Missing or oversized headers end the transport session. |

The UI thread still owns editor operations and response callbacks. The reader and writer workers only handle transport I/O. A new session clears queued frames, and callbacks from an older session cannot continue draining into a restarted client.

## Transport limits

These limits apply to development builds containing the fixes. They are fixed implementation limits, not user settings.

| Limit | Value |
|---|---|
| Header, including its terminator | 8 KiB |
| Message body | 32 MiB |
| Outbound queued bytes, including the in-flight write | 64 MiB |
| Waiting outbound frames | 1,024 |
| Inbound queued bytes | 64 MiB |
| Inbound queued frames | 4,096 |

The reader allows one 8 KiB read beyond the maximum frame size while reassembling input. Outbound limits apply to serialized JSON, so a document near the body limit can exceed it after JSON escaping. Queue or framing failure ends the session with a logged reason. Restart reconnects after the cause is resolved.

## Regression coverage

The test executable launches itself as small fixture servers. These tests need no external Node installation. They cover malformed notifications and responses, payload exceptions, subsequent valid messages, a server that never reads stdin, pending-request failure, queue saturation, invalid framing, and successful restart.

Pure helper tests cover fragmented and combined frames, invalid headers and lengths, UTF-16 surrogate boundaries, CRLF positions, backward indexed lookups, edit overlap rejection, token arithmetic overflow, and large semantic responses on many lines and one long line.

Native tests exercise real LSP and Scintilla behavior: completion after caret movement, after typing, and after restart; valid completion and undo; preservation of following text; the visibility of an inactive unsaved declaration after restarting, and isolation and restoration when switching mods. The existing outline, references, rename, localization, folding, signature, and options checks remain.

The semantic-color check targets `add_gold`, a command annotated by the bundled server. The old check assumed that the declaration at byte 2 always had a semantic token. That assumption depends on indexing state and was not a valid rendering contract. A separate assertion checks lexical punctuation.

A local 620 KB fixture with 20,000 tokens took about 19 seconds before the position-index change and milliseconds afterward. This measures client conversion only. It does not establish server indexing time or whole-editor performance on every mod.
