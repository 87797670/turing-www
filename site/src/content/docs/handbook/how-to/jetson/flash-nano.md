---
title: Flash a Jetson Nano
description: "Flash the original Jetson Nano (B01) in a Turing Pi 2 with Nvidia's SDK Manager, from Ubuntu 18.04 on a computer, a live USB stick or WSL."
slug: handbook/how-to/jetson/flash-nano
---

The original Jetson Nano is flashed with Nvidia's
[SDK Manager](https://docs.nvidia.com/sdk-manager/download-run-sdkm/index.html),
which supports it only from **Ubuntu 18.04**. Anything else -- a newer
Ubuntu, a VirtualBox VM -- tends to fail part-way. The options that work:

- a computer running Ubuntu 18.04, or booted from an
  [Ubuntu 18.04.6](https://releases.ubuntu.com/18.04/) live USB stick;
- on Windows, Ubuntu 18.04 in
  [WSL](https://learn.microsoft.com/en-us/windows/wsl/), following
  Nvidia's [flashing from WSL](https://docs.nvidia.com/sdk-manager/wsl-systems/index.html)
  and with [usbipd-win](https://learn.microsoft.com/en-us/windows/wsl/connect-usb#install-the-usbipd-win-project)
  to give WSL the USB device.

## 1. Put the Nano in recovery mode

With the Nano in node 2 and the node **off**, on the BMC:

```shell
tpi usb flash -n 2
tpi power on -n 2
```

Connect the board's USB OTG port to the Ubuntu machine: the white USB-A
port on a **2.4** board, the USB-C port on a **2.5**
([Board revisions](/handbook/reference/turing-pi-2/board-revisions/)).

## 2. Flash with SDK Manager

Start SDK Manager and log in. It detects the module:

![SDK Manager detecting the Jetson Nano](../../../../../assets/handbook/9cd3785-image.png)

Carry on as Nvidia's documentation describes: choose the JetPack release,
accept the components, and flash.

![Choosing the components](../../../../../assets/handbook/db248d3-image.png)

![Flashing](../../../../../assets/handbook/1160baf-image.png)

When it finishes, set the node's USB mode back and restart it:

```shell
tpi usb host -n 2
tpi power off -n 2
tpi power on -n 2
```
