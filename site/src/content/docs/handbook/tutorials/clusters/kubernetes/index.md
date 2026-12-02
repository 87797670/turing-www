---
title: A Kubernetes cluster on a Turing Pi 2
description: "Build a four-node K3s Kubernetes cluster on a Turing Pi 2, with any mix of RK1, CM4 and Jetson modules: load balancing, NFS storage, an app, Argo CD."
slug: handbook/tutorials/clusters/kubernetes
---

Over six parts you will turn a Turing Pi 2 with four modules into a
working Kubernetes cluster: K3s, MetalLB handing out addresses, NFS storage
on a disk in node 3, a Redis server that keeps its data when it moves
between nodes, and Argo CD deploying from Git. A seventh, optional part
adds a Jetson as a GPU node.

1. [Prepare the nodes](/handbook/tutorials/clusters/kubernetes/prepare-the-nodes/)
2. [Install K3s](/handbook/tutorials/clusters/kubernetes/install-k3s/)
3. [Networking](/handbook/tutorials/clusters/kubernetes/networking/)
4. [Storage](/handbook/tutorials/clusters/kubernetes/storage/)
5. [Deploy an app](/handbook/tutorials/clusters/kubernetes/deploy-an-app/)
6. [Argo CD](/handbook/tutorials/clusters/kubernetes/argo-cd/)
7. [Add a Jetson GPU node](/handbook/tutorials/clusters/kubernetes/gpu-node/) (optional)

Why the cluster is laid out this way -- which node does what, and the
choices behind the storage and networking -- is explained in
[Planning a Kubernetes cluster](/handbook/explanation/clusters/kubernetes/).

## Which modules

Kubernetes does not mind what the nodes are, as long as each runs a 64-bit
Linux. Only part 1 depends on the module, and it covers each:

- **Turing RK1**, running Ubuntu Server
- **Raspberry Pi CM4**, running DietPi
- **Nvidia Jetson**, running JetPack: in part 7, as a GPU node

Mixing them is fine. The original version of this tutorial was built and
run on four CM4s; the RK1 steps in part 1 are added here.

**You need**

- a Turing Pi 2 with four modules, each able to boot an OS. If you have
  never set one up, do the module's getting-started tutorial first:
  [RK1](/handbook/tutorials/rk1/first-board/),
  [CM4](/handbook/tutorials/cm4/first-board/),
  [Jetson](/handbook/tutorials/jetson/first-board/).
- a SATA SSD, for node 3
- a network with a router, and **fifteen free addresses** outside its DHCP
  range: four for the nodes, eleven for services

## The plan

These addresses are this tutorial's. Use free ones from your own network,
and keep using yours wherever these appear.

| Node | Host name | Address | Role |
|---|---|---|---|
| 1 | `cube01` | 10.0.0.60 | control plane, and worker |
| 2 | `cube02` | 10.0.0.61 | worker |
| 3 | `cube03` | 10.0.0.62 | worker, and NFS server with the SSD |
| 4 | `cube04` | 10.0.0.63 | worker (or the Jetson, in part 7) |
| | | 10.0.0.70–80 | MetalLB, for services |

The router is 10.0.0.254. Commands are run as root on `cube01` unless a
step says otherwise; on Ubuntu, `sudo -i` first.

Written for K3s 1.25 in early 2023, and not re-tested since. Newer
versions should follow the same steps; where output differs, the version
numbers are why.
