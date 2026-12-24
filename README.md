<div align="center">

<img src="src-tauri/icons/logo.svg" width="112" alt="Pipa Dual-Boot Studio Logo" />

# Xiaomi Pad 6 Dual-Boot Studio

**Zero-TWRP Native Desktop Installer & Recovery Suite for Xiaomi Pad 6 (`pipa`)**

[![Tauri v2](https://img.shields.io/badge/Tauri-v2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)](https://v2.tauri.app/)
[![Rust](https://img.shields.io/badge/Backend-Rust-F74C00?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![React 19](https://img.shields.io/badge/UI-React%2019%20%2B%20Tailwind-38BDF8?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Platform](https://img.shields.io/badge/OS-Windows%2011%20%7C%20Linux-2F81F7?style=for-the-badge)](#build-from-source)
[![License](https://img.shields.io/badge/License-MIT-2EA043?style=for-the-badge)](LICENSE)

[Overview](#overview) · [Features](#features) · [Dual-Slot Storage Map](#dual-slot-storage-map) · [Quick Start](#quick-start) · [Recovery & Safety](#recovery--safety-gates) · [Build from Source](#build-from-source) · [Fedora OS Builds](https://github.com/Imtiaz-Official/pipa-fedora-builder-45)

</div>

---

## Overview

**Pipa Dual-Boot Studio** is a standalone native desktop utility (built with **Tauri v2 + Rust + React/TypeScript**) that automates installing, dual-booting, backing up, and recovering **Fedora 45 GNOME (Linux 7.1.7)** alongside stock **Android / HyperOS** on the **Xiaomi Pad 6 (`pipa` / `pipa_global`, Snapdragon 870 `sm8250`)** — **no TWRP, custom recovery, or Python environment required**.

The desktop backend manages ADB, Fastboot, Google Platform Tools, release image downloads from [`Imtiaz-Official/pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45), and a deterministic RAM-only USB Serial protocol (`pipa-installer-boot.img`) over `VID_0525`.

---

## Features

### Hardware Detection & Transport Safety
- **Multi-Transport Live Telemetry** — Continuously monitors **ADB**, **Fastboot**, and **USB Gadget Serial (`VID_0525`)** while strictly excluding Bluetooth virtual COM ports.
- **Regional Device Matching** — Validates hardware codenames cleanly (`pipa`, `pipa_global`, `pipa_eea`, etc.) and blocks non-`pipa` devices before any flash or partition write.
- **Pre-Flight Safety Gates** — Checks **Bootloader Unlock status** (`fastboot getvar unlocked`) and **minimum 20% battery level** before repartitioning or flashing Slot B.
- **Smart Android Switch Guard** — Automatically prevents redundant Slot A switches when the tablet is already booted into Android (ADB active).

### Precision Backup, Storage & Provisioning
- **Mandatory SHA-256 Verified PC Backup** — Streams `gpt_sda.bin`, `boot_a.img`, and `dtbo_a.img` from `/dev/sda` over flow-controlled 4 KB CRC32 chunks (~20s over USB).
- **Exact 4096-Byte UFS Partition Math** — Re-slices `userdata` with 1 MiB LBA alignment, preserving partition 33 (`rescue`) cleanly and optionally creating a `128 MiB` FAT32 EFI System Partition (`esp`) for U-Boot.
- **Full GPT Table Inspector** — Inspect every UFS `/dev/sda` partition (`#`, name, start sector, size, block device) before making changes.
- **PC-Synced First-Boot Provisioning** — Automatically maps Windows/Linux host timezone to IANA Linux timezone (`Asia/Dhaka`, etc.) and injects `/etc/pipa-firstboot.env` (user, passwords, hostname, GNOME auto-login, optional Wi-Fi).
- **Local Zip/Folder or Auto-Download** — Use pre-downloaded Fedora 45 release archives (`.zip` / `.tar.zst` / extracted folder) or fetch the latest release from GitHub directly.

### Recovery, Verification & Desktop Polish
- **Tabbed Recovery & Diagnostic Tools**
  - **Diagnostics & Checksum:** Bootloader lock status, Google Platform Tools verifier, Windows `Android Bootloader Interface` driver fix steps, and SHA-256 integrity hashing for local files.
  - **U-Boot & Slot A Restore:** Non-destructive RAM boot testing of `u-boot-pipa.img`, plus 1-click restoration of saved `boot_a.img` and `dtbo_a.img` backups back to Slot A.
  - **Uninstall Dual-Boot & Reclaim Storage:** Safely removes `linux` + `esp` partitions and expands Android `userdata` back to 100% capacity (`REMOVE_DUALBOOT` confirmation guarded).
- **Native Windows 11 Integration** — Dark DWM caption matching (`DWMWA_CAPTION_COLOR`), native **Windows 11 Snap Layouts**, drag-to-resize telemetry log drawer, and custom obsidian dialogs.

---

## Dual-Slot Storage Map

Android stays isolated on **Slot A**, while Fedora Linux boots cleanly from **Slot B**:

| Component | Target | Role | Notes |
| :--- | :--- | :--- | :--- |
| **Android Boot & DTBO** | `boot_a`, `dtbo_a` | HyperOS / Stock Android | Untouched during Fedora flashing |
| **Linux Boot & DTBO** | `boot_b`, `dtbo_b` | Mainline Kernel `7.1.7-pipa` | `dtbo_b` erased cleanly for mainline DTB |
| **Android Data** | `userdata` | Shared Android storage | Resized on first-time split (safe update skips) |
| **EFI / Bootloader** | `esp` (`128 MiB`) | FAT32 U-Boot ESP *(optional)* | 1 MiB LBA aligned |
| **Linux Rootfs** | `linux` (`24–180+ GiB`) | Fedora 45 GNOME `ext4` | Auto-resized + provisioned on first boot |

---

## Quick Start

1. **Prerequisites:**
   - Xiaomi Pad 6 (`pipa`) with an **unlocked bootloader** and **>= 20% battery**.
   - USB data cable connected directly to your PC.
2. **Download:** Grab the latest build from [Releases](https://github.com/Imtiaz-Official/XiaomiPad6-DualBoot-Studio/releases) (`PipaDualBootStudio-Windows-Setup.exe` / `Portable.exe` on Windows, or `.AppImage` / `.deb` on Linux).
3. **5-Step Guided Flow:**
   - **Step 1 — Device & Release:** Install/verify ADB & Fastboot tools, and select your local Fedora 45 release `.zip` / folder (or auto-download from [`pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45/releases/latest)).
   - **Step 2 — Safety Backup:** Connect and probe `/dev/sda` read-only via the RAM installer, then save a SHA-256 verified PC backup.
   - **Step 3 — Partition Studio:** Choose your Android vs. Fedora storage split (or skip if updating an existing dual-boot).
   - **Step 4 — Fedora Account:** Configure username, passwords (with inline visibility toggles), hostname, searchable timezone, and optional Wi-Fi.
   - **Step 5 — Flash & Boot:** Review the Pre-Flight Verification checklist, preview via Dry Run, and click **Flash & Boot Fedora Linux**.

---

## Recovery & Safety Gates

- **Zero TWRP / Zero Flash Probe:** Storage inspection (`PROBE`) and backups (`BACKUP`) boot `pipa-installer-boot.img` strictly in RAM via `fastboot boot` — nothing is written to UFS.
- **Explicit Token Guards:** Destructive storage changes require typing `REPARTITION` (initial split) or `REMOVE_DUALBOOT` (full uninstall & reclaim) inside dedicated guarded confirmation panels.
- **Instant OS Switching:** Use **Switch to Android** in the sidebar from Fastboot/Fedora, install `PipaDualBootSwitcher.apk` via Step 5 over ADB, or trigger **Reboot to Android** inside Fedora GNOME.

---

## Build from Source

### Prerequisites
- **Node.js 20+** and **Rust (stable)**
- **Windows:** MSVC Build Tools (recommended) or MinGW-w64 GNU toolchain + WebView2 Runtime (pre-installed on Windows 11)
- **Linux (Ubuntu/Debian):**
  ```bash
  sudo apt-get update
  sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libssl-dev
  ```

### Development & Release Commands

```bash
git clone https://github.com/Imtiaz-Official/XiaomiPad6-DualBoot-Studio.git
cd XiaomiPad6-DualBoot-Studio

# Install JS dependencies
npm ci

# Run Rust unit tests & TypeScript type check
npx tsc --noEmit
cargo test --manifest-path src-tauri/Cargo.toml

# Build production installer / binary with embedded frontend assets
npx tauri build --features custom-protocol
```

---

## Related Projects

- **[`Imtiaz-Official/pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45)** — Fedora 45 GNOME ARM64 image builder, mainline `7.1.7-pipa` kernel patches, SoftISP `libcamera` RPMs, U-Boot, Zero-TWRP initramfs agent (`pipa-installer-boot.img`), and `PipaDualBootSwitcher.apk`.
- Licensed under the [MIT License](LICENSE).
