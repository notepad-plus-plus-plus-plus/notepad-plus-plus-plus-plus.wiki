# Syntax highlighting

**Status: available at component level.** Highlighting comes from the GPUI Kit editor component, backed by Tree-sitter grammars and a Syntect integration. The build currently enables grammars for:

- Rust
- Python
- JavaScript and TypeScript
- C and C++
- TOML and YAML

Open code written in these languages and it is coloured accordingly. There is no language selection dialog, no user-defined languages, and no theming control yet.

## Language support policy

Grammars are enabled deliberately, one at a time, watching compile time and binary size — not switched on wholesale. Support for a language is only claimed when its grammar is actually enabled and verified. Requests for additional languages are welcome in the issue tracker; they will be added when their highlighting is verified.
