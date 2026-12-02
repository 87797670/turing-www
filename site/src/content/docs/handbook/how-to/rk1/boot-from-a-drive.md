---
title: Boot the RK1 from a drive
description: "Run a Turing RK1's system from an NVMe, SATA or USB drive instead of its eMMC: flash the drive directly, or copy the running system onto it."
slug: handbook/how-to/rk1/boot-from-a-drive
---

**The eMMC still needs an image.** The bootloader always starts from the
eMMC, then hands over to the drive, so
[flash the eMMC](/handbook/how-to/bmc-firmware/flash-a-node/) first even
if the system will run from a drive. The drive then wins: the RK1 boots
NVMe, then SATA, then USB, then eMMC.

## Which drives, in which slot

| Drive | Where |
|---|---|
| **NVMe** | the M.2 slot of the node the RK1 is in; every node has one |
| **SATA** | node 3's SATA ports, or a PCIe SATA controller in node 1 or 2's Mini PCIe slot (ASM106x-based ones work) |
| **USB** | node 4's blue USB 3.0 ports, or a PCIe USB controller in node 1 or 2's Mini PCIe slot (Renesas D720201 and D720202 based should work) |

## If you can plug the drive into a computer

Write the image to it there, then fit it to the board.

- **Any OS:** in [balenaEtcher](https://etcher.balena.io/), choose the
  image, the drive, and **Flash**. Check twice that it is the right drive.

  ![balenaEtcher with an image and a drive chosen](../../../../../assets/handbook/016bcf4-image.png)

- **Linux or macOS:** run `lsblk`, connect the drive, run `lsblk` again;
  the new disk is the drive. Use the disk (`sde`), not a partition
  (`sde1`).

  ![lsblk before and after the drive is connected](../../../../../assets/handbook/209ca19-image.png)

  ```shell
  sudo dd if=/path/to/ubuntu.img of=/dev/sde bs=1M
  ```

## If you cannot

Copy the system the RK1 is running from its eMMC onto the drive, from the
RK1 itself. Find the drive with `lsblk`, then:

```shell
sudo ubuntu-rockchip-install /dev/nvme0n1   # an NVMe drive
sudo ubuntu-rockchip-install /dev/sda       # a SATA drive
```

Reboot when it finishes; the RK1 comes up from the drive.

![ubuntu-rockchip-install copying the system to a drive](../../../../../assets/handbook/e70a822-image.png)

## Keep room for a data partition

`ubuntu-rockchip-install` makes the system partition fill the whole drive.
To keep the rest of a large drive for data, make it smaller before you
run it, then add a partition in the space left.

1. In `/usr/bin/ubuntu-rockchip-install` (`sudo vi`), find the `mkpart`
   line that creates partition 2, which ends at `100%`, and give it a
   smaller end: `4%` of a 1 TB drive is about 40 GB.
2. Run it as above:

   ```shell
   sudo ubuntu-rockchip-install /dev/nvme0n1
   ```

3. Add partition 3 in the free space with `sudo fdisk /dev/nvme0n1`
   (`n`, accept the defaults, `w`), and format and mount it as you like.
4. Reboot from the drive.

An `apt upgrade` can replace the script and undo the edit; check it before
you use it again.

## Refresh the drive from the eMMC

To start the drive's system again from the eMMC's -- after breaking it, or
to roll back -- keep the eMMC's system as a clean, updated install, and copy
it over again:

1. Boot from the eMMC: [Boot an RK1 from its eMMC](/handbook/how-to/rk1/boot-from-emmc/).
2. Back up anything on a data partition first: this rebuilds the drive.
   Delete all its partitions with `sudo fdisk /dev/nvme0n1` (`d` for each,
   then `w`).
3. Copy the system over:

   ```shell
   sudo ubuntu-rockchip-install /dev/nvme0n1
   ```

4. Add the data partition again if you use one, as above, and reboot.
