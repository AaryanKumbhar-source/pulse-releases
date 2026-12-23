# Pulse Tracker — Official Releases

This repository hosts official public Windows installer releases and SHA-256 checksums for **Pulse Tracker**.

## What is Pulse?

Pulse is a **privacy-first, local-first** desktop productivity intelligence application for Windows. It tracks active application context, builds daily summaries, and helps you understand your work patterns — entirely on your own device.

- **Local-only processing:** Activity tracking, classification, and analytics run locally on your machine.
- **No cloud streaming:** Keystrokes, screenshots, and raw window titles are not sent to external servers.
- **Your data stays yours:** Local SQLite history and settings are stored under `%LOCALAPPDATA%\Pulse` and are preserved across upgrades and uninstalls.
- **Offline-ready UI:** The desktop interface is served from a loopback-only (`127.0.0.1`) local service with bundled typography and assets.

## System Requirements

- Windows 10 or Windows 11 (x64)
- Microsoft Edge WebView2 Evergreen Runtime

## Installation & Upgrades

1. Download `PulseTrackerSetup.exe` from the [Releases](https://github.com/AaryanKumbhar-source/pulse-releases/releases) page.
2. Verify the download matches the published SHA-256 checksum:
   ```powershell
   Get-FileHash .\PulseTrackerSetup.exe -Algorithm SHA256
   ```
3. Run `PulseTrackerSetup.exe`. It installs per-user into `%LOCALAPPDATA%\Programs\Pulse` without requiring administrator privileges.
4. Optional desktop and Windows startup shortcuts are unchecked by default.

Upgrading over an existing installation updates the application binaries while preserving your data in `%LOCALAPPDATA%\Pulse`.

---

*This repository contains distribution files and release documentation only.*