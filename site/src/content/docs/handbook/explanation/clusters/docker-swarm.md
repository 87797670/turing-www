---
title: Planning a Docker Swarm cluster
description: "Why choose Docker Swarm over Kubernetes on a Turing Pi 2, how many managers to run, and why a swarm needs a virtual address and shared storage."
slug: handbook/explanation/clusters/docker-swarm
---

The [Docker Swarm tutorial](/handbook/tutorials/clusters/docker-swarm/) builds a
swarm with three managers, Keepalived and GlusterFS. This is why.

## Swarm or Kubernetes

Docker Swarm is Docker's own orchestration: the same `docker` command and
Compose files you may already use, run across several machines. Kubernetes
does far more -- it is the standard for a reason -- but it is more to learn
and more to run. On four small modules, Swarm's lower overhead and
familiarity can be worth more than Kubernetes's features. If you are
learning for work, or need what only Kubernetes has, use
[Kubernetes](/handbook/explanation/clusters/kubernetes/).

## Managers

In a swarm, every node runs containers. Some are also **managers**, which
keep the swarm's state and agree on it; one of them, the leader, makes the
decisions. The managers need a majority to agree, which is why their number
should be odd: three managers survive losing one, and four survive losing
only one as well. One manager is a single point of failure. On a
four-node board, three managers and a worker is the useful choice.

`docker node promote` turns a worker into a manager. Which manager leads is
decided by the managers themselves.

## One address

A service published on a port answers on that port on **every** node:
Swarm's routing mesh passes the connection to a node running it. So any
node's address works -- until that node is down.

Keepalived gives the cluster one more address, which the nodes pass among
themselves: the highest-priority node that is up holds it. Point clients,
DNS names and port forwards at that address, and a node failing does not
change where they connect.

## Storage

Swarm has no storage that follows a container between nodes. If a service
keeps files, they must be somewhere every node can reach.

GlusterFS is a distributed file system served by the nodes themselves.
Its volumes are made of **bricks**, directories on the nodes' disks, and
mounted on every node. With one brick, as in the tutorial, it works like
NFS: simple, with node 3 as a single point of failure. With bricks on three
nodes it can replicate or disperse data, so losing one node loses nothing.
For example, a dispersed volume with one brick's worth of redundancy:

```shell
gluster volume create dockervol2 disperse 3 redundancy 1 \
  cube01:/data/glusterfs/myvol1/brick2 \
  cube02:/data/glusterfs/myvol1/brick2 \
  cube03:/data/glusterfs/myvol1/brick2
```

On a Turing Pi 2, three disks means node 3's SATA ports plus SATA
controllers in nodes 1 and 2's Mini PCIe slots
([Node slots](/handbook/reference/turing-pi-2/node-slots/)). Not SD cards:
they wear out under this kind of load. Gluster's
[volume types](https://docs.gluster.org/en/main/Administrator-Guide/Setting-Up-Volumes/#volume-types)
explain the options.
