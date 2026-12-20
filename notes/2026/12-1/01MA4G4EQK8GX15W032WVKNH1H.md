---
id: 01MA4G4EQK8GX15W032WVKNH1H
created: 2026-12-18T11:55:54.483701Z
updated: 2026-12-20T12:49:01.7841Z
type: task
title: 'Production''s API has room for a busy day: more than one process per copy and more memory, so one heavy screen doesn''t hold up everyone else'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2617
sprint: s7jttha
comments:
- id: 01MA4KHJWTH3DM3SJS62A3AGTT
  author: Steve Vine
  at: 2026-12-18T12:55:30.458523Z
  text: |-
    Chart part built and merged: PR #2604 (independent, no migration, no API change). Production is NOT changed yet: that needs your OK (see below).

    What's in it:
    - A new chart setting, api.workers (the number of API processes per copy). It defaults to 1, so nothing changes anywhere unless it's set. Set to 2 or more, uvicorn runs that many processes behind the one port. A dead process is restarted, and on a rollout each finishes its requests first, as one does today. The probes are unchanged. The assistant's connection is stateless, so any process can answer it.
    - The chart's notes say how to raise it in step: memory and CPU per process, and the database budget (copies × processes × pool, plus worker and Beat, under 100).
    - Staging now runs the proposed shape: 2 processes per copy, 2 GiB, and half the pool and concurrent requests per process (pool 5 + 10, 7 requests at once). A copy's totals are the same as one process had. Staging proves the probes and a rollout's shutdown with two processes before production.

    Proposed for production (needs your agreement before I touch devops.application.compass, envs/prod-uk-compass-app.yaml), plus a release carrying this chart:
      api:
        workers: 2
        resources: {requests: {cpu: 500m, memory: 1Gi}, limits: {cpu: 2000m, memory: 2Gi}}
      config:
        database: {poolSize: 5, maxOverflow: 10}
        apiMaxConcurrentRequests: 7
    Database connections with that: API 2 copies × 2 processes × 15 = 60, the same as today's 2 × 30. The worker and Beat processes drop from 30 to 15 each (same setting), so the total goes down. The setting also needs the nodes to have about 2 CPU / 2 GiB room per API copy.

    Still open on this task: the production change above, then a working day's figures (API CPU and memory against the limits, restarts, database against its 2 cores).
- id: 01MA4WJV6Y7CTEMYACCZT2BM3R
  author: Steve Vine
  at: 2026-12-18T15:33:28.926501Z
  text: |-
    Pre-UAT, 18 Dec: **Failed on cc1b7ad2b, fixed forward in COM-2623, now passing on 15e47d1c6.**

    On cc1b7ad2b, staging's API copy ran two processes but sat at 2,020 MiB of its 2 GiB limit while idle. It was killed for running out of memory at 14:28 when I signed in.

    Cause: uvicorn's supervisor loaded the whole app (~500 MB) on top of each worker's own copy.

    COM-2623 (PR #2608):
    - The supervisor now loads only a small entry point.
    - Staging's API: request 1.5 GiB, limit 3 GiB.

    On 15e47d1c6:
    - Supervisor 31 MB; each process ~590 MB at rest.
    - The copy at 1.1 GiB at rest, peaking at ~1.6 GiB during the full Browser smoke (43/43).
    - No restarts; both processes answer.

    **Revised production proposal** (replaces my earlier one, which said a 2 GiB limit). For two processes per copy: memory request 1.5 Gi, limit 3 Gi; CPU as proposed; pool halved per process as on staging. Not applied: production values need Steve's OK.
- id: 01MA9Q4P1DVW5ADWA1X0062BR6
  author: Steve Vine
  at: 2026-12-20T12:34:34.156998Z
  text: |-
    20 Dec 2026: production values STAGED for Steve to commit (Steve said "Yes, prepare the production values change", after production's API was killed for memory 3 times at 12:25–12:27 UTC, see COM-2650).

    Where: worktree ~/code/devops.application.compass-com-2617, branch com-2617-prod-api-sizing from origin/main (11e73ca), one file staged: envs/prod-uk-compass-app.yaml. The main clone's staged COM-2157 work is untouched.

    What it sets (the revised proposal above): api.workers 2; api.resources requests 500m / 1536Mi, limits 2000m / 3Gi; config.database poolSize 5, maxOverflow 10; config.apiMaxConcurrentRequests 7.

    Validated: helm template of the published chart 0.54.0 renders cleanly. Against today's values the only differences are: DB_POOL_SIZE 10→5, DB_MAX_OVERFLOW 20→10, API_MAX_CONCURRENT_REQUESTS 15→7; the API runs compass_api.asgi:app --factory --workers 2; the API resources as above; the API stays at 2 replicas. Config checksum changes, so compass-api, compass-worker, compass-worker-backup and compass-beat roll once on sync. Converter, frontend and Valkey don't change. Possible DB connections: 150 → 105 at the theoretical maximum.

    No release needed: production is on 0.54.0, which already has api.workers and the COM-2623 entry point.

    Still open after Steve commits and Argo syncs: a working day's figures (API CPU and memory against the new limits, restarts, the database against its 2 cores).
- id: 01MA9QZ5ARBY35XS3J1VCW9M98
  author: Steve Vine
  at: 2026-12-20T12:49:01.783862Z
  text: |-
    20 Dec 2026: production APPLIED. At Steve's request I committed and pushed 7c0ec01 to devops.application.compass main at 12:36:58 UTC. Argo synced at about 12:39.

    Checked in Datadog at 12:48:
    - New API pods compass-api-8bb6ff5f5-rq44j and -7qq4n. Each started two processes cleanly (two "Started server process" lines per pod, "Compass API initialised"). Memory limit 3 GiB. Peak over the first few minutes 1.26 GB and 1.05 GB. 0 restarts. Old pods gone.
    - Worker (598866ff66-62k45) 550 MB, backup worker 374 MB, Beat 334 MB, all with 0 restarts. The directory mirror ran at 12:45 on the halved pool and finished in 46 s.
    - No real errors since the sync. The "error" lines are INFO lines Datadog labels as errors, plus the Twingate client's usual warnings. There was one "held a database connection for a long time" warning at 12:40:52, just after start.

    Still open: a working day's figures (API CPU and memory at peak against the new limits, restarts, the database against its 2 cores). Note: Datadog shows database pod compass-postgres-2 at about 2.1 GB of its 2 GiB memory limit, the same as before the change. That figure includes Postgres's file cache, so it isn't on its own a sign of trouble, but look at it alongside the database's CPU in the day's figures.
assignee: steve
label:
- improvement
priority: high
task_status: done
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
