---
title: Raspberry Pi CM4 specs
description: "The Raspberry Pi Compute Module 4's specifications, and what changes when it sits in a Turing Pi 2: the adapter, no NVMe, its serial port and HDMI."
slug: handbook/reference/cm4/specs
---

| | |
|---|---|
| **SoC** | Broadcom BCM2711: 4 × Cortex-A72, 64-bit, 1.5 GHz |
| **Memory** | LPDDR4-3200: 1, 2, 4 or 8 GB |
| **Storage** | eMMC of 8, 16 or 32 GB, or none (CM4 Lite, which boots from SD) |
| **Wireless** | optional 802.11ac Wi-Fi and Bluetooth 5.0 |
| **PCIe** | 1 lane, PCIe 2.0 |
| **GPIO** | up to 28 GPIOs on a 40-pin header |
| **Video** | 2 × HDMI 2.0, 2-lane MIPI-DSI, 2-lane MIPI-CSI |

Full details are in
[Raspberry Pi's datasheet](https://datasheets.raspberrypi.com/cm4/cm4-datasheet.pdf).

## In a Turing Pi 2

- **It needs the [CM4 adapter](https://turingpi.com/product/cm4-adapter/)**
  to fit a slot ([fitting it](/handbook/how-to/cm4/fit-the-adapter/)). A CM4
  Lite boots from an SD card in the adapter.
- **No NVMe.** Its single PCIe lane does not reach the slot's M.2 drive.
  SATA (in node 3) and USB work; USB Mini PCIe cards only on a 2.4 board
  ([Node slots](/handbook/reference/turing-pi-2/node-slots/)).
- **HDMI** in node 1 needs the SW1 switch set to `on off off on`
  ([SW1](/handbook/reference/turing-pi-2/headers-and-buttons/#hdmi-switch-sw1)).
- **Serial:** its console reaches the BMC, but Raspberry Pi OS ships with it
  off ([turning it on](/handbook/how-to/bmc-firmware/node-console/)). It has
  no second UART for the `UART2 DEBUG` headers.
