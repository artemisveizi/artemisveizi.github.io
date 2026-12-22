---
title: "Cold-Start Predictive Evaluation on AI Benchmarks"
date: 2026-05-01
kind: project
summary: "Predicting whether a language model answers an unseen benchmark item correctly using LLM-judged item categories, hierarchical Bayesian shrinkage, and online Platt scaling."
code: https://github.com/artemisveizi/cs321m-prediction-project
---

*Stanford CS321M Predictive Evaluation Challenge — Spring 2026*

How accurately can we predict the probability that a language model answers an
unseen benchmark item correctly under cold-start conditions, where little or no
prior evaluation data is available for the test items?

### Approach

Using the `aims-foundations/measurement-db` dataset, our submission combines
four lightweight components:

1. **LLM-as-judge item categorization:** Classify each item into ten
   hand-picked categories (math, code, agent, visual, reasoning, factual,
   health, creative, translation, safety) using next-token argmax over letter
   token logits from Qwen2.5-7B-Instruct.
2. **Hierarchical Bayesian shrinkage:** Estimate per-(subject, category)
   empirical accuracy shrunk toward the subject's overall mean.
3. **Condition offset:** Add a per-(subject, condition) logit offset to capture
   within-subject variance across evaluation conditions.
4. **Online Platt scaling:** Fit per-category calibration online on labels
   revealed each round by the evaluation platform.

Our best leaderboard submission achieved **−0.60 negative log-loss** and
**0.70 AUROC**.

[Code and technical report (GitHub)](https://github.com/artemisveizi/cs321m-prediction-project)
