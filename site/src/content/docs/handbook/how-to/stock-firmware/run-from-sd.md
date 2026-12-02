---
title: Run the stock BMC from an SD card
description: "Boot the Turing Pi 2's BMC from stock firmware on an SD card, leaving its own flash untouched, and how to upgrade it there."
slug: handbook/how-to/stock-firmware/run-from-sd
---

This page is about the **stock** firmware's SD card image. The community
firmware's card works differently: [Install](/guides/install/).

The stock firmware's SD card image normally installs itself onto the BMC.
With one file renamed, it runs from the card instead and leaves the BMC's
flash as it was: a way to try a version, or to run one without committing
to it.

1. **Write the card** with the firmware's `.img`, as for
   [an upgrade from 1.x](/handbook/how-to/stock-firmware/upgrade/).
   It ends up with two partitions.

2. **Rename `install.txt`** on the first partition, to anything else, for
   example `no-install.txt`.

   - **Windows** shows the partition as a new drive as soon as the card is
     written; rename the file there.

     ![The card's first partition on Windows](../../../../../assets/handbook/cdf9a58-image.png)

   - **Linux or macOS:** find the partition (`sde1`, from `lsblk`), then:

     ```shell
     sudo mkdir -p /mnt/sdcard
     sudo mount /dev/sde1 /mnt/sdcard
     sudo mv /mnt/sdcard/install.txt /mnt/sdcard/no-install.txt
     sudo umount /mnt/sdcard
     ```

3. **Boot from it:** put the card in the board and power on.

Renaming the file back makes the card install itself onto the BMC at the
next boot, with any changes you made while running from it.

## Upgrading it

The web interface's upgrade does not work for a BMC running from a card.
This does, with the `.tpu` file from
[firmware.turingpi.com](https://firmware.turingpi.com/turing-pi2/):

```shell
ssh root@turingpi.local dd of=/dev/mmcblk0p2 < tp2-ota-v2.x.x.tpu
```

Reboot straight after. The BMC may crash during the write, since the file
system it overwrites is still mounted.
