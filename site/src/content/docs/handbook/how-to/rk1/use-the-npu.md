---
title: Run a model on the RK1's NPU
description: "Get a model onto the Turing RK1's 6 TOPS NPU: convert it to RKNN with RKNN-Toolkit2 on a PC, then run it on the module with the RKNN runtime."
slug: handbook/how-to/rk1/use-the-npu
---

The RK3588's NPU runs models in Rockchip's own format, **RKNN** (`.rknn`
files). A model from anywhere else -- Caffe, TensorFlow, TFLite, ONNX,
Darknet, PyTorch -- is converted first, on a PC, then run on the RK1.

Rockchip's tools change often, and their own repository is the reference
for versions and dependencies:
[airockchip/rknn-toolkit2](https://github.com/airockchip/rknn-toolkit2).
It holds the PC toolkit (`rknn-toolkit2/`), the runtime for the board
(`rknpu2/`) and examples for both. The older
[rockchip-linux/rknpu2](https://github.com/rockchip-linux/rknpu2) is
where older guides point.

## 1. Install RKNN-Toolkit2 on a PC

An x86-64 Linux machine (Ubuntu). In a virtual environment, so its pinned
dependencies do not collide with anything else:

```shell
sudo apt install virtualenv python3 python3-dev python3-pip \
  libxslt1-dev zlib1g zlib1g-dev libglib2.0-0 libsm6 libgl1-mesa-glx libprotobuf-dev gcc
git clone https://github.com/airockchip/rknn-toolkit2.git
cd rknn-toolkit2/rknn-toolkit2
virtualenv -p /usr/bin/python3 venv
source venv/bin/activate
```

Then install the requirements file and the `rknn_toolkit2` wheel that
match your Python version, both under `packages/`. It is installed when
this works:

```shell
python3 -c 'from rknn.api import RKNN'
```

## 2. Convert the model

The toolkit's Python API loads a model, optionally quantises it (to 8-bit
integers, or a hybrid), and exports a `.rknn` file. Start from the
conversion demos in `rknn-toolkit2/examples`: each converts one
kind of model end to end. The toolkit can also simulate the NPU on the PC,
to check the converted model's output and the accuracy lost to quantisation
before you move it.

## 3. Run it on the RK1

The RK1 needs the RKNN runtime library (`librknnrt`, under
`rknpu2/runtime`), and your program uses its API to load the `.rknn` file
and run it. The examples in `rknpu2/examples` build for the RK3588 and show the whole loop; the
toolkit can also push a model to a connected RK1 and time it there.
