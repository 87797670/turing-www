---
title: Flash a node from the BMC
description: "Write an OS image onto a compute module through the Turing Pi 2's BMC, from its web interface or with tpi, without a cable to your computer."
slug: handbook/how-to/turing-pi-2/flash-a-node
---

The BMC can write a raw `.img` file straight onto a module's own storage.
It is slower than flashing over a USB cable, but needs nothing but a
browser.

**You need** stock BMC firmware 2.0 or newer
([upgrade](/handbook/how-to/turing-pi-2/upgrade-stock-firmware/)), and an
uncompressed `.img` file: unpack a `.img.xz` or `.zip` first. The image is
written byte for byte; nothing is converted.

:::caution[On a 2.5 board, flash one node at a time]
With two modules waiting to be flashed at once, the stock firmware writes
to whichever it finds first, whatever node you chose
([details](/handbook/reference/turing-pi-2/board-revisions/#known-problems-on-one-revision)).
This site's firmware refuses a module found on another node's port, but
that has not been proven on two modules at once
([the fault](/reference/known-faults/#flashing-a-module-may-not-target-the-module-you-chose)).
:::

:::caution[Nodes 1 and 2: take USB cards out of the Mini PCIe slot]
A USB device in node 1's or 2's Mini PCIe slot, a Zigbee stick say, can
stop the module being found for flashing ("Compute module's USB interface
not found"). Seen on a 2.4. Power the node off and remove the card while
you flash, or flash the module in node 3 or 4
([the report](/reference/known-faults/#flashing-a-module-in-slot-1-or-2-fails-when-a-mini-pcie-card-uses-usb)).
:::

## From the web interface

1. Open the BMC's web interface
   ([how](/handbook/how-to/turing-pi-2/connect-to-the-bmc/)) and go to
   **Flash Node**.

   ![The Flash Node page](../../../../../assets/handbook/a7f9f1f-image.png)

2. Choose the node and the image file, then **Install OS**, and confirm.

   ![Confirming the flash](../../../../../assets/handbook/aeedfca-image.png)

   The BMC power-cycles the node, prepares it, and starts writing while the
   file uploads. The progress can stall in the first few megabytes while
   the node is prepared; it carries on by itself.

   ![Flashing in progress](../../../../../assets/handbook/de3c65e-image.png)

3. After writing, the BMC reads the image back to verify it. Leave it:
   this takes up to about 10 minutes on a large image.

   ![Verifying the written image](../../../../../assets/handbook/78b5bb8-image.png)

4. When it reports success, the node reboots into the new system.

   ![Flashing finished](../../../../../assets/handbook/09a96e5-image.png)

Any error shows under the progress bar.

## With `tpi`

The same, from a shell on the BMC, with the image on the BMC's SD card
([put it there](/handbook/reference/turing-pi-2/bmc/#the-microsd-slot)). Give an
absolute path: a relative one fails after 10 to 15 seconds.

```shell
tpi flash -n 1 -l -i /mnt/sdcard/images/your-image.img
```

The progress counter stays at zero except for the time spent; that is
normal. A small image takes 5 to 11 minutes.

On this site's firmware, the web interface lists the images on the SD
card and flashes one from there, without the upload:
[Flash from the card](/features/flash-from-the-card/).

## How long it takes

About **8 minutes per GB** of image, plus a few minutes to verify. A Turing
RK1 Ubuntu Server image takes about an hour, the Desktop image about an
hour and a half. Flashing over USB is several times faster:
[RK1](/handbook/how-to/rk1/flash-over-usb/),
[CM4](/handbook/how-to/cm4/flash-over-usb/).
