---
title: A Docker Swarm cluster on a Turing Pi 2
description: "Build a four-node Docker Swarm on a Turing Pi 2 with RK1 or CM4 modules, with one floating address, shared GlusterFS storage and Portainer."
slug: handbook/tutorials/clusters/docker-swarm
---

Over four parts you will turn a Turing Pi 2 with four modules into a
Docker Swarm: three managers and a worker, one virtual address that moves
to a healthy node if one fails, storage every node shares, and Portainer to
manage it from a browser.

1. [Create the swarm](/handbook/tutorials/clusters/docker-swarm/create-the-swarm/)
2. [One address for the cluster](/handbook/tutorials/clusters/docker-swarm/keepalived/)
3. [Shared storage](/handbook/tutorials/clusters/docker-swarm/glusterfs/)
4. [Portainer](/handbook/tutorials/clusters/docker-swarm/portainer/)

Why Swarm rather than Kubernetes, and why these pieces:
[Planning a Docker Swarm cluster](/handbook/explanation/clusters/docker-swarm/).

**You need**

- a Turing Pi 2 with four Turing RK1 or Raspberry Pi CM4 modules, or a mix
- a SATA SSD, for node 3
- a network with five free addresses outside its DHCP range

The original version of this tutorial was built on four CM4s.

## The plan

Use free addresses from your own network in place of these.

| Node | Host name | Address | Role |
|---|---|---|---|
| 1 | `cube01` | 10.0.0.60 | manager |
| 2 | `cube02` | 10.0.0.61 | manager |
| 3 | `cube03` | 10.0.0.62 | manager, with the SSD |
| 4 | `cube04` | 10.0.0.63 | worker |
| | | 10.0.0.70 | the cluster's virtual address |

Written for Docker 23 in early 2023, and not re-tested since.

## Before part 1: the nodes

Prepare the four nodes exactly as in
[part 1 of the Kubernetes tutorial](/handbook/tutorials/clusters/kubernetes/prepare-the-nodes/),
then install Docker on each:

- **CM4 with DietPi:** before the first boot, add Docker, Docker Compose
  and Git to what DietPi installs, in `dietpi.txt`
  (numbers from [DietPi's software list](https://github.com/MichaIng/DietPi/wiki/DietPi-Software-list)):

  ```text
  AUTO_SETUP_INSTALL_SOFTWARE_ID=162
  AUTO_SETUP_INSTALL_SOFTWARE_ID=134
  AUTO_SETUP_INSTALL_SOFTWARE_ID=17
  ```

- **RK1 with Ubuntu:** Docker's own install script, as root:

  ```shell
  curl -fsSL https://get.docker.com | sh
  ```

When you can SSH to all four as root and `docker info` answers on each,
start part 1.
