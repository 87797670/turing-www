---
title: 2. One address for the cluster
description: "Docker Swarm on a Turing Pi 2, part 2: give the swarm one virtual address with Keepalived, held by node 1 and taken over by another node if it fails."
slug: handbook/tutorials/clusters/docker-swarm/keepalived
---

Part 2 of [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/).
At the end, 10.0.0.70 answers from the cluster, and keeps answering when
the node holding it goes down.

Any node of a swarm accepts connections for a published port and passes
them to a container, wherever it runs. But you still have to pick a node's
address, and that node can fail. Keepalived gives the cluster one more
address, which always belongs to a node that is up.

## 1. Install it

On **every** node:

```shell
apt-get -y install keepalived
```

## 2. Configure it

On each node, `/etc/keepalived/keepalived.conf`. On `cube01`:

```text
global_defs {
  router_id DOCKER_INGRESS
}

vrrp_instance VI_1 {
  state MASTER
  interface eth0
  virtual_router_id 51
  priority 100
  advert_int 1
  authentication {
    auth_type PASS
    auth_pass choose-a-password
  }
  virtual_ipaddress {
    10.0.0.70
  }
}
```

On the other three, the same file with two changes: `state BACKUP`, and a
lower `priority` on each node.

| Node | `state` | `priority` |
|---|---|---|
| `cube01` | `MASTER` | 100 |
| `cube02` | `BACKUP` | 90 |
| `cube03` | `BACKUP` | 80 |
| `cube04` | `BACKUP` | 70 |

The address goes to the highest priority among the nodes that are up. The
nodes tell each other they are alive every `advert_int` seconds; the
`virtual_router_id` and password must match on all four.

## 3. Start it

On every node, starting with `cube01`:

```shell
systemctl enable --now keepalived
```

## 4. Check

`cube01` now has the extra address:

```shell
ip a show eth0
```

```text
    inet 10.0.0.60/24 brd 10.0.0.255 scope global eth0
    inet 10.0.0.70/32 scope global eth0
```

And it answers from elsewhere:

```shell
ping -c 3 10.0.0.70
```

To see the failover, power node 1 off (`tpi power off -n 1` on the BMC):
within a few seconds `cube02` holds 10.0.0.70. Turn node 1 back on and it
takes the address back. If something is wrong, Keepalived logs to
`/var/log/syslog`.

Next: [3. Shared storage](/handbook/tutorials/clusters/docker-swarm/glusterfs/)
