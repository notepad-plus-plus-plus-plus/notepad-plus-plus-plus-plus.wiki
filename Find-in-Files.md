# Find in Files

**Status: engine implemented, interface planned.** The platform-independent search engine (`npp-search` crate) is built on the ripgrep ecosystem and tested, but the application does not yet show a Find in Files window.

## What the engine supports (library level)

- Literal and regex search across a directory tree.
- Case sensitivity and whole-word matching.
- Include and exclude filters, for example `*.rs` or `!target/**`.
- Honouring `.gitignore` / `.ignore` files, with a toggle, and optional hidden-file search.
- Line numbers, bounded context lines, and sub-match ranges.
- Binary files are skipped; results stream with a hard cap so memory stays bounded on huge trees.
- Cancellation stops traversal promptly.

## Planned interface

A Find in Files panel with a results list, filters, progress, and a stop button, wired to this engine. Runs off the UI thread.

This page will document the complete workflow (scope, filters, reading results, jumping to matches) once the panel ships.
