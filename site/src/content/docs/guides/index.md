---
title: The community firmware
description: 'The community Turing Pi 2 BMC firmware in the docs: which release they describe, where its pages are, and how each new release gets documented.'
slug: guides
tableOfContents: true
tp:
  htmlTitle: The community firmware
  ogTitle: The community firmware
---

The community firmware is the maintained fork of Turing Machines' BMC
firmware for the Turing Pi 2: the system image, its daemon `bmcd`, the web
interface and `tpi`. The [handbook](/handbook/) is written for it.

## Which release the docs describe

**v2.57.0**, released on 25 November 2026, with bmcd 2.50, BMC-UI 4.8 and
`tpi` 2.0. The BMC pages were last checked against it on 2026-12-02.

Changes merged since, which will ship in v2.58.0, are noted on the pages
they affect as "from v2.58.0". Every release, and everything in it:
[News](/news/) and [the changelogs](/changelog/).

## Where its pages are

In the docs, under **BMC firmware** in each kind.

### Explanation

[What the BMC does](/handbook/explanation/bmc-firmware/the-bmc/) ·
[should it face the internet?](/guides/facing-the-internet/) ·
[why the fork exists](/about/)

### Reference

[The web interface](/handbook/reference/bmc-firmware/web-interface/) ·
[tpi](/handbook/reference/bmc-firmware/tpi/) and
[its newer commands in depth](/reference/cli/) ·
[the API](/reference/api/) ([every operation](/reference/api/operations/),
[what each release's API had](/reference/api-history/)) ·
[metrics](/reference/metrics/) ·
[stock and community, side by side](/reference/comparison/) ·
[what is and isn't fixed](/reference/known-faults/) ·
[the gate's record](/reference/gate-history/) ·
[the factory firmware](/reference/factory-firmware/)

<a id="guides"></a>

### How-to guides

[Install](/guides/install/) ·
[upgrade from stock](/guides/upgrade-from-stock/) ·
[connect to the BMC](/handbook/how-to/bmc-firmware/connect-to-the-bmc/) ·
[flash a node](/handbook/how-to/bmc-firmware/flash-a-node/) ·
[a node's console](/handbook/how-to/bmc-firmware/node-console/) ·
[mount a node](/handbook/how-to/bmc-firmware/mount-a-node/) ·
[power nodes on at startup](/handbook/how-to/bmc-firmware/power-nodes-at-startup/) ·
[install tpi](/handbook/how-to/bmc-firmware/install-tpi/) ·
[a fixed address](/handbook/how-to/bmc-firmware/set-a-fixed-address/) ·
[segment the network](/guides/segment-the-network/) ·
[secure SSH](/handbook/how-to/bmc-firmware/secure-ssh/) ·
[your own certificate](/guides/your-own-certificate/) ·
[monitor it](/guides/monitor-it/) ·
[recover a bad flash](/guides/recover-a-bad-flash/) ·
[safe mode and factory reset](/handbook/how-to/bmc-firmware/safe-mode/) ·
[build it yourself](/guides/development/)

Pages for Turing Machines' original firmware are kept under **Stock
firmware (original)**: for boards that still run it, and for the way up
from it.

## Changes that changed the docs

The firmware changes that alter what a page tells you to do, newest first.
The changelogs have everything else.

| Release | Change | Pages |
|---|---|---|
| v2.58.0 (not yet released) | `tpi firmware unstage`, and a button on the Firmware page, cancel a staged update | [tpi](/handbook/reference/bmc-firmware/tpi/), [the web interface](/handbook/reference/bmc-firmware/web-interface/) |
| v2.55.0 | State changes over GET are refused: scripts must POST, and the stock `tpi` 1.0.x can no longer change anything | [install tpi](/handbook/how-to/bmc-firmware/install-tpi/), [the stock API](/handbook/reference/stock-firmware/api/) |
| v2.49.0 | Node consoles on the BMC are `/dev/ttyNode1` to `/dev/ttyNode4`; `picocom` on `/dev/ttyS*` is refused | [a node's console](/handbook/how-to/bmc-firmware/node-console/), [boot an RK1 from its eMMC](/handbook/how-to/rk1/boot-from-emmc/), [the RK1 tutorial](/handbook/tutorials/rk1/first-board/) |
| v2.46.0 | A board that cannot keep its settings says so, and offers a repair | [recover a bad flash](/guides/recover-a-bad-flash/), [safe mode](/handbook/how-to/bmc-firmware/safe-mode/) |
| September 2026 | The factory password must be changed before anything else works | [connect to the BMC](/handbook/how-to/bmc-firmware/connect-to-the-bmc/), the getting-started tutorials |

## Documenting a new release

When a release changes what someone does or sees:

1. **Find the page for the task**, under BMC firmware in the kind that
   fits: how to do it (how-to), what it is (reference), why it works that
   way (explanation). Change it to describe the new release. If there is
   no page, add one in `handbook/how-to/bmc-firmware/`,
   `handbook/reference/bmc-firmware/` or
   `handbook/explanation/bmc-firmware/`, and to the sidebar.
2. **Say which release brought it** where a reader on an older release
   would otherwise be misled: "from v2.58.0".
3. **Keep the stock firmware's way** only where people still need it: a
   short "On stock firmware" section at the end of the page. A page that
   only applies to stock moves under **Stock firmware (original)**.
4. **Add a row to the table above**, and update the release under "Which
   release the docs describe", here and on the
   [handbook's front page](/handbook/).
