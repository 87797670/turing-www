---
title: Headers and buttons
description: "The Turing Pi 2's serial headers for the BMC and each node, the HDMI switch settings per module, the front-panel header, KEY1 and BMC reset."
slug: handbook/reference/turing-pi-2/headers-and-buttons
---

## Serial (UART)

Every UART on the board is **3.3 V**. A 5 V adapter can damage it.

### BMC

The BMC's console is on the header near the buttons at the top edge of the
board. The BMC runs Linux, and this is its login console. A **2.5** board
also has a USB-UART converter built in: a USB-C cable to the BMC's console
port is enough, with no TTL adapter.

![The BMC's UART header beside the buttons](../../../../../assets/handbook/0ea5eab-image.png)

### Node 1

Node 1's UART is on the 40-pin GPIO header; the pinout follows the module's
own. For a Raspberry Pi module:

![The Raspberry Pi 40-pin GPIO pinout](../../../../../assets/handbook/6b114d0-image.png)

The header differs from a Raspberry Pi's or a Jetson's:

- **Pins 8 and 10.** The module's debug UART goes to the BMC, so these pins
  carry a second UART on a Jetson and are not connected on a CM4.
- **Pin 17 on a 2.4 board is ground**, not 3.3 V. Check that this does not
  clash with anything you plug into the header. On a **2.5** it is 3.3 V,
  as on a Raspberry Pi.

### Nodes 2 to 4

On the top edge near the BMC buttons and micro USB port, marked
`UART2 DEBUG` 2 to 4. The Turing RK1 and the Jetson modules use them. A
Raspberry Pi CM4 has no second UART, so it uses none.

How to open any of these consoles:
[Open a serial console](/handbook/how-to/turing-pi-2/serial-console/).

## HDMI switch (SW1)

Raspberry Pi and Jetson modules put HDMI out on different pins. The
four-way switch SW1 selects which, for the module in node 1.

![The four-way SW1 switch](../../../../../assets/handbook/3092fe9-image.png)

| Module in node 1 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Raspberry Pi CM4 | on | off | off | on |
| Jetson | off | on | on | off |
| Turing RK1 | off | off | off | off |

## Front panel

The front-panel header has the pins a PC case expects: power LED, status
LED, power button and reset button.

![The front-panel header pinout](../../../../../assets/handbook/a78bc6f-image.png)

## Buttons

![KEY1 and BMC RESET on the board](../../../../../assets/handbook/3bf121b-image.png)

**KEY1** does what the case's power button does. A press while any node is
on turns every node off; a long press turns on the nodes that are off.

**BMC RESET**, in the corner, hard-resets the BMC. The BMC does not get to
write out its buffers, so recent changes to its settings can be lost. It is
for a BMC that no longer answers.
