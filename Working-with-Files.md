# Working with files

**Status: planned.** The document library behind the editor already handles loading, encodings and safe saving (see [Encodings and line endings](Encodings-and-Line-Endings)), but the application does not yet offer an open or save dialog, a recent-files list, or drag-and-drop.

## Planned behaviour

- Opening and creating files from a dialog and from the command line.
- Tabs for multiple documents, with session restore between runs.
- Saving to the original file with an atomic write: the file is written to a temporary file in the same directory, flushed, and only then replaces the original, so a failed save cannot destroy your content.
- Large files handled without loading everything onto the UI thread, with cancellable operations.

This page will describe each workflow step by step once the interface exposes it.
