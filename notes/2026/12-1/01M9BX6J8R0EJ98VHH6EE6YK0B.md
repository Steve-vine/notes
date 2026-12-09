---
id: 01M9BX6J8R0EJ98VHH6EE6YK0B
created: 2026-12-08T22:43:14.328281Z
updated: 2026-12-09T00:15:21.022094Z
type: task
title: 'Posture Dashboard: "Failing since" is the day the check last went from passing to failing, not the date of its latest finding'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2481
sprint: sb9n123
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
