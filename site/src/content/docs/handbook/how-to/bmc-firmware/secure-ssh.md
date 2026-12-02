---
title: Secure SSH on the BMC
description: "Log in to the Turing Pi 2 BMC with an SSH key, then turn off password logins, without locking yourself out."
slug: handbook/how-to/bmc-firmware/secure-ssh
---

The BMC accepts root logins with a password over SSH. On a network you trust that may be acceptable for a while; if the
BMC can be reached from anywhere else, it is not. Better still, keep it off
the internet entirely: [Should it face the internet?](/guides/facing-the-internet/)

The community firmware made you replace the factory password `turing` the
first time you opened its web interface. On stock firmware, do it now: log
in and run `passwd`.

## Log in with a key

1. On your computer, if you have no key yet:

   ```shell
   ssh-keygen -t ed25519
   ```

2. Copy it to the BMC:

   ```shell
   ssh-copy-id root@turingpi.local
   ```

3. Check that it works: `ssh root@turingpi.local` must now log in **without
   asking for a password**. Do not go on until it does.

## Turn password logins off

:::caution
Done before the key works, this locks you out of SSH. The
[serial console](/handbook/how-to/turing-pi-2/serial-console/) still gets
you in; without a serial cable, only reflashing the BMC does.
:::

On the BMC, set this in `/etc/ssh/sshd_config`:

```text
PasswordAuthentication no
```

and restart the SSH server:

```shell
/etc/init.d/S50sshd restart
```

Keep your current session open, and check from a second terminal that you
can still log in, before closing it.
