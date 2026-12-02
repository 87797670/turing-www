---
title: 3. Networking
description: "Kubernetes on a Turing Pi 2, part 3: install Helm, give services their own addresses with MetalLB, and reach Traefik by name."
slug: handbook/tutorials/clusters/kubernetes/networking
---

Part 3 of [A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, services get addresses on your network, and
`https://turing-cluster.local` answers from inside the cluster.

## 1. Helm

Helm installs software into Kubernetes from packaged charts. On `cube01`,
first give it a kubeconfig of its own, then install it:

```shell
apt -y install git
export KUBECONFIG=~/.kube/config
mkdir -p ~/.kube
k3s kubectl config view --raw > "$KUBECONFIG"
chmod 600 "$KUBECONFIG"
echo "KUBECONFIG=$KUBECONFIG" >> /etc/environment

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

## 2. MetalLB

A Kubernetes service of type `LoadBalancer` needs something to give it an
address. In a cloud that is the provider; here it is MetalLB, which hands
out addresses from a range you give it and answers for them on your
network.

```shell
helm repo add metallb https://metallb.github.io/metallb
helm upgrade --install metallb metallb/metallb \
  --create-namespace --namespace metallb-system --wait
```

```text
STATUS: deployed
NOTES:
MetalLB is now running in the cluster.
```

Give it the range, 10.0.0.70 to 10.0.0.80:

```shell
cat <<'EOF' | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.0.70-10.0.0.80
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
spec:
  ipAddressPools:
  - default-pool
EOF
```

```text
ipaddresspool.metallb.io/default-pool created
l2advertisement.metallb.io/default created
```

## 3. Traefik

K3s comes with Traefik, a reverse proxy that routes web requests to
services by host name. MetalLB has just given it the first address in the
range:

```shell
kubectl -n kube-system get svc traefik
```

The `EXTERNAL-IP` column says `10.0.0.70`.

To reach it by name you need a DNS entry. For now, on your own computer,
add one to its hosts file -- `/etc/hosts` on Linux and macOS,
`C:\Windows\System32\drivers\etc\hosts` on Windows:

```text
10.0.0.70 turing-cluster turing-cluster.local
```

Open **https://turing-cluster.local** in a browser. Traefik's `404 page not
found` is the right answer: it is up, and has nothing to route yet. Part 6
gives it something.

Only computers with that hosts entry find the name. For the whole network,
add it to your router's or your own DNS server instead.

Next: [4. Storage](/handbook/tutorials/clusters/kubernetes/storage/)
