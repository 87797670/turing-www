---
title: Connect to the BMC
description: "Find the Turing Pi 2's BMC on your network and reach it: the web interface, SSH, or the serial console, with the default login."
slug: handbook/how-to/turing-pi-2/connect-to-the-bmc
---

Connect one of the board's Ethernet ports to your network and power the
board on. The BMC takes its address from your network's DHCP server and
announces itself as **`turingpi.local`**. Give it 20 seconds, or 2 minutes
on its very first boot.

The login everywhere is **`root`** / **`turing`** until you change it.
On this site's firmware, the web interface asks for a new password before
anything else, and the API refuses most requests until you set one.

## Web interface

Open **https://turingpi.local/** in a browser. On some networks plain
`https://turingpi/` works too.

The browser warns that the certificate is not trusted. That is expected:
the BMC makes its own certificate, because it has no public domain name a
real one could be issued for. Continue to the site.

![The browser's certificate warning](../../../../../assets/handbook/6bd3329-image.png)

![Continuing past the warning](../../../../../assets/handbook/eaf99f8-image.png)

To be rid of the warning, give it a certificate your browser trusts:
[Replace the BMC's certificate](/handbook/how-to/turing-pi-2/replace-the-certificate/).
What each page of the interface does is on
[The stock web interface](/handbook/reference/turing-pi-2/web-interface/).

## SSH

```shell
ssh root@turingpi.local
```

Stock firmware older than 2.0 refuses root logins over SSH. Upgrade it
([how](/handbook/how-to/turing-pi-2/upgrade-stock-firmware/)), or log in on
the [serial console](/handbook/how-to/turing-pi-2/serial-console/) and
allow it:

```shell
sed -i.bkp -E 's/^#?PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config
/etc/init.d/S50sshd restart
```

If the BMC can be reached from outside your own network, set up key login
and turn passwords off:
[Secure SSH on the BMC](/handbook/how-to/turing-pi-2/secure-ssh/).

## If `turingpi.local` does not answer

Some networks block the mDNS announcements it relies on.

- **Find its address** in your router's list of DHCP leases, under the name
  `turingpi`, and use that instead: `https://192.0.2.10/`,
  `ssh root@192.0.2.10`.
- **Two boards** on one network: the second announces itself as
  `turingpi-2.local`, the third `turingpi-3.local`.
- **Once you are in**, the web interface's Info page shows the BMC's
  address, and `ping turingpi.local` shows it from any machine that does
  resolve the name.
- **No network at all:** the
  [serial console](/handbook/how-to/turing-pi-2/serial-console/) needs
  none.

To keep the BMC at one address, reserve it in your router's DHCP, or
[give it a fixed address](/handbook/how-to/turing-pi-2/set-a-fixed-address/).
