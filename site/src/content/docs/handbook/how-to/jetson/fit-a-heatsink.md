---
title: Fit a heatsink to a Jetson Orin
description: "Fit Nvidia's Orin heatsink to a Jetson Orin NX or Orin Nano, or adapt a Xavier NX heatsink with a thermal pad when the Orin one is not available."
slug: handbook/how-to/jetson/fit-a-heatsink
---

Orin NX and Orin Nano modules come without a heatsink (only the Orin Nano
Developer Kit has one), and they throttle without one.

## Nvidia's Orin heatsink

![The official Orin heatsink with fan](../../../../../assets/handbook/e0723c8-11524376801949.jpg)

Sold by, among others,
[Waveshare](https://www.waveshare.com/orin-fan-pwm.htm) and
[Silicon Highway](https://www.siliconhighwaydirect.com/product-p/095-0181-000.htm).

1. Screw the bracket to the **back** of the module, with its arms bending
   away from the module.

   ![The bracket on the back of the module](../../../../../assets/handbook/dd662d3-11524392923677.jpg)

2. Lay the heatsink fan-down. Do not touch the thermal paste.

   ![The heatsink fan-down, paste up](../../../../../assets/handbook/8405778-11524376806429.jpg)

3. Lower the module onto it with the screws over their holes. Start each
   screw a few turns, then tighten them in turn, a few turns at a time,
   until they stop.

## A Xavier NX heatsink instead

A Xavier NX heatsink, such as Waveshare's NX-FAN-PWM, has the same holes
and bracket, but the Orin's components are a different height: its core
does not reach the heatsink, and the gap is visible.

![A Xavier NX heatsink](../../../../../assets/handbook/37992ad-11524376808605.png)

![The Orin core's imprint, not touching](../../../../../assets/handbook/0aa2f60-11524376809885.jpg)

![The gap between core and heatsink](../../../../../assets/handbook/885643e-11524376812573.jpg)

Fill the gap with a thermal pad instead of paste:

1. Clean the paste off the heatsink.
2. Put a **0.5 mm** thermal pad on the core. Thermal Grizzly Minus Pad 8,
   30 × 30 × 0.5 mm, is known to work.

   ![The thermal pad](../../../../../assets/handbook/4648357-11524392935965.jpg)

   ![The pad on the core](../../../../../assets/handbook/7917c9b-11524392937245.png)

3. Screw down until the four square coils on the module touch the
   heatsink. The screws do not go all the way in; that is expected.

This was tested under full CPU and GPU load and kept the module cool.
