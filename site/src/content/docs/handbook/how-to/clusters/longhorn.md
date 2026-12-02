---
title: Use Longhorn for storage
description: "Replicated Kubernetes storage across several Turing Pi 2 nodes' disks with Longhorn, instead of one NFS server: install, choose disks, test."
slug: handbook/how-to/clusters/longhorn
---

[Longhorn](https://longhorn.io/) keeps each volume as replicas on several
nodes' disks, so the cluster keeps its data if a node fails. NFS on one
node ([part 4 of the tutorial](/handbook/tutorials/clusters/kubernetes/storage/))
is simpler, but that node is a single point of failure. Why you might
choose one or the other:
[Planning a Kubernetes cluster](/handbook/explanation/clusters/kubernetes/#storage).

**You need** at least three nodes with a disk each, mounted at the same
path; `/storage` here. On a Turing Pi 2, node 3 has the SATA ports, and
nodes 1 and 2 can take a SATA controller in their Mini PCIe slots.
Longhorn uses a directory, not a raw disk: format each disk, add it to
`/etc/fstab` and mount it, as for NFS.

## 1. Prepare every node

On **every** node, even those without a disk:

```shell
apt -y install nfs-common open-iscsi util-linux
mkdir -p /storage
```

## 2. Install Longhorn

On the control plane. With MetalLB
([part 3](/handbook/tutorials/clusters/kubernetes/networking/)), give its web
interface an address of its own:

```shell
helm repo add longhorn https://charts.longhorn.io
helm install longhorn longhorn/longhorn \
  --namespace longhorn-system --create-namespace \
  --set defaultSettings.defaultDataPath="/storage" \
  --set service.ui.type="LoadBalancer" \
  --set service.ui.loadBalancerIP="10.0.0.71"
```

Without MetalLB, leave out the last two `--set` lines and reach the
interface with
`kubectl -n longhorn-system port-forward service/longhorn-frontend 9090:80`,
at `http://127.0.0.1:9090`.

It can take ten minutes to come up. Wait until every pod is `Running`:

```shell
kubectl -n longhorn-system get pods
kubectl get storageclass   # longhorn   driver.longhorn.io
```

## 3. Use only the nodes with disks

Longhorn now uses `/storage` on every node, including those where it is
only a directory on the eMMC or SD card. Take those out of the pool: in
its web interface (`http://10.0.0.71`), **Node**, then on that node
**Operations → Edit node and disks**. Set the disk's **Scheduling** to
**Disabled**, delete it with the bin icon, and **Save**.

![Editing a node's disks](../../../../../assets/handbook/4d6c84b-image.png)

![Disabling scheduling on a disk](../../../../../assets/handbook/2e832fb-image.png)

The same dialog adds disks: a "disk" here is any mounted directory.

## 4. Try it

`pvc_test.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: longhorn
  resources:
    requests:
      storage: 10Mi
```

```shell
kubectl apply -f pvc_test.yaml
kubectl get pvc   # test-pvc  Bound  ...  longhorn
kubectl delete -f pvc_test.yaml
```

The volume also appears in the web interface while it exists.

To use Longhorn in the tutorial's Redis app, put `storageClassName:
longhorn` in its claim.
