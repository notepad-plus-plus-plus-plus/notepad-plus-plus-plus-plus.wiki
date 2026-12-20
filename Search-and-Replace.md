# Search and replace

**Status: available for the current document.** The editor's search panel (Ctrl+F) and replace panel (Ctrl+H) find and replace in the open document, with match-case and whole-word toggles in the panel. Find Next and Find Previous walk the matches. The Find in Files engine (whole directory trees) is implemented as a tested library and has its own page: [Find in Files](Find-in-Files).

## Commands on the current document

All of these live in the **Search** menu and act on the active tab:

- **Count All…** reports how many times a term occurs in the document (literal, case-insensitive, like the reference's default).
- **Mark All…** puts a red gutter dot on every line containing the term and reports the number of marked lines. **Clear All Marks** removes them. The mark count is capped so a pathological document cannot pile up unbounded decorations.
- **Style All Occurrences** fills every occurrence of the selected text with an amber highlight; **Remove Styled Occurrences** clears it. Requires a selection.
- **Highlight Occurrences** fills every occurrence of the token at the caret (the selected text, or the word under the caret) with a soft cyan. Repeat the command on the same token to clear the highlight. The cap is the same as the other marks.

## Replacement behaviour

Replace All in the editor panel replaces every match in the document through one undoable edit, so a bad replacement is a single Ctrl+Z away. The document core's replacement is Unicode-safe: matches never split multi-byte characters.

## Bookmarks

The **Bookmark** submenu toggles a blue gutter mark on the selection's lines, jumps between bookmarks with wrapping at the document ends, and clears all of them. Bookmarks belong to the tab and survive switching to another document.

## Not yet

- A dockable search-results panel (results currently appear through the editor panel and dialogs).
- Incremental search highlight as you type in the panel.
- Replace in Files and Find in Projects (the engine's directory layer exists; the interface is pending).
- Highlighting that follows selection changes automatically (the editor component emits no selection-changed event yet; Highlight Occurrences runs as a command instead).
