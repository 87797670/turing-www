---
title: tpi
description: "The tpi command line tool for the Turing Pi 2 BMC: where it runs, every command, its options, logging in, and how it differs from the stock tool."
slug: handbook/reference/bmc-firmware/tpi
---

`tpi` drives the BMC from a command line. It is installed on the BMC
itself, and runs on Linux, macOS and Windows too
([install it](/handbook/how-to/bmc-firmware/install-tpi/)). From your
computer it talks to the BMC over the network; on the BMC it talks to it
locally. This page describes the community `tpi` **2.0**, which ships with
firmware v2.57.0.

```text
tpi [OPTIONS] <COMMAND>
```

`tpi <command> --help` lists each command's own options. Examples, output
and exit codes for the newer commands: [Command line](/reference/cli/).

## Nodes

| Command | Does |
|---|---|
| `power` | turns nodes on or off, resets them, or shows their state: `tpi power on -n 1`, `tpi power status`. No `-n` means all four |
| `usb` | routes USB to a node as `host`, `device` or `flash`, or shows the routing (`status`); `-b` routes it to the BMC instead of the USB connector |
| `flash` | writes an image to a node: `tpi flash -n 1 -i image.img`, or `-l` for an image already on the BMC; `--sha256`, `--skip-crc` ([how](/handbook/how-to/bmc-firmware/flash-a-node/)) |
| `uart` | reads (`get`) or writes (`set --cmd`) a node's serial console ([how](/handbook/how-to/bmc-firmware/node-console/)) |
| `advanced` | special node modes: `msd` restarts the node as a USB drive, `normal` ends it ([how](/handbook/how-to/bmc-firmware/mount-a-node/)) |
| `sdcard` | what is on the BMC's microSD card, and which of it can be flashed to a node |

## The board

| Command | Does |
|---|---|
| `about` | firmware, daemon and kernel versions, and the board's identity |
| `info` | the board's details, as the stock tool printed them |
| `health` | uptime, load, memory, flash wear and the state of the clock |
| `thermal` | the board's temperatures |
| `cooling` | the fans: `status`, or `set` a speed step; `--hold` keeps it there, `--auto` hands the fan back to the temperature |
| `hostname` | the board's name, which mDNS announces |
| `ntp` | the time servers, and how the clock is doing on them |
| `network` | the BMC's own address (`address`: DHCP or static, applied then confirmed) and the on-board switch (`switch`) |
| `eth` | the switch commands of the stock tool |
| `tls` | the HTTPS certificate: `show` what it serves, `install` your own |
| `config` | `export` every setting as one file, `import` it again |
| `firmware` | the BMC's firmware: `list`, `install`, `check` for a newer one, `upload` a file, `sources` it looks in, and from v2.58.0 `unstage` an update ([how](/guides/install/)) |
| `eeprom` | reads or writes the board's EEPROM on a **2.5**; hidden from `--help` ([its use](/handbook/how-to/turing-pi-2/set-the-mac-address/)) |
| `reboot` | reboots the BMC. On a **2.4** the nodes lose power until it is back; on a **2.5** they keep running |

## Options

| Option | |
|---|---|
| `--host HOST` | the BMC to talk to; default `turingpi.local`. IPv6 in brackets: `[::1]` |
| `--port PORT` | a port other than the default |
| `--user USER`, `--password PASS` | the login; prompted for if not given |
| `--json` | output as JSON |
| `--pin FINGERPRINT` | accept the board's certificate if its SHA-256 fingerprint is this (shown on the web interface's Security page), and remember its key for that host |
| `--insecure` | do not check the certificate at all |
| `-a VERSION` | the API version, `v1` or `v1-1` (default) |
| `-g SHELL` | prints shell completion for bash, elvish, fish, powershell or zsh |

## Logging in

On the BMC itself, `tpi` needs no login. From another computer it does:
give the user, the password, both or neither; whatever is missing is asked
for. After that `tpi` keeps a token, so you are not asked again until it
expires.

It also checks the board's certificate. A board's own certificate is
accepted once you give its fingerprint with `--pin`; `tpi` then remembers
the key for that host.

The token is a file called `tpi_token`:

| | |
|---|---|
| Linux | `$XDG_CACHE_HOME`, or `~/.cache` |
| macOS | `~/Library/Caches` |
| Windows | `%LOCALAPPDATA%` |

## The stock tool

Turing Machines' `tpi` 1.0.x has `power`, `usb`, `flash`, `uart`,
`advanced`, `eth`, `firmware` (upload only), `cooling` (without `--hold` and
`--auto`), `eeprom`, `info` and `reboot`, and an `-a` option choosing the
API version. It does not check the certificate. It works with stock
firmware only: community firmware v2.55.0
and newer refuses the way it asks for changes. On the stock BMC itself it
needs the login too, from firmware 2.0.
