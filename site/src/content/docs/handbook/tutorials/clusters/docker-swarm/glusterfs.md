---
title: 3. Shared storage
description: "Docker Swarm on a Turing Pi 2, part 3: a GlusterFS volume on node 3's SSD, mounted on every node, so containers find their files wherever they run."
slug: handbook/tutorials/clusters/docker-swarm/glusterfs
---

Part 3 of [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/).
At the end, `/mnt/docker-storage` is the same directory on all four nodes,
so a container that moves between them finds its files.

Swarm has no storage of its own that follows a container to another node.
GlusterFS provides it: a file system served by the nodes themselves. This
part keeps it simple, with one disk on node 3. (Spread over three disks,
it survives losing one: see
[Planning a Docker Swarm cluster](/handbook/explanation/clusters/docker-swarm/#storage).)

## 1. Install GlusterFS

On **every** node:

```shell
apt-get -y install glusterfs-server
systemctl enable --now glusterd
```

## 2. Prepare the disk

Power node 3 off, connect the SSD to a SATA port, and power it on again
(`tpi power off -n 3`, then `on`). On `cube03`, find it with `fdisk -l`
(`/dev/sda` here). **This erases it:**

```shell
mkfs.xfs -f /dev/sda
mkdir -p /data/glusterfs/myvol1/brick1
echo "/dev/sda /data/glusterfs/myvol1/brick1 xfs defaults 0 0" >> /etc/fstab
mount -a
mkdir -p /data/glusterfs/myvol1/brick1/brick
df -h /data/glusterfs/myvol1/brick1
```

The directory on the disk that holds the data, `brick`, is what GlusterFS
calls a brick.

## 3. Join the nodes

On `cube01`:

```shell
gluster peer probe cube02
gluster peer probe cube03
gluster peer probe cube04
gluster pool list
```

All four are `Connected`.

## 4. Create the volume

On `cube01`, a volume of the one brick on `cube03`, and start it:

```shell
gluster volume create dockervol1 cube03:/data/glusterfs/myvol1/brick1/brick
gluster volume start dockervol1
gluster volume info
```

Only the nodes should mount it:

```shell
gluster volume set dockervol1 auth.allow 127.0.0.1,10.0.0.60,10.0.0.61,10.0.0.62,10.0.0.63
```

## 5. Mount it everywhere

On **every** node:

```shell
mkdir /mnt/docker-storage
echo "localhost:/dockervol1 /mnt/docker-storage glusterfs defaults,_netdev 0 0" >> /etc/fstab
mount -a
df -h /mnt/docker-storage
```

```text
Filesystem              Size  Used  Avail  Use%  Mounted on
localhost:/dockervol1   466G  8.0G  458G   2%    /mnt/docker-storage
```

## 6. Try it

On `cube04`:

```shell
touch /mnt/docker-storage/test_file
```

On `cube01`, `ls /mnt/docker-storage` shows `test_file`. Mount this
directory into containers for anything they must keep.

Next: [4. Portainer](/handbook/tutorials/clusters/docker-swarm/portainer/)
