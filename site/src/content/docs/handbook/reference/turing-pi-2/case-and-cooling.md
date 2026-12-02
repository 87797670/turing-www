---
title: Case and cooling
description: "Which cases fit the Turing Pi 2, how much cooling its compute modules need, and where the per-node and case fan headers are."
slug: handbook/reference/turing-pi-2/case-and-cooling
---

## Case

The board is Mini ITX and fits any case built for that form factor.

![A Turing Pi 2 in a Mini ITX case](../../../../../assets/handbook/f59dc6f-image.png)

## Cooling

Every supported module runs without a heatsink, but not for long at full
speed: expect thermal throttling. Fit a heatsink to each module and have at
least one fan moving air over them. In a PC case, or a printed one with a
fan over the modules, passive heatsinks are enough.

## Fan headers

| Header | Where | Connector |
|---|---|---|
| Node fans, ×4 | beside each node slot | 4-pin Micro JST 1.25 mm |
| Case fan, ×1 | near the UART headers | 2-pin, 12 V |
| PWM case fan, ×1 (**2.5**) | | 4-pin, speed set by the BMC |

The community firmware reads the board's temperature sensor and speeds
the PWM fan up and down with it; the web interface's Cooling page, or
`tpi cooling`, can hold it at one step instead
([See what the board sees](/features/see-what-the-board-sees/)). The stock
firmware has no temperature to go by: it runs the fan at the step last set
with `tpi cooling`.

![The node fan headers beside each slot, and the case fan header](../../../../../assets/handbook/2336f34-image.png)
