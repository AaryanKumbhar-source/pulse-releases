# Pulse Tracker 2.1.0

**Release Date:** December 23, 2026
**Platform:** Windows 10 or 11 (x64)
**Application Version:** `2.1.0`

## Highlights

- **Local-First Desktop Architecture:** Runs the desktop interface via a loopback-only (`127.0.0.1`) local service with local SQLite storage under `%LOCALAPPDATA%\Pulse`.
- **Offline-Ready UI:** Bundled local typography and assets with no external font requests.
- **Version Metadata Alignment:** Aligned application version (`2.1.0`) and Windows executable/installer `FileVersion` (`2.1.0.0`) and `ProductVersion` (`2.1.0`) metadata.
- **Optional Startup & Shortcuts:** Desktop and Windows Startup shortcuts are unchecked by default.
- **Preserved User Data:** Upgrades install over `{localappdata}\Programs\Pulse` while preserving your local database, settings, and credentials in `%LOCALAPPDATA%\Pulse`.

## System Requirements

- Windows 10 or Windows 11 (x64)
- Microsoft Edge WebView2 Evergreen Runtime

## Installation

1. Download `PulseTrackerSetup.exe`.
2. Verify the SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\PulseTrackerSetup.exe -Algorithm SHA256
   ```
3. Run `PulseTrackerSetup.exe` (per-user install, no administrator privileges required).

## Verified Artifact Checksum (SHA-256)

```text
A688F64F695C7D13A7E8C9E1C6CE17DB7576B6766054B9FB1CEC5DEAD87C80E0 *PulseTrackerSetup.exe
```

- **Asset:** `PulseTrackerSetup.exe`
- **Size:** `89,457,032` bytes (`85.31 MB`)
- **SHA-256:** `A688F64F695C7D13A7E8C9E1C6CE17DB7576B6766054B9FB1CEC5DEAD87C80E0`