---
title: 6. Argo CD
description: "Kubernetes on a Turing Pi 2, part 6: install Argo CD, give it an address, and deploy an app from a Git repository that replaces Traefik's error pages."
slug: handbook/tutorials/clusters/kubernetes/argo-cd
---

Part 6 of [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, Argo CD runs at 10.0.0.72 and has deployed an app from Git:
`https://turing-cluster.local` shows a proper error page instead of
Traefik's bare 404.

Argo CD deploys what a Git repository describes, and keeps the cluster
matching it. In part 5 you applied files by hand; here Git is the source.

## 1. Install it

On `cube01`:

```shell
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd
```

Wait until every pod is `Running`.

## 2. Give it an address

Make its service a `LoadBalancer` at a free address in MetalLB's range:

```shell
kubectl patch service argocd-server -n argocd \
  --patch '{"spec": {"type": "LoadBalancer", "loadBalancerIP": "10.0.0.72"}}'
```

Its password for the user `admin`:

```shell
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Open **https://10.0.0.72**, accept the certificate warning, and log in.

## 3. Deploy from Git

The app is [error-pages](https://github.com/tarampampam/error-pages),
from a [repository](https://gitlab.com/vstrycek/turingpi-error-pages)
prepared for this tutorial. It runs the error-pages container and tells
Traefik to use it for 404s and other errors.

In Argo CD, **New App**, and fill in:

| | |
|---|---|
| Application Name | `error-pages` |
| Project Name | `default` |
| Sync Policy | Manual |
| Auto-Create Namespace | ticked |
| Repository URL | `https://gitlab.com/vstrycek/turingpi-error-pages.git` |
| Revision | `HEAD` |
| Path | `.` |
| Cluster URL | `https://kubernetes.default.svc` |
| Namespace | `error-pages` |

![Creating the application](../../../../../../assets/handbook/8094d5a-image.png)

**Create**. The app appears, but out of sync: with a manual policy, nothing
deploys until you say so. **Sync**, then **Synchronize**, and click the app
to watch it come up.

![The app synchronised and healthy](../../../../../../assets/handbook/de9a7e1-image.png)

Open **https://turing-cluster.local** again.

![The new error page](../../../../../../assets/handbook/17f9e9e-image.png)

:::caution[Deploy from repositories you control]
Argo CD runs whatever the repository says. Before using this for anything
real, copy the repository to your own account and point the app at your
copy; and keep sync manual for any repository someone else can change.
:::

## 4. A shell in the browser (optional)

Argo CD can open a terminal in a running container, but it is off by
default. To turn it on:

```shell
kubectl patch role argocd-server -n argocd --type=json \
  -p='[{"op": "add", "path": "/rules/-", "value": {"apiGroups": [""], "resources": ["pods/exec"], "verbs": ["create"]}}]'
kubectl patch configmap argocd-cm -n argocd -p '{"data": {"exec.enabled": "true"}}'
kubectl delete pods -n argocd --field-selector=status.phase=Running
```

When the pods are `Running` again, a pod's page has a **Terminal** tab for
the admin user. (The error-pages container is locked down and has no
shell; try it on another app.)

## Where next

That is the cluster. From here:

- Spread storage over more disks: [Use Longhorn for storage](/handbook/how-to/clusters/longhorn/).
- Add a Jetson for GPU work: [7. Add a Jetson GPU node](/handbook/tutorials/clusters/kubernetes/gpu-node/).
- Serve Argo CD through Traefik by name instead of its own address:
  [Argo CD's ingress guide](https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/).
