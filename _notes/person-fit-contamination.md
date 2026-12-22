---
title: "Person-Fit Statistics for Benchmark Contamination"
date: 2026-08-01
kind: idea
summary: "Can psychometric person-fit statistics flag a language model that memorized a benchmark's test items using only the graded response matrix?"
---

*Extension — Summer 2026*

A benchmark score is only meaningful if the evaluated model hasn't trained on
the test items. Most existing contamination detectors require privileged
access—model weights, token log-probabilities, or the training corpus—that a
public leaderboard entry does not expose.

### The idea

The mirror question to [sandbagging detection]({{ '/notes/person-fit-sandbagging/' | relative_url }}):
can we flag contamination using only the *graded response matrix*—which items
each model answered correctly?

Borrowing from educational testing, benchmark contamination looks like
psychometric *item preknowledge*. Under an item response theory (IRT) model, a
contaminated model behaves like an aberrant test-taker: it succeeds on items
that are far too difficult for its overall estimated ability because it has
memorized them. A signed decomposition of person-fit aberrance puts
contamination and sandbagging at opposite tails of the same ability–response
axis.

### Caveats

Person-fit detects *aberrance*, of which contamination is only one possible
cause; and near-total memorization of a benchmark gets absorbed into the
model's estimated ability and becomes invisible. That makes the approach better
suited as an access-agnostic triage and flagging signal than a standalone
classifier.
