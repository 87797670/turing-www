---
title: Install tpi
description: "Install the community tpi command line tool on your own computer to control a Turing Pi 2 from it: a release binary, a .deb, or cargo."
slug: handbook/how-to/bmc-firmware/install-tpi
---

`tpi` is already on the BMC, and arrives with every firmware upgrade. To run
it from your own computer, any of:

- **A release binary**, from the community
  [`tpi` releases](https://github.com/excavador-turing/tpi/releases):
  Linux (x86-64 and aarch64), macOS (Intel and Apple silicon) and Windows,
  `.deb` packages for both Linux architectures, and `SHA256SUMS`.
- **From source**, with a Rust toolchain:

  ```shell
  cargo install --git https://github.com/excavador-turing/tpi
  ```

Then try it. `tpi` checks the board's certificate, and the one a board
issues itself is not signed by anyone your computer trusts, so the first
time give its fingerprint. The web interface shows it on the **Security**
page:

```shell
tpi --pin SHA256-FINGERPRINT power status
```

`tpi` then remembers that board's key, and later commands need no `--pin`:

```shell
tpi power status
```

It looks for the board at `turingpi.local`; elsewhere, add
`--host 192.0.2.10`. With [your own certificate](/guides/your-own-certificate/),
from a CA your computer trusts, no pin is needed. What it does: [tpi](/handbook/reference/bmc-firmware/tpi/).

The copy on your computer updates on its own schedule, so it will sometimes
be older or newer than the board. When the board is too old for a command,
`tpi` says which firmware it needs instead of failing obscurely.

:::caution[Not the packages that say `tpi` elsewhere]
The AUR packages, `cargo install tpi` from crates.io and Turing Machines'
own downloads all install the **stock** `tpi` 1.0.x. It cannot change
anything on a board running community firmware v2.55.0 or newer, which
refuses state changes the way that version sends them. It still works with
stock firmware.
:::
