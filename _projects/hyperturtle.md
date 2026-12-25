---
layout: project
title: HyperTurtle
description: Accelerating nested virtualization with eBPF offload. Best Paper, USENIX ATC 2025.
card:
  image: assets/img/projects/hyperturtle-card.webp
  width: 626
  height: 504
figure:
  image: assets/img/projects/hyperturtle-figure.webp
  width: 1653
  height: 750
  alt: >-
    Handling an EPT fault of a nested VM (L2). (a) Vanilla: the L0 hypervisor forwards the fault to the L1 hypervisor and back. (b) HyperTurtle: a hyperupcall installed by the L1 hypervisor handles the fault inside L0.
  caption: >-
    The world switch problem in nested virtualization. HyperTurtle reduces the number of world switches by offloading the handling of events as eBPF programs to L0. (Figure 1 in the paper)
importance: 2
category: Systems &amp; storage
paper: zur2025acc
---

Nested virtualization provides strong isolation but pays a non-trivial cost dominated
by world switches between the bare-metal and nested layers; prior fixes are either
intrusive or give up control over the nested VMs. **HyperTurtle** offloads selected
critical-path parts of the nested hypervisor by encapsulating them as eBPF programs
that run safely in the bare-metal hypervisor context, cutting world switches while
retaining control and avoiding intrusive changes. Applied to memory management,
networking, and profiling, it delivers gains such as 5&times; faster EPT fault handling
and up to 27% faster Kata-container boot.

{% include project_figure.liquid %}

Received a **Best Paper Award** at USENIX ATC 2025.
