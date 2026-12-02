---
title: Give the BMC a fixed address
description: "Set a static IP address, gateway and DNS servers on the Turing Pi 2 BMC, from its web interface or with tpi, so it no longer depends on DHCP."
slug: handbook/how-to/bmc-firmware/set-a-fixed-address
---

The simplest way is a DHCP reservation for the BMC in your router: nothing
changes on the board. To set the address on the BMC itself:

## From the web interface

1. Open the **Network** page and, on the address card, choose **Static**.
2. Give the address with its prefix (`192.168.1.100/24`), the gateway, and
   at least one DNS server. The page refuses a gateway outside the subnet,
   and warns when there is no DNS server: without one the board cannot
   resolve its time servers.
3. **Apply.** The page stops answering at the old address. Open it at the
   new one and press **Keep it** within the time shown. If you do not, the
   board puts the old address back by itself, so a mistake cannot lock you
   out.

## With `tpi`

```shell
tpi network address apply --static 192.168.1.100/24 --gateway 192.168.1.1 --dns 192.168.1.1
```

then confirm it from the new address, with the token the first command
printed:

```shell
tpi --host 192.168.1.100 network address confirm TOKEN
```

To go back to DHCP, `tpi network address apply --dhcp`, then confirm the
same way. The whole story, VLANs included:
[Segment the network](/guides/segment-the-network/).

## On stock firmware

The stock firmware has no address setting; edit its network file. Log in as
root ([how](/handbook/how-to/bmc-firmware/connect-to-the-bmc/)) and:

1. **Address.** In `/etc/network/interfaces`, change the `br0` block from
   `dhcp` to `static`. For 192.168.1.100/24 with the gateway at 192.168.1.1:

   ```text
   auto br0
   iface br0 inet static
     bridge-ports node1 node2 node3 node4 ge0 ge1
     address 192.168.1.100
     netmask 255.255.255.0
     gateway 192.168.1.1
     pre-up /etc/network/nfs_check
     wait-delay 15
     hostname $(hostname)
   ```

   Stock 2.0 and older has an `eth0` block instead, with no
   `bridge-ports` line; change that one the same way.

2. **DNS.** Replace the `nameserver` lines in `/etc/resolv.conf` with your
   own, for example `nameserver 192.168.1.1`.

3. **Apply it** with `/etc/init.d/S40network restart`, and reconnect to the
   new address. Check it with `ip addr` and `ip route`.

The change survives reboots and firmware upgrades
([why](/handbook/explanation/bmc-firmware/the-bmc/#how-its-storage-is-layered)).
If you lock yourself out, the
[serial console](/handbook/how-to/turing-pi-2/serial-console/) still works.
