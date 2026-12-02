---
title: Turing Pi 1 specs
description: "The Turing Pi 1: seven Raspberry Pi compute modules on a Mini ITX board. Specifications, supported modules, ports and the block diagram."
slug: handbook/reference/turing-pi-1/specs
---

The Turing Pi 1 is the Turing Pi 2's predecessor: seven Raspberry Pi
compute modules on a Mini ITX board, with a switch between them. Node 1
is the master: it has the board's HDMI, audio and flashing port, and can
act as the router for the other six.

![The Turing Pi 1](../../../../../assets/handbook/a10e6c0-image.png)

| | |
|---|---|
| **Compute modules** | up to 7 Raspberry Pi CM1, CM3 or CM3+, in 200-pin DDR2 SO-DIMM slots |
| **Totals at most** | 28 CPU cores, 7 GB of memory, 224 GB of eMMC |
| **Storage per node** | the module's eMMC, or a microSD card in the node's slot: **one or the other**, not both |
| **Boot** | eMMC, SD card, or the network (netboot tested with CM3, CM3+ and Hypriot OS 1.11.3) |
| **Network** | 1 × 1 Gb/s Ethernet port; 1 Gb/s switch; 100 Mb/s to each node |
| **Power** | 12 V, 5 A barrel jack (2.1 × 5.5 mm, centre positive), or a 2 × 2 12 V ATX connector; 40 W at most |
| **Form factor** | Mini ITX, 170 × 170 mm |
| **Flashing** | micro USB, master node only, with a jumper for flash or boot mode |
| **GPIO** | 7 × 40-pin, Raspberry Pi 3 pinout, one per node |
| **HDMI, audio** | 1 each, on node 1 |
| **USB 2.0** | 8 ports |
| **RTC** | yes, battery CR2032 |
| **Management** | an I2C bus every node can reach: per-node power, status, RTC, user memory ([details](/handbook/reference/turing-pi-1/management-bus/)) |
| **Hot swap** | compute modules can be swapped with the board running |

## Compute modules

A module with eMMC is the better choice; one without boots from a microSD
card in its node's slot.

![A Raspberry Pi CM3+ with eMMC](../../../../../assets/handbook/5f9dfa2-image.png)

## Block diagram

![The Turing Pi 1 block diagram](../../../../../assets/handbook/e914831-image.png)

## Case, power and cooling

- **Case:** any Mini ITX case. Turing Machines publish an
  [open-source case](https://github.com/turing-machines/mini-itx-case) to
  print or cut, and there is a printable
  [rear I/O shield](https://www.thingiverse.com/thing:4858278).
- **Power:** a 12 V, 5 A (60 W) adapter, or an ATX supply's 2 × 2 12 V
  connector.
- **Cooling:** the Ethernet switch chip runs hot under load. A small
  heatsink on it, of the kind sold for the Raspberry Pi 4, is enough.
