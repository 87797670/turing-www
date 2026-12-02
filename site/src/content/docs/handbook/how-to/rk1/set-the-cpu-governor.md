---
title: Change the RK1 CPU governor
description: "Switch a Turing RK1 between the performance and ondemand CPU governors, for now or for good, and when each is the better choice."
slug: handbook/how-to/rk1/set-the-cpu-governor
---

The RK1 images ship with the `performance` governor: the CPU runs at full
clock all the time. That avoids lag on the Desktop image. On a server,
`ondemand` runs cooler, and in
[some benchmarks](https://openbenchmarking.org/result/2311135-NE-UBUNTUDEF02,2311143-NE-UBUNTUOND78,2311145-NE-UBUNTUCPU51,2311148-NE-UBUNTUCPU79&ppt=D&oss=stockfish%2Cpovray)
is slightly faster.

## Until the next reboot

```shell
echo ondemand | sudo tee /sys/bus/cpu/devices/cpu*/cpufreq/scaling_governor
```

and back:

```shell
echo performance | sudo tee /sys/bus/cpu/devices/cpu*/cpufreq/scaling_governor
```

## For good

The governor is set at boot by a systemd unit. Edit it:

```shell
sudo nano /usr/lib/systemd/system/cpu-governor-performance.service
```

Change `performance` in its command to the governor you want, then save
and exit.
