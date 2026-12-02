---
title: Set the board's MAC address
description: "Write a new MAC address into a Turing Pi 2.5 board's EEPROM from the BMC, with its write protection lifted for one boot. Risky: read the warning."
slug: handbook/how-to/turing-pi-2/set-the-mac-address
---

A **2.5** board keeps its MAC address, with other details of the board, in
an EEPROM the BMC reads at boot. To change the address, boot the BMC once
with the EEPROM's write protection off, and write the new one.

:::danger
The EEPROM also holds information specific to your board. Writing the
wrong thing to it can lose that information, and can leave the board
unable to start properly. Only do this if you need to, and double-check the
address before you write it.
:::

You need the [BMC's serial console](/handbook/how-to/turing-pi-2/serial-console/):
the first step happens before Linux starts.

1. **Stop the boot.** Restart the BMC (BMC RESET) and, on the serial
   console, press any key when U-Boot offers to stop.

2. **Boot without write protection:**

   ```text
   env set boot_unlocked 0; boot
   ```

3. **Write the address.** Logged in to the BMC, with your address in place
   of `deadbeef6666` (twelve hex digits, no separators):

   ```shell
   tpi_mac=deadbeef6666 tpi eeprom set
   ```

4. **Restart** the BMC. It boots normally, write-protected again, with the
   new address.
