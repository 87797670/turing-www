---
title: Mount a node's storage on the BMC
description: "Read and edit a Turing Pi 2 node's files from the BMC, without booting it, by restarting the node as a USB drive with tpi."
slug: handbook/how-to/turing-pi-2/mount-a-node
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

2. Mount the partition you need. The first is usually `/dev/sda1`; if
   not, `dmesg | tail` names it.

   ```shell
   mkdir -p /mnt/node
   mount /dev/sda1 /mnt/node
   ```

3. Read or change what you need under `/mnt/node`.

4. Unmount, and restart the node normally:

   ```shell
   umount /mnt/node
   tpi power off -n 1
   tpi power on -n 1
   ```

If the node does not boot afterwards, it may have been left as a USB
device. Route it back to host, then power-cycle it again:

```shell
tpi usb host -n 1
```
