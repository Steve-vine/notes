---
id: 01MARVBF71K9KEDJHJWXCJYT98
created: 2026-12-26T09:36:47.329507Z
updated: 2026-12-27T09:48:49.067649Z
type: task
title: The software move carries a discard rule only to the titles it actually files
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2728
sprint: shmmcvn
comments:
- id: 01MARY3YBXRDBRWGFEV9Y5VPAS
  author: Steve Vine
  at: 2026-12-26T10:25:06.42949Z
  text: |-
    PR #2717 merged (2faae28f4). Staging deploy and Browser smoke green, 26 Dec 10:24 GMT.
    Pre-UAT (E2E Test Company): **Couldn't check** the new behaviour itself. E2E has no discard rule worded wider than what it files: its only discard rule, "Splashtop updater", matches no mapped title. The move's dry run there is unchanged from before (23 entries, 12 problems, same wording), so nothing regressed. The exact case (an earlier rule taking the main title, and a rule whose every title is taken) is covered by test_a_discard_rule_carries_over_only_to_the_titles_it_files, against real Postgres.
    On production the move has already run, with the two affected rules switched off by hand, so nothing there waits on this release.
assignee: steve
label: null
priority: medium
task_status: done
---
Found 26 Dec on Moneypenny production. "Discard: SSIS Integration Toolkit add-ons" (name starts with "SSIS Integration Toolkit") and "Discard: Net2 Access Control parts" (starts with "Net2 Access Control") each file only the parts: an earlier rule files the main product's own title first, because the first rule that matches wins. The move ignored that order. It turned each into a Not tracked catalogue rule for every product its wording matches, the main product included, so SSIS Integration Toolkit and Net2 Access Control would have read Not tracked. On production the two rules were switched off before the move, and replacement Not tracked rules naming only the parts were proposed (SMR-318, SMR-319).

**Done when:**
- A discard rule (or an add rule that sets approval) becomes a catalogue rule only for the products of titles it would itself file: a title an earlier switched-on rule takes is left out.
- If every title it matches is taken by earlier rules, it says so and carries nothing.
- Tested against real Postgres.