---
title: Safe mode and factory reset
description: "Get into a Turing Pi 2 BMC that no longer boots properly or lets you in: safe mode, fixing a broken file, a forgotten password, a factory reset."
slug: handbook/how-to/bmc-firmware/safe-mode
---

Safe mode and the factory reset work the same on the community firmware and
the stock firmware. If the trouble began with a firmware update, start with
[Recover a bad flash](/guides/recover-a-bad-flash/) instead: the community
firmware has usually undone a bad update by itself.

What safe and recovery mode are, and why your files survive both:
[What the BMC does](/handbook/explanation/bmc-firmware/the-bmc/#when-it-will-not-boot).

## Boot into safe mode

Safe mode starts the BMC with factory settings for one boot. None of your
files are removed.

1. Press and hold **BMC RESET** and **KEY1** together.
2. Release **BMC RESET**, count to five, then release **KEY1**.

The BMC restarts, which on a **2.4** board also power-cycles the nodes. It
comes up with its factory network settings, SSH on, and the login
`root` / `turing`.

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

**Forgotten the root password?** Either way below works; then `reboot`.

- Delete `/mnt/overlay/upper/etc/shadow`. The password goes back to the
  factory one, `turing`.
- Or add your SSH public key to
  `/mnt/overlay/upper/root/.ssh/authorized_keys`, log in with it after the
  reboot, and set a new password with `passwd`.

## Reset it to factory settings

To throw away **all** your changes for good -- settings, keys, files --
delete the writable layer. In safe mode, without running `mount_overlay`
first, check the volume is there:

```shell
ubinfo -d 0 -n 2
```

then delete it, and reboot:

```shell
ubirmvol /dev/ubi0 -N overlay
reboot
```

The BMC starts as it was when its firmware was installed.

## Settings lost at every reboot

If the BMC comes back with the factory password and a new certificate after
every reboot, it is starting in safe mode by itself, because the volume
holding your changes will not mount. The community firmware says so in a
banner on every page, with a button to repair it:
[Recover a bad flash](/guides/recover-a-bad-flash/#if-the-board-comes-up-but-forgets-its-settings-at-every-reboot).

## Recovery mode

If safe mode does not help, hold **KEY1** for **15 seconds** as the BMC
starts. It also enters recovery mode by itself when it finds no system to
boot.

- **Running from its internal flash**, it tries to boot over the network by
  DHCP, then offers a U-Boot console over the network (netconsole).
- **Running from an SD card**, it presents the card to a computer over
  USB as a storage device, so you can rewrite it.

From there the way back is a fresh firmware image from an SD card:
[Install](/guides/install/) for the community firmware, or
[Upgrade the stock firmware](/handbook/how-to/stock-firmware/upgrade/).
