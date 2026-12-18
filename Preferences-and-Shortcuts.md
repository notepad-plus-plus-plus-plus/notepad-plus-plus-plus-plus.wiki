# Preferences and shortcuts

**Status: planned.** The settings engine is not implemented yet; the `npp-settings` crate currently contains the design skeleton only. Nothing described below exists in a build you can download, and this page will change status only after the implementation lands and its tests pass.

## Planned behaviour

- A preferences dialog with typed, validated fields — no hand-editing required (though the TOML file remains readable).
- Configurable keyboard shortcuts with a defaults file.
- Separation of persistent preferences (documented here) from transient UI state (window geometry, session).
- Crash-safe persistence: a damaged configuration file is preserved for diagnosis and replaced with defaults instead of crashing or being silently overwritten.

## Design, not implementation

The list above is the target design for the `npp-settings` crate, written down so the behaviour is agreed on before it is built. Treat it as a plan, not a feature list.

Credentials and tokens will never be stored in settings files.

## Current shortcut set

There is no configurable shortcut system yet. Default editing keys come from the GPUI Kit editor component. This page will list the full shortcut table once configuration lands.
