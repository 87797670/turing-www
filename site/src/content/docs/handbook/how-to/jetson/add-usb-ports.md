---
title: Add USB ports for a Jetson
description: "A Jetson cannot use the Turing Pi 2's USB OTG port for a keyboard. Add a Mini PCIe USB controller to node 1 instead: which ones work, and fitting one."
slug: handbook/how-to/jetson/add-usb-ports
---

A Jetson cannot act as USB host on the port it is flashed through, so a
keyboard and mouse on the board's USB OTG port do nothing for it. To give a
Jetson in node 1 USB ports -- for its first-boot setup, say -- add a USB
controller to node 1's Mini PCIe slot.

**Which controller:** any based on the Renesas **D720201** or **D720202**
works without drivers.

## A full-size card

The Inline 66905, a full-size Mini PCIe USB 3.0 card, is known to work.

![The Inline 66905 Mini PCIe card](../../../../../assets/handbook/53577fc-11525183649053.jpg)

![The card in node 1's slot](../../../../../assets/handbook/b34b7a2-11525224625053.jpg)

Two catches:

- The board has a standoff soldered in for half-size cards, in the middle
  of the slot. A full-size card sits over it, so the standoff has to be
  desoldered first.
- It takes power from a Molex connector, so it also needs a SATA to Molex
  power adapter.

## A half-size card

A half-size card fits the existing standoff and takes SATA power directly.

![A half-size Mini PCIe USB controller](../../../../../assets/handbook/eea608f-11525238304925.jpg)

The one tested has a single internal USB 3.0 header (two ports) and comes
without a cable: you also need a USB 3.0 header to USB-A cable.
