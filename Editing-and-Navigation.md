# Editing and navigation

**Status: available.** The editor surface comes from the GPUI Kit editor component (a Ropey-backed buffer with multi-caret editing, rectangular selection, line numbers, and folding mechanics), and the application shell adds the Edit menu commands, bookmarks, a status bar, and keyboard shortcuts.

## Menus and shortcuts

The menu bar mirrors the reference's structure: File, Edit, Search, View, Encoding, Language, Tools. Commands work on the active tab. The commonly used shortcuts:

| Action | Shortcut |
| --- | --- |
| Undo / Redo | Ctrl+Z / Ctrl+Y (editor) |
| Cut / Copy / Paste | Ctrl+X / Ctrl+C / Ctrl+V (editor) |
| Select All | Ctrl+A (editor) |
| Find / Replace | Ctrl+F / Ctrl+H |
| Go to Line | Ctrl+G |
| Toggle Line Comment | Ctrl+Q |
| Duplicate / Delete Current Line | Ctrl+D / Ctrl+Shift+L |
| Move Lines Up / Down | Ctrl+Shift+Up / Ctrl+Shift+Down |
| Join / Split Lines | Ctrl+J / Ctrl+I |
| Uppercase / lowercase | Ctrl+Shift+U / Ctrl+U |
| Zoom in / out / reset | Ctrl+= / Ctrl+- / Ctrl+0 |
| Next / previous tab | Ctrl+Tab / Ctrl+Shift+Tab |
| Toggle / next / previous bookmark | Ctrl+F2 / F2 / Shift+F2 |
| Go to matching brace | Ctrl+B |

## Line operations

**Edit → Line Operations** has the reference's commands: duplicate, remove duplicates, split and join lines, move up/down, delete the current line, insert blank lines, reverse and randomize order, and the full sort set (lexicographic with and without case, integer, decimal with dot or comma separator, by length). With a selection the command covers the selection's lines; without one it covers the current line. A selection that ends exactly at the start of a line does not include that line, matching the reference.

## Case conversion and blank operations

**Edit → Convert Case of Text** covers UPPERCASE, lowercase, Proper Case, Sentence case and their blend variants (only word- and sentence-initial letters are rewritten), iNVERT cASE, and ranDOm CasE. **Edit → Blank Operations** has the trim commands, empty-line removal, and the tab/space conversions:

- **Tab to Space** expands every tab to the next tab stop of the saved tab width.
- **Space to Tab (All)** and **Space to Tab (Leading)** compress space runs that start on a tab stop; a run that would shift a following character onto a different column is left alone.

## Column Editor

**Edit → Column Editor…** inserts text or a number sequence at one column across the selected lines (or the current line without a selection). Shorter lines are padded with spaces first, so the insertions line up in a real visual column. The number field takes `start step` (the step defaults to 1 and may be negative).

## Comments and language

**Edit → Toggle Line Comment** (Ctrl+Q) adds or removes the language's line-comment token (`//`, `#`) at the start of the selection's lines. A mixed range comments every line; a fully commented range uncomments. A document with no language — an untitled buffer that has not been assigned one — asks you to pick a language first (see [Syntax highlighting](Syntax-Highlighting)).

## Bookmarks and navigation

- **Search → Bookmark** menu: Toggle (Ctrl+F2), Next (F2), Previous (Shift+F2, both wrapping), Clear All. Bookmarked lines carry a blue gutter mark and survive tab switches.
- **Search → Go to Line…** (Ctrl+G) jumps to a 1-based line number.
- **Go to Matching Brace** (Ctrl+B) moves the caret to the bracket matching the one before the caret; **Select Matching Braces** (Ctrl+Alt+B) selects both.

## Status bar

The status bar shows the caret position, a modified marker, line/word/character counts, the zoom percentage, the document's line endings (mixed endings are labelled as such), its encoding, and the effective language.
