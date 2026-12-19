# Preferences and shortcuts

**Status: settings file in use, dialog planned.** The application reads `settings.toml` at startup and applies what the editor currently exposes: the line-number gutter and word wrap. The View menu can toggle either at runtime, and the choice is written back to the settings file atomically. Everything else in the typed preference model is stored and validated but has no visible effect yet, because the GPUI Kit editor in use exposes no public API for font, tab width, or theme settings in the resolved version. There is no preferences dialog yet; until one exists, editing the file by hand is the only way to change these values.

## Settings file

- Location: `settings.toml` inside the per-user configuration directory for the application — `%APPDATA%\notepad-plus-plus-plus-plus` on Windows, `~/Library/Application Support/notepad-plus-plus-plus-plus` on macOS, and `$XDG_CONFIG_HOME/notepad-plus-plus-plus-plus` (or `~/.config/notepad-plus-plus-plus-plus`) on Linux.
- Format: TOML with a `schema_version` key. Unknown keys are ignored; missing keys and missing sections fall back to their documented defaults, so a first run without a file behaves exactly like the defaults.
- A file written by a newer application version is refused instead of being silently downgraded; a malformed file is reported at startup and preserved, never silently overwritten.
- Saves are atomic: the new file is written beside the old one, flushed, and renamed into place, so a failed save leaves the previous file byte-identical.

## What takes effect today

| Setting | Effect |
| --- | --- |
| `editor.show_line_numbers` | Shows or hides the line-number gutter |
| `editor.word_wrap` | Wraps long lines at the window edge |

Recent files and the last-session snapshot are kept in a separate `session.toml` with the same atomic-write and recovery rules; see [Working with files](Working-with-Files). All other stored preferences (font family and size, tab width, theme, search defaults) are validated and persisted but not yet consumed by the editor.

## Planned behaviour

- A preferences dialog with typed, validated fields — no hand-editing required (though the TOML file remains readable).
- Applying the remaining stored preferences as the editor component exposes the needed APIs.
- Configurable keyboard shortcuts with a defaults file.
- Separation of persistent preferences (documented here) from transient UI state (window geometry, session).

Credentials and tokens will never be stored in settings files.

## Current shortcut set

There is no configurable shortcut system yet. Default editing keys come from the GPUI Kit editor component. This page will list the full shortcut table once configuration lands.
