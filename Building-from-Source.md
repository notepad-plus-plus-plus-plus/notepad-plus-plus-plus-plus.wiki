# Building from source

Target platform today: Windows 10/11 x64. Linux and macOS build support is planned but not available.

## Prerequisites

1. Rust stable via [rustup](https://rustup.rs/). The repository pins stable with `rustfmt` and `clippy` in `rust-toolchain.toml`.
2. Visual Studio 2022 Build Tools (or Visual Studio) with the **Desktop development with C++** workload.
3. The MSVC x64 toolchain and a Windows 10 or 11 SDK.
4. Git.

Verify the toolchain:

```powershell
rustc --version
cargo --version
where.exe cl.exe
where.exe link.exe
```

## Build and test

From the repository root:

```powershell
cargo run -p notepad-plus-plus-plus-plus
cargo fmt --all -- --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace --all-targets
cargo build --release -p notepad-plus-plus-plus-plus
```

The first build downloads dependencies and takes a while; later builds are incremental. `Cargo.lock` is committed so everyone resolves the same dependency graph — do not delete it.

## Shader compiler note

GPUI's Windows backend may need the Windows SDK shader compiler `fxc.exe` for release builds. If it is installed but not on `PATH`, set it for the current PowerShell session:

```powershell
$env:GPUI_FXC_PATH = "C:\Program Files (x86)\Windows Kits\10\bin\10.0.22621.0\x64\fxc.exe"
```

(Adjust the SDK version folder to what you have installed.)

## Windows 10/11 client verification in CI

The CI pipeline builds on GitHub-hosted Windows Server runners, which is repeatable but not the same as retail Windows 10/11 desktops. Optional verification jobs run on self-hosted machines labelled `npp-windows-10` / `npp-windows-11` and stay disabled until the corresponding repository variables (`NPP_WINDOWS_10_RUNNER`, `NPP_WINDOWS_11_RUNNER`) are set. See `BUILD.md` in the repository for details.
