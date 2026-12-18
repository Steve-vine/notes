---
id: 01MA4RQTBP23NT4YETMRWPWRF0
created: 2026-12-18T14:26:17.59084Z
updated: 2026-12-18T15:17:56.291958Z
type: task
title: 'Two API processes per copy fit in their memory: uvicorn''s supervisor no longer loads the whole app, and staging has room for both'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2623
sprint: s7jttha
comments:
- id: 01MA4VPBC8NKW6KPQ7BE1AT9VR
  author: Steve Vine
  at: 2026-12-18T15:17:55.208082Z
  text: |-
    Built, merged and on staging: PR #2608, staging 15e47d1c6, Browser smoke 43/43.

    Found in my pre-UAT of COM-2617 on staging cc1b7ad2b: the API copy sat at 2,020 MiB of its 2 GiB limit while idle, and was killed for running out of memory at 14:28:25 as soon as I signed in ("Compass can't be reached just now").

    Cause: uvicorn loads the whole app in its supervising process before starting the workers, only to check that it loads. That cost about 500 MB the supervisor never uses, on top of each worker's own copy.

    Fix:
    - With more than one process, the API now starts on a small entry point. The supervisor loads nothing heavy, and each worker builds the app itself. One process runs exactly as before.
    - Staging's API: request 1.5 GiB, limit 3 GiB.

    Measured on staging after the deploy:
    - Supervisor 31 MB (was ~500 MB); each worker ~590 MB at rest.
    - The copy: 1,113 MiB at rest, peaking at about 1.6 GiB of 3 GiB during the full Browser smoke.
    - No restarts.

    COM-2617's production proposal is revised to match.
assignee: steve
label:
- bug
priority: high
task_status: review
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