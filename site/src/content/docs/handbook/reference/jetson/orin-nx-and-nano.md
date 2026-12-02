---
title: Jetson Orin NX and Orin Nano
description: "Nvidia's Jetson Orin NX and Orin Nano in a Turing Pi 2: storage on NVMe, cooling, power modes, USB, HDMI, and where their full specs are."
slug: handbook/reference/jetson/orin-nx-and-nano
---

Nvidia's Orin modules use the same 260-pin SO-DIMM edge as the Turing Pi
2's slots. Their full specifications are Nvidia's:
[Jetson Orin modules](https://developer.nvidia.com/embedded/jetson-modules).

| Module | AI performance | Memory |
|---|---|---|
| Orin NX 16GB | 100 TOPS | 16 GB LPDDR5 |
| Orin NX 8GB | 70 TOPS | 8 GB LPDDR5 |
| Orin Nano 8GB | 40 TOPS | 8 GB LPDDR5 |
| Orin Nano 4GB | 20 TOPS | 4 GB LPDDR5 |

The Orin Nano Super is an Orin Nano running a higher power mode, with
correspondingly higher figures.

## In a Turing Pi 2

- **Storage is an NVMe drive.** The production modules have no eMMC; the
  system goes on an NVMe drive in the node's M.2 slot. (The module from the
  Orin Nano Developer Kit uses an SD card instead.)
- **It needs a heatsink**, which the module does not come with
  ([fitting one](/handbook/how-to/jetson/fit-a-heatsink/)).
- **HDMI** works in node 1 with the SW1 switch at `off on on off`
  ([SW1](/handbook/reference/turing-pi-2/headers-and-buttons/#hdmi-switch-sw1)).
- **A keyboard** works in node 1's USB-A port on a **2.5** board. On a
  **2.4** that port is the flashing port, where a Jetson cannot be USB
  host, so a keyboard needs a USB controller in a Mini PCIe slot
  ([adding one](/handbook/how-to/jetson/add-usb-ports/)).
- **Serial:** the debug console goes to the BMC; pins 8 and 10 of the GPIO
  header carry a second UART.
- **Flashing** is done from an Ubuntu computer with Nvidia's tools, not
  through the BMC ([how](/handbook/how-to/jetson/flash-orin/)).

## Power modes

The module's power budget is a mode, set with `nvpmodel`. Not every module
starts in its fastest one.

| Module | Modes | Default |
|---|---|---|
| Orin NX 16GB | 0: MAXN, 1: 10 W, 2: 15 W, 3: 25 W | 2 |
| Orin NX 8GB | 0: MAXN, 1: 10 W, 2: 15 W, 3: 20 W | 2 |
| Orin Nano 8GB | 0: 15 W, 1: 7 W | 0 |
| Orin Nano 4GB | 0: 10 W, 1: 7 W AI, 2: 7 W CPU | 0 |

These are the modes of Jetson Linux 35 (JetPack 5); later releases add
more. Changing it: [Set up JetPack](/handbook/how-to/jetson/set-up-jetpack/#power-mode).
