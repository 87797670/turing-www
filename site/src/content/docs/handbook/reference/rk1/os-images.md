---
title: RK1 OS images
description: "The Ubuntu images for the Turing RK1: which exist, where to download them, their default logins, known limitations, and the boot order."
slug: handbook/reference/rk1/os-images
---

## Images

All three are Ubuntu 22.04 LTS.

| Image | Kernel | Login |
|---|---|---|
| **Server** | Rockchip BSP Linux 5.10 | `ubuntu` / `ubuntu`, changed at first login |
| **Desktop** | Rockchip BSP Linux 5.10 | set up on first boot, at the screen ([how](/handbook/how-to/rk1/finish-the-desktop-setup/)) |
| **Server, mainline kernel** | mainline | experimental, work in progress |

The BSP images are the stable ones.

## Where to get them

- **[firmware.turingpi.com/turing-rk1](https://firmware.turingpi.com/turing-rk1/)**
  is Turing Machines' download, and has the newest official build.
- They are built from Joshua Riek's
  [ubuntu-rockchip](https://github.com/Joshua-Riek/ubuntu-rockchip). His
  own releases also run on the RK1, but may add or lack features compared
  with the official ones.

## Flashing time

| | Through the BMC | Over USB |
|---|---|---|
| Server image | about 60 minutes | about 10 minutes |
| Desktop image | about 90 minutes | about 15 minutes |

How: [through the BMC](/handbook/how-to/bmc-firmware/flash-a-node/) or
[over USB](/handbook/how-to/rk1/flash-over-usb/).

## Boot order

U-Boot on the RK1 tries these in order, and boots the first that holds a
system:

```text
boot_targets=mmc1 nvme scsi usb mmc0 pxe dhcp spi
```

That is: SD, NVMe, SATA, USB, the **eMMC**, then the network. A system on
a drive therefore wins over the eMMC's; to boot the eMMC's once anyway, see
[Boot an RK1 from its eMMC](/handbook/how-to/rk1/boot-from-emmc/).

U-Boot itself always runs from the **eMMC**, even when the system is on a
drive, so the eMMC must hold an image even when you run from a drive
([why](/handbook/explanation/rk1/how-it-boots/)).

## GPU acceleration

The RK3588's GPU is a Mali-G610. Mainline Linux drives it with `panthor`
(Linux 6.10 and newer, with Mesa 24.1 or newer); `panfrost` does not cover
this GPU. The BSP-kernel images have relied on *panfork*, a separate
userspace fork of Mesa, for acceleration.

## Known limitations

- **USB ports on a Jetson carrier board** do not work in the images as
  shipped. Update the system (`sudo apt update && sudo apt -y upgrade`) and
  reboot.
- **DSI** (the display connector) is not supported.
- **HDMI on a 2.4 Turing Pi 2** offers 1080p to every monitor; the
  monitor's own modes are not read.
- **The first 100 RK1s**, shipped before the module was announced, may
  have no HDMI picture on some monitors on a Jetson carrier board. On the
  Turing Pi 2 it works. Two solder bridges fix it on the module.
- **The CPU governor** is set to `performance`: full clock all the time.
  On a desktop this avoids lag; elsewhere `ondemand` runs cooler
  ([Change the CPU governor](/handbook/how-to/rk1/set-the-cpu-governor/)).
