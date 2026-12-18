# Preferences and shortcuts

**Status: settings engine implemented, interface planned.** The `npp-settings` crate implements typed preferences with TOML persistence, sensible defaults, safe atomic writes, recovery from malformed configuration files, and schema versioning with migrations. It is tested. The application has no settings dialog yet, so there is nothing to configure as a user today.

## Planned behaviour

- A preferences dialog with typed, validated fields — no hand-editing required (though the TOML file remains readable).
- Configurable keyboard shortcuts with a defaults file.
- Separation of persistent preferences (documented here) from transient UI state (window geometry, session).
- Crash-safe persistence: a damaged configuration file is preserved for diagnosis and replaced with defaults instead of crashing or being silently overwritten.

Credentials and tokens will never be stored in settings files.

## Current shortcut set

There is no configurable shortcut system yet. Default editing keys come from the GPUI Kit editor component. This page will list the full shortcut table once configuration lands.
