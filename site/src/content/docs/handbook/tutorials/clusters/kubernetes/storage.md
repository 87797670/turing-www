---
title: 4. Storage
description: "Kubernetes on a Turing Pi 2, part 4: make node 3 an NFS server with a SATA SSD, and let the cluster create volumes on it on demand."
slug: handbook/tutorials/clusters/kubernetes/storage
---

Part 4 of [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, any app in the cluster can ask for storage, and gets a
directory on node 3's SSD that follows it from node to node.

Node 3 is the one wired to the board's SATA ports. (The alternative,
Longhorn, spreads storage over several nodes' disks:
[Use Longhorn for storage](/handbook/how-to/clusters/longhorn/).)

## 1. Fit the SSD

Turn node 3 off first -- do not plug a disk in while it runs. On the BMC,
`tpi power off -n 3`. Connect the SSD to one of the SATA ports, then
`tpi power on -n 3`.

## 2. Make node 3 an NFS server

On `cube03`. Find the disk:

```shell
fdisk -l
```

```text
Disk /dev/sda: 465.76 GiB, 500107862016 bytes, 976773168 sectors
Disk model: Samsung SSD 870
```

Here it is `/dev/sda`. **This erases it:**

```shell
mkfs.ext4 /dev/sda
mkdir /data
echo "/dev/sda /data ext4 defaults 0 0" >> /etc/fstab
mount -a
df -h /data
```

Share it over NFS:

```shell
apt install -y nfs-server
echo "/data *(rw,no_subtree_check,no_root_squash)" >> /etc/exports
systemctl enable --now nfs-server
exportfs -ar
showmount -e localhost
```

```text
Export list for localhost:
/data *
```

## 3. NFS clients

On **every** node:

```shell
apt install -y nfs-common
```

## 4. A storage class

On `cube01`, install the provisioner that creates a directory on the share
for each volume the cluster asks for:

```shell
helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner/
helm install nfs-subdir-external-provisioner \
  nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
  --set nfs.server=10.0.0.62 \
  --set nfs.path=/data \
  --create-namespace --namespace nfs-system
kubectl get storageclass
```

```text
NAME         PROVISIONER                                     RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION
nfs-client   cluster.local/nfs-subdir-external-provisioner   Delete          Immediate           true
```

## 5. Try it

The provisioner's own test: a claim for 1 MB, and a pod that writes a file
called `SUCCESS` into it.

```shell
kubectl create -f https://raw.githubusercontent.com/kubernetes-sigs/nfs-subdir-external-provisioner/master/deploy/test-claim.yaml
kubectl create -f https://raw.githubusercontent.com/kubernetes-sigs/nfs-subdir-external-provisioner/master/deploy/test-pod.yaml
kubectl get pvc
kubectl get pods
```

The claim is `Bound` and `test-pod` is `Completed`. On `cube03`:

```shell
ls /data/default-test-claim-pvc-*/
```

```text
SUCCESS
```

Clean up:

```shell
kubectl delete -f https://raw.githubusercontent.com/kubernetes-sigs/nfs-subdir-external-provisioner/master/deploy/test-pod.yaml
kubectl delete -f https://raw.githubusercontent.com/kubernetes-sigs/nfs-subdir-external-provisioner/master/deploy/test-claim.yaml
```

Next: [5. Deploy an app](/handbook/tutorials/clusters/kubernetes/deploy-an-app/)
