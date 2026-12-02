---
title: Replace the BMC's certificate
description: "Give the stock Turing Pi 2 BMC's web interface a certificate of your own, or regenerate its self-signed one."
slug: handbook/how-to/stock-firmware/replace-the-certificate
---

The web interface is served by `bmcd`, the BMC's daemon, with a
self-signed certificate it makes itself. These steps are for **stock**
firmware. The community firmware renews its own certificate and installs
yours from the web interface or `tpi tls install`:
[Your own certificate](/guides/your-own-certificate/).

## Use your own certificate

1. Copy the certificate and key to the BMC:

   ```shell
   scp my_cert.pem my_key.pem root@turingpi.local:/etc/ssl/certs/
   ```

2. Log in (`ssh root@turingpi.local`) and give both files the right
   permissions:

   ```shell
   chmod 644 /etc/ssl/certs/my_cert.pem /etc/ssl/certs/my_key.pem
   ```

3. In `/etc/bmcd/config.yaml`, point the `tls` section at them:

   ```yaml
   tls:
     certificate: /etc/ssl/certs/my_cert.pem
     private_key: /etc/ssl/certs/my_key.pem
   ```

4. Restart `bmcd`:

   ```shell
   /etc/init.d/S94bmcd restart
   ```

## Regenerate the self-signed certificate

For a fresh key and certificate, for example after a
[backup](/handbook/reference/stock-firmware/web-interface/#info) left your
hands:

```shell
ssh root@turingpi.local '/etc/bmcd/generate_self_signedx509.sh && /etc/init.d/S94bmcd restart'
```
