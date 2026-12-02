---
title: Planning a Kubernetes cluster
description: "What to think about before building Kubernetes on a Turing Pi 2: memory per node, where storage lives, which slot has which disk, and the network."
slug: handbook/explanation/clusters/kubernetes
---

A Turing Pi 2 with four modules gives you a small cluster with no cabling
to plan. What is left to plan are the things the board cannot decide for
you: whether your workloads fit the nodes, where their data lives, and how
the cluster meets your network. The
[Kubernetes tutorial](/handbook/tutorials/clusters/kubernetes/) makes one set of
choices; this is why.

## A node is the limit

Kubernetes places each pod on one node. It cannot combine two nodes' memory
for one app: four 2 GB CM4s are four places to run apps of up to 2 GB, not
one 8 GB machine. Size modules by the biggest thing you will run. On small
nodes memory is usually the constraint before CPU, so when choosing
between modules, more memory beats more cores.

## Storage

A stateless app needs nothing: lose the pod, start another. Anything that
keeps data -- a database, a queue, a file store -- needs storage that
outlives the pod and follows it to whichever node it lands on next. That
is the decision to make before anything else.

On the Turing Pi 2, **where a disk can go depends on the slot**
([Node slots](/handbook/reference/turing-pi-2/node-slots/)): the SATA ports
belong to node 3; nodes 1 and 2 can take a SATA controller in their Mini
PCIe slots; every slot has an M.2 slot, but a CM4 cannot use it. The SD
cards and eMMC are not good places for cluster storage: small, slow and
wearing out under constant writes.

Two practical choices:

- **NFS from one node.** One disk on node 3, shared over NFS, and a
  provisioner that creates a directory for each volume. One disk, little
  to set up -- but if node 3 goes down, every app with storage stops. The
  tutorial uses this.
- **[Longhorn](https://longhorn.io/).** Each volume is replicated on
  several nodes' disks, so the cluster survives losing one. It needs at
  least three nodes with disks: on a Turing Pi 2 with CM4s, that means node
  3's SATA plus SATA controllers in nodes 1 and 2
  ([setting it up](/handbook/how-to/clusters/longhorn/)).

Either way, storage traffic crosses the network whenever a pod runs on a
different node from its data. The board's switch gives every node 1 Gb/s,
which is usually the limit before the disks are.

## Network

The on-board switch joins the four nodes; connect it to your router and
each node gets an address like any other machine. Two more things matter:

- **Fixed node addresses.** Nodes find each other by address. Give each a
  fixed one, outside your DHCP range or reserved in it.
- **Addresses for services.** Kubernetes services that should be reachable
  from your network need addresses of their own. On a cloud, the provider
  supplies them; here something must hand them out. MetalLB does, from a
  range you set aside.

To reach services by name -- several web apps behind one address, routed by
host name, as K3s's Traefik does -- you also need DNS entries for those
names, in your router or your own DNS server.
