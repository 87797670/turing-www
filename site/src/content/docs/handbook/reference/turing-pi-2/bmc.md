---
title: BMC hardware
description: "The Turing Pi 2 BMC's hardware: Allwinner T113-S3, memory, NAND flash, its microSD slot, the file systems the slot takes, and its default login."
slug: handbook/reference/turing-pi-2/bmc
---

| | |
|---|---|
| **SoC** | Allwinner T113-S3 |
| **CPU** | 2 × ARM Cortex-A7 |
| **Memory** | 128 MB DDR3 |
| **Storage** | NAND flash: 128 MB on a 2.4 (MX35LF1GE4AB, 1 Gbit), 256 MB on a 2.5 |
| **Extra storage** | microSD slot, on the back of the board |
| **Console** | 3.3 V UART header ([where](/handbook/reference/turing-pi-2/headers-and-buttons/#bmc)), 115200 baud |
| **Factory login** | `root` / `turing`, for SSH, the serial console and the web interface. The community firmware makes you change it first |
| **Host name** | `turingpi`, announced over mDNS as `turingpi.local`; changeable on the community firmware |

## The microSD slot

The BMC mounts a card in the slot at **`/mnt/sdcard`** when it starts. It
is the place for images to flash, scripts and anything too big for the
BMC's own storage.

| File system | |
|---|---|
| **exFAT** | the best choice if the card is also used on Windows |
| **ext4** | fine |
| **NTFS** | works; eject it properly on Windows, or Linux may mount it read-only |
| **FAT32** | works, but takes no file over 4 GB, which rules out larger OS images |

## Storage space

The web interface's **Dashboard** shows how much of the BMC's flash is free
for your files, and so does `tpi health` (the stock interface: its **Info**
page). The system's own image and your writable layer
([how they fit](/handbook/explanation/bmc-firmware/the-bmc/#how-its-storage-is-layered))
share the flash; your layer can grow into the space left.
