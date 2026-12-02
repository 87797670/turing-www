---
title: The stock BMC API
description: "The HTTP API of Turing Machines' stock BMC firmware 2.0.x: authentication, and every opt and type the web interface and tpi use."
slug: handbook/reference/stock-firmware/api
---

The stock BMC's daemon, `bmcd`, serves an HTTP API; its web interface and
`tpi` both use it. This page describes it as of stock firmware **2.0.3**.
The community firmware answers most of these calls too, but from v2.55.0
only over POST, never GET, for anything that changes state; its API is
larger, and documented:
[The API](/reference/api/).

## Authentication

From 2.0.0 every request must be authenticated, one of two ways.

**Bearer token.** Ask for one:

```shell
curl -k -X POST https://turingpi.local/api/bmc/authenticate \
  -d '{"username":"root", "password":"turing"}'
```

and send it with each request:

```shell
curl -k 'https://turingpi.local/api/bmc?opt=get&type=usb' \
  -H "Authorization: Bearer TOKEN"
```

The token lasts as long as `authentication.token_expires` in
`/etc/bmcd/config.yaml` says; 3 hours by default.

**Basic.** `root:turing`, base64-encoded:

```shell
curl -k 'https://turingpi.local/api/bmc?opt=get&type=usb' \
  -H "Authorization: Basic $(echo -n 'root:turing' | base64)"
```

`-k` accepts the BMC's self-signed certificate.

## Requests

Every request is a GET to `/api/bmc?opt=OPT&type=TYPE&…`, and the answer is
JSON, `[{"response": …}]`. The shape is kept for compatibility with older
clients. `node` counts from 0: `node=0` is node 1.

| `type` | `opt` | Parameters | Does |
|---|---|---|---|
| `power` | `set` | `node1`…`node4` = `0` or `1` | turns the given nodes off or on: `opt=set&type=power&node1=0&node3=1` |
| `power` | `get` | | each node's power state |
| `reset` | `set` | `node` | resets one node |
| `usb` | `set` | `node`, `mode` | routes USB ([modes](#usb-modes)) |
| `usb` | `get` | | `mode`, `node`, and `route`: the BMC or the USB connector |
| `usb_boot` | `set` | `node` | puts a node in USB boot mode; on a CM4, pulls `nRPIBOOT` (pin 93) low |
| `clear_usb_boot` | `set` | `node` | clears it |
| `node_to_msd` | `set` | `node` | reboots a node as a USB mass storage device |
| `uart` | `set` | `cmd` | writes `cmd` to the node's serial port |
| `uart` | `get` | `encoding` (`utf8` default, `utf16`, `utf16le`, `utf16be`, `utf32`, `utf32le`, `utf32be`) | reads, and clears, what the node has printed |
| `network` | `set` | | resets the network switch |
| `sdcard` | `get` | | the microSD card's `total`, `use` and `free` bytes |
| `info` | `get` | | network interfaces with addresses, and BMC and SD storage |
| `other` | `get` | | `api`, `version`, `buildtime`, and eth0's `ip` and `mac` |
| `about` | `get` | | as `other`, plus `buildroot` and `build_version` |
| `reboot` | `set` | | reboots the BMC (on a **2.4**, the nodes too) |
| `reload` | `set` | | restarts `bmcd` |
| `flash` | `set` | `length`, `local`, `file` | starts writing an image to a node |
| `firmware` | `set` | `length`, `local`, `file` | starts upgrading the BMC |
| `flash` | `get` | | progress of either |
| `nodeinfo` | | | removed in 2.0.0; answers empty |

`flash` and `firmware` answer with a `handle`. Upload the data to
`/api/bmc/upload/HANDLE`, or cancel with `/api/bmc/upload/HANDLE/cancel`.
With `local`, the BMC reads the image from its own file system at `file`
instead.

## USB modes

| `mode` | Mode | Routed to |
|---|---|---|
| 0 | host | USB connector |
| 1 | device | USB connector |
| 2 | flash (host) | USB connector |
| 3 | flash (device) | USB connector |
| 4 | host | BMC |
| 5 | device | BMC |
| 6 | flash (host) | BMC |
| 7 | flash (device) | BMC |
