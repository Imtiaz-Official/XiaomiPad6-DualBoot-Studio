# Changelog

All notable changes to **Xiaomi Pad 6 Dual-Boot Studio** are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and adheres to [Semantic Versioning](https://semver.org/).

---

## [Unreleased]

- **Dynamic Active / Inactive Slot Support:** Automatically detects the active HyperOS Android slot (`_a` or `_b` via ADB `ro.boot.slot_suffix`, probe `dtbo_*_state`, or pre-install Fastboot `current-slot`) and targets the opposite inactive slot for Fedora Linux (`boot_<linux>`, clearing `dtbo_<linux>`) plus dynamic slot override (`Auto | Android: A | Android: B`) in Recovery Tools.
- Paired dynamic slot switching across `pipa-installer-agent.sh` (`DTBO_*_STATE` + `boot_b`/`dtbo_b` backups), `pipa-switch-to-android`, `PipaDualBootSwitcher.apk`, and `pipa-dualboot.py`.

---

## [2.0.0] - 2026-12-24

### Added
- **Native Tauri v2 Desktop Studio:** Rebuilt from scratch with a Rust backend and React 19 + TypeScript + Tailwind UI (no Python installation required).
- **Live Multi-Transport Detection:** Real-time monitoring across ADB, Fastboot, and USB Gadget Serial (`VID_0525`), filtering out Bluetooth virtual COM ports and accepting regional codenames (`pipa`, `pipa_global`, etc.).
- **Safety Gates:** Pre-flight bootloader unlock verification (`fastboot getvar unlocked`) and minimum 20% ADB battery enforcement prior to repartitioning or flashing; disables **Switch to Android** automatically when Android is already booted (`Already in Android`).
- **SHA-256 Backup & CRC32 Streaming:** Flow-controlled 4 KB chunk streaming (`gpt_sda.bin`, `boot_a.img`, `dtbo_a.img`) with end-to-end SHA-256 verification.
- **Exact UFS Partition Studio & GPT Inspector:** 4096-byte UFS LBA calculator preserving partition 33 (`rescue`), optional 128 MiB FAT32 ESP, and a full **Inspect GPT** modal covering all `/dev/sda` partitions.
- **Tabbed Recovery & Diagnostic Tools:** Added **Diagnostics & SHA-256 Checksum**, **U-Boot (`u-boot-pipa.img`) RAM Boot**, **Stock Slot A Restore**, and token-guarded **Uninstall Dual-Boot & Reclaim Storage** (`REMOVE_DUALBOOT`).
- **Windows 11 Desktop Polish:** Dark DWM caption integration (`DWMWA_CAPTION_COLOR`), native Windows 11 Snap Layouts hover menu on Maximize, drag-to-resize telemetry log drawer, custom `StudioCheckbox` / searchable `StudioSelect`, and dark in-app `StudioDialog` prompts.
- **Automated Release CI:** Cross-platform GitHub Actions workflow producing Windows Setup/Portable executables, Linux AppImage/DEB packages, SHA-256 checksums, and categorized changelogs.
