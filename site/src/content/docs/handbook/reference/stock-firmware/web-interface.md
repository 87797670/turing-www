---
title: The stock web interface
description: "Each page of the stock Turing Pi 2 BMC web interface: Info, Power, USB, Firmware Upgrade and Flash Node, and what each control does."
slug: handbook/reference/stock-firmware/web-interface
---

The web interface of Turing Machines' stock firmware 2.x, at
`https://turingpi.local/` ([connecting](/handbook/how-to/bmc-firmware/connect-to-the-bmc/)).
The login is `root` / `turing` until you change it. The community
firmware's interface is different:
[The web interface](/handbook/reference/bmc-firmware/web-interface/).

![The stock interface's Info page](../../../../../assets/handbook/33482fd-info.png)

The pages show what was true when they loaded. A change made elsewhere, by
`tpi` say, shows after a reload.

## Info

**Storage.** How much of the BMC's flash is free for your own files, and the
SD card's space if one is in.

![The BMC storage gauge](../../../../../assets/handbook/2e37f53-bmc_000.png)

![The SD card gauge](../../../../../assets/handbook/5d93a6c-sdcard.png)

**Backup user data** downloads, as one archive, every file you have changed
or added on top of the firmware. It takes from a few seconds to a minute.
Firmware upgrades keep these files anyway; the backup is for restoring or
moving to another board.

:::caution[The backup holds your secrets]
It includes the BMC's SSH host keys, its TLS key and any password files.
Keep it somewhere safe, and if it may have leaked,
[regenerate the certificate](/handbook/how-to/stock-firmware/replace-the-certificate/#regenerate-the-self-signed-certificate)
and change your passwords.
:::

**Network interfaces.** Each interface's IP and MAC address. **Reset
network** restarts the on-board switch; it takes about 5 seconds.

## Power

Turns each node on or off.

## USB

Routes the USB OTG port to one node, as host or device. One node at a time.

## Firmware Upgrade

Upgrades the BMC from a `.tpu` file, keeping your files: see
[Upgrade the stock firmware](/handbook/how-to/stock-firmware/upgrade/).
Not available before 2.0.

## Flash Node

Writes an OS image onto a node's module: see
[Flash a node from the BMC](/handbook/how-to/bmc-firmware/flash-a-node/).
