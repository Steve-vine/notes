---
id: 01M8YRP0F26DMJ34AH2G67ZFC9
created: 2026-12-03T20:14:09.890995Z
updated: 2026-12-03T21:31:38.264049Z
type: task
title: The Security Dashboard's cards show a change from the first night kept ("since 4 Dec") until the history reaches back to the start of the chosen period, so Incidents, Secrets and the Feed show a change after two nights rather than after 7 or 30 days
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2428
sprint: sy55wsa
comments:
- id: 01M8YX3TJEJ9JNBTQWA9D1BQN3
  author: Steve Vine
  at: 2026-12-03T21:31:36.910763Z
  text: |-
    Merged to main in PR #2428 (4e1dbb01b) and on staging since 21:12 (99fcbe150). Deploy and Browser smoke are green.

    What people see:
    - **While the nightly history is shorter than the chosen period**, the Open incidents, Notifications due, Secrets overdue or expired and Feed items affecting us cards compare with the first night kept. The change says so, e.g. "−2 since 3 Dec", and hovering reads "Compared with 3 Dec 2026".
    - **Once the history covers the period**, they compare with its start, as before, with no date on the change.
    - **The two Vulnerabilities cards** are unchanged, because they have their own longer history.
    - **Before any earlier night is kept**, including today, the history's first day, the cards show no change.

    ADR 0193 §10 has a dated amendment, and the IA brief is updated. No change to the API's shape. Tests: an integration test for the first-night comparison and for "nothing on the first day", plus a screen test for the label.

    Pre-UAT on staging, 3 Dec: **Couldn't check yet.** The history began tonight (3 Dec), so there's no earlier night to compare with. Staging correctly shows no change today.

    For you on Fri 4 Dec, after the 3 Dec 23:45 run, E2E Test Company, 30-day view:
    - The four Incidents, Secrets and Feed cards show a change labelled "since 3 Dec".
    - Critical & high still says "since 30 days ago".
    - The Incidents, Secrets and Feed panels draw a line from 3 Dec (COM-2416).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (no migration; the dashboard's response keeps its shape). Fix-forward from the COM-2416 pre-UAT pass on staging, 3 Dec.

## What's wrong
Each card's change compares with the night before the chosen period began: 7 days back on the 7-day view, 30 on the default 30-day view. The nightly history only started on 3 Dec, so:
- Open incidents, Notifications due, Secrets overdue or expired, and Feed items affecting us show no change until 10 Dec on the 7-day view, and 2 Jan on the 30-day view.
- COM-2416's "Done when" expects a change after two nightly runs.

## What people should see
- While the history doesn't reach back to the start of the period, a card compares with the **first night kept** instead. Its line says "since 4 Dec" (the date), and hovering says "Compared with 4 Dec".
- Once the history covers the period, it's as now: "Compared with 30 days ago".
- Before any night has been kept, no change, as now.
- Vulnerabilities, with its own longer history, are unchanged: they show "since 30 days ago" today.

## Notes (technical)
- `core/security_history.history`: when there's no `SecuritySnapshot` on `before_on`, use the earliest row within the period and set `before_on` to its date. Per area: Vulnerabilities still read `VulnerabilitySnapshot` on the period's own start.
- The frontend's `changed()` title and the Critical & high line read the date from `history.before_on` rather than assuming `days` ago. Vulnerabilities need their own date, so the response may need a `vulnerabilities_before_on`; adding a field is an API change, so it joins the chain if needed.
- Tests: two nights kept, 30-day view → change against the first night, labelled with its date. A full period kept → as now.

**Done when:** on staging after tonight's run (3 Dec 23:45), on 4 Dec the four cards for Incidents, Secrets and the Feed show a change against 3 Dec, labelled with the date. The 30-day Vulnerabilities cards still say "since 30 days ago". Browser smoke green.