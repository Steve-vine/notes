---
id: 01MA4G4EQK8GX15W032WVKNH1H
created: 2026-12-18T11:55:54.483701Z
updated: 2026-12-18T12:27:44.731395Z
type: task
title: 'Production''s API has room for a busy day: more than one process per copy and more memory, so one heavy screen doesn''t hold up everyone else'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2617
sprint: s7jttha
assignee: steve
label:
- improvement
priority: high
task_status: active
---
**Independent** (no migration, no API change: a chart setting and production's values). Found on production, 18 Dec 2026.

## What happened
Steve noticed Compass getting slower, particularly lists and filters. On 18 Dec (Datadog, compass-prod):
- Each API copy is a single process limited to one processor. Overnight they use almost nothing. From 07:30, with the volume of access changes, they ran at about 1.3–1.5 cores, at or over that limit. One busy request (for example the Role matrix) makes everyone else's requests queue behind it.
- Each copy used just over 1 GB against its 1 GB memory limit. One copy restarted once today (cause not confirmed).
- The database peaked at about 1.95 of its 2 cores at 08:30–09:00, alongside the directory reads, shared mailbox reads and access changes.

## What people see after the fix
- On a busy day screens respond at about the same speed as on a quiet one. A slow screen no longer slows the others.
- Nothing else changes.

## Done when
- [ ] The chart can run several API processes per copy (a setting, defaulting to today's behaviour of one), and the probes and graceful shutdown still work with it.
- [ ] Production runs with more than one process per copy, a memory limit that fits them with headroom, and a CPU limit to match. Proposed: 2 processes, 2 GB, 2 CPU; adjust after a day's measurements.
- [ ] Database connections still fit: (processes × copies × connection pool, including overflow) plus workers, beat and backups stays under the database's limit of 100. Reduce the pool per process if needed.
- [ ] After a working day on the new settings: API CPU and memory below their limits at peak, no restarts, and the database checked against its 2-core limit (raise it as a separate change if it's still at its ceiling).
- [ ] The before and after figures are put on this task.

## Notes (technical)
- `chart/templates/api/deployment.yaml` starts uvicorn with no `--workers`, so one Python process (one GIL) per pod. Add `api.workers` to `chart/values.yaml` (default 1), passed as `--workers`. Alternatively gunicorn with uvicorn workers. Check the `/healthz` startup/readiness probes and `terminationGracePeriodSeconds`.
- The production preset (`size: production`) gives the API requests 100m/512Mi and limits 1000m/1Gi, 2 replicas. Production's own values are in devops.application.compass `envs/prod-uk-compass-app.yaml`, deployed by Argo CD; today they only override the worker resources. Steve agrees any change to that repo before it's made. The infrastructure repo stays hands-off.
- DB pool: `db_pool_size` 10 + `db_max_overflow` 20 per process (`core/config.py`, `db/session.py`). At 2 copies × 2 processes that's up to 120 from the API alone, over CNPG's `max_connections` 100. Set the pool per process (e.g. 5 + 10) or raise `max_connections` on the cluster.
- Memory per process: see the glibc arenas finding (API memory grew per walk until `MALLOC_ARENA_MAX` was set). Confirm it's set for the API, and size memory per process, not per pod.
- Cheaper alternative or addition: more replicas (3–4) with today's single process. That has the same effect on queueing, but each pod carries its own overhead.
- Pairs with the Role matrix task logged alongside it. That one removes the heaviest request; this one stops any single heavy request from holding up the rest.
