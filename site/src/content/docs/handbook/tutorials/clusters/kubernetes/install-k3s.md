---
title: 2. Install K3s
description: "Kubernetes on a Turing Pi 2, part 2: install K3s as the control plane on node 1, join nodes 2 to 4 as workers, and label them."
slug: handbook/tutorials/clusters/kubernetes/install-k3s
---

Part 2 of [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, `kubectl get nodes` lists four nodes, all `Ready`.

K3s is a complete Kubernetes in one small binary, light enough for a CM4.

## 1. The control plane, on node 1

On `cube01`. Choose a long random token and keep it: the workers need it
to join.

```shell
curl -sfL https://get.k3s.io | sh -s - \
  --write-kubeconfig-mode 644 \
  --token YOUR-RANDOM-TOKEN \
  --node-ip 10.0.0.60 \
  --disable servicelb \
  --disable local-storage \
  --disable-cloud-controller
```

The `--disable` flags leave out what later parts replace: MetalLB instead
of K3s's own load balancer, NFS instead of its local storage.

```shell
kubectl get nodes
```

```text
NAME     STATUS   ROLES                  AGE     VERSION
cube01   Ready    control-plane,master   6m22s   v1.25.6+k3s1
```

## 2. The workers

On `cube02`, `cube03` and `cube04`, at the same time if you like:

```shell
curl -sfL https://get.k3s.io | K3S_URL=https://10.0.0.60:6443 K3S_TOKEN=YOUR-RANDOM-TOKEN sh -
```

Back on `cube01`:

```shell
kubectl get nodes
```

```text
NAME     STATUS   ROLES                  AGE   VERSION
cube01   Ready    control-plane,master   43m   v1.25.6+k3s1
cube04   Ready    <none>                 38s   v1.25.6+k3s1
cube02   Ready    <none>                 35s   v1.25.6+k3s1
cube03   Ready    <none>                 34s   v1.25.6+k3s1
```

## 3. Label them

Two labels on every node: one so `kubectl` shows them as workers, and one
that part 5 uses to choose where an app may run.

```shell
for n in cube01 cube02 cube03 cube04; do
  kubectl label nodes $n kubernetes.io/role=worker node-type=worker
done
kubectl get nodes
```

```text
NAME     STATUS   ROLES                         AGE   VERSION
cube01   Ready    control-plane,master,worker   52m   v1.25.6+k3s1
cube02   Ready    worker                        10m   v1.25.6+k3s1
cube03   Ready    worker                        10m   v1.25.6+k3s1
cube04   Ready    worker                        10m   v1.25.6+k3s1
```

You have a Kubernetes cluster.

Next: [3. Networking](/handbook/tutorials/clusters/kubernetes/networking/)
