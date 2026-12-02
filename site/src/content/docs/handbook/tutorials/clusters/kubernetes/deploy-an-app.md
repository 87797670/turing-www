---
title: 5. Deploy an app
description: "Kubernetes on a Turing Pi 2, part 5: run a Redis server with persistent NFS storage and its own MetalLB address, from three YAML files."
slug: handbook/tutorials/clusters/kubernetes/deploy-an-app
---

Part 5 of [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, a Redis server runs at 10.0.0.73, and keeps its data on
node 3's SSD wherever in the cluster it runs.

It uses everything so far: the node labels (part 2), MetalLB (part 3) and
the storage class (part 4). Three files, applied one at a time.

On `cube01`:

```shell
mkdir redis-deployment && cd redis-deployment
kubectl create namespace redis-server
```

## 1. Storage: `pvc.yaml`

A claim for 5 GB from the `nfs-client` storage class:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: redis-pvc
  namespace: redis-server
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: nfs-client
  resources:
    requests:
      storage: 5Gi
```

```shell
kubectl apply -f pvc.yaml
kubectl get pvc -n redis-server
```

`redis-pvc` is `Bound`.

## 2. The server: `deployment.yaml`

One Redis container, allowed on nodes labelled `node-type: worker`, with
the claim mounted at `/data`, where Redis keeps its data:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-server
  namespace: redis-server
spec:
  replicas: 1
  selector:
    matchLabels:
      app: redis-server
  template:
    metadata:
      labels:
        app: redis-server
    spec:
      nodeSelector:
        node-type: worker
      containers:
      - name: redis-server
        image: redis
        args: ["--appendonly", "yes"]
        ports:
          - containerPort: 6379
        volumeMounts:
          - name: data
            mountPath: /data
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: redis-pvc
```

```shell
kubectl apply -f deployment.yaml
kubectl get pods -n redis-server
```

Wait for `Running`.

## 3. An address: `service.yaml`

A `LoadBalancer` service, so MetalLB gives it an address of its own on your
network. It finds the pod by its `app: redis-server` label:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis-server
  namespace: redis-server
spec:
  selector:
    app: redis-server
  type: LoadBalancer
  loadBalancerIP: 10.0.0.73
  ports:
    - port: 6379
      targetPort: 6379
```

```shell
kubectl apply -f service.yaml
kubectl get svc -n redis-server
```

```text
NAME           TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)
redis-server   LoadBalancer   10.43.233.56   10.0.0.73     6379:31424/TCP
```

Redis is at 10.0.0.73:6379, from anywhere on your network.

## See it survive a move

Write a key, delete the pod, and read it back from the replacement, which
may start on another node:

```shell
kubectl -n redis-server exec deploy/redis-server -- redis-cli set hello turing
kubectl -n redis-server delete pod -l app=redis-server
kubectl -n redis-server rollout status deploy/redis-server
kubectl -n redis-server exec deploy/redis-server -- redis-cli get hello
```

```text
"turing"
```

## Clean up

```shell
kubectl delete -f service.yaml -f deployment.yaml -f pvc.yaml
```

Next: [6. Argo CD](/handbook/tutorials/clusters/kubernetes/argo-cd/)
