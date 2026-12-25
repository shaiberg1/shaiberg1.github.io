---
layout: project
title: Translation Pass-Through (TPT)
description: Near-native paging for VMs with one-dimensional page tables.
card:
  image: assets/img/projects/tpt-card.webp
  width: 291
  height: 496
figure:
  image: assets/img/projects/tpt-figure.webp
  width: 1654
  height: 954
  alt: >-
    Three paging designs side by side. (a) Nested: a 2D page walk over the guest and nested page tables. (b) Shadow: a 1D walk over a shadow page table that needs cross-domain updates. (c) Pass-through: a 1D walk over the guest's own page table, with a permission check on host frames in the MMU.
  caption: >-
    Existing (nested, shadow) and proposed pass-through paging approaches. GVA and GPA mean guest virtual and physical address, HPA means host physical address, PW means page walk. (Figure 1 in the paper)
importance: 4
category: Systems &amp; storage
paper: bergman2023tpt
---

Address translation for VMs with large working sets is expensive: nested paging pays a
worst-case cost that grows with page-table depth, while shadow and paravirtualized
paging incur heavy hypervisor intervention on every guest page-table update.
**Translation Pass-Through** lets a VM directly control guest-virtual to host-physical
translation through one-dimensional page tables, while the host enforces inter-VM
isolation using new commodity-CPU support for physical-memory tagging. Prototyped in
KVM/QEMU with an enlightened Linux guest, TPT reaches native performance on real
data-center applications — up to 2.4&times; faster than nested and 1.4&times; faster
than shadow paging.

{% include project_figure.liquid %}

Published at USENIX ATC 2023.
