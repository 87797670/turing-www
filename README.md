# turingpi.xyz

The source of [turingpi.xyz](https://turingpi.xyz). Turing Machines have
stopped working on the Turing Pi 2's software and its documentation. This
project carries on with both:

- **The firmware, mostly.** A maintained fork of the Turing Pi 2 BMC
  firmware.
- **The documentation.** The Turing Pi handbook, carried on from
  [docs.turingpi.com](https://docs.turingpi.com/).

This repository is the site. The firmware itself is in its own
repositories, listed below.

If Turing Machines take this work back into their own project, or open
theirs to the community, this project steps aside and hands it back.

## The firmware

A fork of Turing Machines'
[BMC firmware](https://github.com/turing-machines/BMC-Firmware), whose last
release was in February 2025. It updates the BMC without touching the
nodes, and boots a new image on trial, taking it back if the board does
not come back right. It runs on a longterm kernel and a supported
Buildroot. It reads the board's temperature and drives the fan from it,
and puts each node's serial console in the browser. Every claim on the site
comes with the measurement behind it.

| Repository | What it is |
|---|---|
| [BMC-Firmware](https://github.com/excavador-turing/BMC-Firmware) | the image the BMC runs, and its releases |
| [bmcd](https://github.com/excavador-turing/bmcd) | the daemon: the API, power, flashing, updates |
| [BMC-UI](https://github.com/excavador-turing/BMC-UI) | the web interface |
| [tpi](https://github.com/excavador-turing/tpi) | the command line |

On the site: [what it does](https://turingpi.xyz/features/) ·
[install it](https://turingpi.xyz/guides/install/) ·
[upgrade from stock](https://turingpi.xyz/guides/upgrade-from-stock/) ·
[stock and this fork, side by side](https://turingpi.xyz/reference/comparison/) ·
[what is still broken](https://turingpi.xyz/reference/known-faults/) ·
[the roadmap](https://turingpi.xyz/roadmap/) ·
[why the fork exists](https://turingpi.xyz/about/)

## The handbook

The documentation for:

- the Turing Pi 2 and Turing Pi 1;
- the community firmware that runs the Turing Pi 2's BMC;
- the Turing RK1, Raspberry Pi CM4 and Nvidia Jetson modules that go in them;
- the Kubernetes and Docker Swarm clusters people build on them.

It began as Turing Machines' own documentation
([source](https://github.com/turing-machines/turingpi-docs)). They wrote it,
and the original is still there to read. Here it has been rewritten,
organised by
[the four kinds of documentation](https://docs.divio.com/documentation-system/)
(explanation, reference, how-to guides, tutorials) and then by subject,
and corrected where it was wrong. It tells the 2.4 and 2.5 board revisions
apart wherever they differ.

It is written for the current community firmware release, and says where
Turing Machines' stock firmware differs; pages that apply only to the stock
firmware are kept apart. The firmware's own guides and reference are part
of the same tree. Which release the docs describe, and how each new release
gets documented:
[The community firmware](site/src/content/docs/guides/index.md).

Start at [the handbook's front page](site/src/content/docs/handbook/index.md);
its pages are under [`site/src/content/docs/handbook/`](site/src/content/docs/handbook/).

## Working on the site

Astro Starlight, built by CI, served by a Cloudflare Worker.

```
just            # the recipes
just serve      # live reload on :4321
just check      # everything CI checks, in the order CI checks it
```

How it is built, the rules it keeps and why, what generates what, and what
will bite: [DEVELOPMENT.md](DEVELOPMENT.md).
