---
title: Cloud morning reports start with an empty ledger
kind: gotcha
tags: [cloud, god-mode, ledger]
paths: [.grok/god-mode/**]
created: 2026-12-30
last_used: 2026-12-30
hits: 0
count: 1
---

ledger.jsonl is gitignored, so a fresh cloud VM reports zero workflow runs even after earlier local or cloud runs. Treat a missing ledger as zero local runs, not as proof the team did nothing.
