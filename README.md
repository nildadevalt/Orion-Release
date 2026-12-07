# Orion-Release

Self-update feed for the Orion build. The app reads `version.json` from this
repository on startup and replaces only the files whose SHA-256 differs from
the installed copy.

| file | what it is |
| --- | --- |
| `version.json` | version, target client version, notes, and the sha256 of every payload |
| `Module.dll` | the native module the client loads |
| `RobloxPlayerBeta.dll` | the patched client DLL |
| `Orion-Setup.exe` | framework-dependent installer |

Payloads are build artifacts. Nothing here is hand edited: `UI/tools/stage_release.ps1`
regenerates the hashes, and a push only happens after the build it describes has been
run against a live client.

**special thanks to: @ezanism**
