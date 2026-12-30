---
title: models.json still leaves every step on the session model
kind: gotcha
tags: [god-mode, models]
paths: [.grok/god-mode/models.json]
created: 2026-12-30
last_used: 2026-12-30
hits: 0
count: 1
---

plan, check, build, and scan are all null in .grok/god-mode/models.json, so cost routing is inactive. Run godmode.py models auto after the grok CLI is available.
