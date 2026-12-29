# A server that never stops

When a server stops for a twentieth of a second, all its players see everybody jump at the same time.
This page helps you find what stops yours, and avoid it. It is about servers on Linux, Windows and macOS: a PS5
joins a server that runs on one of them.

## Look first

Type `status` in the console of the server. For example:

```text
64 of 64 players, 0 waiting, 30 Hz, tick p99 0.75 ms, up 5400 s
over the last 10 s, what a player does leaves for the players near it after 3.8 ms (95%: 14.8, 99%: 32.8, worst 34.8), then waits 0.0 ms for the network (95%: 0.0, 99%: 0.1, worst 0.2)
5 late ticks since the start, the longest one ended 60.8 ms after its time; 5 of them only because the machine gave the server no processor: see docs/platforms/smooth.md
```

| What you read | What it means |
|---|---|
| No line about late ticks | The server was never late |
| Late ticks because of the machine | Something took the processor away from the server. Read on: the server cannot repair that |
| Other late ticks | The server had too much to do. Lower `tick_hz`, or take a faster processor |
| A long wait for the network | The line of the machine is full, or its network card is |

The tick p99 of the first line is about the last second only. Only a server on Linux can tell why a tick was
late. On Windows and macOS the late ticks are counted without their reason.

A monitoring tool finds the same figures in the metrics of the server, as `mp_state_wait_seconds` and
`mp_tick_overruns_total`. A wait reads `NaN` while there is nothing to measure, for example when no player is near
another.

## What stops a server

We tried each of these on Linux, with 64 simulated players in the same place at 30 ticks, for one minute.

| What went on | Late ticks | The longest |
|---|---|---|
| Nothing else | 0 | 2.2 ms after its time |
| A resource that computes for 20 ms at each tick | 0 | 4.0 ms |
| A resource that saves megabytes without a pause, while the processor limit of the machine was reached | 5, all because of that limit | 60.8 ms |

A slow resource and a save run beside the ticks, not in them. They still use the processor. If the machine has
a limit, they use up the share of the ticks too.

## Linux

**Set no hard limit on the processor.** This is the most common reason. A limit of two cores means 200 ms of
work in each tenth of a second, for all the threads together. Once they are used, the whole server stands still
until the next tenth begins.

| Where | Avoid | Use |
|---|---|---|
| Docker | `--cpus`, `--cpu-quota` | `--cpu-shares 4096` |
| systemd | `CPUQuota=` | `CPUWeight=1000` |
| Kubernetes | A `cpu` limit | A `cpu` request |

To know whether a limit stopped your server, read its `nr_throttled`. It must stay at 0. An empty answer is good
too: there is no limit.

| Where the server runs | What to type |
|---|---|
| In a container | `grep nr_throttled /sys/fs/cgroup/cpu.stat`, inside the container |
| As a service of systemd | `grep nr_throttled /sys/fs/cgroup/system.slice/kiwi6.service/cpu.stat`, with the name of your unit |

Outside a container, the first line is about the whole machine: it says 0 even when a limit stops your server. If
the file does not exist, your Linux is an older one: write `/sys/fs/cgroup/cpu/` in place of `/sys/fs/cgroup/`.

The limit may also belong to a group above yours, where you cannot see it. The host of your machine can tell you.

- Give the server two whole cores or more. On a rented machine, ask for cores that you do not share.
- Run backups, builds and updates at the lowest priority: `nice -n 19 ionice -c3 your-backup`.
- Set the processor to its full speed: `cpupower frequency-set -g performance`.
- Allow larger network buffers when the server warns that it got less than it asked:
  `sysctl -w net.core.rmem_max=16777216 net.core.wmem_max=16777216`.

## Windows

The server asks Windows for precise waits by itself: you have nothing to set. We compared both on Windows 11, with
8 simulated players at 30 ticks, for one minute each.

| What we measured | Ordinary waits of Windows | This server |
|---|---|---|
| A tick starts after its time by (99%) | 16.1 ms | 0.7 ms |
| What a player does leaves for the players near it after | 16.4 ms (95%: 32.8) | 9.7 ms (95%: 17.4) |
| Another player with a home line sees it after, half of the time | 63 ms | 56 ms |

The rest is up to you:

- Choose the power mode **Best performance**.
- In the Task Manager, look at the process of the server: **Efficiency mode** must be off.
- Plan the scans of the antivirus, the updates and the backups for the hours without players.
- Do not play on the machine that hosts a large server.

## macOS

Nobody has run a server on a Mac yet. What the system documents:

- Start it with `caffeinate -i ./kiwi6-server`, so that the Mac does not go to sleep.
- Turn off **Low Power Mode**.
- With `launchd`, set `ProcessType` to `Interactive`. Otherwise the system may slow the server down.

## 30 or 60 ticks

`tick_hz` in `server.toml` says how many times per second the server tells the players what the others do. It is
30 by default. With 60, a movement is shown up to 17 ms sooner. It costs about twice as much:

| Players in the same place | Ticks | To each player | From each player | Sent by the server | Processor |
|---|---|---|---|---|---|
| 64 | 30 | 138 kbit/s | 25 kbit/s | 9 Mbit/s | 0.08 core |
| 64 | 60 | 267 kbit/s | 38 kbit/s | 17 Mbit/s | 0.15 core |
| 200 | 30 | 299 kbit/s | 26 kbit/s | 60 Mbit/s | 0.42 core |
| 200 | 60 | 592 kbit/s | 40 kbit/s | 118 Mbit/s | 0.86 core |

This is the hardest case: everybody sees everybody and nobody stands still. Players spread over a map cost much
less. The figures come from simulated players on a recent desktop processor, without resources, voice or
downloads. Yours will differ.

At 60 ticks a player can receive more than `max_downstream_kbps` says, 480 by default: each tick may always carry
one full packet, which makes about 600 kbit/s.

- Stay at **30** if you share your machine, if your line sends less than 50 Mbit/s, or if you do not know.
- Try **60** with cores of your own and a good line. Look at `status` with your usual number of players: go back
  to 30 if ticks are late.
