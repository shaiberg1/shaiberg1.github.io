---
layout: project
title: ZNSwap
description: Un-blocking OS swap by co-designing it with ZNS SSDs.
card:
  image: assets/img/projects/znswap-card.webp
  width: 1017
  height: 319
figure:
  image: assets/img/projects/znswap-figure.webp
  width: 1654
  height: 537
  alt: >-
    Two line charts over device utilization from 0 to 80%. Left, swap-out bandwidth: Linux swap drops from over 400 to under 200 MiB/s by about 20% utilization, ZNSwap declines gradually to about 270. Right, write amplification: Linux swap rises to about 3.7, ZNSwap to about 2.
  caption: >-
    Swap-out bandwidth and write amplification factor (WAF) of random memory accesses, with default Linux swap on a Block SSD and ZNSwap on a ZNS SSD. The two 1TB SSDs share the same hardware platform and media. (Figure 1 in the paper)
importance: 3
category: Systems &amp; storage
paper: bergman2022znswap
journal_paper: bergman23znswap
---

Swapping to conventional SSDs suffers from opaque flash management: the device's
own garbage collection runs uncoordinated with the OS, causing write amplification,
throughput cliffs, and poor isolation between tenants. **ZNSwap** redesigns the Linux
swap subsystem around Zoned Namespace (ZNS) SSDs, moving garbage collection into the
host and co-designing it with the kernel swap logic so the two share usage statistics
and correctly account for GC bandwidth. The result is stable throughput across access
patterns, up to 10&times; lower tail latency, and 5&times; higher throughput for an
in-memory key-value store.

{% include project_figure.liquid %}

Published at USENIX ATC 2022 and in ACM Transactions on Storage 2023.
