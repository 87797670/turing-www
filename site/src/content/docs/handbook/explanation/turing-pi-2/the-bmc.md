---
title: What the BMC does
description: "The Turing Pi 2's BMC is a small Linux computer that runs the board. What it is, what it controls, how its storage is layered, and its safe and recovery modes."
slug: handbook/explanation/turing-pi-2/the-bmc
---

A **baseboard management controller** is a computer inside a computer: in a
server, it is what lets an administrator power the machine on, watch its
temperatures and reach its console without being in the room. The Turing
Pi 2 has one for its four nodes.

## A small Linux computer

The BMC is an Allwinner T113-S3: two ARM cores, 128 MB of memory and 128 MB
of NAND flash (256 MB on a 2.5) ([full specs](/handbook/reference/turing-pi-2/bmc/)). It runs a
small Linux built with Buildroot, and it is on whenever the board has
power, whether any node is.

It has the board's wiring that the nodes do not: the power rail of each
slot, the USB routing, each node's serial console, the network switch's
configuration, and the path for writing a module's storage. Everything it
does for you comes from that:

- **Power:** each node on, off or reset, independently.
- **Flashing:** writing an OS image onto a module, without a cable to a
  computer.
- **Consoles:** each node's serial output, readable after the fact.
- **USB:** which node the OTG port belongs to, and whether that node is
  the USB host or a device.

You reach all of it three ways: a web interface, the `tpi` command line,
and the HTTP API underneath both. On the BMC itself there is also a root
shell, over SSH or its own serial console.

## How its storage is layered

The BMC's system is a read-only image (EROFS), with a writable layer on top
for everything you change: your SSH keys, a network setting, a file you
copy there. Reading a file gives the top layer's copy if there is one, the
image's otherwise.

That is why a firmware upgrade keeps your changes: it replaces the image
underneath and leaves your layer alone. It is also why a bad change can be
stepped around without losing it.

## When it will not boot

**Safe mode** boots the image without your layer: factory settings, for
one boot. Your files are untouched; they are mounted aside so you can fix
the one that broke it, and the next normal boot uses them again. Hold
**KEY1** while the BMC starts: press both buttons, let go of BMC RESET,
and keep KEY1 held for five seconds more.

**Recovery mode** is below that. Holding KEY1 for **15 seconds** while it
starts, or having no valid system to boot, enters it. What it does depends
on where the system lives: from the internal flash it tries to boot over the
network (DHCP), and falls back to a U-Boot console over the network; from
an SD card it offers the card to a computer as a USB drive.

How to use both: [Recover the stock BMC](/handbook/how-to/turing-pi-2/recover-the-bmc/).

## Stock firmware, and this site's

Turing Machines' BMC firmware is
[open source](https://github.com/turing-machines/BMC-Firmware). The
firmware this site is about is a fork of it: the same BMC, with the
changes listed on [Upstream vs this fork](/reference/comparison/). The
handbook's BMC pages describe the stock firmware unless they say otherwise.
