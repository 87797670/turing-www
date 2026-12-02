---
title: Jetson Nano
description: "The original Nvidia Jetson Nano in a Turing Pi 2: which revision works, its specs, and what it cannot use on the board."
slug: handbook/reference/jetson/nano
---

The original Jetson Nano, from before the Orin generation. Only the **B01**
revision works in a Turing Pi 2; the A02 does not.

| | |
|---|---|
| **AI performance** | 472 GFLOPS |
| **GPU** | 128-core Maxwell, up to 921 MHz |
| **CPU** | 4 × Cortex-A57, up to 1.43 GHz |
| **Memory** | 4 GB LPDDR4, 64-bit, 25.6 GB/s |
| **Storage** | 16 GB eMMC on the production module; a microSD slot on the developer kit's |
| **Video encode** | 1 × 4K30, 2 × 1080p60 (H.265) |
| **Video decode** | 1 × 4K60, 2 × 4K30, 4 × 1080p60, 8 × 1080p30 (H.265) |

## In a Turing Pi 2

Of the board's extras it can use only M.2 (at PCIe 2.0 ×1) and USB 2.0:
no Mini PCIe, SATA or USB 3.0
([Node slots](/handbook/reference/turing-pi-2/node-slots/)). It is flashed
with Nvidia's SDK Manager:
[Flash a Jetson Nano](/handbook/how-to/jetson/flash-nano/).
