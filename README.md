<div align="center">

<img src="src-tauri/icons/128x128@2x.png" width="96" height="96" alt="Pipa Dual-Boot Studio" />

<h1>Xiaomi Pad 6 Dual-Boot Studio</h1>

<p><strong>Zero-TWRP native desktop installer &amp; recovery suite for Xiaomi Pad 6 (<code>pipa</code>)</strong></p>

<p>
  <a href="https://github.com/Imtiaz-Official/XiaomiPad6-DualBoot-Studio/releases"><img src="https://img.shields.io/badge/v2.0.0-18181b?style=flat&logo=tauri&logoColor=24C8DB&label=Studio&labelColor=09090b" alt="Studio v2.0.0" /></a>
  <img src="https://img.shields.io/badge/Rust_%2B_React_19-18181b?style=flat&logo=rust&logoColor=DEA584&label=Stack&labelColor=09090b" alt="Rust + React 19" />
  <img src="https://img.shields.io/badge/Windows_11_%C2%B7_Linux-18181b?style=flat&logo=linux&logoColor=93C5FD&label=OS&labelColor=09090b" alt="Windows and Linux" />
  <a href="https://github.com/Imtiaz-Official/pipa-fedora-builder-45"><img src="https://img.shields.io/badge/Xiaomi_Pad_6_(pipa)-18181b?style=flat&logo=fedora&logoColor=51A2DA&label=Target&labelColor=09090b" alt="Xiaomi Pad 6" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/MIT-18181b?style=flat&logo=opensourceinitiative&logoColor=34D399&label=License&labelColor=09090b" alt="MIT License" /></a>
</p>

<p>
  <a href="#overview">Overview</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#features">Features</a> ·
  <a href="#dual-slot-storage-map">Storage Map</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="#build-from-source">Build</a> ·
  <a href="https://github.com/Imtiaz-Official/pipa-fedora-builder-45">Fedora 45 OS Builds</a>
</p>

</div>

---

## Overview

**Pipa Dual-Boot Studio** is a standalone native desktop utility powered by **Tauri v2**, **Rust**, and **React + TypeScript** that automates installing, dual-booting, backing up, and recovering **Fedora 45 GNOME (Linux 7.1.7)** alongside stock **Android / HyperOS** on the **Xiaomi Pad 6 (`pipa` / `pipa_global`, Snapdragon 870 `sm8250`)** — with **zero TWRP, custom recovery, or Python required**.

The Rust backend coordinates ADB, Fastboot, Google Platform Tools, release image downloads from [`Imtiaz-Official/pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45), and a deterministic RAM-only USB Serial protocol (`pipa-installer-boot.img`) over `VID_0525`.

> [!IMPORTANT]
> Requires a Xiaomi Pad 6 (`pipa`) with an **unlocked bootloader** and at least **20% battery** before repartitioning or flashing Slot B.

---

## How It Works

<div align="center">
  <img src="docs/architecture.png" alt="Xiaomi Pad 6 Zero-TWRP Dual-Boot Architecture" width="100%" />
</div>

1. **Pre-Flight Verification & USB Link (PC Control Plane):**
   The Rust backend verifies your device is a genuine Xiaomi Pad 6 (`pipa` / `pipa_global`), checks bootloader unlock state (`unlocked=yes`) and battery (`>= 20%`), and binds only verified ADB, Fastboot, or USB Gadget Serial (`VID_0525`) ports — ignoring Bluetooth virtual COM devices.
2. **RAM-Only Zero-TWRP Storage Agent (`pipa-installer-boot.img`):**
   Rather than modifying recovery or requiring TWRP, Studio boots a tiny signed RAM kernel via `fastboot boot` on your **inactive** slot. Over flow-controlled 4 KB CRC32 serial packets, it inspects `/dev/sda` read-only (`PROBE`, including `dtbo_a`/`dtbo_b` state), streams SHA-256 verified backups of your active Android slot (`BACKUP` → `gpt_sda.bin`, `boot_<active>.img`, `dtbo_<active>.img`), slices `userdata` with 1 MiB LBA alignment (`REPART`), injects `/etc/pipa-firstboot.env` (`PROVISION`), or cleanly removes Linux partitions (`RECLAIM`).
3. **Dynamic Active / Inactive Boot Isolation:**
   Studio detects your active Android slot automatically (`ro.boot.slot_suffix`, Fastboot `current-slot`, or `dtbo` state) and targets only the **opposite inactive slot** for Fedora 45 GNOME (`boot_<linux>` + cleared `dtbo_<linux>` + `ext4` `linux`). Your live Android slot (`A` or `B`, even after HyperOS OTA updates) stays untouched.

---

## Features

| Category | Capabilities |
| :--- | :--- |
| **USB & Safety Gates** | Live ADB, Fastboot, and `VID_0525` USB Gadget Serial telemetry (excludes Bluetooth virtual COM ports), regional `pipa_*` detection, **dynamic Active (Android) ↔ Inactive (Linux) slot targeting**, bootloader unlock check, 20% minimum battery check, and `Already in Android` switch guard |
| **Backup & Partitioning** | SHA-256 verified PC backup (`gpt_sda.bin`, `boot_<android>.img`, `dtbo_<android>.img`) over 4 KB CRC32 chunks (~20s), exact 4096-byte UFS `sgdisk` slicing (preserving partition 33 `rescue`), optional `128 MiB` FAT32 ESP, and full GPT table inspector |
| **Provisioning** | Host-to-IANA timezone auto-detection, GNOME auto-login, user/root credentials, optional Wi-Fi pre-configuration via `/etc/pipa-firstboot.env`, and local `.zip`/folder or GitHub release auto-download |
| **Recovery & UI** | Tabbed recovery tools (**Diagnostics & Slot Mapping**, **Verify File SHA-256**, **RAM-Test `u-boot-pipa.img`**, **Restore Stock Android Backup**, **Uninstall Dual-Boot & Reclaim Storage**), Windows 11 dark DWM caption + Snap Layouts, and resizable live telemetry drawer |

---

## Dual-Slot Storage Map

Android remains untouched on your **Active Slot** (`A` or `B`), while Fedora Linux boots cleanly from the **Inactive Slot** (`B` or `A`):

| Partition / Target | Role | Notes |
| :--- | :--- | :--- |
| `boot_<active>`, `dtbo_<active>` | HyperOS / Android boot | Untouched during Fedora installation |
| `boot_<inactive>`, `dtbo_<inactive>` | Fedora Kernel `7.1.7-pipa` | `dtbo_<inactive>` cleared cleanly for mainline DTB |
| `userdata` | Shared Android storage | Shrunk once on initial setup (safe update preserves data) |
| `esp` (`128 MiB`) | FAT32 U-Boot ESP *(optional)* | 1 MiB LBA aligned |
| `linux` (`24–180+ GiB`) | Fedora 45 GNOME `ext4` | Expanded & configured automatically on first boot |

---

## Quick Start

1. **Download** the latest desktop binary from [Releases](https://github.com/Imtiaz-Official/XiaomiPad6-DualBoot-Studio/releases) (`PipaDualBootStudio-Windows-Setup.exe` / `Portable.exe` on Windows, or `.AppImage` / `.deb` on Linux).
2. **Connect** your Xiaomi Pad 6 via a USB data cable (USB Debugging enabled in Android, or booted into Fastboot).
3. **Follow the 5-step guided flow:**
   - **Step 1 — Device & Release:** Verify ADB/Fastboot tools and select a local Fedora 45 archive or download the latest release from [`pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45/releases/latest).
   - **Step 2 — Safety Backup:** Probe `/dev/sda` read-only in RAM and save a SHA-256 verified backup to your PC.
   - **Step 3 — Partition Studio:** Set Android vs. Linux sizes (or skip repartitioning when updating an existing dual-boot).
   - **Step 4 — Fedora Account:** Configure username, passwords, hostname, searchable timezone, and optional Wi-Fi.
   - **Step 5 — Flash & Boot:** Run the Pre-Flight Verification checklist, preview via Dry Run, and click **Flash & Boot Fedora Linux**.

> [!TIP]
> Open **Recovery & Utilities...** in the sidebar anytime to check SHA-256 checksums, RAM-boot `u-boot-pipa.img`, restore backed-up `boot_a`/`dtbo_a`, or uninstall dual-boot and reclaim 100% stock Android storage.

---

## Recovery & Safety Gates

- **RAM-Only Probe & Backup:** `PROBE` and `BACKUP` boot `pipa-installer-boot.img` strictly in RAM via `fastboot boot` with zero UFS writes.
- **Confirmed Destructive Actions:** Repartitioning (`REPARTITION`) and full dual-boot removal (`REMOVE_DUALBOOT`) require explicit confirmation tokens inside guarded panels.
- **1-Tap OS Switching:** Switch back via **Switch to Android** in the sidebar (from Fastboot/Fedora), install `PipaDualBootSwitcher.apk` via Step 5 over ADB, or use **Reboot to Android** inside Fedora GNOME.

---

## Build from Source

### Prerequisites
- **Node.js 20+** and **Rust (stable)**
- **Windows:** MSVC Build Tools (recommended) or MinGW-w64 GNU toolchain + WebView2 Runtime
- **Linux (Ubuntu / Debian):**
  ```bash
  sudo apt-get update
  sudo apt-get install -y libwebkit2gtk-4.1-dev libappindicator3-dev librsvg2-dev patchelf libssl-dev
  ```

### Commands

```bash
git clone https://github.com/Imtiaz-Official/XiaomiPad6-DualBoot-Studio.git
cd XiaomiPad6-DualBoot-Studio

npm ci
npx tsc --noEmit
cargo test --manifest-path src-tauri/Cargo.toml

# Build production installer / binary with embedded frontend assets
npx tauri build --features custom-protocol
```

---

## Related Projects

- **[`Imtiaz-Official/pipa-fedora-builder-45`](https://github.com/Imtiaz-Official/pipa-fedora-builder-45)** — Fedora 45 GNOME ARM64 image builder, kernel `7.1.7-pipa` patches, SoftISP `libcamera`, U-Boot, `pipa-installer-boot.img`, and `PipaDualBootSwitcher.apk`.
- Licensed under the [MIT License](LICENSE).
