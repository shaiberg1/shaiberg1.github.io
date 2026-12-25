---
layout: project
title: PACER
description: IO-aware power efficiency for ARM-based all-flash storage servers.
card:
  image: assets/img/projects/pacer-card.webp
  width: 1017
  height: 468
figure:
  image: assets/img/projects/pacer-figure.webp
  width: 1597
  height: 1199
  alt: >-
    Block diagram of PACER. The infrastructure layer collects CPU and I/O information and checks for bursts, stability and idleness. The model layer updates parameters and adapts CPU frequency and core count. The task scheduler migrates tasks and schedules background work, and the CPU resource manager groups the cores.
  caption: >-
    Overview of PACER. (Figure 8 in the paper)
importance: 7
category: Systems &amp; storage
paper: caoanswering
---

On-premise storage servers account for a large share of data-center power, yet
power-efficiency research has largely targeted compute and accelerators rather than
storage. **PACER** is a power-saving subsystem for ARM-based all-flash storage servers
that, unlike conventional CPU governors, is guided by storage-specific I/O metrics: it
monitors the server's operational state and predicts the performance impact of
power-saving actions, staying within configurable tolerance bounds. On real-world
traces it achieves 1.23&times; higher IOPS/watt than the native system, with power
savings on MLPerf Storage workloads at no performance cost.

{% include project_figure.liquid %}

Published at IEEE MSST 2024.
