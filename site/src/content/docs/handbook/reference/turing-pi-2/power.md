---
title: Power
description: "How the Turing Pi 2 is powered: the 24-pin ATX socket, a PicoPSU or a PC power supply, and how long the BMC takes to start."
slug: handbook/reference/turing-pi-2/power
---

The board and all four modules are powered through one standard 24-pin ATX
socket. Two ways to feed it:

- **A PicoPSU** ([Turing Pi's](https://turingpi.com/product/pico-psu/))
  plugged straight into the socket. It needs a 12 V
  [external supply](https://turingpi.com/product/power-supply/) with a
  2.5 × 5.5 mm barrel plug.
- **An ATX power supply**, as in a PC case.

The connector fits one way round. Push it in until the latch on its side
clicks; a half-seated plug gives intermittent power.

![The 24-pin ATX socket with a PicoPSU fitted](../../../../../assets/handbook/e95b9ec-image.png)

## When power comes on

The BMC starts by itself as soon as the socket has power; the nodes do
not. The BMC takes **10 to 20 seconds** to boot, and up to **2 minutes**
the first time, while it generates its SSH and TLS keys. Its serial
console shows the boot as it happens.

Nodes are then turned on from the BMC, with [KEY1](/handbook/reference/turing-pi-2/headers-and-buttons/#buttons),
or with the case's power button.

On a **2.4** board, the BMC drives the nodes' power directly, so rebooting
the BMC also power-cycles the nodes. A **2.5** keeps them running
([Board revisions](/handbook/reference/turing-pi-2/board-revisions/)).
