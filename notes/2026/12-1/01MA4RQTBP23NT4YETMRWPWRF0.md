---
id: 01MA4RQTBP23NT4YETMRWPWRF0
created: 2026-12-18T14:26:17.59084Z
updated: 2026-12-18T14:26:21.163792Z
type: task
title: 'Two API processes per copy fit in their memory: uvicorn''s supervisor no longer loads the whole app, and staging has room for both'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2623
sprint: s7jttha
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (no migration, no API change). Fix-forward from the pre-UAT pass of COM-2617, 18 Dec 2026, on staging cc1b7ad2b.

## What happened
Staging now runs two API processes per copy (COM-2617). Idle, the copy used 2,020 MiB of its 2 GiB limit (99%). Under load it would be killed for running out of memory.
- uvicorn's supervising process imports the whole application before it starts its workers, only to check that it loads. That costs about 500 MB for nothing: it never serves a request.
- Each worker then loads the application again in a process of its own, about 0.8–0.9 GB idle on staging.

## What people see after the fix
Nothing, except that staging's API isn't on the edge of being killed. The supervisor stays small (about 30 MB, measured locally, against 505 MB). Staging has room for two workers and headroom.

## Done when
- [ ] With more than one process, the chart starts uvicorn on a small entry point (`compass_api.asgi:app --factory`), so the supervisor doesn't load the app; with one process, the command is unchanged.
- [ ] Staging's API: request 1.5 GiB, limit 3 GiB.
- [ ] On staging, the copy's memory is well under its limit at idle, and both workers answer.
- [ ] COM-2617's production proposal is revised to match (2 processes need about 2–2.5 GB at peak: limit 3 GiB).