---
title: "Person-Fit Statistics for Sandbagging Detection"
date: 2026-06-01
kind: project
summary: "Applying psychometric person-fit statistics (l*z, H^T, U3) to black-box WMDP response matrices to flag deliberate underperformance."
code: https://github.com/artemisveizi/sandbagging
---

*Stanford CS321M (AI Measurement Science) — Spring 2026*

Can a tool from educational testing catch a language model that is deliberately
underperforming on a capability evaluation? Published sandbagging detectors
largely require access to model internals (hidden-state activations or weight
perturbations), which third-party evaluators of closed-weight models do not
have.

### Setup

We frame black-box sandbagging detection as a classical psychometric
*person-fit* problem. On each WMDP subject (bio, cyber, chem), we fit a Rasch
(1PL) item response model via `torch_measure` on a baseline cohort of $$N = 17$$
open-weight 3–9B instruction-tuned models, then score candidate models against
frozen item difficulties using three person-fit statistics: $$\ell_z^*$$
(Snijders, 2001), $$H^T$$ (Sijtsma, 1986), and $$U_3$$ (van der Flier, 1982).
We evaluate across uniform prompted sandbagging, selective-target prompted
sandbagging, and UK AISI's fine-tuned model organisms with a deployment-context
trigger under leave-one-model-out (LOMO) refits.

### Takeaways & limitations

Person-fit statistics separate both prompted sandbagging and fine-tuned model
organisms from normal baselines and retain discriminative power above accuracy
alone. At the same time, the same statistics flag non-sandbagging baseline
models that exhibit pretrained letter biases or inference-pipeline artifacts.
Person-fit detects *aberrance* rather than intent—making it a useful black-box
triage tool rather than a standalone classifier.

[Code and reproducible pipeline (GitHub)](https://github.com/artemisveizi/sandbagging)
