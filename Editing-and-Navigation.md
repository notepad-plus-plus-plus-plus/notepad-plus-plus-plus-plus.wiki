# Editing and navigation

**Status: available at component level.** The editor surface comes from the GPUI Kit editor component, which provides:

- A Ropey-backed text buffer (fast insertion and deletion even in large documents).
- Multi-caret editing and rectangular selection.
- Line numbers; soft wrap is currently off.
- Folding and in-buffer search mechanics.

What the Notepad++++ shell around it does not have yet: menus, configurable shortcuts, bookmarks, a status bar, or command routing. Those are app-level features and are [planned](Home).

## Current usage

Launch the app (see [Installation and first launch](Installation-and-First-Launch)) and type. The editing area behaves like a plain code editor with line numbers.

This page will grow into a full editing guide (navigation, selection techniques, folding usage, bookmarks) as the shell features land.
