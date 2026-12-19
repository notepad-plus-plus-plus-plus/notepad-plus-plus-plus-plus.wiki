# Notepad++++ Wiki

**A native Rust text and source-code editor for Windows 10 and Windows 11.**

Notepad++++ is an independent, early-stage editor. It takes the practical workflows of Notepad++ as its behavioural reference and rebuilds them on a modern Rust foundation. It is not affiliated with or endorsed by the Notepad++ project.

## Project status

There is no stable release yet. Development builds are published as prereleases from the `develop` branch; stable releases are published from `main` after maintainer review.

| Area | Status |
| --- | --- |
| Editor window with line numbers and syntax highlighting | Available |
| Creating, opening, and saving files (File menu, Ctrl+N/O/S, atomic save) | Available (in-app path prompt; no native dialogs yet) |
| Recent files and last-session restore | Available (stored in `session.toml`) |
| Settings applied at startup, View-menu toggles persist | Available (no dialog yet) |
| Syntax highlighting for common file types | Wired; pending verification on Windows builds |
| Find in Files engine (library core) | Implemented, not yet wired into the app |
| Tabs | Planned |
| Linux and macOS builds | Planned |

"Available" means you can use it in the current development build. "Implemented, not yet wired into the app" means the library code exists and is tested, but the interface does not expose it yet. Nothing is claimed to work before it is verified.

## Pages

See also the [feature checklist](https://github.com/notepad-plus-plus-plus-plus/notepad-plus-plus-plus-plus#feature-checklist) in the README: the full Notepad++ feature inventory and where Notepad++++ stands on each item.

- [Installation and first launch](Installation-and-First-Launch)
- [Working with files](Working-with-Files)
- [Editing and navigation](Editing-and-Navigation)
- [Search and replace](Search-and-Replace)
- [Find in Files](Find-in-Files)
- [Syntax highlighting](Syntax-Highlighting)
- [Encodings and line endings](Encodings-and-Line-Endings)
- [Preferences and shortcuts](Preferences-and-Shortcuts)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Contributing and development setup](Contributing-and-Development)
- [Building from source](Building-from-Source)

## Where things stand, honestly

Right now the application opens a single editor window backed by a fast, tested text core. The plan is to make opening a file uneventful — the kind of thing you do a thousand times a day without ever seeing a progress bar — and to keep it uneventful at two bytes or two hundred megabytes. Features appear on this wiki only after they actually work.
