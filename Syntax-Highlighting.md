# Syntax highlighting

**Status: available for seven languages, with a Language menu.** Highlighting comes from the GPUI Kit editor component, backed by Tree-sitter grammars and a Syntect integration. The build currently enables grammars for:

- Rust
- Python
- JavaScript and TypeScript
- C and C++
- TOML and YAML

## Automatic detection and the Language menu

A file whose extension matches one of the shipped languages is highlighted automatically when it opens. The **Language** menu applies any of the shipped languages to the active document right away, and the pick sticks to that tab until you pick another one or the tab loads a different document — so an untitled buffer can be given a language explicitly.

The status bar shows the effective language. The choice also drives **Edit → Toggle Line Comment** (Ctrl+Q): `//` for the C-family languages, `#` for Python, TOML, and YAML.

## Language support policy

Grammars are enabled deliberately, one at a time, watching compile time and binary size — not switched on wholesale. A language appears in the menu only when its grammar is actually enabled and its highlighting and comment token are wired up. Requests for additional languages are welcome in the issue tracker; they will be added when their highlighting is verified.

## Not yet

- The ~80 languages the reference covers; user-defined languages (UDL).
- Per-language color themes and the Style Configurator.
- Auto-completion and function call tips.
