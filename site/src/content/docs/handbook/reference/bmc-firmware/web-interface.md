---
title: The web interface
description: "Each page of the community Turing Pi 2 BMC web interface: the dashboard, the nodes, the network, cooling, firmware, maintenance and security."
slug: handbook/reference/bmc-firmware/web-interface
---

The web interface of the community firmware, BMC-UI **4.8**, which ships
with firmware v2.57.0. It is at **https://turingpi.local/**
([connecting](/handbook/how-to/bmc-firmware/connect-to-the-bmc/)), and you
can [try it in the demo](/demo/) without a board.

On a board still on the factory password, the only page is the one that
sets a new password. The pages are grouped in the sidebar as below.

## Dashboard

What the board is running: the firmware, daemon, interface, kernel and
Buildroot versions, the API version, and the board's model, serial number
and name. The BMC's own controls are here too: **reboot** the BMC, or
**reload** its daemon. On a **2.4** a BMC reboot power-cycles the nodes,
and the dialog says so.

## Nodes

| Page | Does |
|---|---|
| **Power Control** | turns each node on or off, or restarts it, and shows how long each has been on; names each node and its module, and sets the speed of its serial console |
| **Console** | each node's serial console, with what it printed before you opened it ([how](/handbook/how-to/bmc-firmware/node-console/)) |
| **Flash Node** | writes an OS image to a node, from your computer or the BMC's SD card ([how](/handbook/how-to/bmc-firmware/flash-a-node/)) |
| **USB** | routes the USB OTG port to one node, as host or device |

## Network

| Page | Does |
|---|---|
| **Network** | the BMC's address, DHCP or static, applied then confirmed ([how](/handbook/how-to/bmc-firmware/set-a-fixed-address/)), and the board's name |
| **Switch** | the on-board switch: each port's link and counters, VLANs, and LACP on the two uplinks ([Segment the network](/guides/segment-the-network/)) |

## System

| Page | Does |
|---|---|
| **Cooling** | the board's temperature, the fan's step and the temperature trip behind it; the fan can be held at a step, or left to follow the temperature ([more](/features/see-what-the-board-sees/)) |
| **Firmware** | the firmware the board could install, from every configured source, with how each was verified, and install one; from v2.58.0 also cancel one waiting for the next boot ([more](/features/pick-a-version/)) |
| **Maintenance** | the time servers and how the clock is doing on them; **back up** the board's settings (name, time servers, firmware sources, node names) to a file, and **restore** them |
| **Security** | the password, the trusted proxy, and the HTTPS certificate: what it serves, its fingerprint, and installing your own ([Your own certificate](/guides/your-own-certificate/)) |

The interface reads everything from the board's API, so whatever a page
does can be scripted too: [tpi](/handbook/reference/bmc-firmware/tpi/),
[the API](/reference/api/).

The stock firmware's interface has five pages:
[The stock web interface](/handbook/reference/stock-firmware/web-interface/).
