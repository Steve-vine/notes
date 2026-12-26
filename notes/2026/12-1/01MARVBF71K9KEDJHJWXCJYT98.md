---
id: 01MARVBF71K9KEDJHJWXCJYT98
created: 2026-12-26T09:36:47.329507Z
updated: 2026-12-26T09:36:49.927643Z
type: task
title: The software move carries a discard rule only to the titles it actually files
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2728
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 26 Dec on Moneypenny production. "Discard: SSIS Integration Toolkit add-ons" (name starts with "SSIS Integration Toolkit") and "Discard: Net2 Access Control parts" (starts with "Net2 Access Control") each file only the parts: an earlier rule files the main product's own title first, because the first rule that matches wins. The move ignored that order. It turned each into a Not tracked catalogue rule for every product its wording matches, the main product included, so SSIS Integration Toolkit and Net2 Access Control would have read Not tracked. On production the two rules were switched off before the move, and replacement Not tracked rules naming only the parts were proposed (SMR-318, SMR-319).

**Done when:**
- A discard rule (or an add rule that sets approval) becomes a catalogue rule only for the products of titles it would itself file: a title an earlier switched-on rule takes is left out.
- If every title it matches is taken by earlier rules, it says so and carries nothing.
- Tested against real Postgres.