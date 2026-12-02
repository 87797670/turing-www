---
title: Turing Pi 2 specs
description: "The Turing Pi 2 board's specifications: form factor, power, network switch, storage, USB, display, expansion, fan and serial interfaces."
slug: handbook/reference/turing-pi-2/specs
---

| | |
|---|---|
| **Form factor** | Mini ITX, 17 × 17 cm (6.7 × 6.7 in) |
| **Power** | Standard 24-pin ATX socket |
| **Node slots** | 4 × 260-pin SO-DIMM (DDR4 form) |
| **Network switch** | Realtek RTL8370MB-CG, managed, 1 Gb/s; 10/100/1000 Mb/s, full and half duplex, VLANs |
| **Ethernet ports** | 2 × 1 Gb/s, bridged by default |
| **Storage** | 4 × M.2 (2260 or 2280 NVMe), one per node, on the back<br>2 × SATA III, 6 Gb/s, on node 3<br>microSD slot for the BMC |
| **USB** | 2 × USB 3.0 and a 20-pin USB 3.0 front-panel header, on node 4<br>USB 2.0 OTG, switchable to any one node: the USB-A port on a **2.4**, a USB-C port on a **2.5** (whose USB-A port is node 1's) |
| **Display** | 1 × HDMI, 1 × DSI, on node 1 |
| **Expansion** | 2 × Mini PCIe, on nodes 1 and 2; node 1's has a SIM slot |
| **GPIO** | 40-pin header, Raspberry Pi layout, on node 1 ([differences](/handbook/reference/turing-pi-2/headers-and-buttons/#node-1)) |
| **Fan headers** | 4 × 4-pin Micro JST 1.25 mm, one beside each node<br>1 × 2-pin 12 V case fan header; a **2.5** adds a 4-pin PWM case fan header the BMC controls |
| **RTC battery** | CR2032; CR1220 on a **2.4** |
| **BMC** | Micro USB port for flashing the BMC; 3.3 V serial console header. A **2.5** adds a USB-C console port and a FEL recovery button |
| **Node serial** | 3.3 V UART headers for nodes 2–4; node 1's is on the GPIO header |
| **Buttons** | KEY1 (all nodes on/off), BMC reset; FEL on a **2.5** |
| **Expansion** (2.5) | 8-pin header: I²C, 4 GPIOs, 3.3 V, ground |
| **Switch mode** (2.5) | a switch selects managed or unmanaged |
| **Front panel** | Power and status LEDs, power and reset buttons |

Some of this differs between the **2.4** and **2.5** boards: see
[Board revisions](/handbook/reference/turing-pi-2/board-revisions/).
Which node reaches which port is on [Node slots](/handbook/reference/turing-pi-2/node-slots/);
the headers, switches and buttons are on
[Headers and buttons](/handbook/reference/turing-pi-2/headers-and-buttons/).

## Front

![The front of the Turing Pi 2, with the node slots, ports and headers labelled](../../../../../assets/handbook/e5637c6-TuringPi_V2_interconnection.png)

## Back

![The back of the Turing Pi 2, with the four M.2 slots](../../../../../assets/handbook/ab43914-image.png)
