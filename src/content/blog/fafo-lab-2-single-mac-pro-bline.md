---
title: "FAFO Lab 2.0: Consolidating Three Servers Into One Mac Pro — and Hitting 319 tok/s on Dual Arc Pro B70s"
description: "Why I retired the old Dell hypervisor and second Mac Pro, consolidated Proxmox VE and local AI onto one 480 GB ECC Mac Pro, switched to b-line for a 6x–10x coding speedup, and put backups on a nightly Wake-on-LAN schedule."
pubDate: 2026-12-29
category: "Homelab"
tags: ["homelab", "proxmox", "local-llm", "gpu", "intel-arc", "networking", "mikrotik", "ai-lab", "backups"]
author: "JD"
draft: false
---

Five months ago, [Anatomy of the FAFO Lab](/blog/anatomy-of-the-fafo-lab/) was a story about scaling *out*: a Dell Precision 5820 running Proxmox VE, a second 5820 for backups, and **two** 2019 Mac Pros wired together over a 25-gigabit DAC pooling six GPUs (four AMD Vega II MPX modules and two Intel Arc Pro B70s) to run Qwen3.5-397B at 10 tokens per second.

It was a blast to build. It was also three full-size workstations pulling wall power around the clock, split across ROCm, Vulkan, SYCL, and llama.cpp RPC — and for actual day-to-day coding agents, 10–29 tok/s starts feeling sluggish fast once you live inside multi-step agent loops.

So over the last two months, the lab went the opposite direction: **consolidation**. One Mac Pro hypervisor. One local AI engine. One sleeping backup box. And instead of 29 tok/s, the local coding model now hits **319 tok/s** in production.

![FAFO Lab Consolidated Single-Node Architecture (December 2026)](/images/lab/fafo-lab-topology.svg)

> For the always-current hardware table, stack overview, and evolution timeline, see the new dedicated [FAFO Lab Architecture page](/lab/).

## Why Consolidate Down to One Compute Node (`AI3`)

Two realizations drove the rebuild:

1. **A 2019 Mac Pro is an absurdly good Proxmox box.** With a 24-core / 48-thread Xeon W-3265M, 12 DDR4 ECC DIMM slots, an internal 4 TB NVMe SSD, and dual 10GbE plus PCIe expansion, it had more than enough headroom to absorb every VM and LXC from the old Dell hypervisor *and* keep hosting local AI.
2. **Real coding throughput beat giant-model bragging rights.** Running a 397B model across six GPUs at 10 tok/s proved the physics, but every real agent workflow (automated PR loops, code reviews, MCP tool calls, internal web apps) lives or dies on **speed + latency + tool-calling reliability**.

In October, every guest migrated off the Dell hypervisor onto `AI3` running **Proxmox VE 9.2**. In December, `AI2` was permanently retired and `AI3` was upgraded into the 4 TB Mac Pro chassis with:

- **CPU:** Intel Xeon W-3265M (24 cores / 48 threads)
- **RAM:** **480 GB DDR4-2933 ECC** (6× 64 GB + 6× 16 GB; 768 GB ready when the second 6× 64 GB kit drops in)
- **Boot Storage:** **Dell BOSS-S1 hardware RAID1** (2× 120 GB M.2 SATA) so the hypervisor OS never shares fate with VM storage
- **VM / Container Storage:** 4 TB Apple NVMe SSD (`3.57 TiB` `local-lvm` thin pool)
- **GPUs:** **2× Intel Arc Pro B70 32 GB** (64 GB VRAM total), both Vega II MPX modules retired
- **Networking:** Onboard 2.5G/10G LAN + dual-port Mellanox ConnectX-4 Lx 25G/10G SFP28 into the MikroTik 10G jumbo fabric

### Two Hardware Scars Worth Writing Down

If you ever run Proxmox VE + dual Intel Arc Pro B70s + a Mellanox NIC inside a 2019 Mac Pro:

- **Pin kernel `6.17.13-21-pve`:** On the 7.0.x Proxmox kernel, PCI BAR assignment fails for the ConnectX-4 Lx sitting behind the Mac Pro's PLX switch alongside the B70s. Pinning `6.17` keeps both B70s and the 10G/25G NIC solid.
- **Power-cap both B70s to 200 W:** Respecting Apple's auxiliary PCIe power budget with two B70s is trivial under the `xe` driver — a tiny systemd oneshot + udev rule writes `200000000` µW to `/sys/class/drm/card*/device/hwmon/hwmon*/power1_cap` at boot and on driver rebind. And skip MPX bay 1 for the B70; slots 4 and 5 link clean at x16 Gen3 over the same PLX switch.

## The 6×–10× Speedup: `b-line` on Dual Arc Pro B70s

Moving both B70s into `AI3` unlocked **b-line** (a native C++20 / SYCL / ESIMD inference engine built specifically for Intel Battlemage GPUs) inside a single unprivileged Proxmox LXC (`64 GB` RAM, both `/dev/dri/card*` and `renderD*` passed through).

Because both B70s sit behind the same PLX switch, tensor-parallelism (`TP2`) runs direct **peer-to-peer** GPU transport, paired with a **DFlash2** block speculative drafter. The numbers aren't even close to what we were getting before:

![Measured single-stream decode speeds on AI3: b-line vs llama.cpp SYCL vs legacy Vega II](/images/lab/bline-benchmarks.svg)

| Config (2× Arc Pro B70 @ 200 W cap) | Decode (Thinking Off) | Decode (Thinking On) | TTFT / Prefill | Notes |
|---|---|---|---|---|
| **Qwen4-35B-A3B int8 + DFlash2** | **319 tok/s** | **302 tok/s** | **44 ms** (~4.5k tok/s prefill) | **Live production `forge`** (57 GB in VRAM) |
| Qwen4-35B-A3B int4 + DFlash2 | **371 tok/s** | **352 tok/s** | 45 ms (~4.6k tok/s prefill) | Leaves 13.7 GiB/card free |
| Qwen3.8-27B Dense W4A16 + DFlash2 | **297 tok/s** | **246 tok/s** | 59 ms (~2.8k tok/s prefill) | **~6× faster** than llama.cpp SYCL (~50 tok/s) |
| Legacy llama.cpp SYCL (27B Q6 + MTP2) | ~50 tok/s | — | — | Previous B70 baseline |
| Legacy 2× Mac Pro Vega II / RPC | 10–29 tok/s | — | — | July–October 2026 baseline |

At 319 tok/s with ~44 ms time-to-first-token, a local 35B coding model feels **faster than cloud APIs** — and feeds every coding agent, kanban board, MCP tool, and internal app in the lab from one OpenAI-compatible endpoint.

## Nightly Wake-on-LAN Backups & Rack Power

The other big quality-of-life win was stopping the backup server from idling 23 hours a day.

- **Proxmox Backup Server (`PBS`)** stays on its dedicated Dell Precision 5820, wired into the **10G MTU-9000 MikroTik CRS305** storage fabric (`9.92 Gbps` verified line rate).
- Instead of running 24/7, PBS **sleeps by day** and wakes automatically at **02:50 AM** via Wake-on-LAN, catches every deduplicated VM/LXC backup plus the hypervisor's `/etc` cluster DB, and powers back down when the window closes.
- Rack 2 (AI3, PBS, and rack switching — ~360 W normal draw) now sits behind an **APC Smart-UPS 2200** with a hardened Network Management Card monitored read-only via NUT. After an early NUT false-shutdown taught me the hard way, every power automation starts monitor-only until the battery and self-test path are proven under load.

## Knowledge, Security & Operations v2

The surrounding lab tooling matured just as much as the compute layer:

- **`brain-rag`:** The lab's markdown wiki outgrew raw grepping, so it now runs behind a hybrid semantic + keyword retrieval daemon that auto-reindexes within seconds of any edit and injects grounded lab context into every agent session (both on Linux and Windows PowerShell).
- **Self-Hosted DevSecOps:** Internal **GitLab CE** enforces branch-and-MR discipline with automated push mirroring to public GitHub repos; a zero-dependency **Secrets Vault + Centralized Syslog + Change Management** container gives every lab host encrypted secret versioning and FTS5 log search.
- **Signal Ops & Zero-WinPE Bench:** Phone-driven ops run over a Signal bridge alongside the Entra-authenticated web cockpit, and the imaging bench runs [WipeBench 3.0](/blog/wipebench-3-zero-winpe-cross-platform-kiosk/) with zero WinPE across both Linux Kiosks and Windows 11.

Less hardware, lower power, simpler failure domains, and **10× faster local AI**. That's a consolidation I'll take every time.
