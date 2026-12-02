---
title: Flash a Turing Pi 1 module
description: "Write an OS onto a Raspberry Pi compute module's eMMC in a Turing Pi 1, through the master node's micro USB port with rpiboot."
slug: handbook/how-to/turing-pi-1/flash-a-module
---

Modules are flashed in the **master node** (node 1) slot, over its micro
USB port: `rpiboot` makes the module's eMMC appear on your computer as a
disk. A module without eMMC boots from an SD card instead, which you write
in a card reader.

## 1. Flash mode

Move the jumper by the master node to **flash**, put the module in the
master slot, and connect the micro USB port to your computer. Use a short
cable straight into the computer, not a hub: a weak cable is the usual
cause of failures here.

![The flash-mode jumper and micro USB port](../../../../../assets/handbook/b643330-image.png)

## 2. Run rpiboot

Build `rpiboot` from [raspberrypi/usbboot](https://github.com/raspberrypi/usbboot)
(it needs `libusb`; on macOS, `brew install libusb`):

```shell
git clone --depth=1 https://github.com/raspberrypi/usbboot
cd usbboot
make
sudo ./rpiboot
```

Power the board on. `rpiboot` finds the module and finishes:

```text
Waiting for BCM2835/6/7/2711...
Sending bootcode.bin
...
Second stage boot server done
```

The eMMC appears as a disk. macOS may say it cannot read it; choose
**Ignore**.

![macOS's unreadable disk dialog](../../../../../assets/handbook/8f2f645-image.png)

## 3. Write the image

Raspberry Pi Imager or balenaEtcher write it as they would an SD card. Or,
on macOS, find the disk with `diskutil list` (an external, physical disk
of the eMMC's size), then:

```shell
diskutil unmountDisk /dev/disk2
sudo dd bs=1m if=your-image.img of=/dev/rdisk2
```

`pv your-image.img | sudo dd bs=1m of=/dev/rdisk2` shows progress
(`brew install pv`).

Set up SSH in the image before you boot it -- Raspberry Pi Imager's
settings do this -- so you never need a keyboard on the node.

## 4. Boot it

1. Unplug power and the USB cable.
2. Move the jumper back to **boot**.
3. Power the board on.
