---
layout: project
title: SPIN
description: Peer-to-peer DMA between SSDs and GPUs, inside the OS file stack.
card:
  image: assets/img/projects/spin-card.webp
  width: 995
  height: 505
figure:
  image: assets/img/projects/spin-figure.webp
  width: 1375
  height: 1200
  alt: >-
    A pread call with a GPU buffer enters SPIN's P-router, which picks one of two paths. The P2PDMA path tunnels the GPU address through the file system and block layer to the NVMe driver, and the SSD transfers directly to the GPU. The other path goes through the page cache.
  caption: >-
    SPIN high-level design and control flow of <code>pread()</code>. (Figure 2 in the paper)
importance: 6
category: Systems &amp; storage
paper: bergman2017spin
journal_paper: bergman2019spin
---

GPUs can DMA data directly from NVMe SSDs to keep the CPU off the data path, but doing
so bypasses the OS file I/O layers and loses the page cache, read-ahead, and POSIX
consistency. **SPIN** integrates peer-to-peer DMA into the standard OS file I/O stack,
dynamically choosing between the P2P and page-cache paths, re-enabling read-ahead for
sequential access while preserving POSIX semantics and portability across GPUs and
SSDs. It exceeds raw P2P throughput by up to an order of magnitude and speeds real
GPU-accelerated applications by 2.6&ndash;3.3&times;.

{% include project_figure.liquid %}

Published at USENIX ATC 2017 and in ACM Transactions on Computer Systems 2019.
