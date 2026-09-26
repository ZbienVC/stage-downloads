# Stage downloads

Installers for **Stage**, a local-first search and workspace app for the files on your own
computer. Stage indexes the folders you choose and finds files by name, by the words inside
them, and by meaning. Everything runs on your machine.

## Download the latest version

| Platform | File |
| --- | --- |
| Windows (installer) | [Stage-Windows-Setup.exe](https://github.com/ZbienVC/stage-downloads/releases/latest/download/Stage-Windows-Setup.exe) |
| Windows (MSI) | [Stage-Windows.msi](https://github.com/ZbienVC/stage-downloads/releases/latest/download/Stage-Windows.msi) |
| macOS (Apple silicon and Intel) | [Stage-Mac.dmg](https://github.com/ZbienVC/stage-downloads/releases/latest/download/Stage-Mac.dmg) |

These links always point at the newest release. Release notes and older versions are on the
[Releases page](https://github.com/ZbienVC/stage-downloads/releases).

## Installing

The installers are not code-signed yet, so your OS will warn the first time:

- **Windows:** SmartScreen shows "Windows protected your PC". Click **More info**, then **Run anyway**.
- **macOS:** open the `.dmg`, drag Stage to Applications, then right-click the app and choose
  **Open** the first time.

Stage is built primarily for Windows. Optional: install [Ollama](https://ollama.com) and run
`ollama pull nomic-embed-text` to turn on search by meaning.
