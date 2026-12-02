---
title: How the RK1 boots
description: "The Turing RK1's boot chain, from the RK3588's boot ROM through U-Boot on the eMMC to a system on NVMe, and why a bad bootloader cannot brick it."
slug: handbook/explanation/rk1/how-it-boots
---

Knowing the RK1's boot chain explains three things that otherwise look odd:
why the eMMC must hold an image even when the system runs from NVMe, how
the BMC can flash a module that will not boot, and why it is safe to
experiment with the bootloader.

## From power on to U-Boot

The RK3588 starts in its **boot ROM**, code built into the chip. The ROM
looks for something to load, in order:

1. **SPI flash.** The RK1 has none, so this is skipped.
2. **The eMMC.** At block 64 it finds the *IDB*: the program that sets up
   the memory, and U-Boot's first stage (SPL). That loads the full
   **U-Boot**, from block 16384.
3. **USB.** If nothing bootable was found -- or if the **FORCE_RECOVERY**
   pin is held, which skips straight here -- the ROM waits for a computer
   to send it code over USB. This is *maskrom* mode.

So the start of the eMMC always matters: it holds the bootloader, whatever
disk the system is on.

## From U-Boot to the system

U-Boot then looks for a system to start, in the order of its
`boot_targets` variable. On the Turing RK1 images it is:

```text
boot_targets=mmc1 nvme scsi usb mmc0 pxe dhcp spi
```

| Target | Is |
|---|---|
| `mmc1` | the SD card interface |
| `nvme` | an NVMe drive in the node's M.2 slot |
| `scsi` | SATA |
| `usb` | USB storage |
| `mmc0` | the eMMC |
| `pxe`, `dhcp` | the network |
| `spi` | not fitted on the RK1 |

The first that holds a system wins, which is why an RK1 with a system on
both NVMe and eMMC boots from the NVMe. It is also how you get back into
the eMMC's system when the NVMe one is broken: stop U-Boot and give it a
different order ([how](/handbook/how-to/rk1/boot-from-emmc/)).

## Why it cannot be bricked

The BMC can hold the module's FORCE_RECOVERY pin. Then the boot ROM skips
the eMMC entirely and waits for USB, and the BMC (or a computer, with
`rkdeveloptool`) sends it a small *miniloader*: memory setup plus a stub
that exposes the eMMC over USB. That is how flashing works, through the BMC
or [over USB](/handbook/how-to/rk1/flash-over-usb/), and it works whatever
is on the eMMC, including a broken bootloader.

So building your own bootloader is low-risk. Mainline U-Boot supports the
RK1 (since 2024.04). Building it needs the U-Boot source, an ARM64 cross
compiler, Rockchip's RK3588 memory-init program and ARM Trusted Firmware's
BL31. For U-Boot's output on the node's serial console, set the memory-init
program's UART to the one the board wires to the BMC, with Rockchip's
`ddrbin_tool`:

```text
uart id=9
uart iomux=0
uart baudrate=115200
```
