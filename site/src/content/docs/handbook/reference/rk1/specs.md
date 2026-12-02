---
title: Turing RK1 specs
description: "The Turing RK1 compute module's specifications: Rockchip RK3588 CPU, GPU, 6 TOPS NPU, memory, eMMC, video, interfaces and size."
slug: handbook/reference/rk1/specs
---

The Turing RK1 is Turing Machines' own module, built on the Rockchip RK3588
(8 nm).

| | |
|---|---|
| **CPU** | 8 cores, 64-bit ARMv8-A: 4 × Cortex-A76 and 4 × Cortex-A55 (DynamIQ), up to 2.4 GHz |
| **GPU** | Mali-G610 MP4: OpenGL ES 1.1, 2.0 and 3.2, OpenCL up to 2.2, Vulkan 1.2; a separate 2D engine |
| **NPU** | 6 TOPS ([using it](/handbook/how-to/rk1/use-the-npu/)) |
| **Memory** | LPDDR4, up to 32 GB |
| **Storage** | 32 GB eMMC 5.1; SD 3.0 |
| **Ethernet** | 1 Gb/s |
| **USB** | 2 × USB 3.0, 2 × USB 2.0 |
| **PCIe** | Gen 3 (×4 to the M.2 slot on a Turing Pi 2) |
| **Display out** | HDMI 2.1 (8K at 60 fps), DisplayPort 1.4, MIPI-DSI |
| **Camera in** | MIPI-CSI: 2 × 4-lane, plus 1 × 4-lane D-PHY |
| **Audio** | 2 × I2S |
| **Video encode** | H.264 8K at 30 fps; H.265 and VP9 8K at 60 fps; AV1 and AVS2 4K at 60 fps |
| **Video decode** | H.265, H.264, VP9, AV1, AVS2, up to 8K at 60 fps |
| **Temperature** | −20 to 70 °C operating, −40 to 85 °C stored |
| **Size, weight** | 69.6 × 45 mm, 17 g |
| **Connector** | 260-pin SO-DIMM |

Not every interface is wired out on every carrier board: what a Turing Pi 2
slot gives it is on [Node slots](/handbook/reference/turing-pi-2/node-slots/).
Which systems it runs: [RK1 OS images](/handbook/reference/rk1/os-images/).
