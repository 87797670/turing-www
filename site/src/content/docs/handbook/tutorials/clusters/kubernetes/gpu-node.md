---
title: 7. Add a Jetson GPU node
description: "Kubernetes on a Turing Pi 2, part 7: join an Nvidia Jetson as a GPU node, with the device plugin and a pod that finds the GPU."
slug: handbook/tutorials/clusters/kubernetes/gpu-node
---

Part 7, optional, of
[A Kubernetes cluster on a Turing Pi 2](/handbook/tutorials/clusters/kubernetes/).
At the end, a Jetson in node 4 is a worker in your cluster, Kubernetes
knows it has a GPU, and a test pod has run CUDA on it. The Jetson becomes
`cube04`, in place of the fourth node from part 1.

It was written on a
**Jetson Nano** with JetPack 4.6 (Ubuntu 18.04), in February 2023. On an
Orin with JetPack 5 or later the steps are the same, but the versions in
the output and the test image (built for JetPack 4) differ.

**You need**

- the cluster from that tutorial, with `cube01` running K3s
- a Jetson with JetPack installed and reachable over SSH
  ([A Turing Pi 2 with a Jetson Orin](/handbook/tutorials/jetson/first-board/),
  or [Flash a Jetson Nano](/handbook/how-to/jetson/flash-nano/))

A Jetson runs Nvidia's Ubuntu-based JetPack, so it is prepared here
rather than in part 1. Run
everything on the Jetson as root (`sudo -i`) unless a step says `cube01`.

## 1. Check the container runtime

JetPack includes Nvidia's container runtime, which lets containers use the
GPU:

```shell
nvidia-container-runtime --version
```

The toolkit must be **1.12 or newer**; older ones do not work under
Kubernetes on a Jetson:

```shell
dpkg -l nvidia-container-toolkit
```

If it is older, switch to Nvidia's newer repository and upgrade:

```shell
distribution=$(. /etc/os-release; echo $ID$VERSION_ID)
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey \
  | gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/experimental/$distribution/libnvidia-container.list \
  | sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' \
  > /etc/apt/sources.list.d/nvidia-container-toolkit.list
apt update && apt -y upgrade
```

## 2. Make it `cube04`

Update it and install `jtop`, a monitor for the Jetson's CPU, GPU and power:

```shell
apt-get update && apt-get -y upgrade && apt -y autoremove
apt-get -y install python3-pip curl
pip3 install -U jetson-stats
```

**Turn off IPv6** by adding to the end of `/etc/sysctl.conf`:

```text
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
```

**Give it its fixed address.** In `/etc/default/networking` set
`CONFIGURE_INTERFACES=no`, then add to `/etc/network/interfaces`:

```text
auto eth0
iface eth0 inet static
  address 10.0.0.63
  netmask 255.255.255.0
  gateway 10.0.0.254
```

**Name it**, and add the cluster to `/etc/hosts` as on the other nodes:

```shell
hostnamectl set-hostname cube04
cat >> /etc/hosts <<'EOF'
10.0.0.60 cube01 cube01.local
10.0.0.61 cube02 cube02.local
10.0.0.62 cube03 cube03.local
10.0.0.63 cube04 cube04.local
EOF
reboot
```

Log back in at 10.0.0.63. `jtop` should show the board.

![jtop on the Jetson](../../../../../../assets/handbook/1b76ce8-image.png)

## 3. Make room

A full JetPack nearly fills a 16 GB Nano:

```text
/dev/mmcblk0p1   14G   13G  461M  97% /
```

Samples, the desktop and static libraries are not needed on a cluster node:

```shell
apt autoremove -y && apt clean
apt remove -y thunderbird libreoffice-*
rm -rf /usr/local/cuda/samples /usr/src/cudnn_samples_* \
  /usr/src/tensorrt/data /usr/src/tensorrt/samples \
  /usr/share/visionworks* ~/VisionWorks-SFM*Samples \
  /opt/nvidia/deepstream/deepstream*/samples
apt-get purge -y gnome-shell ubuntu-wallpapers-bionic light-themes chromium-browser* libvisionworks libvisionworks-sfm-dev
apt-get autoremove -y && apt clean
rm -f /usr/local/cuda/targets/aarch64-linux/lib/*.a \
  /usr/lib/aarch64-linux-gnu/libcudnn.a \
  /usr/lib/aarch64-linux-gnu/libnvcaffe_parser*.a \
  /usr/lib/aarch64-linux-gnu/libnvinfer*.a \
  /usr/lib/aarch64-linux-gnu/libnvonnxparser*.a \
  /usr/lib/aarch64-linux-gnu/libnvparsers*.a
```

```text
/dev/mmcblk0p1   14G  9.2G  3.9G  71% /
```

Still short? Put the container storage on an NVMe drive:
[Move K3s storage to another disk](/handbook/how-to/clusters/move-k3s-storage/).

## 4. Join the cluster

With the token from part 2:

```shell
curl -sfL https://get.k3s.io | K3S_URL=https://10.0.0.60:6443 K3S_TOKEN=YOUR-RANDOM-TOKEN sh -
```

On `cube01`, label it. `node-type=jetson`, not `worker`, so ordinary apps
stay off it and GPU work can ask for it:

```shell
kubectl label nodes cube04 kubernetes.io/role=worker node-type=jetson
```

## 5. Make the Nvidia runtime the default

K3s finds Nvidia's runtime by itself;
`/var/lib/rancher/k3s/agent/etc/containerd/config.toml` has a section for
it:

```text
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes."nvidia"]
  runtime_type = "io.containerd.runc.v2"
```

But containers only get the GPU if they ask for that runtime. Make it the
default instead. K3s rewrites `config.toml` at every start, so change the
template it starts from:

```shell
cd /var/lib/rancher/k3s/agent/etc/containerd/
cp config.toml config.toml.tmpl
```

In `config.toml.tmpl`, under `[plugins."io.containerd.grpc.v1.cri".containerd]`,
add the last line:

```text
[plugins."io.containerd.grpc.v1.cri".containerd]
  snapshotter = "overlayfs"
  disable_snapshot_annotations = true
  default_runtime_name = "nvidia"
```

```shell
systemctl restart containerd
systemctl restart k3s-agent
```

## 6. See the GPU from a container

Nvidia's `deviceQuery` sample, in a container, on the Jetson:

```shell
ctr i pull docker.io/xift/jetson_devicequery:r32.5.0
ctr run --rm --gpus 0 --tty docker.io/xift/jetson_devicequery:r32.5.0 deviceQuery
```

```text
Detected 1 CUDA Capable device(s)

Device 0: "NVIDIA Tegra X1"
...
Result = PASS
```

## 7. Tell Kubernetes about the GPU

Nvidia's device plugin reports each node's GPUs to Kubernetes, so pods can
request one. On `cube01` (check
[its releases](https://github.com/NVIDIA/k8s-device-plugin/releases) for a
newer version):

```shell
kubectl create -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.13.0/nvidia-device-plugin.yml
kubectl get pods -n kube-system | grep nvidia-device-plugin
```

It runs on every node. On the Jetson's, the log ends with:

```text
Detected Tegra platform: /etc/nv_tegra_release found
Registered device plugin for 'nvidia.com/gpu' with Kubelet
```

(It also says it cannot load NVML. That is expected on a Jetson.)

```shell
kubectl describe node cube04 | grep nvidia.com/gpu
```

```text
  nvidia.com/gpu:     1
  nvidia.com/gpu:     1
```

## 8. Run a pod on the GPU

`gpu-test.yaml`, asking for one GPU rather than naming the node:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nvidia-query
spec:
  restartPolicy: OnFailure
  containers:
  - name: nvidia-query
    image: xift/jetson_devicequery:r32.5.0
    command: ["./deviceQuery"]
    resources:
      limits:
        nvidia.com/gpu: 1
  tolerations:
  - key: nvidia.com/gpu
    operator: Exists
    effect: NoSchedule
```

```shell
kubectl create -f gpu-test.yaml
kubectl get pods
kubectl logs nvidia-query
```

```text
deviceQuery, CUDA Driver = CUDART, CUDA Driver Version = 10.2, CUDA Runtime Version = 10.2, NumDevs = 1
Result = PASS
```

Kubernetes placed the pod on the only node with a GPU, and it ran there.
`nodeSelector: {node-type: jetson}` would have done the same by name.
