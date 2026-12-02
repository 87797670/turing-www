---
title: 1. Create the swarm
description: "Docker Swarm on a Turing Pi 2, part 1: start a swarm on node 1, join two more managers and a worker, and move the ingress network off your LAN's range."
slug: handbook/tutorials/clusters/docker-swarm/create-the-swarm
---

Part 1 of [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/).
At the end, `docker node ls` shows four nodes, three of them managers.

## 1. Start it on node 1

On `cube01`:

```shell
docker swarm init --advertise-addr 10.0.0.60
```

```text
Swarm initialized: current node (myjwx5z3m7kcrplih1yw0e2sy) is now a manager.

To add a worker to this swarm, run the following command:

    docker swarm join --token SWMTKN-1-…-729yfmz5… 10.0.0.60:2377
```

Keep that `docker swarm join` line: it is how workers join.

## 2. Two more managers

Managers hold the swarm's state. With three, the swarm keeps working when
one fails. Get the command for joining as a manager, on `cube01`:

```shell
docker swarm join-token manager
```

and run what it prints on `cube02` and `cube03`:

```shell
docker swarm join --token SWMTKN-1-…-eba5cbn1… 10.0.0.60:2377
```

## 3. A worker

On `cube04`, the worker command from step 1 (`docker swarm join-token
worker` on a manager prints it again):

```shell
docker swarm join --token SWMTKN-1-…-729yfmz5… 10.0.0.60:2377
```

```text
This node joined a swarm as a worker.
```

## 4. Check

On any manager:

```shell
docker node ls
```

```text
ID                          HOSTNAME   STATUS   AVAILABILITY   MANAGER STATUS   ENGINE VERSION
myjwx5z3m7kcrplih1yw0e2sy   cube01     Ready    Active         Leader           23.0.0
hox556neondt5kloil0norswb * cube02     Ready    Active         Reachable        23.0.0
m9a7tbcksnjhm01bs8hyertik   cube03     Ready    Active         Reachable        23.0.0
ylkhufgruwpq2iafjwsw01h4r   cube04     Ready    Active                          23.0.0
```

One manager is the **Leader**; the others take over if it fails.

## 5. Move the ingress network

Swarm creates an internal network, `ingress`, for published ports. If its
range overlaps your LAN's, published ports do not work. Check it:

```shell
docker network inspect --format='{{json .IPAM.Config}}' ingress
```

If it is a `10.0.0.0/8` range and your nodes are on 10.0.0.x, as here,
replace it with one that does not overlap. On a manager:

```shell
docker network rm ingress
docker network create --driver overlay --ingress \
  --subnet 172.16.0.0/16 --gateway 172.16.0.1 ingress
```

Then restart all four nodes.

Next: [2. One address for the cluster](/handbook/tutorials/clusters/docker-swarm/keepalived/)
