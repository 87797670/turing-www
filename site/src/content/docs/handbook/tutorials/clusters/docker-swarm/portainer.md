---
title: 4. Portainer
description: "Docker Swarm on a Turing Pi 2, part 4: run Portainer as a swarm stack, keep its data on GlusterFS, and manage the cluster from a browser at the virtual address."
slug: handbook/tutorials/clusters/docker-swarm/portainer
---

Part 4 of [A Docker Swarm cluster on a Turing Pi 2](/handbook/tutorials/clusters/docker-swarm/).
At the end, Portainer runs on the swarm, at `http://10.0.0.70:9000`, and
keeps its settings on the shared storage.

Portainer is a web interface for Docker: containers, services, volumes and
networks across the whole swarm. It is also the first real app deployed on
it, using the pieces from parts 2 and 3.

## 1. Prepare

On **every** node, create a directory Portainer's agent expects, whose
absence makes the deployment fail:

```shell
mkdir -p /var/lib/docker/volumes
```

On `cube01`, a directory on the shared storage for Portainer's data, and
Portainer's stack file. (Portainer publishes a
[current link](https://docs.portainer.io/start/install-ce/server/swarm/linux);
this is the one the tutorial used.)

```shell
mkdir -p /mnt/docker-storage/portainer
curl -L https://downloads.portainer.io/ce2-16/portainer-agent-stack.yml -o portainer-agent-stack.yml
```

## 2. Keep its data on GlusterFS

Edit `portainer-agent-stack.yml`. Under `services` → `portainer`, replace
its `volumes` with:

```yaml
    volumes:
      - type: bind
        source: /mnt/docker-storage/portainer
        target: /data
```

and delete the top-level block at the end of the file:

```yaml
volumes:
  portainer_data:
```

Wherever the swarm runs Portainer, it now finds the same data.

## 3. Deploy it

```shell
docker stack deploy -c portainer-agent-stack.yml portainer
docker service ls
```

```text
NAME                  MODE         REPLICAS   IMAGE                           PORTS
portainer_agent       global       4/4        portainer/agent:2.16.2
portainer_portainer   replicated   1/1        portainer/portainer-ce:2.16.2   *:8000->8000/tcp, *:9000->9000/tcp, *:9443->9443/tcp
```

The agent runs on every node; Portainer itself on one.

## 4. Open it

Go to **http://10.0.0.70:9000**, the cluster's address from part 2.
Whichever node holds it passes the connection on to Portainer, wherever it
runs. Create the admin user, and you see the swarm.

![Portainer's first-run page](../../../../../../assets/handbook/106fcda-image.png)

![The swarm in Portainer](../../../../../../assets/handbook/209ada8-image.png)

To remove it: `docker stack rm portainer`.
