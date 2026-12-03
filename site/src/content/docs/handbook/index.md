---
title: Docs overview
description: 'The Turing Pi boards, the community BMC firmware and the compute modules: specs, flashing, the BMC, clusters. Carried on from docs.turingpi.com.'
slug: handbook
tp:
  htmlTitle: The Turing Pi handbook
---

The documentation for the Turing Pi 2 and Turing Pi 1, the community
firmware that runs the Turing Pi 2's BMC, the Turing RK1, Raspberry Pi CM4
and Nvidia Jetson modules that go in the boards, and the clusters people
build on top.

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
then by subject. Pick the kind by what you need right now:

- **[Explanation](#explanation)** is the background: what the parts are,
  and why things are done the way they are. Start here to understand the
  board.
- **[Reference](#reference)** describes the hardware, the firmware and the
  tools, to look things up in.
- **[How-to guides](#how-to-guides)** solve one problem you already have.
- **[Tutorials](#tutorials)** take you from nothing to something working,
  one step at a time: first a module up and running, then something to
  build with it. Start here if you are new and want to get going.

Within each kind, the subjects are the **Turing Pi 2** board, its **BMC
firmware**, each **module**, and **clusters**. Pages that apply only to
Turing Machines' original firmware are kept apart, under **Stock firmware
(original)**.

:::note[Two things to know first]
**Board revision.** The Turing Pi 2 came in two generations: the **2.4**
(including the Kickstarter editions) and the **2.5**. Some steps differ, and
pages say so where they do:
[Board revisions](/handbook/reference/turing-pi-2/board-revisions/).

**Firmware.** Pages about the BMC are written for the **community
firmware**, v2.57.0, and say where the stock firmware differs. What changes
with each release, and how the documentation keeps up:
[The community firmware](/guides/).
:::

The BMC pages were checked against the community firmware's source for
v2.57.0. The module and cluster pages have been rewritten, not re-tested:
the commands and steps are the original's, corrected where they were
plainly wrong, and pages say which versions they were written for.

<div class="tp-kinds">

### Explanation

| | |
|---|---|
| **Turing Pi 2** | [What the Turing Pi 2 is](/handbook/explanation/turing-pi-2/the-board/) |
| **BMC firmware** | [What the BMC does](/handbook/explanation/bmc-firmware/the-bmc/) · [should it face the internet?](/guides/facing-the-internet/) · [why the community firmware exists](/about/) |
| **Turing RK1** | [How the RK1 boots](/handbook/explanation/rk1/how-it-boots/) |
| **Clusters** | [Planning a Kubernetes cluster](/handbook/explanation/clusters/kubernetes/) · [planning a Docker Swarm cluster](/handbook/explanation/clusters/docker-swarm/) |

### Reference

| | |
|---|---|
| **Turing Pi 2** | [Specs](/handbook/reference/turing-pi-2/specs/) · [board revisions](/handbook/reference/turing-pi-2/board-revisions/) · [node slots](/handbook/reference/turing-pi-2/node-slots/) · [headers and buttons](/handbook/reference/turing-pi-2/headers-and-buttons/) · [power](/handbook/reference/turing-pi-2/power/) · [case and cooling](/handbook/reference/turing-pi-2/case-and-cooling/) · [compute modules](/handbook/reference/turing-pi-2/compute-modules/) · [BMC hardware](/handbook/reference/turing-pi-2/bmc/) |
| **BMC firmware** | [The web interface](/handbook/reference/bmc-firmware/web-interface/) · [tpi](/handbook/reference/bmc-firmware/tpi/) · [the API](/reference/api/) · [metrics](/reference/metrics/) · [stock and community, side by side](/reference/comparison/) · [what is and isn't fixed](/reference/known-faults/) · [changelogs](/changelog/) |
| **Turing RK1** | [Specs](/handbook/reference/rk1/specs/) · [OS images](/handbook/reference/rk1/os-images/) |
| **Raspberry Pi CM4** | [Specs](/handbook/reference/cm4/specs/) |
| **Nvidia Jetson** | [Orin NX and Orin Nano](/handbook/reference/jetson/orin-nx-and-nano/) · [Nano](/handbook/reference/jetson/nano/) |
| **Turing Pi 1** | [Specs](/handbook/reference/turing-pi-1/specs/) · [management bus](/handbook/reference/turing-pi-1/management-bus/) |
| **Stock firmware (original)** | [The stock web interface](/handbook/reference/stock-firmware/web-interface/) · [the stock API](/handbook/reference/stock-firmware/api/) |

### How-to guides

| | |
|---|---|
| **Turing Pi 2** | [Insert a module](/handbook/how-to/turing-pi-2/install-a-module/) · [the BMC's serial console](/handbook/how-to/turing-pi-2/serial-console/) · [set the MAC address](/handbook/how-to/turing-pi-2/set-the-mac-address/) |
| **BMC firmware** | [Install it](/guides/install/) · [upgrade from stock](/guides/upgrade-from-stock/) · [connect to the BMC](/handbook/how-to/bmc-firmware/connect-to-the-bmc/) · [flash a node](/handbook/how-to/bmc-firmware/flash-a-node/) · [a node's console](/handbook/how-to/bmc-firmware/node-console/) · [a fixed address](/handbook/how-to/bmc-firmware/set-a-fixed-address/) · [your own certificate](/guides/your-own-certificate/) · [monitor it](/guides/monitor-it/) · [recover a bad flash](/guides/recover-a-bad-flash/) · [and more](/guides/) |
| **Turing RK1** | [Fit the heatsink](/handbook/how-to/rk1/fit-the-heatsink/) · [flash over USB](/handbook/how-to/rk1/flash-over-usb/) · [boot from a drive](/handbook/how-to/rk1/boot-from-a-drive/) · [or from its eMMC](/handbook/how-to/rk1/boot-from-emmc/) · [use the NPU](/handbook/how-to/rk1/use-the-npu/) |
| **Raspberry Pi CM4** | [Fit the adapter](/handbook/how-to/cm4/fit-the-adapter/) · [flash over USB](/handbook/how-to/cm4/flash-over-usb/) |
| **Nvidia Jetson** | [Fit a heatsink](/handbook/how-to/jetson/fit-a-heatsink/) · [flash an Orin](/handbook/how-to/jetson/flash-orin/) · [set up JetPack](/handbook/how-to/jetson/set-up-jetpack/) · [flash a Nano](/handbook/how-to/jetson/flash-nano/) |
| **Turing Pi 1** | [Flash a module](/handbook/how-to/turing-pi-1/flash-a-module/) · [use the management bus](/handbook/how-to/turing-pi-1/use-the-management-bus/) |
| **Clusters** | [Longhorn storage](/handbook/how-to/clusters/longhorn/) · [move K3s storage](/handbook/how-to/clusters/move-k3s-storage/) |
| **Stock firmware (original)** | [Upgrade it](/handbook/how-to/stock-firmware/upgrade/) · [run it from an SD card](/handbook/how-to/stock-firmware/run-from-sd/) · [replace its certificate](/handbook/how-to/stock-firmware/replace-the-certificate/) |

### Tutorials

**Get started** -- one per module, from parts to logged in:
[Turing RK1](/handbook/tutorials/rk1/first-board/) ·
[Raspberry Pi CM4](/handbook/tutorials/cm4/first-board/) ·
[Jetson Orin](/handbook/tutorials/jetson/first-board/)

**Build a cluster** -- on whichever modules you have:

- [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/), in six parts, plus an optional Jetson GPU node
- [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/), in four parts

</div>
