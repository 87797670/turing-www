---
title: A Turing Pi 2 with a Jetson Orin
description: "From parts to an SSH login: fit a Jetson Orin NX or Orin Nano with an NVMe drive to a Turing Pi 2, flash Jetson Linux onto it and log in."
slug: handbook/tutorials/jetson/first-board
---

By the end of this you will have a Jetson Orin NX or Orin Nano in node 2 of
a Turing Pi 2, running Jetson Linux from an NVMe drive, and you will be
logged in to it over SSH.

This is the longest of the getting-started tutorials: Nvidia's tools run
only on an Ubuntu computer, and a Jetson cannot be flashed through the
BMC. Allow an afternoon, most of it preparing that computer once.

**You need**

- a Turing Pi 2, and to know whether it is a **2.4** or a **2.5**
  ([the difference](/handbook/reference/turing-pi-2/board-revisions/))
- a Jetson Orin NX or Orin Nano, and a heatsink for it
- an M.2 NVMe drive: the Orin modules have no storage of their own
- a power supply for the board, and an Ethernet cable to your network
- an x86-64 computer that can run Ubuntu 20.04, directly or in a VM
- a plain USB data cable: **A to A** for a 2.4, **A to C** for a 2.5

## 1. Fit the heatsink

Follow [Fit a heatsink to a Jetson Orin](/handbook/how-to/jetson/fit-a-heatsink/).
The module throttles quickly without one, even while flashing.

## 2. Fit the drive and the module

With the board unplugged:

1. Put the NVMe drive in **M.2 slot 2**, on the back of the board. Each
   node has its own M.2 slot; slot 2 belongs to node 2.
2. Put the Orin in the **node 2** slot: line up the notch, press straight
   down until the white arms click.

Node 2, not node 1, because flashing over USB fails in node 1 on some
2.4 boards; on a 2.5 either works. You can move the module and its drive later.

Connect Ethernet and power. Only the BMC starts. A new board runs Turing
Machines' stock firmware; this tutorial is written for the community
firmware, so install it now
([Upgrading from stock](/guides/upgrade-from-stock/)).

## 3. Prepare the flashing computer

Set up Ubuntu 20.04, on a spare machine or in VMware, as in
[Prepare a Jetson flashing host](/handbook/how-to/jetson/prepare-a-flashing-host/).
In a VM, make new USB devices connect to it automatically: flashing
reconnects the module several times.

## 4. Flash it

Follow [Flash a Jetson Orin](/handbook/how-to/jetson/flash-orin/), with
these choices:

- in step 1, **do** create the user, with host name `orin1`: then no
  monitor or keyboard is needed
- in steps 2 and 3, node **2**, and the NVMe command
  (`--external-device nvme0n1p1`)

The flash takes 15 to 30 minutes after the preparation.

## 5. Log in

When the flasher has finished, step 4 of that page puts the node back to
normal and restarts it. Give it a minute, then from your computer:

```shell
ssh YOUR-USER@orin1.local
```

If the name does not answer, look up `orin1` in your router's DHCP leases
and use its address. You are on your Orin.

## Next

- Install CUDA and the rest, and choose its power mode:
  [Set up JetPack](/handbook/how-to/jetson/set-up-jetpack/).
- Make it the GPU node of a cluster:
  [Add a Jetson GPU node](/handbook/tutorials/clusters/kubernetes/gpu-node/).
