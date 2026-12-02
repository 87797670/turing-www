---
title: Compute modules
description: "Every compute module the Turing Pi 2 takes, what each needs to fit, and where to find its own specs and setup."
slug: handbook/reference/turing-pi-2/compute-modules
---

The four slots are 260-pin SO-DIMM sockets, and any slot takes any
supported module. Modules from different makers can share a board.

| Module | Maker | Notes |
|---|---|---|
| [Turing RK1](/handbook/reference/rk1/specs/) | Turing Machines | |
| [Raspberry Pi CM4](/handbook/reference/cm4/specs/) | Raspberry Pi | needs the [CM4 adapter](https://turingpi.com/product/cm4-adapter/); no NVMe |
| [Jetson Orin NX](/handbook/reference/jetson/orin-nx-and-nano/) | Nvidia | |
| [Jetson Orin Nano](/handbook/reference/jetson/orin-nx-and-nano/) | Nvidia | including the Orin Nano Super |
| Jetson Xavier NX | Nvidia | |
| Jetson TX2 NX | Nvidia | |
| [Jetson Nano](/handbook/reference/jetson/nano/) | Nvidia | B01 only; the A02 does not work |

What each module can reach from each slot is on
[Node slots](/handbook/reference/turing-pi-2/node-slots/).
