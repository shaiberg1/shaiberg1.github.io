---
layout: project
title: HotBox
description: Rethinking OS memory management for disaggregated memory.
card:
  image: assets/img/projects/hotbox-card.webp
  width: 1016
  height: 225
figure:
  image: assets/img/projects/hotbox-figure.webp
  width: 1654
  height: 659
  alt: >-
    Remote memory is scanned periodically in batches, and its pages are classified as cold, warm or hot. Hot pages move to the active LRU list in local memory. Under memory pressure, pages on the inactive LRU list return to the active list if they were accessed, or to remote memory if not.
  caption: >-
    Overview of local and remote page scanning and migration in HotBox. (Figure 9 in the paper)
importance: 5
category: Systems &amp; storage
paper: bergman2022reconsidering
---

Tiered-memory optimizations were designed for local byte-addressable non-volatile
memory that is only a few times slower than DRAM. Disaggregated memory is far
slower, which undermines those well-established techniques. Through analysis of real
workloads, this work shows that disaggregation calls for different design choices, and
builds **HotBox**, a Linux disaggregated-memory management subsystem that maximizes the
local-memory hit rate with low overhead and only minor kernel changes — outperforming
state-of-the-art tiered-memory systems by up to 2.25&times; on memory-intensive
benchmarks.

{% include project_figure.liquid %}

Published at ACM SIGPLAN ISMM 2022.
