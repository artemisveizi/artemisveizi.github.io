---
title: "Rating Format and the Minority's Ranking After DPO Training"
date: 2026-12-01
kind: project
summary: "When a crowd of raters disagrees about answer length, compare-two choices reverse the minority's internal ranking under DPO while best-of-four choices preserve it."
code: https://github.com/artemisveizi/cs329h-elicitation-format
---

*Stanford CS329H Final Project — Fall 2026*

When preference data comes from a heterogeneous crowd of raters, does the
*elicitation format*—asking raters to compare two answers versus pick the best
of four—change whose preferences survive post-training?

We test this in a controlled setting where simulated raters disagree on answer
length: 75% prefer long ("thorough") answers and 25% prefer short ("concise")
answers. Across 620 UltraChat prompts (400 train, 220 held-out), we generate
eight length-controlled candidate answers per prompt with Qwen3-8B, score menus
of size 2, 3, 4, and 8 using Qwen2.5-7B-Instruct personas, and train 21 LoRA
DPO models across rating formats and controls.

### Main finding

The rating format determines whether the minority's own ranking *within* the
subset of answers it prefers survives into the learned reward:

- A reward fitted to **compare-two** choices reverses the minority's internal
  ranking.
- A reward fitted to **best-of-four** choices preserves it—both in the rating
  data itself and in Qwen3-8B models trained with DPO on those labels, including
  under a **matched-pairs** control that reduces best-of-four labels to one pair
  per label so the training pair count matches `compare_two`.
- Reranking held-out answers with the trained models' learned rewards shows the
  same separation.

[Code, data, and reproduction scripts (GitHub)](https://github.com/artemisveizi/cs329h-elicitation-format)
