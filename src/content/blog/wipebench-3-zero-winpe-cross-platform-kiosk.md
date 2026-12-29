---
title: "WipeBench 3.0: Zero WinPE, 70-Second Frozen-NVMe Wipes, and One Kiosk UI for Windows & Linux"
description: "How WipeBench evolved into a single-boot pure-Linux NIST 800-88 wipe and Windows 11 reimage appliance with multi-vendor drivers, encrypted multi-payload provisioning, and a native Windows Kiosk builder."
pubDate: 2026-12-29
category: "Imaging"
tags: ["wipebench", "windows-11", "imaging", "nist-800-88", "nvme", "linux", "powershell", "drivers", "homelab", "3d-printing"]
author: "JD"
draft: false
---

For a long time, building a reliable field wipe-and-reimage USB stick meant juggling two completely different worlds: a Linux partition to run real NIST SP 800-88 firmware erasures, and a 1.5 GB WinPE partition to reboot into afterward so `dism.exe` and `bcdboot.exe` could lay down Windows 11 and inject drivers.

It worked, but every machine took two boots, two OS environments to maintain, and a 2 GB FAT32 boot partition full of WinPE plumbing that had to be babysat whenever Windows ADK or storage drivers moved.

**WipeBench 3.0** (`MIT` licensed on [GitHub — Biggoan1/wipebench](https://github.com/Biggoan1/wipebench)) cuts WinPE out completely and brings the entire Kiosk experience natively to **both Linux and Windows**.

![WipeBench 3.0 Zero-WinPE Single-Boot Architecture and GPT Partition Layout](/images/wipebench-3/wipebench-architecture.svg)

## Zero WinPE: Single-Boot Pure Linux Wipe + Windows 11 Reimage

A WipeBench 3.0 USB stick uses a clean 3-partition GPT layout:

| Partition | Size | Format | Label | Purpose |
|---|---|---|---|---|
| **P1** | 512 MiB | FAT32 (ESP) | `WB_EFI` | Pure GRUB2 UEFI boot (`EFI/Boot` + `boot/grub`, ~7 MB compressed) |
| **P2** | 8 GiB | ext4 | `WIPEBENCHTUX` | Clean generic Debian 13 WipeBench OS (`linux-part.img`) |
| **P3** | Remainder | NTFS | `WIPEBENCHNTFS` | `sources/install.wim`, `Drivers/`, `Tools/`, `Evidence/`, optional `Branding/` & Custom Payload |

When a target laptop or desktop boots Option 1 (**Auto Wipe + Win11 Reimage**), everything happens inside that single Linux boot:

1. **BIOS prep (Dell):** Switches Intel VMD/RAID storage controllers to `AHCI/NVMe` via CCTK so Windows 11 never hits `INACCESSIBLE_BOOT_DEVICE` on first boot.
2. **NIST SP 800-88 Rev. 1 sanitization:** Runs the fastest hardware erase first (**NVMe Sanitize** block/crypto → **NVMe Format NVM** → **ATA Sanitize**), verifies with 65× 1 MB read-back samples, and logs every drive to `wipe-log.csv` + per-drive certificates.
3. **Direct Windows 11 deployment from Linux:** Formats the internal NVMe/SATA drive (GPT: 260 MiB ESP + 16 MiB MSR + NTFS Windows), applies the right edition from `install.wim` via `wimlib-imagex` (`Pro for Workstations` on Precision / Pro Max / ZBook / ThinkStation / Xeon, `Pro` on everything else), stages matched drivers into `C:\Windows\Setup\Drivers\` with an `Unattend.xml` specialize `pnputil` pass, builds the UEFI BCD hive straight from `BCD-Template` via `python3-hivex`, registers `Windows Boot Manager` in UEFI NVRAM with `efibootmgr`, syncs, and powers off cleanly after a 5-second countdown.

No WinPE reboot. No ADK image servicing. Unplug the stick, hit power, and the laptop boots straight into Windows 11.

## The 70-Second Frozen-NVMe Breakthrough (Toughbooks & BIOS-Frozen SSDs)

If you have ever tried to wipe a Panasonic Toughbook (like a CF-33) or another business laptop whose BIOS locks the internal NVMe with **ATA Security Freeze Lock** (`secp 0xEF` status `0x29`) and TCG Block SID, you know the pain: `nvme sanitize` and `nvme format` both bounce back with `0x4286`, forcing you onto a multi-hour software overwrite.

Testing live against a BIOS-frozen 512 GB NVMe SSD turned up a much cleaner answer: **direct `NVME_IOCTL_IO_CMD` NVMe Write Zeroes (`opcode 0x08`) in 32 MiB chunks followed by NVMe Flush (`opcode 0x00`)**. Because Write Zeroes is an NVM I/O command rather than a Security/Sanitize Admin command, it bypasses BIOS ATA Freeze Lock and TCG Block SID completely while explicitly zeroing every LBA at full controller speed:

- Verified live on a 512 GB Toshiba BG4 inside a frozen CF-33: **70.0 seconds (7.32 GB/s)**, verified `0/65` non-zero across a PCIe reset, logged as NIST 800-88 Clear — down from ~4 hours with `nwipe`.
- Non-zero overwrite policies (DoD 3-pass / 7-pass, RCMP OPS-II, PRNG, Gutmann) are still configurable from **Tab 5 → Wipe Method Policy** when compliance requires multi-pass software overwrites.

## One Kiosk UI on Windows & Linux

Previously, Windows stick builders used a separate WinForms PowerShell console while Linux stations ran the `:8080` touchscreen Kiosk UI. In WipeBench 3.0, **Windows runs the exact same Kiosk web UI** via one pure-ASCII PowerShell 5.1 launcher:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-WipeBenchKiosk.ps1
```

What `Start-WipeBenchKiosk.ps1` handles automatically:

- **Python 3.10+ bootstrap:** If Python is missing or older, it offers to install/upgrade Python 3.12 via `winget` **or** drop an isolated portable Python into `bin\python\` without touching system Python.
- **Optional WSL2 setup:** Offers to install WSL2 if you want to build custom Debian 13 Linux images locally (`tools/build-linux-image.sh`). If you prefer prebuilt images, skip WSL2 altogether.
- **1-Click OS Image Downloads on Tab 2:**
  - **Linux OS Image:** Downloads the clean, generic `linux-part.img.tar.zst` (~744 MB) + pure-GRUB `efi.tar.gz` (~7 MB) directly from [GitHub Releases (`v3.0.0`)](https://github.com/Biggoan1/wipebench/releases/tag/v3.0.0), verifies SHA-256 of every file, and extracts using Windows 11's built-in `tar.exe` (native `libzstd` — zero third-party binaries).
  - **Windows 11 `install.wim`:** Pulls the official Microsoft Business Editions ESD (`LinkId=2156292`), verifies SHA-1, and exports all Business editions in exact index order (`5 = Pro`, `9 = Pro for Workstations`) using built-in `expand.exe` and `dism.exe`.
- **Self-Update with Auto-Refresh:** Clicking **Update Kiosk from Git** on Tab 5 checks remote `version.py` before touching files, blocks downgrades, patches stick images on Linux, restarts the Kiosk server, and reloads the UI automatically once the new version is live.
- **Smart On-Screen Keyboard & In-App MIT License:** Automatically suppresses the pop-up touch keyboard whenever a physical QWERTY keyboard is connected (while staying automatic on touchscreen-only tablets and keeping the header toggle available anytime), and exposes the MIT License right inside the Kiosk UI.

![WipeBench Kiosk — Build, Upgrade and Sync USB Sticks (Tab 2)](/images/wipebench-3/kiosk-build-stick.png)

![WipeBench Kiosk — External NVMe and SATA Dock Wipe (Tab 1)](/images/wipebench-3/kiosk-dock-wipe.png)

## Multi-Vendor Drivers + Custom Vendors

WipeBench 3.0 replaces hardcoded vendor checks with a declarative registry (`config/vendors.json` + user-persistent `Drivers/custom-vendors.json`) and built-in support for six major OEMs out of the box:

- **Dell** (`DriverPackCatalog.cab` — matched by DMI `SystemSKU`)
- **HP** (`HPClientDriverPackCatalog.cab` — matched by 4-hex baseboard `SystemId` like `896D`)
- **Lenovo** (`catalogv2.xml` — matched by 4-char Machine Type prefix like `21KC`)
- **Microsoft Surface** (OSD catalog + live MSI resolver — matched via `match-rules.json`)
- **Panasonic Toughbook** (Enterprise CAB catalog — matched by baseboard like `CF33-4`)
- **Getac** (built-in DMI & model prefix matching for `A140`, `B360`, `F110`, `S410`, `V110`, etc. with `.generic/Common` fallback and manual pack import since Getac gates downloads behind its portal)

Need another OEM (ASUS, Acer, Framework, etc.)? Click **+ Vendors / Import** on Tab 3 to register a custom vendor (with DMI match strings and optional JSON catalog URL) or import a local folder, `.zip`, `.cab`, `.exe`, `.msi`, `.wim`, or direct URL with an optional wildcard match rule. Rebuilding `.generic/` dynamically generates `.generic/<Vendor>` fallback tiers across every installed vendor — and whenever an exact model pack matches a machine, WipeBench stages **only** that model pack.

![WipeBench Kiosk — Multi-Vendor Driver Repository (Tab 3)](/images/wipebench-3/kiosk-drivers.png)

## Multi-Profile Organization Branding & Multi-Payload AES-256 Provisioning

Two things that used to tempt people into baking secrets or logos into `linux-part.img` are now completely decoupled from the OS image:

- **Multi-Profile Organization Branding (Tab 5 & Tab 2 dropdown):** Generic **WipeBench** by default (`None (Generic WipeBench)`). Store multiple named branding profiles (organization name, app header title, sanitization policy label, accent color, and logo) in **Tab 5**, then pick any profile from the **Organization Branding** dropdown on **Tab 2** when building or upgrading a stick. Branding rides on `WIPEBENCHNTFS\Branding\` and loads automatically on Live Kiosk boot or Kiosk install — your `linux-part.img` stays 100% generic.

![WipeBench Kiosk — Logs, Wipe Method Policy and Organization Branding Profiles (Tab 5)](/images/wipebench-3/kiosk-settings-branding.png)

- **Multi-Payload Custom Payload Builder (Tab 2):** Create, unlock/edit, and delete **multiple named** AES-256-CBC (PBKDF2-SHA256 200k) encrypted payloads (`Default`, `Home Lab`, `Work Fleet`, etc.) and pick whichever one you want from the **Custom Payload** dropdown before building or upgrading a stick. Each payload can stage:
  - Quick Winget apps + arbitrary custom Winget package IDs
  - **OpenSSH Server (`Win32-OpenSSH`)** with TCP 22 firewall rule, PowerShell default shell, and multi-key **Fleet SSH Public Keys** (`administrators_authorized_keys`)
  - Wi-Fi XML auto-connect profiles, Skip-OOBE Unattend, local admin account, edition-matched Windows activation keys, and remote PowerShell bootstrap scripts
  - Passphrase verified before any disk is touched and decrypted directly onto the USB stick — zero plaintext ever touches the Kiosk SSD.

![WipeBench Kiosk — AES-256 Custom Payload Builder Modal](/images/wipebench-3/kiosk-custom-payload.png)

## Recommended Bench Hardware & 3D-Printed M.2 SATA Clip

These are the exact pieces of bench gear I use with WipeBench every day:

- **M.2 NVMe & SATA USB Dock (`xiaobi Bi-MS02`):** [Amazon (`B0FR46D1R2`)](https://www.amazon.com/dp/B0FR46D1R2) — Native support in **Tab 1: Dock Wipe** for NVMe Sanitize/Format and SATA Sanitize/nwipe erasure over the JMicron bridge.
- **M.2 SATA (NGFF) to SATA III Adapter:** [Amazon (`B07R6KNR4H`)](https://www.amazon.com/dp/B07R6KNR4H) — Makes wiping or formatting Dell BOSS / M.2 SATA drives painless in any standard SATA dock.
- **3D-Printed Tool-Free M.2 SATA Slide-Over Clip:** [slide-over-clip.stl](https://github.com/Biggoan1/wipebench/blob/main/hardware/3d-prints/m2-sata-clip/slide-over-clip.stl) (parametric OpenSCAD source: [m2_sata_clip.scad](https://github.com/Biggoan1/wipebench/blob/main/hardware/3d-prints/m2-sata-clip/m2_sata_clip.scad)) — Support-free 1-piece slide-over retainer clip sized for the `B07R6KNR4H` adapter so you can swap M.2 2280 SATA drives in and out without fighting tiny M2 screws.

![3D-Printed Tool-Free M.2 SATA Slide-Over Retainer Clip](/images/wipebench-3/m2-sata-clip-render.png)

## Getting Started

Clone the repo (MIT licensed) or grab the prebuilt clean generic Linux + EFI release assets:

- **Repository:** [github.com/Biggoan1/wipebench](https://github.com/Biggoan1/wipebench)
- **Prebuilt Clean Generic Image (`v3.0.0`):** [github.com/Biggoan1/wipebench/releases/tag/v3.0.0](https://github.com/Biggoan1/wipebench/releases/tag/v3.0.0)
- **Windows Quick Start:** Run `powershell -NoProfile -ExecutionPolicy Bypass -File .\Start-WipeBenchKiosk.ps1`, download the Linux OS image and Microsoft `install.wim` on Tab 2, plug in a USB SSD, and click **BUILD NEW STICK**.
