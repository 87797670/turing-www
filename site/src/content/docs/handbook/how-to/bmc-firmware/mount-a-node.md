---
title: Mount a node's storage on the BMC
description: "Read and edit a Turing Pi 2 node's files from the BMC, without booting it, by restarting the node as a USB drive with tpi."
slug: handbook/how-to/bmc-firmware/mount-a-node
---

The BMC can restart a node as a USB mass storage device, which it then
mounts like any USB drive. Useful to fix a node that no longer boots, or to
edit a freshly flashed image (`config.txt`, `dietpi.txt`, an SSH key)
before its first boot.

On the BMC (`ssh root@turingpi.local`):

1. Restart node 1 as a drive:

   ```shell
   tpi advanced msd -n 1
   ```

   It prints `ok`. Give it about 10 seconds.

2. Mount the partition you need. Check with `lsblk` which disk the node
   is (`/dev/sda`, or `/dev/sdb` if the BMC already has one):

   ```shell
   mkdir -p /mnt/node
   mount /dev/sda1 /mnt/node
   ```

3. Read or change what you need under `/mnt/node`.

4. Unmount, take the node out of drive mode, and turn it off:

   ```shell
   umount /mnt/node
   tpi advanced normal -n 1
   tpi power off -n 1
   ```

   Turn it on again when you are ready: `tpi power on -n 1`.
