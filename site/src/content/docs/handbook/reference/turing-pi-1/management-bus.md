---
title: Turing Pi 1 management bus
description: "The Turing Pi 1's I2C cluster management bus: its devices and addresses, the power and status registers for each node, user memory and the RTC."
slug: handbook/reference/turing-pi-1/management-bus
---

The cluster management bus (CMB) is an I2C bus that every node can reach,
as I2C bus 1 on the module's GPIO 44 and 45
([setting it up](/handbook/how-to/turing-pi-1/use-the-management-bus/)).

| Address | Device | |
|---|---|---|
| `0x57` | I2C expander ([DS4520](https://www.analog.com/media/en/technical-documentation/data-sheets/ds4520.pdf)) | node power and status, 64 bytes of user EEPROM |
| `0x5C` | Ethernet switch (RTL8370) | |
| `0x6F` | real-time clock ([MCP7940N](http://ww1.microchip.com/downloads/en/DeviceDoc/MCP7940N-Battery-Backed-I2C-RTCC-with-SRAM-20005010G.pdf)) | time, alarms, 64 bytes of battery-backed SRAM |

There is also an external I2C header for more devices, such as a display:

| 1 | 2 | 3 | 4 |
|---|---|---|---|
| GND | VCC | SCL | SDA |

## I2C expander, `0x57`

| Register | |
|---|---|
| `0x00`–`0x3F` | 64 bytes of user EEPROM, `0x00` by default |
| `0xF2` | control: node power, `0xFF` by default (all on) |
| `0xF8` | status: which nodes are fitted and on |
| `0xFA`–`0xFF` | 6 bytes of user SRAM |

### Node bits

Registers `0xF2` and `0xF8` use the same bit for each node. The order is
not the obvious one:

| Bit | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| **Node** | 5 | 6 | 7 | 4 | 3 | 2 | 1 (master) | – |
| **Mask** | `0x80` | `0x40` | `0x20` | `0x10` | `0x08` | `0x04` | `0x02` | |

In `0xF2`, a 1 is power on. In `0xF8`, a 1 means a module is fitted **and**
on; 0 means it is missing or off. So `0x0E` with `0xF2` at `0xFF` means
nodes 1, 2 and 3 are fitted.

## Real-time clock, `0x6F`

Keeps time on its battery when the board has no power, and records when
power failed and came back.

| Register | |
|---|---|
| `0x00`–`0x06` | time and date |
| `0x07`–`0x09` | configuration and trimming |
| `0x0A`–`0x10` | alarm 0 |
| `0x11`–`0x17` | alarm 1 |
| `0x18`–`0x1F` | power-fail and power-up time stamps |
| `0x20`–`0x5F` | 64 bytes of user SRAM, kept by the battery |
