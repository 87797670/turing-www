---
title: Power nodes on at startup
description: "Which nodes the stock Turing Pi 2 BMC turns on when the board gets power, how to make it a fixed set, and setting USB routing first."
slug: handbook/how-to/turing-pi-2/power-nodes-at-startup
---

**The BMC remembers which nodes were on.** The stock daemon, `bmcd`, saves
each node's power state whenever it changes. When the board gets power, it
turns the nodes that were on back on. A node you had turned off stays off.
So after a power cut the cluster comes back as it was. It restores the
last USB routing too.

This is how the stock daemon in firmware 2.1 behaves, read from
[its source](https://github.com/turing-machines/bmcd); older firmware was
not checked. The firmware on this site behaves the same after a power cut.
On a BMC reboot it also leaves running nodes exactly as they are
([changelog](/changelog/firmware/)).

## Always turn on a fixed set

To have nodes come on at every start, whatever state they were left in,
add a startup script. On the BMC, create `/etc/init.d/S99znodes`:

```sh
#!/bin/sh
# Wait for bmcd to answer, then turn the nodes on.
TPI="tpi --user root --password YOUR-PASSWORD"
until $TPI power status >/dev/null 2>&1; do sleep 1; done

$TPI power on              # all four nodes
# $TPI power on -n 1       # or only node 1
```

and make it executable:

```shell
chmod +x /etc/init.d/S99znodes
```

- **The name matters.** Scripts in `/etc/init.d` run in name order, and
  this one must run after `S94bmcd`, which starts the daemon `tpi` talks to.
- **The password is in the file**, readable by root on the BMC. From
  firmware 2.0 `tpi` refuses to work without it.

## Set USB routing first

**2.4 boards only.** The USB lines of node 1 and node 2's Mini PCIe slots
are shared with the USB OTG port. (A 2.5 gives the slots their own USB
interface, so this does not apply.) While the OTG port is routed to node
1 or 2, a USB device in that node's Mini PCIe slot is not seen. The BMC
restores the last routing at startup; on a new board, or after a factory
reset, that is node 1, as host.

To free node 1's slot, route the port somewhere else once, with
`tpi usb host -n 3`: the BMC remembers it. To be sure of it at every start,
put the same line in the script, before `power on`:

```sh
$TPI usb host -n 3
```

Change the USB routing **before** powering on the nodes it affects; a node
that starts with the wrong routing does not see the device.
