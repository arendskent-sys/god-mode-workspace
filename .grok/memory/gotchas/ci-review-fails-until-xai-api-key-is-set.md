---
title: CI review fails until XAI_API_KEY is set
kind: gotcha
tags: [ci, god-mode]
paths: [.github/workflows/god-mode-review.yml]
created: 2026-12-29
last_used: 2026-12-29
hits: 0
count: 1
---

god-mode-review.yml runs grok with secrets.XAI_API_KEY. When that Actions secret is empty, grok exits with Not signed in and the review job fails. Confirmed again on 2026-12-29 from run 52355197572.
