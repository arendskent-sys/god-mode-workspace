---
title: Cloud morning reports start with an empty ledger
kind: gotcha
tags: [cloud, god-mode, ledger]
paths: [.gitignore, .grok/god-mode/**]
created: 2026-12-29
last_used: 2026-12-29
hits: 0
count: 1
---

.grok/god-mode/ledger.jsonl is gitignored, so a fresh cloud VM reports zero workflow runs even after earlier cloud briefs. Still list GitHub draft PRs and Actions failures.
