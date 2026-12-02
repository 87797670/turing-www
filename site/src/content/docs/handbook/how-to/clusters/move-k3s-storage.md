---
title: Move K3s storage to another disk
description: "Move a K3s node's container images and pod data off a small eMMC onto an NVMe or SATA drive, for a Jetson Nano or any node short of space."
slug: handbook/how-to/clusters/move-k3s-storage
---

A K3s node keeps images and pod data under three directories. K3s does not
let you move all of them with a setting, so move them to the new disk and
leave links behind. Written for a Jetson Nano whose 16 GB fills up, with an
NVMe drive in its slot; it works the same on any K3s agent.

On the node, as root:

1. **Prepare the disk.** Find it, format it (**this erases it**) and mount
   it at `/containerd`:

   ```shell
   lsblk | grep disk          # e.g. nvme0n1
   mkfs.ext4 /dev/nvme0n1
   mkdir /containerd
   echo "/dev/nvme0n1 /containerd ext4 defaults 0 1" >> /etc/fstab
   mount -a
   df -h /containerd
   ```

2. **Stop K3s** and everything it started:

   ```shell
   systemctl stop k3s-agent
   systemctl stop containerd
   /usr/local/bin/k3s-killall.sh
   ```

3. **Move the data and link it back:**

   ```shell
   mkdir -p /containerd/run-k3s /containerd/var-k3s-pods /containerd/var-k3s-rancher
   mv /run/k3s/ /containerd/run-k3s/
   mv /var/lib/kubelet/pods/ /containerd/var-k3s-pods/
   mv /var/lib/rancher/ /containerd/var-k3s-rancher/
   ln -s /containerd/run-k3s/ /run/k3s
   ln -s /containerd/var-k3s-pods/ /var/lib/kubelet/pods
   ln -s /containerd/var-k3s-rancher/ /var/lib/rancher
   ```

4. **Start it again:**

   ```shell
   systemctl start k3s-agent
   ```

`kubectl get nodes` on the control plane should show the node `Ready`
again within a minute.
