---
title: Use a node's serial console
description: "Reach a Turing Pi 2 node's serial console through the BMC: in the browser, with picocom on the BMC, or a line at a time with tpi."
slug: handbook/how-to/bmc-firmware/node-console
---

Every node's serial console is wired to the BMC, so you can watch a node
boot and log in to it without a cable or a network connection to the node.

**On a Raspberry Pi CM4, turn it on first.** Raspberry Pi OS ships with the
serial console off. Set `enable_uart=1` under `[all]` in `config.txt` on
the boot partition, then restart the node. Any of:

- logged in to the node: `sudo raspi-config`, **Interface Options**,
  **Serial Port**;
- logged in to the node: add the line to `/boot/config.txt` yourself;
- not logged in: [mount the node from the BMC](/handbook/how-to/bmc-firmware/mount-a-node/)
  and edit the file there.

## In the browser

Open the web interface's **Console** page and pick the node. It replays what
the node printed before you opened it, so a boot you were not watching is
still there to read, and what you type goes to the node.

The console needs a certificate your browser trusts; clicking through the
warning is not enough:
[Your own certificate](/guides/your-own-certificate/).
More: [A console to every module](/features/a-console-to-every-module/).

## On the BMC, with `picocom`

Log in to the BMC (`ssh root@turingpi.local`) and open the node's console
device, `/dev/ttyNode1` to `/dev/ttyNode4`, numbered as on the board:

```shell
picocom /dev/ttyNode1
```

Turn the node on, and its boot log appears; log in at the prompt. Leave
`picocom` with Ctrl-A, Ctrl-X. It shows the same as the web console, and
both can be open at once.

- **Not `/dev/ttyS1` to `/dev/ttyS4`.** The daemon reads the ports itself and
  locks them, so `picocom` refuses them with `cannot lock`.
- **The speed is the node's setting**, 115200 unless changed; a `-b` given to
  `picocom` has no effect. To change it, for a module whose console runs at
  1500000 say, edit the node on the **Power Control** page and set its
  console speed (or `uart_baud` through [the API](/reference/api/nodes/)).

The console devices arrived in firmware v2.49.0.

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

## On stock firmware

There is no browser console, and `picocom` opens the port directly, at
115200 baud. Which port is which node depends on the version:

| Node | Stock 2.1.0 and newer | Stock 2.0.5 and older |
|---|---|---|
| 1 | `/dev/ttyS1` | `/dev/ttyS2` |
| 2 | `/dev/ttyS2` | `/dev/ttyS1` |
| 3 | `/dev/ttyS3` | `/dev/ttyS4` |
| 4 | `/dev/ttyS4` | `/dev/ttyS5` |

```shell
picocom -b 115200 /dev/ttyS1
```
