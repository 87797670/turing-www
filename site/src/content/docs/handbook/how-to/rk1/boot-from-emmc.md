---
title: Boot an RK1 from its eMMC
description: "Start a Turing RK1 from the system on its eMMC when the one on its NVMe drive will not boot, by stopping U-Boot from the BMC."
slug: handbook/how-to/rk1/boot-from-emmc
---

An RK1 with a system on both its NVMe drive and its eMMC boots from the
NVMe ([why](/handbook/explanation/rk1/how-it-boots/#from-u-boot-to-the-system)).
If the NVMe system is broken -- a damaged partition, a bad update -- start
the eMMC one instead, for one boot, from the BMC. No change is saved.

1. Log in to the BMC and open the node's
   [serial console](/handbook/how-to/turing-pi-2/node-console/):

   ```shell
   ssh root@turingpi.local
   picocom -b 115200 /dev/ttyS1
   ```

   (`/dev/ttyS1` is node 1 on BMC firmware 2.1 and newer.)

2. Restart the node, from a second session on the BMC:

   ```shell
   tpi power reset -n 1
   ```

3. When U-Boot offers to stop, press any key. At its prompt:

   ```text
   setenv boot_targets "mmc0"; boot
   ```

   The node boots the eMMC's system. From there you can repair the NVMe
   one, or write a fresh copy to it
   ([Boot the RK1 from a drive](/handbook/how-to/rk1/boot-from-a-drive/#refresh-the-drive-from-the-emmc)).

The next normal boot goes back to the NVMe.
