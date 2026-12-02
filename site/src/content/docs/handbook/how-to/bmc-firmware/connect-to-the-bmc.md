---
title: Connect to the BMC
description: "Find the Turing Pi 2's BMC on your network and reach it: the web interface, SSH, or the serial console, and the password it asks for first."
slug: handbook/how-to/bmc-firmware/connect-to-the-bmc
---

Connect one of the board's Ethernet ports to your network and power the
board on. The BMC takes its address from your network's DHCP server and
announces itself as **`turingpi.local`**. Give it 20 seconds, or 2 minutes
on its very first boot.

A board leaves the factory with the login **`root`** / **`turing`**, the
same on every board. The community firmware makes you change it first: until
you do, the web interface shows only the page that sets a new password, and
the API refuses everything else. The new password is also the SSH password.

## Web interface

Open **https://turingpi.local/** in a browser.

The browser warns that the certificate is not trusted. That is expected:
the BMC issues its own certificate, named after the board, because it has
no public domain name a real one could be issued for. Continue to the site.

![The browser's certificate warning](../../../../../assets/handbook/6bd3329-image.png)

![Continuing past the warning](../../../../../assets/handbook/eaf99f8-image.png)

Accepting the warning works for every page but the serial console, which
needs a certificate the browser trusts:
[Your own certificate](/guides/your-own-certificate/). What each page of the
interface does: [The web interface](/handbook/reference/bmc-firmware/web-interface/).

## SSH

```shell
ssh root@turingpi.local
```

With the password you set. If the BMC can be reached from outside your own
network, log in with a key and turn passwords off:
[Secure SSH on the BMC](/handbook/how-to/bmc-firmware/secure-ssh/).

## If `turingpi.local` does not answer

Some networks block the mDNS announcements it relies on.

- **Find its address** in your router's list of DHCP leases, under the name
  `turingpi`, and use that instead: `https://192.0.2.10/`,
  `ssh root@192.0.2.10`.
- **Several boards** on one network: give each its own name on the web
  interface's Network page, or with `tpi hostname`; each announces its own.
- **No network at all:** the
  [serial console](/handbook/how-to/turing-pi-2/serial-console/) needs
  none.

To keep the BMC at one address, reserve it in your router's DHCP, or
[give it a fixed address](/handbook/how-to/bmc-firmware/set-a-fixed-address/).

## On stock firmware

The stock firmware does not ask for a new password: `root` / `turing` keeps
working until you run `passwd`. A second stock board on the same network
announces itself as `turingpi-2.local`. Stock firmware older than 2.0
refuses root logins over SSH; log in on the
[serial console](/handbook/how-to/turing-pi-2/serial-console/) and allow it:

```shell
sed -i.bkp -E 's/^#?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
/etc/init.d/S50sshd restart
```

Its interface: [The stock web interface](/handbook/reference/stock-firmware/web-interface/).
