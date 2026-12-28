---
id: 01MAYHKJSQDV8ARH9253JG793W
created: 2026-12-28T14:41:53.975301Z
updated: 2026-12-28T14:42:12.169838Z
type: task
title: The worker stops running out of memory, and a run lost to a restart says so
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2764
sprint: s027cqc
assignee: steve
label:
- bug
priority: high
task_status: todo
---
**Steve, 28 Dec 2026:** "Yes, log the worker memory task and add it to the queue." Found while checking the rules switch-off: Intune ▸ Devices' run (started 12:23:49) was lost when the worker was killed for running out of memory.

## What's wrong
Production's worker container (`compass-worker`, kube_namespace:compass-prod) is OOM-killed (exit 137) **1–5 times a day** on every version from v0.54.0 to v0.67.0. From Datadog events "ran out of memory", counting distinct containers:

| Day | Worker kills |
|---|---|
| 21 Dec | 4 |
| 22 Dec | 5 |
| 23 Dec | 2 |
| 24 Dec | 2 |
| 25 Dec | 1 |
| 26 Dec | 4 |
| 27 Dec | 4 |
| 28 Dec (to 14:00) | 5 |

- **When:** regularly about 00:15–00:30 and 01:45 UTC (nightly jobs), plus daytime ones during big reads or feed runs: 28 Dec 08:30, 11:30 and 12:43. The 12:43 kill took the Intune ▸ Devices run, which then read "The run didn't finish within an hour, so Compass stopped waiting for it" (STALE_ERROR in `core/feeds/run.py`). That message is misleading: the worker died.
- **The API was killed too:** twice on 28 Dec (12:08, during heavy Polaris reads) and five times on 20 Dec.
- **The effect:** whatever runs on the worker is lost (feed runs, Security Feed matching, nightly jobs), and late or missing nightly figures follow.
- Since v0.68.0 (COM-2763), the nightly figures run in their own `worker-figures` container with max-memory-per-child. The main worker is still exposed.

## Fix
1. **Find what drives memory.** Using Datadog (container memory metrics per pod, the tasks running at each kill time) and local profiling of the heaviest tasks, name the jobs whose memory climbs. Likely candidates: Collection feed runs with ~1,200 follow-on reads (Intune, Automox), `security_feed.raise_exact_matches` / `raise_all_exact_matches` / `rematch_company`, the nightly jobs around 00:15 and 01:45, and the software/asset rebuilds. Write the findings in the PR.
2. **Make those jobs work in bounded memory.** Stream or batch instead of loading whole estates. Expire the ORM session between batches. Release big lists when done. No change to what they decide.
3. **Recycle worker processes:** each Celery child is replaced after a set memory (`worker_max_memory_per_child`) and/or a number of tasks, so one job's growth can't kill the container and everything beside it. It must still be safe for a single long task: it finishes, then its process is replaced. See also the API memory note on glibc arenas (MALLOC_ARENA_MAX) and apply it to the worker if it helps.
4. **Say so when a run is lost to a restart.** A feed run or job orphaned by a worker restart reads "The worker restarted while this was running (it ran out of memory). The next run tries again." rather than "didn't finish within an hour". It's detected the way "Handed back jobs a stopped worker had lined up" already is.
5. **If more memory is genuinely needed,** change only the chart in this repo and say exactly what production's values need. Production values are changed by Steve.

## Done when
- The PR names the jobs that drove memory, with numbers before and after (local measurement on a production-sized dataset, or a test that bounds memory).
- Worker children recycle by memory, with a test or config check.
- A run orphaned by a worker restart reads the new message (test).
- After release, Datadog shows no worker OOM kills for 48 hours on production, including two nightly runs and an Intune ▸ Devices run that finishes.

Independent unless it needs a migration. Queued after the v0.68.0 release work.