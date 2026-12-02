---
title: Handbook
description: 'The Turing Pi boards and their compute modules: build a cluster, flash an OS, wire up the BMC, and look up specs. Carried on from docs.turingpi.com.'
slug: handbook
tp:
  htmlTitle: The Turing Pi handbook
---

The boards themselves, and everything around them that is not this
firmware: the Turing Pi 2 and Turing Pi 1, the compute modules that go in
them, and the clusters people build on top.

## Where this comes from

This handbook is a copy of the documentation Turing Machines publish at
**[docs.turingpi.com](https://docs.turingpi.com/docs/turing-pi2-intro)**
([source](https://github.com/turing-machines/turingpi-docs), taken at commit
`6fd1246`, 2026-11-17). They wrote it, the boards are theirs, and the
original is still there to read. Everything here started as their work.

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
hand it back. This handbook goes with it: every correction made here is in
a public repository, ready to return to theirs.

## How it is organised

The pages are being sorted into
[the four kinds of documentation](https://docs.divio.com/documentation-system/),
because each kind answers a different need:

- **[Tutorials](#tutorials)** take you through building something from
  start to finish: a board with its modules in, a Kubernetes or Docker
  Swarm cluster.
- **[How-to guides](#how-to-guides)** solve one problem you already have:
  flash an OS onto a module, or reach the BMC's console.
- **[Reference](#reference)** describes the hardware and tools: specs,
  ports, the BMC's interface and API, `tpi`.
- **[Explanation](#explanation)** is the background: what the board is,
  and why a cluster is laid out the way it is.

Most pages are still as they were imported, and some mix these kinds. The
pages about the BMC firmware describe **stock** firmware. For this fork,
see [the guides](/guides/) and the [reference](/reference/comparison/).

### Tutorials

- Your first Turing Pi 2: [install the modules](/handbook/turing-pi2-hardware-installation/), [power it on](/handbook/turing-pi2-powering-on-the-device/), [first steps](/handbook/turing-pi2-installing-os/)
- [A Kubernetes cluster](/handbook/how-to-plan-kubernetes-installation/), in nine parts
- [A Docker Swarm cluster](/handbook/docker-swarm-cluster-plan/), in six parts

### How-to guides

- Flash an OS: [Turing RK1](/handbook/turing-rk1-flashing-os/), [Raspberry Pi CM4](/handbook/raspberry-pi-cm4-flashing-os/), [Jetson Orin NX / Nano](/handbook/orin-nxnano-flashing-os/), [Jetson Nano](/handbook/nvidia-jetson-nano-flashing-os/), [Turing Pi 1](/handbook/turing-pi1-flashing-compute-modules/)
- [Connect to the BMC](/handbook/turing-pi2-bmc-how-to-get-started/), and its serial console from [Windows](/handbook/windows-usb-to-ttl/), [macOS](/handbook/macos-usb-to-ttl/) or [Linux](/handbook/turing-pi2-bmc-linux-usb-to-ttl/)
- [Use a node's UART](/handbook/tpi-uart/), [reach a node's filesystem](/handbook/tpi-accessing-nodes-filesystems/), [power nodes on at startup](/handbook/turing-pi2-automating-node-and-usb-settings/)
- [Upgrade the stock BMC firmware](/handbook/turing-pi2-bmc-firmware-upgrade/)

### Reference

- [Turing Pi 2 specs and ports](/handbook/turing-pi2-specs-and-io-ports/), [supported compute modules](/handbook/turing-pi2-supported-compute-modules/)
- Modules: [Turing RK1](/handbook/turing-rk1-specs-and-io-ports/), [Jetson Orin NX / Nano](/handbook/nvidia-jetson-orin-nx-intro-specs/), [Jetson Nano](/handbook/nvidia-jetson-nano-intro-specs/), [Raspberry Pi CM4](/handbook/raspberry-pi-cm4-intro-specs/)
- The stock BMC: [its interface](/handbook/turing-pi2-bmc-ui/), [its API](/handbook/turing-pi2-bmc-api/); and [`tpi`](/handbook/tpi-usage/)
- [Turing Pi 1](/handbook/turing-pi1-intro-specs/)

### Explanation

- [What the Turing Pi 2 is](/handbook/turing-pi2-intro/)
- [What the BMC does](/handbook/turing-pi2-bmc-intro-specs/)
- [How the BMC boots, and its safe and recovery modes](/handbook/turing-pi2-bmc-failsafe-boot/)
