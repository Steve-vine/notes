---
id: 01M9BX6J8R0EJ98VHH6EE6YK0B
created: 2026-12-08T22:43:14.328281Z
updated: 2026-12-09T01:10:20.148632Z
type: task
title: 'Posture Dashboard: "Failing since" is the day the check last went from passing to failing, not the date of its latest finding'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2481
sprint: sb9n123
comments:
- id: 01M9C467VHBK1770MMW8JZ1C3G
  author: Steve Vine
  at: 2026-12-09T00:45:23.697008Z
  text: |-
    Merged as PR #2477. A Non-compliant check's "since" is now the day it last went from passing (or never run) to failing. Later failing runs don't move it, however much they find, and a couldn't-tell run in between doesn't restart it. Passing, or being switched off, ends the run, and failing again starts a new date.

    Where it shows: the Posture Dashboard's Failing since (still longest-failing first, and hovering shows "Failing for N days"), the check's own page, the control's Checks card, All checks, and Polaris's answers. A Compliant or Unchecked check's "since" is unchanged, and so is anything labelled as a latest finding's or capture's date.

    Different from the task's notes: the date is worked out from the history Compass already keeps, not stored. For Compass's own checks that's the test's results, the same history the control's History reads. For a collected check it's each capture's status, per account it reads. So it needed no migration and no backfill, it can't drift, and checks failing before this read their true date straight away (production's CHB-4: 5 Nov 2026). With the full history always there, nothing needs marking "at least since".

    It turned out independent (no migration, no API shape change). Tested in test_failing_since.py (built-in and collected) and the dashboard's tests. Staging deploy and pre-UAT follow.
- id: 01M9C5KX7MPDDV4ER5V71DERRB
  author: Steve Vine
  at: 2026-12-09T01:10:20.148481Z
  text: |-
    Pre-UAT: Passed. Staging 0faa80d96 (deploy and Browser smoke green 01:09), E2E Test Company, E2E Admin A, 9 Dec 01:10.

    Checked against each check's own history (the control's History list):
    - CHB-1 is staging's version of the production example. Its history: started failing 30 Oct, couldn't tell 6 Nov, started failing 9 Nov. It reads 30 Oct 2026 (before this: 8 Dec), so couldn't-tell is neutral.
    - CHB-4: started failing 30 Oct, couldn't tell 6 Nov, failing 9 Nov, switched off 18 Nov 01:09, failing again 18 Nov 01:10. It reads 18 Nov 2026 (before: 8 Dec). Switching it off ended the earlier run.
    - Posture Dashboard, still 15 failing checks, longest first: CHB-1 and CHB-3 30 Oct, CHB-10 11 Nov, CHB-12 and CHB-6 17 Nov, CHB-4 18 Nov, … CHB-21 8 Dec. Before, ten of them read 3–8 Dec.
    - Hovering CHB-4's date shows "Failing for 20 days".
    - CHB-4's own page: "Failing, 181 of 1,281 · since 18 Nov 2026 · last ran 9 Dec 2026, 00:40". The last-ran time is unchanged.
    - Compliant checks keep their status's date (e.g. CHB-2 17 Nov, CHB-5 18 Nov).

    On staging no collected check is failing, so that path is covered by test_failing_since.py only.

    Steve to check on production after release: CHB-4 reads 5 Nov 2026.

    Screenshot: ~/compass-uat/sb9n123/COM-2481/2481-hover.png.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 8 Dec. A follow-up to COM-2480.

The Posture Dashboard's Failing checks panel shows "Non-compliant since its latest finding". That date resets whenever what a check finds changes (CHB-4 going from 181 to 182 accounts, say), and for a collected check it's the date of the latest capture. So a check that has failed for a month can look a day old. Steve wants the real date.

## What people see
- The column reads **Failing since**: the day the check **last went from passing (or never run) to failing**. Further failing runs don't move it, however much what it finds changes.
  - A check that passes and later fails again starts from the new failure.
  - A run that couldn't tell, between two failing runs, doesn't restart it.
- **Longest-failing first** sorts by this date.
- Hovering the date shows "Failing for N days".
- The same date is shown wherever a check's state reads "since…": the check's own page and All checks. Today these use the latest finding's date. They change only where they claim to say when the check started failing; a "latest finding" date stays as it is and keeps its label.
- **Checks failing before this ships** get their date from their history, the "started failing" entries already in the check's changes. Where there's no history, the earliest finding still failing is used, and the date is marked "at least since".

## Done when
- [ ] A check that fails, keeps failing with a different count, then fails again keeps its first-failed date. Tested for a built-in check and a collected check.
- [ ] Pass then fail gives a new date. A couldn't-tell run in between doesn't reset it.
- [ ] A check failing before the change shows the date its changes say it started failing.
  - Production's CHB-4 is the worked example. Its changes read: started failing 5 Nov 2026, couldn't tell 7 Nov, started failing 10 Nov. So it reads **5 Nov 2026**, because couldn't-tell is neutral.
  - Check the same on staging with a seeded history.
- [ ] The Posture Dashboard sorts longest-failing first by this date, and shows "Failing for N days" on hover.
- [ ] Nothing that's labelled as the latest finding's date changes.

## Notes (implementation)
- **On the chain:** a stored "failing since" on each check's per-company state, set when the state goes to non_compliant from passing / unchecked and kept while it stays non_compliant or goes to couldn't-tell and back (a migration, plus the field on the checks list API that COM-2480 reads).
- **Backfill from the check's change history** (the "Compass's test started failing" / "couldn't tell" entries posture_get_check already returns under `changes`), skipping over couldn't-tell. Run it in the migration or a one-off task, and check it against a populated database (see migrations-fresh-db blind spot).
- Couldn't tell / unknown is neutral: it neither starts nor ends a failing run.
