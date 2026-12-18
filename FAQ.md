# FAQ

## Is this Notepad++?

No. Notepad++++ is an independent project written in Rust. Notepad++ is a behavioural reference for practical editing workflows; nothing is copied from it, and this project is not affiliated with or endorsed by the Notepad++ team.

## Is it faster than Notepad++?

No performance claims are made until they can be measured and reproduced. When numbers exist, they will be published with their methodology.

## Where are the installers?

Not built yet. Development builds ship as a zip with a single `.exe`. Installer packaging (with the application icon, shortcuts, and an uninstaller) is planned.

## Why does the logo feature a panicked chameleon on a rocket?

Rust's mascot is a crab; this editor needed something faster. The chameleon is holding on and so is the project — early days, but moving.

## Which files can I open?

Any text file, typed directly or via the editor. The open-file dialog is not wired up yet; see [Working with files](Working-with-Files) for what is planned. The document core already distinguishes UTF-8, UTF-16 and BOM variants correctly, so the foundation for correct text handling is there.

## Can I use it on Linux or macOS?

Not yet. Windows 10/11 x64 is the first target; Linux and macOS are architectural goals and must not be claimed as supported until they build and pass tests.
