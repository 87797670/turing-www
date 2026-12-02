---
title: Handbook
description: 'The Turing Pi 2 and Turing Pi 1 boards and their compute modules: hardware, power, flashing an OS, the BMC, the tpi tool, and clusters on top.'
slug: handbook
tp:
  htmlTitle: The Turing Pi handbook
---

The boards themselves, and everything around them that is not this
firmware: specs and ports, installing compute modules, power, flashing an
operating system onto each kind of module, and building a Kubernetes or
Docker Swarm cluster on top.

:::note[Where this comes from]
These pages started as the documentation Turing Machines published at
docs.turingpi.com
([source](https://github.com/turing-machines/turingpi-docs), imported at
commit `6fd1246`, 2026-11-17). They are being reviewed and corrected here.
This site is not Turing Machines, and the pages describe the stock firmware
unless they say otherwise; for this fork's own install and upgrade steps,
see [the guides](/guides/).
:::

## Turing Pi 2

- [Overview](/handbook/turing-pi2-intro/) and [specs and ports](/handbook/turing-pi2-specs-and-io-ports/)
- [Supported compute modules](/handbook/turing-pi2-supported-compute-modules/)
- [Hardware installation](/handbook/turing-pi2-hardware-installation/), [power](/handbook/turing-pi2-powering-on-the-device/) and [first steps](/handbook/turing-pi2-installing-os/)
- [The BMC](/handbook/turing-pi2-bmc-intro-specs/) and [the tpi tool](/handbook/tpi-overview/)

## Compute modules

- [Turing RK1](/handbook/turing-rk1-specs-and-io-ports/)
- [Nvidia Jetson Orin NX / Nano](/handbook/nvidia-jetson-orin-nx-intro-specs/) and [Jetson Nano (B01)](/handbook/nvidia-jetson-nano-intro-specs/)
- [Raspberry Pi CM4](/handbook/raspberry-pi-cm4-intro-specs/)

## Clusters

- [Kubernetes](/handbook/how-to-plan-kubernetes-installation/)
- [Docker Swarm](/handbook/docker-swarm-cluster-plan/)

## Turing Pi 1

- [Intro and specs](/handbook/turing-pi1-intro-specs/)
