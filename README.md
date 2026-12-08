<div align="center">
  <img src="./docs/assets/insight-autopower-github-banner.png" alt="INSIGHT AutoPower Banner" width="100%" />
  <h1>INSIGHT AutoPower (v1.0.0)</h1>
  <p><strong>Smart Windows Power Automation, Scheduled Shutdown Timer & Keep-Awake Utility</strong></p>
  <p>
    <a href="./README.ar.md">العربية</a> ·
    <a href="https://software.insight-ye.com/software/insight-autopower">Official Product Page</a> ·
    <a href="https://github.com/alarifi/InsightAutoPower/releases">GitHub Releases</a>
  </p>
</div>

---

## Overview & Problem Solved
Prevents wasted electricity or interrupted long downloads, video renders, and backups caused by rigid Windows sleep timers.

- **Version & Status:** `v1.0.0` — **Stable** (Released `2026-10-18`)

## Key Features
- 8 Power Modes: Shutdown, Full Shutdown, Restart, Hibernate, Sleep, Lock Screen, Log Off, and Keep-Awake (source-verified).
- 5 Scheduler Modes: Countdown Timer, Specific Time, Daily Recurring, Weekly, and Idle Detection (source-verified).
- 15-second pre-action warning toast with audio alert (`notify.wav`) and instant cancel/reset.
- Background System Tray minimization and optional Run on Windows Startup.
- Bilingual English & Arabic interface with dark/light theme support.

## Practical Use Cases
- Auto-shutting down after overnight downloads or video exports.
- Keeping the PC awake during presentations or large file transfers.
- Locking or sleeping an unattended workstation via idle detection.

## Interface Screenshots
- ![INSIGHT AutoPower UI](./docs/screenshots/main_window.png)
- ![INSIGHT AutoPower UI](./docs/screenshots/main_window_screen.png)

## Direct Downloads & Integrity Verification
| Edition | Download Link | File Size | SHA-256 Checksum |
|---|---|---|---|
| **Setup Installer** | [InsightAutoPower_Setup_v1.0.0.exe](https://github.com/alarifi/InsightAutoPower/releases/download/v1.0.0/InsightAutoPower_Setup_v1.0.0.exe) | 4.47 MB (4,685,716 bytes) | `7945587aff62cc81ed20d203f33e6059cb50ecf661be135d0cd51346bfe40391` |
| **Portable ZIP** | [InsightAutoPower_Portable_v1.0.0.zip](https://github.com/alarifi/InsightAutoPower/releases/download/v1.0.0/InsightAutoPower_Portable_v1.0.0.zip) | 2.06 MB (2,164,086 bytes) | `30bf626dd048a706df4caa793a49b5f87dae79cfa54ca1f36e67dee7d1d07c3a` |

> **Note:** SHA-256 verifies file integrity against corruption or tampering; it is **not** an Authenticode digital signature. Executables are currently unsigned.

## System Requirements
Windows 10 / Windows 11 (64-bit) · Microsoft .NET 10.0 Desktop Runtime (x64) required (compact framework-dependent edition) · 512 MB RAM · 20 MB disk space.

## Installation
1. Download Setup `.exe` or Portable `.zip`.
2. Verify the SHA-256 checksum.
3. Install `.NET 10.0 Desktop Runtime (x64)` if prompted.
4. Run the installer or extract the ZIP and launch `InsightAutoPower.exe`.

## Quick Usage Guide
1. Select a Power Mode (e.g., Shutdown or Keep-Awake).
2. Choose a Scheduler Mode (Countdown, Specific Time, Daily, Weekly, or Idle).
3. Click Start and optionally minimize to the System Tray.

## Known Limitations & Warnings
Executables are currently unsigned (Windows SmartScreen may prompt on first run). Enabling Force Close will terminate open apps without saving unsaved documents. Features above are source-verified; destructive OS power triggers were not executed during audit.

## Frequently Asked Questions
**Q: Does it include .NET 10?**
No, it is a compact framework-dependent build requiring .NET 10 Desktop Runtime (x64).

**Q: Does Force Close save open files?**
No, save your work before scheduling a forced shutdown.


## License & Privacy
- **License:** Freeware for personal and internal business productivity use.
- **Privacy:** Runs locally with no user activity telemetry.

## Support & Official Website
- **Official Website:** [https://software.insight-ye.com/software/insight-autopower](https://software.insight-ye.com/software/insight-autopower)
- **Issue Tracker:** [GitHub Issues](https://github.com/alarifi/InsightAutoPower/issues)
