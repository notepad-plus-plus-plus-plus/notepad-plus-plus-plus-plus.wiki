# Working with files

**Status: available, with limits.** You can create, open, save, and save a copy under a new name from the File menu, and keep several documents open at once in tabs. The document core handles loading, encodings and safe saving (see [Encodings and line endings](Encodings-and-Line-Endings)).

gpui 0.3, the window toolkit this build uses, exposes no native open/save dialogs yet, so File → Open and File → Save As show a small in-window prompt that asks for a file path. It is a path field, not a file browser: type an absolute or relative path and confirm. Filesystem errors are reported in a dialog, and a failed save never touches the file on disk.

## Creating a new file

1. Open the **File** menu and choose **New** (Ctrl+N).
2. A fresh tab starts with an untitled buffer. A still-pristine untitled tab (no text, no edits) is reused instead of stacking empty tabs.
3. Its first save uses the platform line ending (`general.default_line_ending` preference, Auto means CRLF on Windows) and UTF-8 without a BOM.

## Opening an existing file

1. Open the **File** menu and choose **Open…** (Ctrl+O).
2. Type the path in the prompt and choose **Open**. The file opens in a new tab; if the current tab is still a pristine untitled buffer, the file takes its place instead.
3. A file that is already open in another tab comes to the front rather than opening a second view of it.
4. You can also pass a file on the command line: `notepad-plus-plus-plus-plus.exe C:\path\to\file.txt`. A file whose encoding cannot be determined confidently is refused with a message instead of being decoded with a guessed encoding.

## Tabs

- The tab strip sits between the menu bar and the editor. Click a tab to switch; every tab keeps its own undo history, scroll position, bookmarks, and highlights.
- A tab label shows the file name and a dot marker while the document has unsaved changes.
- Ctrl+Tab and Ctrl+Shift+Tab cycle through the open tabs.
- **File → Save All** saves every modified document that already has a path and tells you which untitled documents still need Save As.
- **File → Close** (Ctrl+W-less; the menu item) closes the current tab, asking first when it has unsaved changes. **Close All** and **Close All But This** work the same way with one confirmation for the whole scope.
- Closing the last tab leaves a fresh untitled buffer, like the reference: the window never ends up without an editor.

## Saving

1. Choose **File → Save** (Ctrl+S). An opened or previously saved document writes back to its path with its original encoding; line endings are preserved exactly, mixed endings included.
2. For an untitled document, Save falls back to **Save As…** (Ctrl+Shift+S): type a path and confirm. The file is created on the first save.
3. Every save is atomic: the text is written to a uniquely named temporary file in the destination directory, flushed to disk, and only then renamed over the destination. A failed save leaves the original file byte-identical.
4. **Save a Copy As…** writes the current buffer to a path without switching the tab to it, and **Rename…** saves to a new path and removes the old file.

## What is remembered between runs

Opening or saving a file records it in the recent-files list (bounded by `general.recent_files_limit`), and every open tab's path is stored as the last session. When `general.restore_last_session` is enabled (the default) and no command-line file is given, the next launch reopens all of those files in their own tabs; files that no longer exist are skipped with a note on the terminal. The session lives in `session.toml` beside `settings.toml` and follows the same recovery rules: a malformed file is reported and left untouched, never silently overwritten.

## Not yet

- Native open/save dialogs, drag-and-drop, and a file browser.
- Tab colors, tab locking, and vertical tabs.
- Reload-on-external-change detection.
- Session snapshots with unsaved-buffer contents (crash recovery).
