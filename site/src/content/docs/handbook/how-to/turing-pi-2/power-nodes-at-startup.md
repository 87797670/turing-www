---
title: Power nodes on at startup
description: "Make the stock Turing Pi 2 BMC turn some or all nodes on by itself when the board gets power, and set USB routing before it does."
slug: handbook/how-to/turing-pi-2/power-nodes-at-startup
---

The stock BMC turns no node on when the board gets power. After a power
cut, the cluster stays off until someone turns it on. A startup script on
the BMC changes that.

## Turn nodes on

On the BMC, create `/etc/init.d/S99znodes`:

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
interface, so this does not apply.) While the OTG port is routed to node 1 or 2, a USB device in that
node's Mini PCIe slot is not seen. After a cold start, the stock BMC routes
it to node 1, as host.

To free node 1's slot, route the port somewhere else before the nodes come
up. In the same script, before `power on`:

```sh
$TPI usb host -n 3
```

Change the USB routing **before** powering on the nodes it affects; a node
that starts with the wrong routing does not see the device.
