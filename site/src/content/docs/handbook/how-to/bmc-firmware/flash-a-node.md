---
title: Flash a node from the BMC
description: "Write an OS image onto a compute module through the Turing Pi 2's BMC, from its web interface or with tpi, without a cable to your computer."
slug: handbook/how-to/bmc-firmware/flash-a-node
---

The BMC can write a raw `.img` file straight onto a module's own storage.
It is slower than flashing over a USB cable, but needs nothing but a
browser.

**You need** an
uncompressed `.img` file: unpack a `.img.xz` or `.zip` first. The image is
written byte for byte; nothing is converted.

:::caution[On a 2.5 board, flash one node at a time]
With two modules in flashing mode at once, the BMC may not write to the one
you chose. The community firmware refuses a module it finds on another
node's port, but that has not yet been proven with two modules at once; the
stock firmware writes to whichever it finds first
([details](/reference/known-faults/#flashing-a-module-may-not-target-the-module-you-chose)).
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
   ([how](/handbook/how-to/bmc-firmware/connect-to-the-bmc/)) and go to
   **Flash Node**, under Nodes.
2. Choose the node and the image: a file from your computer, or one already
   on the BMC's SD card, which the page lists, saying which can be written
   and why the rest cannot
   ([Flash from the card](/features/flash-from-the-card/)). A SHA-256 is
   optional; given one, the BMC checks the image against it.
3. **Install OS**, and confirm. The BMC puts the node in flashing mode and
   writes while the file transfers.
4. After writing, the BMC checks what it wrote (the CRC). Leave it: this
   takes up to about 10 minutes on a large image. **Skip CRC** saves the
   time, at the cost of not noticing a bad write.
5. When it reports success, the node reboots into the new system.

Any error shows on the page. A flash that fails or is cancelled turns the
node off and puts the USB routing back as it was.

## With `tpi`

From your computer, `tpi` uploads the image as the web interface does:

```shell
tpi flash -n 1 -i your-image.img
```

From a shell on the BMC, with the image on its SD card
([put it there](/handbook/reference/turing-pi-2/bmc/#the-microsd-slot)),
add `-l` and give an absolute path. `tpi sdcard` lists what is on the card
and which files can be flashed:

```shell
tpi sdcard
tpi flash -n 1 -l -i /mnt/sdcard/images/your-image.img
```

`--sha256` checks the image against a checksum you give; `--skip-crc` skips
the check after writing.

## How long it takes

About **8 minutes per GB** of image, plus a few minutes to verify. A Turing
RK1 Ubuntu Server image takes about an hour, the Desktop image about an
hour and a half. Flashing over USB is several times faster:
[RK1](/handbook/how-to/rk1/flash-over-usb/),
[CM4](/handbook/how-to/cm4/flash-over-usb/).
