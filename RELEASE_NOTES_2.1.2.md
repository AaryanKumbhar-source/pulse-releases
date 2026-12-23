# Pulse Tracker 2.1.2

**Release Date:** December 24, 2026
**Platform:** Windows 10 or 11 (x64)
**Application Version:** `2.1.2`

## What's Fixed

- **Vite Asset URL Stability:** Replaced timestamped build asset filenames (`Date.now()`) with deterministic content hashes (`assets/[name]-[hash].[ext]`) so unchanged images and fonts keep stable URLs across rebuilds instead of returning HTTP 404 to open WebView2 sessions.
- **Daily Pulse Newspaper Image Rendering:** Confirmed all 7 weekday front-page illustrations and the horological chronometer engraving render cleanly with zero failed requests or broken-image placeholders.
- **Newspaper Typography Preserved:** Retains the scoped `Playfair Display`, `Oswald`, and `Newsreader` typography fix inside `.pulse-newspaper-sheet` while keeping all other dashboard pages on `Geist Variable`.
- **Local-First Architecture Unchanged:** No external font dependencies; local SQLite storage and user data in `%LOCALAPPDATA%\Pulse` are preserved across upgrades and uninstalls.

## System Requirements

- Windows 10 or Windows 11 (x64)
- Microsoft Edge WebView2 Evergreen Runtime

## Installation & Upgrade

1. Download `PulseTrackerSetup.exe` from the assets below.
2. Verify the SHA-256 checksum in PowerShell:
   ``powershell
   Get-FileHash .\PulseTrackerSetup.exe -Algorithm SHA256
   ``
3. Exit any running Pulse instance from the system tray, then run `PulseTrackerSetup.exe` (per-user install into `%LOCALAPPDATA%\Programs\Pulse`; existing data in `%LOCALAPPDATA%\Pulse` is preserved).

## Verified Artifact Checksum (SHA-256)

``text
5ECE9F95C15CDC04B897BBC78D8C934D474EF3A9D8838EDA59C6A679C07204D2 *PulseTrackerSetup.exe
``

- **Asset:** `PulseTrackerSetup.exe`
- **Size:** `89456643` bytes (`85.31 MB`)
- **SHA-256:** `5ECE9F95C15CDC04B897BBC78D8C934D474EF3A9D8838EDA59C6A679C07204D2`