---
title: Prepare a Jetson flashing host
description: "Set up the Ubuntu 20.04 computer Nvidia's Jetson flashing tools need: on bare metal, or in a VMware Player virtual machine with USB passed through."
slug: handbook/how-to/jetson/prepare-a-flashing-host
---

Nvidia's tools for flashing an Orin module run on **Ubuntu 20.04** (for
Jetson Linux 35 / JetPack 5), on an x86-64 computer. Either install it on
a spare machine, or run it in a virtual machine that can take over a USB
device.

## On a computer

Download the
[Ubuntu 20.04 desktop ISO](https://releases.ubuntu.com/focal/ubuntu-20.04.6-desktop-amd64.iso),
write it to a USB stick (Ubuntu's guides for
[Windows](https://ubuntu.com/tutorials/create-a-usb-stick-on-windows),
[macOS](https://ubuntu.com/tutorials/create-a-usb-stick-on-macos) and
[Ubuntu](https://ubuntu.com/tutorials/create-a-usb-stick-on-ubuntu)), boot
from it and install. The minimal installation is enough.

## In VMware Player

Other virtualisation software works too, if it can hand a USB device to the
VM. VMware Player is the one this was tested with.

1. Install VMware Workstation, which replaced Workstation Player and is
   free for personal use:
   [VMware desktop hypervisors](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion).
   The steps below are as they were in Player 17.

2. **Have new USB devices connect to the VM.** Flashing disconnects and
   reconnects the module several times, and once comes back as a different
   device; without this, you must answer a dialog each time, within about
   30 seconds.

   ![VMware's USB preference](../../../../../assets/handbook/1320efa-11525700970653.png)

   ![Connecting new USB devices to the VM](../../../../../assets/handbook/c9ee40a-11525730576285.png)

3. **Create the VM:** install the OS later, guest Ubuntu, a 120 GB disk.

   ![Creating a virtual machine](../../../../../assets/handbook/3539580-11526170974365.png)

4. **Customise the hardware:** set the network adapter to **Bridged**, and
   under **Configure Adapters** tick only your main network card. Point
   the CD/DVD drive at the Ubuntu ISO.

   ![The network adapter set to Bridged](../../../../../assets/handbook/90ecba3-11526170990493.png)

   ![Only the main network card ticked](../../../../../assets/handbook/4338448-11526197980189.png)

5. **Start it** and install Ubuntu with the defaults. The minimal
   installation is enough. "Erase disk" erases only the VM's virtual disk.

## Then

On the new system, open a terminal and bring it up to date:

```shell
sudo apt update
sudo apt -y full-upgrade
sudo reboot
```

Next: [Flash a Jetson Orin](/handbook/how-to/jetson/flash-orin/).
