# Troubleshooting

## The application does not start

- Development builds are unsigned Windows executables. Windows SmartScreen may warn on first run; choose *More info* and *Run anyway* if you trust the build. Always download from the official [Releases](https://github.com/notepad-plus-plus-plus-plus/notepad-plus-plus-plus-plus/releases) page.
- Confirm your Windows version: Windows 10 or 11 on x64 is the supported target. Other platforms are not supported yet.

## Build failures from source

- `error: Microsoft Visual C++ 14.0 or greater is required` (or missing `cl.exe` / `link.exe`): install Visual Studio 2022 Build Tools with the *Desktop development with C++* workload and a Windows 10/11 SDK. See [Building from source](Building-from-Source).
- A shader-compiler error mentioning `fxc.exe`: the release build needs the Windows SDK shader compiler. Set `GPUI_FXC_PATH` to the full path of `fxc.exe` (usually under `C:\Program Files (x86)\Windows Kits\10\bin\...\x64\fxc.exe`).
- Rust version errors: run `rustup update` — the project uses current stable Rust with `rustfmt` and `clippy`.

## Something behaves wrong in the editor

Please open an issue with: the development build version (from the release it came from), the Windows version, and the smallest file or input that reproduces the problem. Encoding and line-ending bugs are taken seriously: include the file's encoding if you know it.
