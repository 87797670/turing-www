---
title: Set up JetPack on a Jetson Orin
description: "After flashing a Jetson Orin on a Turing Pi 2: install JetPack, set the power mode and fan profile, and add TensorFlow or PyTorch."
slug: handbook/how-to/jetson/set-up-jetpack
---

Flashed by hand ([how](/handbook/how-to/jetson/flash-orin/)), an Orin has
Jetson Linux but not JetPack: no CUDA, cuDNN or TensorRT yet. Log in to it
over SSH for all of this.

## Install JetPack

```shell
sudo apt update
sudo apt -y full-upgrade
sudo apt install --fix-broken -o Dpkg::Options::="--force-overwrite"
sudo reboot
```

then:

```shell
sudo apt -y install nvidia-jetpack
sudo reboot
```

## Power mode

The modules do not all start in their fastest mode
([the modes](/handbook/reference/jetson/orin-nx-and-nano/#power-modes)).
To see the current one, and change it:

```shell
sudo nvpmodel -q
sudo nvpmodel -m 0
```

On the desktop, the power menu at the top right does the same.

## Fan profile

The default profile is `quiet`. For sustained load, `cool` is still
fairly quiet:

```shell
sudo sed -i 's/FAN_DEFAULT_PROFILE .*/FAN_DEFAULT_PROFILE cool/' /etc/nvfancontrol.conf
sudo rm /var/lib/nvfancontrol/status
sudo systemctl restart nvfancontrol
```

Put `quiet` in place of `cool` to go back.

## TensorFlow or PyTorch

Nvidia builds both for each JetPack release, and publishes the wheels per
release under
[developer.download.nvidia.com/compute/redist/jp](https://developer.download.nvidia.com/compute/redist/jp/).
Install the one that matches your JetPack:

```shell
JP=$(apt-cache show nvidia-jetpack | grep -m1 Version | grep -oP '(?<=: ).*?(?=-)' | tr -d '.')
URL=https://developer.download.nvidia.com/compute/redist/jp/v$JP

# TensorFlow
sudo pip3 install --no-cache "$URL/tensorflow/$(curl -s $URL/tensorflow/ | grep -oP 'tensorflow-.*?\.whl' | sort -V | tail -n 1)"

# PyTorch
sudo pip3 install --no-cache "$URL/pytorch/$(curl -s $URL/pytorch/ | grep -oP 'torch-.*?\.whl' | sort -V | tail -n 1)"
```

Nvidia's own install guides list the system packages each one needs:
[TensorFlow](https://docs.nvidia.com/deeplearning/frameworks/install-tf-jetson-platform/),
[PyTorch](https://docs.nvidia.com/deeplearning/frameworks/install-pytorch-jetson-platform/).
