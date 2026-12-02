---
title: Fit a CM4 to its adapter
description: "Mount a Raspberry Pi Compute Module 4 on the CM4 adapter so it fits a Turing Pi 2 slot, and where its SD card goes."
slug: handbook/how-to/cm4/fit-the-adapter
---

A Raspberry Pi CM4 does not fit the Turing Pi 2's slots by itself. It
needs the [CM4 adapter](https://turingpi.com/product/cm4-adapter/), which
carries it on two 100-pin connectors and has the 260-pin edge the board
takes.

1. Find the outline of the module printed on the adapter. The CM4 goes
   inside it, the right way round: check the outline before pressing it
   down.

   ![A CM4 above its adapter](../../../../../assets/handbook/6ea3b97-image.png)

2. Press the CM4 down onto both connectors evenly until it seats. There is
   a 1.5 mm gap between the module and the adapter when it is fully home.

   ![The CM4 lined up with the outline](../../../../../assets/handbook/f06b008-image.png)

   ![The CM4 seated on the adapter](../../../../../assets/handbook/61d568d-image.png)

3. **If it has no eMMC** (a CM4 Lite), put an SD card in the adapter's slot.
   The slot is reachable from the side even with the module in the board,
   and the card can be flashed in place later.

   ![The adapter's SD card slot](../../../../../assets/handbook/7e2079a-image.png)

The connectors hold the module well enough for a desk or a rack. Where it
will be shaken -- a vehicle, anything vibrating -- fix the module to the
adapter as well.

Then [insert it into the board](/handbook/how-to/turing-pi-2/install-a-module/).
