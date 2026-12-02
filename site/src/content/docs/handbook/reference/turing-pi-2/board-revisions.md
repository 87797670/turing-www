---
title: Board revisions
description: "Every difference between the Turing Pi 2's 2.4 board, which includes the Kickstarter editions, and the 2.5: USB, BMC, power, GPIO, HDMI, SATA, RTC."
slug: handbook/reference/turing-pi-2/board-revisions
---

There are two generations of the Turing Pi 2, and several steps in this
handbook differ between them. Pages that depend on the revision say so,
under a **2.4** or **2.5** heading or tab.

| Revision | What it is |
|---|---|
| **2.4** | The first boards shipped, including the Kickstarter "very early" and "early" editions |
| **2.5** | The redesign, in production from September 2024 as **2.5.2**; 2.5 and 2.5.1 are earlier revisions of it |

The table below is Turing Machines' own list of what the 2.5 changed
([announcement](https://turingpi.com/turing-pi-2-5-production-kicks-off/),
September 2024, and the list of improvements formerly on docs.turingpi.com).

## USB

| | 2.4 | 2.5 |
|---|---|---|
| **Flashing port** (`USB_OTG`) | USB-A: needs a USB **A to A** cable | **USB-C**: USB A to C or C to C |
| **USB-A port on the back** | Is the flashing port; can be routed to any node | **Node 1 only**, for a keyboard, mouse and other peripherals |
| **Modules in flashing mode** | One at a time, through the BMC's routing | An internal USB hub joins all four, so the BMC sees every module in flashing mode at once |
| **Flashing in node 1 or 2** | Fails on some boards in node 1, and occasionally node 2 | Fixed |
| **USB in the Mini PCIe slots** (nodes 1 and 2) | Shared with the flashing port | On its own USB interface: RK1 and Jetson modules can use USB Mini PCIe cards. **A CM4 cannot**: it has only one USB interface |

## BMC

| | 2.4 | 2.5 |
|---|---|---|
| **Nodes during a BMC reboot** | **Power-cycled**: the BMC drives their power directly | Stay powered on: their power is latched. A stock firmware upgrade still cycles them ([why](/handbook/how-to/stock-firmware/upgrade/)) |
| **Serial console** | 3.3 V UART header: needs a USB to TTL cable | Also a built-in USB-UART converter, on a **USB-C** port |
| **Flash storage** | 128 MB | 256 MB |
| **Recovery** | | A **FEL button**, to recover from a failed firmware upgrade |
| **MAC address** | | Each board has its own, allocated by Turing Machines, stored in an EEPROM ([changing it](/handbook/how-to/turing-pi-2/set-the-mac-address/)) |

## Everything else

| | 2.4 | 2.5 |
|---|---|---|
| **GPIO pin 17** (node 1's 40-pin header) | Ground | **3.3 V**, as on other boards |
| **HDMI** (node 1) | Lower resolutions; on an RK1, 1080p is offered to every monitor | Higher resolutions, including 4K, especially with Jetson modules |
| **SATA in node 3** | Some systems cannot boot from it (an unconnected `CLKREQ#`; mostly Talos on a CM4) | Fixed |
| **Network switch** | Managed | A switch on the board selects managed or unmanaged |
| **Expansion header** | | 8 pins: I²C, 4 GPIOs, 3.3 V and ground, meant for a small screen and buttons |
| **Case fan** | 2-pin 12 V header | Also a 4-pin **PWM** header the BMC controls |
| **Mini PCIe and M.2 standoffs** | Soldered | Removable: fits full-size Mini PCIe cards, 2260 and double-sided M.2 drives; screws included |
| **RTC battery** | CR1220, or CR2032 with the RTC battery adapter board | CR2032, no adapter needed; a more accurate clock |
| **Node power** | | More efficient: a little less power and heat, and no faint whine from powered nodes |

## Known problems on one revision

**2.5**

- With two modules in flashing mode at once, the BMC may write to the
  wrong one: the stock firmware writes to whichever it finds first, and the
  community firmware's refusal of a module on the wrong port is not yet
  proven ([details](/reference/known-faults/#flashing-a-module-may-not-target-the-module-you-chose)).
  Flash one node at a time.

## Which one you have

The stock firmware's web interface shows a board revision, but it is not
reliable: stock firmware built in 2024 reports a 2.5.2 as a 2.5.1
([how that was found](/reference/factory-firmware/)). The hardware is the
surer test: a USB-C flashing port and a USB-C BMC console port mean a 2.5.

The community firmware runs on every revision, 2.4 to 2.5.2
([install guide](/guides/install/)).
