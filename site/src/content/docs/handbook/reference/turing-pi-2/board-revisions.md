---
title: Board revisions
description: "What differs between the Turing Pi 2's 2.4 board, which includes the Kickstarter editions, and the 2.5 boards: USB, node power, RTC and flashing."
slug: handbook/reference/turing-pi-2/board-revisions
---

There are two generations of the Turing Pi 2, and several steps in this
handbook differ between them. Pages that depend on the revision say so,
under a **2.4** or **2.5** heading or tab.

| Revision | What it is |
|---|---|
| **2.4** | The first boards shipped, including the Kickstarter "very early" and "early" editions |
| **2.5** | The later boards: 2.5, 2.5.1 and 2.5.2 |

## What differs

| | 2.4 | 2.5 |
|---|---|---|
| **USB OTG port** (flashing a module over USB, a keyboard for a node) | The white USB-A port on the back, labelled `USB_OTG`; switchable to any node | A USB-C port on the back, labelled `USB_OTG` |
| **USB-A port on the back** | Is the OTG port, above | Wired to node 1 only, for a keyboard and mouse |
| **Cable for flashing over USB** | USB A to A | USB A to C |
| **Node power across a BMC reboot** | The BMC drives the power rails directly: rebooting the BMC **power-cycles all four nodes** | Each node's power rail has a latch: nodes keep running |
| **USB between BMC and nodes** | | A USB hub per node on the BMC side |
| **RTC battery** | CR1220 | CR2032 |
| **Real-time clock chip** | | PCF8563, except on the 2.5.1, which has none |

So on a 2.4, shut the nodes down before you reboot the BMC or upgrade its
firmware.

## Known problems on one revision

**2.4**

- Flashing a module over USB in **node 1** fails on some boards. Move the
  module to another slot to flash it, then move it back.
- With a Turing RK1 in node 1, the HDMI output offers 1080p to every
  monitor; the monitor's own modes (EDID) are not read.

**2.5**

- With two modules in maskrom at once, the stock firmware's flash writes to
  whichever enumerates first, whatever node was chosen
  ([details](/reference/known-faults/#flashing-a-module-may-not-target-the-module-you-chose)).
  Flash one node at a time.

## Which one you have

The stock firmware's web interface shows a board revision, but it is not
reliable: stock firmware built in 2024 reports a 2.5.2 as a 2.5.1
([how that was found](/reference/factory-firmware/)).

For the firmware on this site, the revisions it runs on are listed in the
[install guide](/guides/install/).
