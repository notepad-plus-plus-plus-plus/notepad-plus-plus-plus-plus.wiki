# Contributing and development setup

Thank you for considering a contribution. Development happens on the `develop` branch; `main` is reserved for stable releases and is updated by the maintainer.

## Ground rules

1. Read [`AGENTS.md`](https://github.com/notepad-plus-plus-plus-plus/notepad-plus-plus-plus-plus/blob/develop/AGENTS.md) in the repository — it is the shared engineering contract: architecture, correctness standards, branch policy and expectations.
2. Base your work on the latest `develop` and open pull requests **against `develop`**, not `main`.
3. Use short, task-based branch names that describe the change (for example `feature/document-core`, `fix/save-atomicity`).
4. Keep changes focused; do not reformat or rename unrelated files.

## Checks before you open a PR

```powershell
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
cargo build --release -p notepad-plus-plus-plus-plus
```

Report only checks you actually ran. Text correctness (encodings, line endings, safe saving, search semantics) is tested heavily on purpose; keep that bar when adding code.

## Architecture in one paragraph

The workspace has four crates: `crates/app` (the GPUI Kit application shell), `crates/core` (document I/O, encodings, line endings), `crates/search` (Find in Files engine) and `crates/settings` (typed preferences). The platform-independent crates must not depend on GPUI. Platform-specific behaviour stays behind narrow adapters. See `AGENTS.md` for the full contract.
