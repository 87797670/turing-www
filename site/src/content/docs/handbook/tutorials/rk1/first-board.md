---
title: A Turing Pi 2 with an RK1
description: "From parts to an SSH login: fit a Turing RK1 to a Turing Pi 2, power it up, flash Ubuntu Server through the BMC and log in to it."
slug: handbook/tutorials/rk1/first-board
---

By the end of this you will have a Turing RK1 in node 1 of a Turing Pi 2,
running Ubuntu Server, and you will be logged in to it over SSH. Everything
is done from a browser and a terminal; no cable to the module is needed.

It takes about 20 minutes of your time and an hour of waiting while the
BMC writes the image.

**You need**

- a Turing Pi 2, any revision
- a Turing RK1 with its heatsink kit
- a power supply for the board ([options](/handbook/reference/turing-pi-2/power/))
- an Ethernet cable to your network, which hands out addresses by DHCP
- a computer on the same network

## 1. Fit the heatsink

Follow [Fit the RK1 heatsink](/handbook/how-to/rk1/fit-the-heatsink/): two
thermal pads, the heatsink, four screws. The RK1 will run without it, but
throttles within minutes.

## 2. Put the RK1 in node 1

With the board unplugged, line the module's notch up with the key in the
**node 1** slot and press it straight down until the white arms click shut
over its edges.

![A module seated in its slot](../../../../../assets/handbook/4863946-image.png)

## 3. Connect and power up

Connect either Ethernet port to your network. Then plug the power in.

The nodes stay off; only the BMC starts. Give it **2 minutes** the first
time while it makes its keys.

## 4. Open the BMC

On your computer, open **https://turingpi.local/**. Accept the certificate
warning (the BMC issues its own). If the page does not load, find the BMC's
address in your router's DHCP leases, under `turingpi`, and use that
([more](/handbook/how-to/bmc-firmware/connect-to-the-bmc/)).

A new board runs Turing Machines' **stock** firmware: its interface logs
in as `root` / `turing` and opens on an **Info** page. This tutorial is
written for the **community** firmware. Install it now, following
[Upgrading from stock](/guides/upgrade-from-stock/), and come back.

On the community firmware, the BMC first asks for a new password: choose
one of twelve characters or more. It is also the BMC's SSH password. You
then see the **Dashboard**.

## 5. Download Ubuntu Server

From [firmware.turingpi.com/turing-rk1](https://firmware.turingpi.com/turing-rk1/),
download the newest **Ubuntu 22.04 Server** image. Unpack it: you need the
`.img` file inside the `.img.xz`. On Windows, 7-Zip opens it; on macOS or
Linux, `xz -d` the file.

## 6. Flash it

In the BMC, open **Flash Node** (under Nodes), choose **Node 1** and the
`.img` file, and press **Install OS**. Confirm.

Leave the page open. Writing takes about an hour, then the BMC checks what
it wrote. When it says it is done, node 1 reboots into Ubuntu by itself.

## 7. Find the RK1 on the network

Your router's list of DHCP leases now has a new device: that is the RK1.
If you cannot see the list, ask the RK1 itself, over its serial console,
which is wired to the BMC. Log in to the BMC from a terminal:

```shell
ssh root@turingpi.local
```

and open node 1's console:

```shell
picocom /dev/ttyNode1
```

Press Enter: an `ubuntu login:` prompt appears. Log in as `ubuntu` /
`ubuntu`. Ubuntu makes you choose a new password straight away. Then:

```shell
ip -4 addr show
```

Note the address on the Ethernet interface, and leave `picocom` with
Ctrl-A, Ctrl-X.

## 8. Log in over SSH

From your computer:

```shell
ssh ubuntu@192.0.2.20
```

with the address you noted, and the password you just chose. You are on
your RK1.

## Next

- Update it: `sudo apt update && sudo apt -y upgrade`.
- Fill the other three slots, the same way.
- Run it from an NVMe drive:
  [Boot the RK1 from a drive](/handbook/how-to/rk1/boot-from-a-drive/).
- Flash the next one in 10 minutes instead of 60:
  [Flash an RK1 over USB](/handbook/how-to/rk1/flash-over-usb/).
- Build something with them: [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
