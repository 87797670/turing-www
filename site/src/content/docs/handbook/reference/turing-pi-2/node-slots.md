---
title: Node slots
description: "Which of the Turing Pi 2's ports each of its four node slots is wired to, and which compute modules can use each one."
slug: handbook/reference/turing-pi-2/node-slots
---

Each slot is wired to its own set of ports. A module in slot 3 is the only
one that sees the SATA ports, for example, whatever the other slots hold.

| Slot | Wired to |
|---|---|
| **Node 1** | 40-pin GPIO header, Mini PCIe with SIM slot, HDMI, DSI, M.2 slot 1 |
| **Node 2** | Mini PCIe, M.2 slot 2 |
| **Node 3** | 2 × SATA III, M.2 slot 3 |
| **Node 4** | 2 × USB 3.0 and the front-panel USB 3.0 header, M.2 slot 4 |
| **Any one node** | the USB 2.0 OTG port, switched by the BMC |

The M.2 slots are on the back of the board. The OTG port reaches one node
at a time; the BMC chooses which. It is the USB-A port on a **2.4** board
and a USB-C port on a **2.5**, where the USB-A port is wired to node 1
([Board revisions](/handbook/reference/turing-pi-2/board-revisions/)).

## What each module can use

| Module | Mini PCIe | M.2 (NVMe) | SATA | USB 3.0 | USB 2.0 |
|---|---|---|---|---|---|
| **Turing RK1** | yes | yes, PCIe 3.0 ×4 | yes | yes | yes |
| **Raspberry Pi CM4** | 2.4 only | **no** | yes | yes | yes |
| **Jetson Orin NX** | yes | yes, PCIe 4.0 ×4 | yes | yes | yes |
| **Jetson Orin Nano** | yes | yes, PCIe 3.0 ×4 | yes | yes | yes |
| **Jetson Xavier NX** | yes | yes, PCIe 4.0 ×4 | yes | yes | yes |
| **Jetson TX2 NX** | yes | yes, PCIe 3.0 ×2 | yes | yes | yes |
| **Jetson Nano (B01)** | no | yes, PCIe 2.0 ×1 | no | no | yes |

On a **2.5** board the Mini PCIe slots' USB has its own interface on the
module, which RK1 and Jetson modules have and a CM4 does not; so a CM4 on a
2.5 cannot use a USB Mini PCIe card
([Board revisions](/handbook/reference/turing-pi-2/board-revisions/#usb)).

A CM4 has no PCIe lane to give an M.2 slot, so an NVMe drive behind a CM4
node is not seen. Put the CM4 where it needs no M.2 drive, or boot it from
its eMMC or an SD card.

The full list of modules the board takes is on
[Compute modules](/handbook/reference/turing-pi-2/compute-modules/).
