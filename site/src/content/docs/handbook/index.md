---
title: Handbook
description: 'The Turing Pi boards and their compute modules: build a cluster, flash an OS, wire up the BMC, and look up specs. Carried on from docs.turingpi.com.'
slug: handbook
tp:
  htmlTitle: The Turing Pi handbook
---

The boards themselves, and everything around them that is not this
firmware: the Turing Pi 2 and Turing Pi 1, the Turing RK1, Raspberry Pi CM4
and Nvidia Jetson modules that go in them, and the clusters people build
on top.

## Where this comes from

This handbook began as the documentation Turing Machines publish at
**[docs.turingpi.com](https://docs.turingpi.com/docs/turing-pi2-intro)**
([source](https://github.com/turing-machines/turingpi-docs), taken at commit
`6fd1246`, 2026-11-17). On 2026-12-02 every page of that copy was
compared with the live site, which ReadMe serves, and the text is the
same. They wrote it, the boards are theirs, and the
original is still there to read. Every page here started as their work; it
has since been rewritten and reorganised, and errors found along the way
corrected.

## Why it is carried on here

turingpi.xyz exists to fill the gaps the stock firmware leaves. Turing
Machines are not developing it any further, so the fixes and improvements
happen here instead. The documentation is in the same state: it describes
the firmware as it shipped, and nobody is correcting it as the boards and
modules change. This copy is where those corrections go, next to the
firmware they describe.

## If Turing Machines pick it back up

If Turing Machines decide to merge this work into the stock firmware, or
open their own project to the community, turingpi.xyz will step aside and
hand it back. This handbook goes with it: every change made here is in a
public repository, ready to return to theirs.

## How it is organised

By [the four kinds of documentation](https://docs.divio.com/documentation-system/),
then by hardware. Pick the kind by what you need right now:

- **[Tutorials](#tutorials)** take you from nothing to something working,
  one step at a time: first a module up and running, then something to
  build with it. Start here if you are new.
- **[How-to guides](#how-to-guides)** solve one problem you already have.
- **[Reference](#reference)** describes the hardware and tools, to look
  things up in.
- **[Explanation](#explanation)** is the background: what the parts are,
  and why things are done the way they are.

:::note[Two things to know first]
**Board revision.** The Turing Pi 2 came in two generations: the **2.4**
(including the Kickstarter editions) and the **2.5**. Some steps differ, and
pages say so where they do:
[Board revisions](/handbook/reference/turing-pi-2/board-revisions/).

**Stock firmware.** Pages about the BMC describe Turing Machines' stock
firmware unless they say otherwise. For this site's firmware, see
[the guides](/guides/) and [reference](/reference/comparison/).
:::

The pages have been rewritten, not re-tested: the commands and steps are
the original's, corrected where they were plainly wrong, and pages say
which versions they were written for.

### Tutorials

**Get started** -- one per module, from parts to logged in:
[Turing RK1](/handbook/tutorials/rk1/first-board/) ·
[Raspberry Pi CM4](/handbook/tutorials/cm4/first-board/) ·
[Jetson Orin](/handbook/tutorials/jetson/first-board/)

**Build a cluster** -- on whichever modules you have:

- [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/), in six parts, plus an optional Jetson GPU node
- [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/), in four parts

### How-to guides

| | |
|---|---|
| **Turing Pi 2** | [Insert a module](/handbook/how-to/turing-pi-2/install-a-module/) · [connect to the BMC](/handbook/how-to/turing-pi-2/connect-to-the-bmc/) · [its serial console](/handbook/how-to/turing-pi-2/serial-console/) · [flash a node from the BMC](/handbook/how-to/turing-pi-2/flash-a-node/) · [a node's console](/handbook/how-to/turing-pi-2/node-console/) · [upgrade the stock firmware](/handbook/how-to/turing-pi-2/upgrade-stock-firmware/) · [and more](/handbook/how-to/turing-pi-2/power-nodes-at-startup/) |
| **Turing RK1** | [Fit the heatsink](/handbook/how-to/rk1/fit-the-heatsink/) · [flash over USB](/handbook/how-to/rk1/flash-over-usb/) · [boot from a drive](/handbook/how-to/rk1/boot-from-a-drive/) · [or from its eMMC](/handbook/how-to/rk1/boot-from-emmc/) · [use the NPU](/handbook/how-to/rk1/use-the-npu/) |
| **Raspberry Pi CM4** | [Fit the adapter](/handbook/how-to/cm4/fit-the-adapter/) · [flash over USB](/handbook/how-to/cm4/flash-over-usb/) |
| **Nvidia Jetson** | [Fit a heatsink](/handbook/how-to/jetson/fit-a-heatsink/) · [flash an Orin](/handbook/how-to/jetson/flash-orin/) · [set up JetPack](/handbook/how-to/jetson/set-up-jetpack/) · [flash a Nano](/handbook/how-to/jetson/flash-nano/) |
| **Turing Pi 1** | [Flash a module](/handbook/how-to/turing-pi-1/flash-a-module/) · [use the management bus](/handbook/how-to/turing-pi-1/use-the-management-bus/) |
| **Clusters** | [Longhorn storage](/handbook/how-to/clusters/longhorn/) · [move K3s storage](/handbook/how-to/clusters/move-k3s-storage/) |

### Reference

| | |
|---|---|
| **Turing Pi 2** | [Specs](/handbook/reference/turing-pi-2/specs/) · [board revisions](/handbook/reference/turing-pi-2/board-revisions/) · [node slots](/handbook/reference/turing-pi-2/node-slots/) · [headers and buttons](/handbook/reference/turing-pi-2/headers-and-buttons/) · [the BMC](/handbook/reference/turing-pi-2/bmc/) · [tpi](/handbook/reference/turing-pi-2/tpi/) · [the stock API](/handbook/reference/turing-pi-2/stock-api/) |
| **Turing RK1** | [Specs](/handbook/reference/rk1/specs/) · [OS images](/handbook/reference/rk1/os-images/) |
| **Raspberry Pi CM4** | [Specs](/handbook/reference/cm4/specs/) |
| **Nvidia Jetson** | [Orin NX and Orin Nano](/handbook/reference/jetson/orin-nx-and-nano/) · [Nano](/handbook/reference/jetson/nano/) |
| **Turing Pi 1** | [Specs](/handbook/reference/turing-pi-1/specs/) · [management bus](/handbook/reference/turing-pi-1/management-bus/) |

### Explanation

| | |
|---|---|
| **Turing Pi 2** | [What the Turing Pi 2 is](/handbook/explanation/turing-pi-2/the-board/) · [what the BMC does](/handbook/explanation/turing-pi-2/the-bmc/) |
| **Turing RK1** | [How the RK1 boots](/handbook/explanation/rk1/how-it-boots/) |
| **Clusters** | [Planning a Kubernetes cluster](/handbook/explanation/clusters/kubernetes/) · [planning a Docker Swarm cluster](/handbook/explanation/clusters/docker-swarm/) |
