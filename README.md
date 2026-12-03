<div align="center">

# Free-SDB.EXE

**Standalone Smart Development Bridge (`sdb.exe`) for Windows — Zero Bloat, Zero SDK Required.**  
Connect, debug, and sideload `.tpk` & `.wgt` packages to Tizen devices straight from the command line.

[![Download](https://img.shields.io/github/v/release/aidensjohn/Free-SDB.EXE?label=Release&color=4F6EF7&labelColor=2B303A)](https://github.com/aidensjohn/Free-SDB.EXE/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%C2%B7%2011%20%C2%B7%20x64-00A4EF?labelColor=2B303A)](#download)
[![Tizen](https://img.shields.io/badge/Target-Tizen%20OS-00A9E0?labelColor=2B303A)](#supported-devices)
[![Cost](https://img.shields.io/badge/Price-100%25%20Free-10B981?labelColor=2B303A)](#download)

</div>

**Free-SDB.EXE** gives you the standalone **Samsung Smart Development Bridge (`sdb.exe`)** executable for Windows without forcing you to download, install, or configure the multi-gigabyte Tizen Studio IDE. Whether you are sideloading preserved watch faces onto a Samsung Galaxy Watch after the Galaxy Store shutdown or automating Tizen device commands, just drop `sdb.exe` into your folder or system `PATH` and start running commands immediately.

> **100% Free & Ready Out of the Box:** No Tizen Studio installer, no account logins, and no bloated SDK dependencies.

[Download](#download) · [Quick Start](#quick-start) · [Common Commands](#common-commands) · [Supported Devices](#supported-devices) · [GUI Alternative](#gui-alternative)

---

## Download

| File | Platform | Description |
| :--- | :--- | :--- |
| **`sdb.exe`** | Windows 10 / 11 (x64) | Standalone Smart Development Bridge CLI binary |

👉 **[Grab the latest `sdb.exe` from Releases](https://github.com/aidensjohn/Free-SDB.EXE/releases/latest)** *(or clone/download directly from the repository files)*

---

## Quick Start

1. **Enable Debugging on your Tizen Watch / Device:**
   - Open **Settings → About watch → Debugging** and toggle it **On** (reboot the watch if prompted).
   - Connect your watch and Windows PC to the **same Wi-Fi network** *(tip: temporarily turn Bluetooth **Off** on your watch so it stays connected to Wi-Fi)*.
2. **Open a Terminal:**
   - Open **Command Prompt (`cmd`)** or **PowerShell** in the folder where you saved `sdb.exe` (or add that folder to your Windows `PATH`).
3. **Connect & Accept RSA Prompt:**
   ```powershell
   .\sdb.exe connect <WATCH_IP_ADDRESS>
   ```
   - Watch your smartwatch screen and tap **Accept / Allow** on the RSA debugging authorization prompt.

---

## Common Commands

| Action | Command |
| :--- | :--- |
| **Connect over Wi-Fi** | `sdb.exe connect 192.168.1.XX` |
| **List connected devices** | `sdb.exe devices` |
| **Install a `.tpk` or `.wgt` app** | `sdb.exe install path\to\app.tpk` |
| **Uninstall an app by package ID** | `sdb.exe uninstall org.example.app` |
| **Open interactive device shell** | `sdb.exe shell` |
| **Disconnect all devices** | `sdb.exe disconnect` |
| **Kill / restart SDB server** | `sdb.exe kill-server` |

---

## Supported Devices

Works with Tizen-powered wearables and devices, including:

- **Samsung Galaxy Watch 3**
- **Samsung Galaxy Watch** (42mm / 46mm)
- **Samsung Galaxy Watch Active 2 / Active**
- **Samsung Gear S3** (Classic & Frontier)
- **Samsung Gear Sport** & other Tizen OS smartwatches

---

## GUI Alternative

Prefer a full visual interface with built-in SDB, automatic network scanning, and a searchable catalog of 700+ preserved Tizen apps? Check out **[wristport](https://github.com/aidensjohn/-Wristport-)** for Windows & macOS.
