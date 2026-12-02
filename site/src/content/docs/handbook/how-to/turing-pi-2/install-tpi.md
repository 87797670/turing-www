---
title: Install tpi
description: "Install the tpi command line tool on your own computer to control a Turing Pi 2 from it: a release binary, the AUR, or cargo."
slug: handbook/how-to/turing-pi-2/install-tpi
---

`tpi` is already on the BMC. To run it from your own computer, any of:

- **A release binary**, from the
  [`tpi` releases](https://github.com/turing-machines/tpi/releases):
  Linux, macOS and Windows, and `.deb` packages.
- **The newest build**, from the tool's
  [build workflow](https://github.com/turing-machines/tpi/actions/workflows/build.yml):
  open a run, and its files are under **Artifacts**.
- **Arch Linux:** the [`tpi` AUR package](https://aur.archlinux.org/packages/tpi).
- **From source**, with a Rust toolchain:

  ```shell
  cargo install tpi
  ```

  or clone [the repository](https://github.com/turing-machines/tpi) and
  `cargo build --release`.

Then try it:

```shell
tpi power status
```

It looks for the board at `turingpi.local`; elsewhere, add
`--host 192.0.2.10`. What else it does: [tpi](/handbook/reference/turing-pi-2/tpi/).

**On this site's firmware**, take this site's `tpi` instead, from
[its releases](https://github.com/excavador-turing/tpi/releases). It has
the commands the stock one lacks (firmware versions, temperatures, the
board's name and clock, settings backup), and says so when the board is
too old for a command:
[Command line](/reference/cli/).
