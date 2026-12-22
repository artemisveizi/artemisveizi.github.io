---
title: "Towards Machine Learning for Network Optimization — Buffer Sizing via Reinforcement Learning"
date: 2023-05-01
kind: thesis
summary: "Princeton ECE senior thesis (G. David Forney Jr. Thesis Prize) on using reinforcement learning for dynamic network buffer sizing in NS-3."
pdf: /files/veizi-thesis.pdf
---

*Princeton ECE Senior Thesis — 2023 &middot; G. David Forney Jr. Thesis Prize*

I completed my undergraduate thesis in the ECE Department, under the guidance of
Professor Maria Apostolaki in the NetSyn Lab at Princeton. We present a
reinforcement learning algorithm to select optimal buffer thresholds, with the
aim of developing a buffer management strategy which more dynamically responds to
changes in network traffic. We use NS–3 (Network Simulator 3) to simulate
different network configurations with varying traffic loads, TCP protocols, and
per-priority queue weights on a fixed topology, and compare our reinforcement
learning algorithm (RLBM) to a statically-configured buffer management scheme
(SB). Within a limited topological scope, simulation results indicate that RLBM
produces the same or better throughput as SB in simulations with larger physical
buffers. The RLBM scheme also showed significant improvement in the worst
observed FCT slowdown and end-to-end delay for small buffer sizes. Our findings
indicate that reinforcement learning algorithms could improve network performance
over traditional buffer management schemes, and warrant further exploration of
reinforcement learning solutions to the buffer management problem.

[Read the thesis (PDF)]({{ '/files/veizi-thesis.pdf' | relative_url }})
