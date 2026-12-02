---
title: Use a node's serial console
description: "Reach a Turing Pi 2 node's serial console from the BMC, interactively with picocom or one line at a time with tpi, including enabling it on Raspberry Pi OS."
slug: handbook/how-to/turing-pi-2/node-console
---

Each node's serial console is wired to the BMC, so you can watch a node
boot and log in to it with no network and no cable.

**On a Raspberry Pi CM4, turn it on first.** Raspberry Pi OS ships with the
serial console off. Set `enable_uart=1` under `[all]` in `config.txt` on
the boot partition, then restart the node. Any of:

- logged in to the node: `sudo raspi-config`, **Interface Options**,
  **Serial Port**;
- logged in to the node: add the line to `/boot/config.txt` yourself;
- not logged in: [mount the node from the BMC](/handbook/how-to/turing-pi-2/mount-a-node/)
  and edit the file there.

## Interactively, with `picocom`

Log in to the BMC (`ssh root@turingpi.local`) and open the node's port at
115200 baud:

```shell
picocom -b 115200 /dev/ttyS1
```

| Node | Firmware 2.1.0 and newer | 2.0.5 and older |
|---|---|---|
| 1 | `/dev/ttyS1` | `/dev/ttyS2` |
| 2 | `/dev/ttyS2` | `/dev/ttyS1` |
| 3 | `/dev/ttyS3` | `/dev/ttyS4` |
| 4 | `/dev/ttyS4` | `/dev/ttyS5` |

Turn the node on, and its boot log appears; log in at the prompt. Leave
`picocom` with Ctrl-A, Ctrl-X.

## A line at a time, with `tpi`

From the BMC or your computer. `get` prints what the node has written since
the last `get`; `set` types a line.

```shell
tpi uart -n 1 get
tpi uart -n 1 set --cmd 'pi'
tpi uart -n 1 set --cmd 'your-password'
tpi uart -n 1 set --cmd 'uname -a'
tpi uart -n 1 get
```

Slow, but it needs no session and works from a script.

## On this site's firmware

Each node's console is also in the web interface, in the browser. It
replays what the node printed before you opened it, so you see a boot you
were not watching:
[A console to every module](/features/a-console-to-every-module/).
