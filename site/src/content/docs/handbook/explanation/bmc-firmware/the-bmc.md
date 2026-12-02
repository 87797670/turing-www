---
title: What the BMC does
description: "The Turing Pi 2's BMC is a small Linux computer that runs the board: what it controls, how its firmware updates and stores your changes, and safe mode."
slug: handbook/explanation/bmc-firmware/the-bmc
---

A **baseboard management controller** is a computer inside a computer: in a
server, it is what lets an administrator power the machine on, watch its
temperatures and reach its console without being in the room. The Turing
Pi 2 has one for its four nodes.

## A small Linux computer

The BMC is an Allwinner T113-S3: two ARM cores, 128 MB of memory and 128 MB
of NAND flash (256 MB on a 2.5) ([full specs](/handbook/reference/turing-pi-2/bmc/)).
It runs a small Linux built with Buildroot, and it is on whenever the board
has power, whether any node is.

It has the board's wiring that the nodes do not: the power rail of each
slot, the USB routing, each node's serial console, the network switch, the
fan, a temperature sensor, and the path for writing a module's storage.
Everything it does for you comes from that:

- **Power:** each node on, off or restarted, independently, and back as it
  was after a power cut.
- **Flashing:** writing an OS image onto a module, without a cable to a
  computer.
- **Consoles:** each node's serial output, kept so you can read a boot you
  did not watch.
- **USB:** which node the OTG port belongs to, and whether that node is
  the USB host or a device.
- **Network:** the switch's ports and VLANs, and the BMC's own address.
- **Cooling:** the fan, driven from the board's temperature.

You reach all of it three ways: a [web interface](/handbook/reference/bmc-firmware/web-interface/),
the [`tpi`](/handbook/reference/bmc-firmware/tpi/) command line, and
[the HTTP API](/reference/api/) underneath both. On the BMC itself there is
also a root shell, over SSH or its own serial console.

## How its storage is layered

The BMC's system is a read-only image, with a writable layer on top for
everything you change: your password, an SSH key, a network setting, a file
you copy there. Reading a file gives the top layer's copy if there is one,
the image's otherwise.

That is why a firmware update keeps your changes: it replaces the image
underneath and leaves your layer alone. It is also why a bad change can be
stepped around without losing it.

## How it updates itself

The flash holds room for two system images: the one running, and a spare.
An update is written to the spare, and the next boot tries it **on trial**.
Before the new image is kept, the board checks that its daemon answers,
that every node's switch port exists, and that it is the image that was
staged. If any check fails, it reboots into the image it had, and records
why. A bad update undoes itself, without a trip to the board
([how it decides](/features/updates-that-undo-themselves/)).

On a **2.5** the nodes keep running through all of this; the board latches
their power. On a **2.4** the BMC drives their power directly, so every BMC
reboot, an update's included, power-cycles them.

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

How to use both: [Safe mode and factory reset](/handbook/how-to/bmc-firmware/safe-mode/).

## Stock firmware, and the community firmware

Turing Machines' BMC firmware is
[open source](https://github.com/turing-machines/BMC-Firmware); its last
release, 2.1.0, was in February 2025. The community firmware is a fork of
it, maintained since: the same BMC, on a longterm kernel, with the update
trial, the consoles, the temperature-driven fan and the rest
([side by side](/reference/comparison/)). These pages describe the community
firmware, and say where the stock firmware differs. Pages that apply only
to the stock firmware are grouped under **Stock firmware (original)**.
