# Working with files

**Status: available, with limits.** You can create, open, save, and save a copy under a new name from the File menu. The document core handles loading, encodings and safe saving (see [Encodings and line endings](Encodings-and-Line-Endings)).

gpui 0.3, the window toolkit this build uses, exposes no native open/save dialogs yet, so File → Open and File → Save As show a small in-window prompt that asks for a file path. It is a path field, not a file browser: type an absolute or relative path and confirm. Filesystem errors are reported in a dialog, and a failed save never touches the file on disk.

## Creating a new file

1. Open the **File** menu and choose **New** (Ctrl+N).
2. A fresh, untitled buffer starts. Its first save uses the platform line ending (`general.default_line_ending` preference, Auto means CRLF on Windows) and UTF-8 without a BOM.

## Opening an existing file

1. Open the **File** menu and choose **Open…** (Ctrl+O).
2. If the current document has unsaved changes, a dialog asks whether to continue; opening another file discards them.
3. Type the path in the prompt and choose **Open**.
4. You can also pass a file on the command line: `notepad-plus-plus-plus-plus.exe C:\path\to\file.txt`. A file whose encoding cannot be determined confidently is refused with a message instead of being decoded with a guessed encoding.

## Saving

1. Choose **File → Save** (Ctrl+S). An opened or previously saved document writes back to its path with its original encoding; line endings are preserved exactly, mixed endings included.
2. For an untitled document, Save falls back to **Save As…** (Ctrl+Shift+S): type a path and confirm. The file is created on the first save.
3. Every save is atomic: the text is written to a uniquely named temporary file in the destination directory, flushed to disk, and only then renamed over the destination. A failed save leaves the original file byte-identical.

## What is remembered between runs

Opening or saving a file records it in the recent-files list (bounded by `general.recent_files_limit`), and the open file is stored as the last session. When `general.restore_last_session` is enabled (the default) and no command-line file is given, the next launch reopens that file. The session lives in `session.toml` beside `settings.toml` and follows the same recovery rules: a malformed file is reported and left untouched, never silently overwritten.

## Not yet

- Native open/save dialogs, drag-and-drop, and a file browser.
- Tabs for several documents at once; the last-session snapshot currently holds one file.
- Reload-on-external-change detection.
