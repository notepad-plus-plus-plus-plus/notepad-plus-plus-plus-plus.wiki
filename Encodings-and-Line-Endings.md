# Encodings and line endings

**Status: implemented in the document core, interface planned.** The document library (`npp-core` crate) implements the text-format handling the editor will use. It is tested, but the application UI cannot select encodings yet.

## What the core does

- Detects UTF-8, UTF-16 LE and UTF-16 BE, including byte-order marks.
- Never silently replaces undecodable input: invalid sequences are an error, not mojibake.
- Ambiguous files are reported as ambiguous (for example, a byte file that is not valid UTF-8 is not quietly relabelled as Windows-1252).
- Keeps line endings exactly as they are: LF, CRLF and CR are preserved, including mixed endings within one file. Normalisation happens only on an explicit user action (planned UI toggle).
- Saves atomically: write to a temporary file in the destination directory, flush, then replace the original. A failed save leaves the original file untouched.

## Planned interface

An encoding selector (detected vs. user-selected, with ambiguity made visible) and a line-ending indicator in the status bar. This page will document the complete re-encode and line-ending workflows then.
