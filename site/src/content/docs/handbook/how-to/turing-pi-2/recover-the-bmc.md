---
title: Recover the stock BMC
description: "Get a stock Turing Pi 2 BMC that no longer boots, or no longer lets you in, working again: safe mode, fixing your files, and recovery mode."
slug: handbook/how-to/turing-pi-2/recover-the-bmc
---

These steps are for **stock** firmware. For the firmware on this site, see
[Recover a bad flash](/guides/recover-a-bad-flash/).

What safe and recovery mode are, and why your files survive both:
[What the BMC does](/handbook/explanation/turing-pi-2/the-bmc/#when-it-will-not-boot).

## Boot into safe mode

Safe mode starts the BMC with factory settings for one boot. None of your
files are removed.

1. Restart the BMC: press **BMC RESET**, or remove and restore power. On a
   **2.4** board this also power-cycles the nodes.
2. As it starts, hold **KEY1** for **5 seconds**.

On the [serial console](/handbook/how-to/turing-pi-2/serial-console/) you
see:

```text
PREINIT: Starting
PREINIT: Entering safemode
```

Logged in, this confirms it:

```shell
$IS_SAFEMODE && echo "in safe mode"
```

## Fix the file that broke it

In safe mode your changes are not applied, but they are there to edit.
Mount them:

```shell
mount_overlay && cd /mnt/overlay/upper
```

The files you changed are under this directory, at their usual paths: a
broken `/etc/ssh/sshd_config` is `etc/ssh/sshd_config` here. Fix or delete
it, then `reboot`. The BMC starts normally, with your files.

## Recovery mode

If safe mode does not help, hold **KEY1** for **15 seconds** as the BMC
starts. It also enters recovery mode by itself when it finds no system to
boot.

- **Running from its internal flash**, it tries to boot over the network by
  DHCP, then offers a U-Boot console over the network (netconsole).
- **Running from an SD card**, it presents the card to a computer over
  USB as a storage device, so you can rewrite it.

From there the way back is a fresh firmware image:
[Upgrade the stock firmware](/handbook/how-to/turing-pi-2/upgrade-stock-firmware/).
