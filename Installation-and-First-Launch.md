# Installation and first launch

There is no installer yet. Today you run Notepad++++ from a development build or from source.

## Option 1: download a development build

1. Open the [Releases](https://github.com/notepad-plus-plus-plus-plus/notepad-plus-plus-plus-plus/releases) page.
2. Under the newest prerelease, download `notepad-plus-plus-plus-plus-x86_64-pc-windows-msvc.zip`.
3. Extract the `.exe` anywhere you like and run it. No installation step is performed.

Prereleases are published automatically for every code change on the `develop` branch. They can be unstable; that is what "pre" means here.

## Option 2: build from source

See [Building from source](Building-from-Source). It needs the standard Rust toolchain plus the MSVC C++ build tools and a Windows SDK.

## First launch

The application opens a single editor window with a line-numbered editing area. Type in it; that is the current feature set. There is no menu bar, no file dialog and no tab strip yet, so nothing can get in your way.

If a settings file from an earlier run exists, the line-number and word-wrap choices are restored at startup; a first run has no file, so the defaults apply. See [Preferences and shortcuts](Preferences-and-Shortcuts).
