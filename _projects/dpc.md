---
layout: project
title: DPC
description: A single cluster-wide page cache over CXL — no replication.
card:
  image: assets/img/projects/dpc-card.webp
  width: 1016
  height: 349
figure:
  image: assets/img/projects/dpc-figure.webp
  width: 1654
  height: 1050
  alt: >-
    Two cluster diagrams. Top, traditional: each node caches pages on its own, so pages 0, 5 and 9 are held twice, and a miss goes to the storage server. Bottom, DPC: each page is held by one node, and the other nodes map it remotely over CXL.
  caption: >-
    Top: a traditional cluster, where each node maintains an independent page cache. Bottom: a DPC-enabled cluster, where nodes share a page cache and pages may be mapped locally or remotely. “F” marks frames freed by remote mappings. (Figure 1 in the paper)
importance: 1
category: Systems for AI &amp; genomics
paper: bergman2026dpc
---

Distributed file systems rely on uncoordinated per-node page caches that replicate hot
data across every node, wasting aggregate cluster DRAM and paying heavy coherence
overhead. **DPC** is an OS-level distributed page cache built on CXL 3.0 memory
semantics that treats all cluster DRAM as a single cache budget and enforces a
single-copy invariant: each file page has exactly one owner node holding the sole DRAM
copy, and other nodes reach it through CXL-based remote mappings rather than replicating
it. On a multi-host CXL 3.0 emulation framework, DPC delivers up to 12.4&times; speedup
and a 5.6&times; geometric-mean speedup on data-sharing workloads.

{% include project_figure.liquid %}

Preprint (arXiv:2604.19494), 2026.
