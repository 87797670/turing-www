---
title: Power nodes on at startup
description: "Which nodes the Turing Pi 2 BMC turns on when the board gets power, how to make it a fixed set instead, and setting USB routing first."
slug: handbook/how-to/bmc-firmware/power-nodes-at-startup
---

**The BMC remembers which nodes were on.** It saves each node's power state
whenever it changes, and when the board gets power it turns the nodes that
were on back on. A node you had turned off stays off. So after a power cut
the cluster comes back as it was. It restores the last USB routing too.

A reboot of the BMC alone is different. On a **2.5** the community firmware
leaves running nodes exactly as they are. On a **2.4** the BMC drives the
nodes' power itself, so any BMC reboot power-cycles all four
([why](/handbook/reference/turing-pi-2/board-revisions/#bmc)).

The stock firmware also restores the saved state at power-on (read from the
source of its daemon, firmware 2.1).

## Always turn on a fixed set

To have nodes come on at every start, whatever state they were left in,
add a startup script. On the BMC, create `/etc/init.d/S99znodes`:

```sh
#!/bin/sh
# Wait for bmcd to answer, then turn the nodes on.
until tpi power status >/dev/null 2>&1; do sleep 1; done

tpi power on              # all four nodes
# tpi power on -n 1       # or only node 1
```

and make it executable:

```shell
chmod +x /etc/init.d/S99znodes
```

**The name matters.** Scripts in `/etc/init.d` run in name order, and this
one must run after `S94bmcd`, which starts the daemon `tpi` talks to.

On stock firmware 2.0 and newer, `tpi` on the BMC needs the login too:
write `tpi --user root --password YOUR-PASSWORD` for each `tpi`, and know
that the password is then in the file. The community firmware's `tpi` on the
BMC needs none.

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
tpi usb host -n 3
```

Change the USB routing **before** powering on the nodes it affects; a node
that starts with the wrong routing does not see the device.
