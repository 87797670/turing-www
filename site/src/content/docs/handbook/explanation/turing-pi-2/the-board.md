---
title: What the Turing Pi 2 is
description: "The Turing Pi 2 is four computers on one Mini ITX board, with a network switch and a management controller built in. How the parts fit together."
slug: handbook/explanation/turing-pi-2/the-board
---

![The Turing Pi 2 with four compute modules installed](../../../../../assets/handbook/3bdc626-image.png)

A small cluster usually means a stack of single-board computers, each with
its own power supply, an Ethernet cable each into a switch, and a trip to
each one when it stops answering. The Turing Pi 2 puts all of that on one
Mini ITX board.

## Four nodes

The board has four slots for compute modules -- Turing RK1, Raspberry Pi
CM4 or Nvidia Jetson -- and they can be mixed. Each module is a whole
computer: its own CPU, memory and storage, running its own operating
system. The board gives them power, a network and ports.

The ports are not shared out evenly. Each slot is wired to its own set:
only node 1 has HDMI and the GPIO header, only node 3 has the SATA ports,
only node 4 has USB 3.0 (the full list is on
[Node slots](/handbook/reference/turing-pi-2/node-slots/)). So where a
module goes matters: a node that needs disks belongs in slot 3.

## A switch

A managed gigabit switch on the board connects the four nodes to each
other and to the two Ethernet ports, so the cluster needs one cable to the
rest of the network. It is a real switch, with VLANs, not a bridge through
one of the nodes.

## A management controller

The **BMC** (baseboard management controller) is a small fifth computer
that is always on while the board has power. It does not run your
workloads; it runs the board. From it you can turn each node on and off,
flash an operating system onto a module, reach each node's serial console,
and switch the USB 2.0 port between nodes -- from a web page, a command
line tool or an API, without touching the hardware.

That is what makes the board practical to run from elsewhere: a node that
hangs can be power-cycled, and one that will not boot can be reflashed,
without anyone standing next to it. More on it:
[What the BMC does](/handbook/explanation/bmc-firmware/the-bmc/).

## What people build on it

A Kubernetes or Docker Swarm cluster to learn on or run a home lab, edge
AI with Jetson or RK1 nodes, or simply four machines in the space and power
budget of one. The [tutorials](/handbook/#tutorials) build some of these
from scratch.
