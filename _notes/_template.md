---
# Copy this file to _notes/<slug>.md to publish a new note at /notes/<slug>/.
# Files starting with an underscore are ignored by Jekyll, so this template is
# never built or published.
#
# Optional fields:
#   kind:         short label shown on the Notes index (e.g. idea, note, thesis, project)
#   summary:      1–2 sentence blurb shown on the Notes index
#   pdf:          path or URL to a PDF (e.g. /files/my-paper.pdf)
#   code:         URL to a code repository
#   external_url: if set, the index title links directly there instead of /notes/<slug>/
#   draft:        true to hide from the Notes index while drafting
#   math:         false to disable KaTeX on this note (enabled by default)
title: "Your Note Title"
date: 2026-12-20
kind: idea
summary: "One or two sentences on what the idea is and why it might be worth putting out there."
---

Opening paragraph framing the idea, motivation, or question.

## Setup

Use `$$...$$` for inline math like $$\ell_z^* = \frac{\ell_0 - E[\ell_0]}{\sqrt{V[\ell_0]}}$$
so Kramdown protects underscores and asterisks from Markdown formatting.

For display equations, put `$$...$$` on its own paragraph:

$$
\mathbb{E}\left[\sum_{i=1}^{n} x_i\right] = \sum_{i=1}^{n} \mathbb{E}[x_i]
$$

## What didn't work (yet)

Honest notes on where experiments fell short, open questions, or what you'd try next.
