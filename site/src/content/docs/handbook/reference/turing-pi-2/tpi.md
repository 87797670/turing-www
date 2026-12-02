---
title: tpi
description: "The tpi command line tool for the Turing Pi 2 BMC: where it runs, its commands and options, logging in, and where it keeps its token."
slug: handbook/reference/turing-pi-2/tpi
---

[`tpi`](https://github.com/turing-machines/tpi) drives the BMC from a
command line. It is installed on the BMC itself, and runs on Windows, macOS
and Linux too ([install it](/handbook/how-to/turing-pi-2/install-tpi/)).
From your computer it talks to the BMC over the network; on the BMC it
talks to it locally.

```text
tpi [OPTIONS] <COMMAND>
```

`tpi <command> --help` lists each command's own options. This describes
the stock tool; the firmware on this site has its own:
[Command line](/reference/cli/).

## Commands

| Command | Does |
|---|---|
| `power` | turns nodes on or off, resets them, or shows their state: `tpi power on -n 1`, `tpi power status` |
| `usb` | routes USB to a node as `host`, `device` or `flash`, or shows the routing (`status`); `-b` routes it to the BMC instead of the USB connector |
| `flash` | writes an image to a node: `tpi flash -n 1 -i image.img`, or `-l` for an image already on the BMC |
| `uart` | reads (`get`) or writes (`set --cmd`) a node's serial console |
| `advanced` | special node modes, such as `msd`: the node as a USB drive |
| `eth` | configures the on-board switch |
| `cooling` | shows the fans (`status`) or sets one's speed step (`set`); the BMC keeps the speed after a restart |
| `eeprom` | reads or writes the board's EEPROM on a **2.5**; hidden from `--help` ([its use](/handbook/how-to/turing-pi-2/set-the-mac-address/)) |
| `firmware` | upgrades the BMC |
| `info` | the board's details |
| `reboot` | reboots the BMC. On a **2.4** board the nodes lose power until it is back |

## Options

| Option | |
|---|---|
| `--host HOST` | the BMC to talk to; default `turingpi.local`. IPv6 in brackets: `[::1]` |
| `--port PORT` | a port other than the default |
| `--user USER`, `--password PASS` | the login; prompted for if not given |
| `--json` | output as JSON |
| `-a VERSION` | the API version, `v1` or `v1-1` (default); try `v1` against old firmware |
| `-g SHELL` | prints shell completion for bash, elvish, fish, powershell or zsh |

## Logging in

From firmware 2.0, `tpi` must log in. Give the user, the password, both or
neither; whatever is missing is asked for. After you type both at the
prompt, `tpi` keeps a token, so you are not asked again until it expires: 3
hours by default (`authentication.token_expires` in the BMC's
`/etc/bmcd/config.yaml`).

The token is a file called `tpi_token`:

| | |
|---|---|
| Linux | `$XDG_CACHE_HOME`, or `~/.cache` |
| macOS | `~/Library/Caches` |
| Windows | `%LOCALAPPDATA%` |
