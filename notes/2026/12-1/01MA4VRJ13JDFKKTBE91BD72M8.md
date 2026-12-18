---
id: 01MA4VRJ13JDFKKTBE91BD72M8
created: 2026-12-18T15:19:07.555688Z
updated: 2026-12-18T15:19:12.289123Z
type: task
title: 'A person''s Activity counts calendar days: yesterday evening reads "1 day ago", not "today"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2624
sprint: s7jttha
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (frontend only). Fix-forward from my pre-UAT of COM-2612, 18 Dec 2026, on staging 15e47d1c6.

## What happened
In a person's window, Activity said "Last background sign-in: Dec 17, 2026, 5:00 pm · today", checked at 3:18 pm on 18 Dec. "How long ago" counted 24-hour periods, so anything less than 24 hours old read "today" even when it happened yesterday. In the same window, a sign-in at 11:44 am on 17 Dec correctly read "1 day ago".

## Done when
- [ ] "Today", "1 day ago" and "N days ago" count calendar days in the viewer's own time zone: anything yesterday reads "1 day ago", whatever the hour.
- [ ] A clock change (BST ↔ GMT) between the two dates doesn't add or lose a day.