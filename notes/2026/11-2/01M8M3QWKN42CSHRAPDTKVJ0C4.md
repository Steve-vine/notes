---
id: 01M8M3QWKN42CSHRAPDTKVJ0C4
created: 2026-11-29T16:55:47.061466Z
updated: 2026-11-29T18:02:48.738982Z
type: task
title: 'Event log changes from testing: break-glass is Info, a vulnerability raised to Critical is logged, and the log is kept through a restore other than the full one'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2282
sprint: stm49ky
comments:
- id: 01M8M7JJ9KYV4Y8S048VPKWE93
  author: Steve Vine
  at: 2026-11-29T18:02:46.963073Z
  text: |-
    Built and merged: PR #2284 (main 3c36cabd0); on staging since 5d9439397.

    What changes:
    - A break-glass sign-in is logged as **Info**.
    - A vulnerability **raised to Critical** is an Alert: "VUL-n · <title> was raised to Critical (was High)", grouped with new Criticals when one save brings in more than a few. Another edit to a Critical one, or lowering it, logs nothing.
    - A **Keep audit logs** restore now carries the Event log as it does the other logs (the live entries win; the restore's own entries are put back once). Only an **Everything** restore takes the log back with the data. The Event log isn't held to that restore's "nothing changed while reading" check, so an event written in the seconds between its read and its swap can't stop a restore (that one line may be lost). ADR 0189 amended.

    Checked on staging (5d9439397), E2E Test Company: **Passed** for the first two — the deploy's smoke sign-ins logged break-glass as info; VUL-80 recorded at High then raised to Critical logged "VUL-80 · UAT 134 raised-to-Critical check was raised to Critical (was High)" as an Alert (VUL-80 then logged in error). **Couldn't check** the restore on shared staging (it takes Compass offline); covered by tests against a real restore (an entry written after the copy is kept, and an event written mid-restore doesn't stop it). Tests: area events + both restore suites, 87 passed.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (follows COM-2261). Steve, 29 Nov 2026, after sprint 134's pre-UAT.

## What changes
- **A break-glass sign-in is Info**, not Alert. (It's worth recording, not a security alert in itself.)
- **A vulnerability raised to Critical is logged** (Alert), as one newly recorded at Critical already is: "<VUL-n> <title> raised to Critical (was High)". The same grouping applies when many are raised in one save.
- **The Event log is kept through a restore**, as the backups list is: entries from before the restore and the restore's own stay. Only the full restore (the one that replaces everything, "nuclear") takes the log back with the data, as today.

**Done when:** on staging, a break-glass sign-in logs Info; raising a vulnerability's severity to Critical logs an Alert; and after a restore that isn't the full one, the Event log still holds what it held before, plus the restore's entries.