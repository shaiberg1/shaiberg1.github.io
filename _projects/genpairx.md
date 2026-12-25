---
layout: project
title: GenPairX
description: A hardware-algorithm co-designed accelerator for paired-end read mapping.
card:
  image: assets/img/projects/genpairx-card.webp
  width: 1034
  height: 500
figure:
  image: assets/img/projects/genpairx-figure.webp
  width: 1612
  height: 1201
  alt: >-
    Four steps. 1: both reads of a pair are split into seeds. 2: the seeds are looked up in the SeedMap's seed and location tables. 3: paired-adjacency filtering keeps locations of the two reads that are at most delta apart. 4: light alignment aligns each read using Hamming masks.
  caption: >-
    Overview of the four online steps of the GenPair algorithm for read mapping. (Figure 3 in the paper)
importance: 1
category: Systems for AI &amp; genomics
paper: eudine2026genpairx
---

Read mapping — aligning sequenced DNA fragments to a reference genome — is a major
bottleneck in genome analysis because of expensive dynamic-programming alignment, and
existing filters handle the dominant paired-end reads poorly by evaluating each read of
a pair independently. **GenPairX** is a hardware-algorithm co-designed accelerator that
introduces a filter jointly considering both reads in a pair for far higher filtering
effectiveness, plus a lightweight alignment algorithm that replaces most costly dynamic
programming, backed by two specialized hardware mechanisms. It achieves orders of
magnitude higher throughput-per-watt than leading CPU-based mappers and 1.43&times; over
the best accelerator-based mapper, with no loss of accuracy.

{% include project_figure.liquid %}

Published at IEEE HPCA 2026.
