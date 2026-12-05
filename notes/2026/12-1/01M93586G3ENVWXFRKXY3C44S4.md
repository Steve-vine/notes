---
id: 01M93586G3ENVWXFRKXY3C44S4
created: 2026-12-05T13:10:46.531509Z
updated: 2026-12-05T13:11:01.729135Z
type: task
title: Vulnerabilities ▸ Register grouped by issue counts closed vulnerabilities too, so its total disagrees with the Open view
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2454
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Fix-forward on COM-2446**, found in pre-UAT on staging 850b3a4af (5 Dec).

## What happens
E2E Test Company ▸ Vulnerabilities ▸ Register, Open view, switch on Group by issue. The result bar says "132 open vulnerabilities, in 114 issues", but the Open view and the plain list both say 130. With Severity Critical + High it says "62 of 130 … match" against 61 everywhere else. The extra rows are closed ones in an issue that also has open ones: CVE-2023-48795 has 4 vulnerabilities (3 open), and CHB-34 has 2 (1 open).

Technical reason: the grouped list's total adds up every vulnerability in each issue, not just those in the chosen view.

## What people see after the fix
- Grouped and plain read the same number of vulnerabilities for the same view and filters ("130 open vulnerabilities, in 114 issues").
- An issue's own count in a grouped row counts only the vulnerabilities in the view.
- This holds for every view (Open, Awaiting retest, Fixed, Accepted, False positive, All) and with filters.

## Done when
- On staging, the grouped total equals the view count and the plain total, in E2E and in Test Company.
- A test covers an issue with both open and closed vulnerabilities.