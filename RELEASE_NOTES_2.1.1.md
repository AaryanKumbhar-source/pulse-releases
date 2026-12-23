# Pulse Tracker 2.1.1

**Release Date:** December 24, 2026
**Platform:** Windows 10 or 11 (x64)
**Application Version:** `2.1.1`

## What's Fixed

- **Daily Pulse Newspaper Typography:** Restored authentic editorial typography across the entire Reflection newspaper sheet (`Playfair Display`, `Oswald`, and `Newsreader`).
- **Font Inheritance & SVG Chart Typography:** Scoped newspaper font rules inside `.pulse-newspaper-sheet` so global `Geist Variable` element rules and `svg text` rules no longer override metadata, Almanac labels/values, captions, buttons, or chart axis labels.
- **Verified Newspaper Image Rendering:** Confirmed all 7 weekday front-page illustrations and the chronometer engraving load cleanly with zero console or network errors.
- **Dashboard Typography Preserved:** All other Pulse pages remain unchanged on `Geist Variable`.
- **Local-First Architecture Unchanged:** No external font dependencies and no changes to local SQLite storage or upgrade preservation under `%LOCALAPPDATA%\Pulse`.

## System Requirements

- Windows 10 or Windows 11 (x64)
- Microsoft Edge WebView2 Evergreen Runtime

## Installation & Upgrade

1. Download `PulseTrackerSetup.exe` from the assets below.
2. Verify the SHA-256 checksum in PowerShell:
   ``powershell
   Get-FileHash .\PulseTrackerSetup.exe -Algorithm SHA256
   ``
3. Run `PulseTrackerSetup.exe` (per-user install into `%LOCALAPPDATA%\Programs\Pulse`; existing data in `%LOCALAPPDATA%\Pulse` is preserved).

## Verified Artifact Checksum (SHA-256)

``text
BD0FBDEEF2E3C24785AC632CEA87C98A3EE76CFAC71BBCDDE11BEC5263BA73F8 *PulseTrackerSetup.exe
``

- **Asset:** `PulseTrackerSetup.exe`
- **Size:** `89457839` bytes (`85.31 MB`)
- **SHA-256:** `BD0FBDEEF2E3C24785AC632CEA87C98A3EE76CFAC71BBCDDE11BEC5263BA73F8`