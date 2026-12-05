---
id: 01M93586G3ENVWXFRKXY3C44S4
created: 2026-12-05T13:10:46.531509Z
updated: 2026-12-05T15:13:48.916008Z
type: task
title: Vulnerabilities ▸ Register grouped by issue counts closed vulnerabilities too, so its total disagrees with the Open view
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2454
sprint: s5b5ggc
comments:
- id: 01M937CVRDB2P8085BXRH267R3
  author: Steve Vine
  at: 2026-12-05T13:48:16.525308Z
  text: |-
    Built and merged: PR #2453 (squash 6da837fb3). No migration, and the response shape is unchanged. Every check was green first run.

    What people now see:
    - Vulnerabilities ▸ Register with Group by issue counts only the vulnerabilities in the chosen view and filters, the same as the plain list: "130 open vulnerabilities, in 114 issues", not 132. With filters (e.g. Critical + High) grouped and plain agree. This holds in every view.
    - Each issue's own count covers what's in the view: in Open, an issue with 3 open and 1 fixed reads "3 of 3"; under All it still reads "3 of 4 open".
    - An opened issue lists the same vulnerabilities its row counts (in Open, fixed ones no longer appear faded underneath; under All they do). Its buttons, ticking issues and "Select all that match" act on exactly what's counted, so the bulk bar's number is the number that changes.
    - Polaris's grouped list reads the same, so it still matches the screen.

    Decisions for Steve:
    - The rule is now: the grouped Register is the plain list's vulnerabilities, grouped by issue. Before, the view picked the issues, but each issue counted vulnerabilities in every state.
    - Side effects: in Open, "3 of 3" no longer shows that a fix landed elsewhere (All still does). In Fixed or Accepted, an issue's "Mark fixed on all open" and "Assign all open" are greyed out, because no open ones are in that view.

    Tests: a real-Postgres integration test (an issue with one open and one fixed vulnerability; grouped = plain for Open, Fixed, Awaiting retest and All, and with severity and system filters), plus a screen test.

    Pre-UAT: after the next staging deploy.
- id: 01M93C9FVM8B3QJ2Y01Q4K3J4N
  author: Steve Vine
  at: 2026-12-05T15:13:48.91586Z
  text: |-
    Pre-UAT on staging 37dca109a (5 Dec, E2E Admin A; Test Company read only): PASSED.
    Grouped vs plain agree in every view tried:
    - E2E: Open 130 ("130 open vulnerabilities, in 114 issues"), Fixed 5 (3 issues), All 139 (119 issues), Open Critical + High 61 ("61 of 130 … match, in 54 issues"). All / Fixed / Accepted / False positive with Critical + High also agree (66, 3, 1, 3).
    - Test Company: Open 10,193 (5,115 issues), Fixed 223, All 10,416, Open Critical + High 5,159 of 10,193; each equals the plain list.
    - CVE-2023-48795 reads "3 of 3" in Open and, opened, lists only its 3 open vulnerabilities; under All it reads "3 of 4" and adds the False positive. CHB-34 reads "1 of 1" in Open and "1 of 2" under All (adds the Fixed one).
    Light and dark fine. Screenshots: ~/compass-uat/sprint-136/COM-2454/recheck-*.
assignee: steve
label:
- bug
priority: medium
task_status: review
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