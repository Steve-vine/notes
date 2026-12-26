---
id: 01MASD39GRV1RGJ5M3TAD7R349
created: 2026-12-26T14:46:53.720959Z
updated: 2026-12-26T15:13:20.922202Z
type: task
title: The software move's dry run never finishes on a large company
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2731
sprint: shmmcvn
assignee: steve
priority: medium
task_status: review
---
Found 26 Dec on Moneypenny production, straight after v0.61.0: "Move software into products" (dry run) times out every time; it answered in well under a minute on v0.60.0. Cause: since COM-2728 the move works out, for each of the company's software rules, which titles no earlier rule takes by checking every title against every earlier rule again. With Moneypenny's ~260 rules and ~1,900 titles that is over a hundred million checks.

**Done when:**
- The move (dry run and real) works out the titles each rule decides in one pass over the rules, with the same outcome as COM-2728 (an earlier switched-on rule still files a title first).
- COM-2728's tests still pass, and a test with several hundred rules and a few thousand titles finishes in seconds.
- On Moneypenny production after release the dry run answers.

Independent (no migration, no API change).