---
title: Use the Turing Pi 1 management bus
description: "Turn on the Turing Pi 1's I2C management bus and RTC on a node, then switch other nodes on and off and read the clock from it."
slug: handbook/how-to/turing-pi-1/use-the-management-bus
---

Any node can drive the board's management bus. These steps are for
Raspberry Pi OS on that node. The registers are described in
[Turing Pi 1 management bus](/handbook/reference/turing-pi-1/management-bus/).

## 1. Turn the bus and the clock on

Add to `/boot/config.txt`:

```text
dtoverlay=i2c1,pins_44_45
dtoverlay=i2c-rtc,mcp7940x
```

Enable I2C in `sudo raspi-config` (**Interfacing Options** → **I2C**), and
reboot. Then check:

```shell
ls /dev/i2c-1 /dev/rtc0
dmesg | grep rtc   # ... registered as rtc0
```

## 2. Install the tools

```shell
sudo apt-get update
sudo apt-get install i2c-tools
```

The three devices should answer:

```shell
sudo i2cdetect -y 1
```

```text
50: -- -- -- -- -- -- -- 57 -- -- -- -- 5c -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- 6f
```

## Switch nodes on and off

Write register `0xF2` of the expander at `0x57`. The mask (`-m`) chooses
which nodes the write touches; `0xFF` turns them on, `0x00` off. Each node's
mask is in the [bit table](/handbook/reference/turing-pi-1/management-bus/#node-bits).

```shell
# node 3 off
sudo i2cset -m 0x08 -y 1 0x57 0xf2 0x00
# node 7 on
sudo i2cset -m 0x20 -y 1 0x57 0xf2 0xff
# every node except the master off, then on
sudo i2cset -m 0xfc -y 1 0x57 0xf2 0x00
sudo i2cset -m 0xfc -y 1 0x57 0xf2 0xff
```

Read what is set, and what is fitted and running:

```shell
sudo i2cget -y 1 0x57 0xf2
sudo i2cget -y 1 0x57 0xf8
```

## Read the clock

```shell
sudo hwclock --show
```

## Store a few bytes

The expander keeps 64 bytes (`0x00`–`0x3F`) across power cuts:

```shell
sudo i2cset -y 1 0x57 0x00 0x77
sudo i2cget -y 1 0x57 0x00   # 0x77
```

## From a Docker container

Containers do not see the bus by default. Pass it in:

```shell
docker run --device /dev/i2c-1 your-image
```

`--privileged` also works, but gives the container every device.
