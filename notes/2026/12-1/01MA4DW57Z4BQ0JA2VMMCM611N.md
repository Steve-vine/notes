---
id: 01MA4DW57Z4BQ0JA2VMMCM611N
created: 2026-12-18T11:16:25.471008Z
updated: 2026-12-18T15:33:18.675513Z
type: task
title: System status stops showing a job as running once the worker that was running it has gone
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2615
sprint: s7jttha
comments:
- id: 01MA4DYGYT9SDBQ7R5XTDNYB4C
  author: Steve Vine
  at: 2026-12-18T11:17:43.002502Z
  text: |-
    Extra finding, 18 Dec: restarting the worker doesn't clear a leftover today. `worker_ready` in `core/worker_telemetry.py` clears running entries only when their `worker` equals the starting worker's own hostname, and on production every pod has a new name (compass-worker-<replicaset>-<id>), so it never matches. `worker_shutdown` removes the worker from the online set but leaves its running entries. Either fix closes the gap: the heartbeat cross-check in this task, or `worker_shutdown` also deleting the entries it owns.

    Clearing one by hand meanwhile: in production's Valkey, find the entry in the `compass:status:running` hash (HGETALL; the one whose worker is compass-worker-557f945fc5-dg5hh) and HDEL it. Otherwise it goes by itself 6 hours after it started.
- id: 01MA4KGXD4CXGWTKQGXFD135W1
  author: Steve Vine
  at: 2026-12-18T12:55:08.452643Z
  text: |-
    Built and merged: PR #2602 (independent, no migration, no API change).

    What changes: a job cut off by a worker restart or rollout leaves System status's running list within a couple of minutes (the next refresh after its worker stops beating), instead of 6 hours later. Its worker isn't counted as busy, and the history chart and Scheduled jobs' "running" flag follow the same rule. A long job on a live worker stays listed. If Compass can't tell which workers are online (none seen lately), only the 6-hour backstop applies, as before.

    How:
    - Each worker now refreshes its "last seen" mark from Celery's own heartbeat (every 2 s in the worker's main process, written at most every 30 s), so a worker busy on long jobs still reads as online. Before this, the mark only moved when a job started.
    - A running entry whose worker isn't online is dropped and cleared.
    - A warm shutdown also clears the jobs its worker owned. Restart in place under the same name was already cleared by worker_ready, and now has a test.

    Tests: gone worker dropped and cleared, long job kept, scheduled jobs agree; no worker seen means backstop only; heartbeat throttle; shutdown and restart clean-up.

    Production's leftover from 18 Dec has long since gone by itself (6 h). Check on staging: Admin ▸ System status after a deploy. A worker rollout shouldn't leave a job "running".
- id: 01MA4WJH6KSG0YFFAVK5XXM7X2
  author: Steve Vine
  at: 2026-12-18T15:33:18.675275Z
  text: |-
    Pre-UAT, 18 Dec 15:23, staging 15e47d1c6, signed in as E2E Admin A: **Passed**, with one finding that predates this sprint (COM-2625).

    System status after two worker rollouts today (the deploys at ~12:40 and 14:53):
    - "Running now: Nothing is running." No job cut off by either rollout is left showing as running.
    - 5 workers online; scheduled jobs all Worked / On schedule.

    Finding, not caused by COM-2615: General read **Stuck** ("4 queued, oldest 31 min"), with empty queues.
    - One of the four was a job the replaced worker had lined up at 14:53:08 but never started. That worker was killed when its 30 seconds to stop ran out, so the job wasn't handed back.
    - The broker redelivers it only after an hour, and until then System status counts it as waiting.
    - The wait chart shows the same climb toward an hour after the earlier deploy.

    Logged as COM-2625 in this sprint (To do; it needs a choice about how such jobs are handed back).

    Screenshot: ~/compass-uat/sprint-142/COM-2615/system-status.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (no migration, no API change expected). Found on production, 18 Dec 2026.

## What happened
System status showed "Reading shared mailboxes" running for over 3 hours. It wasn't. The 07:50 read had just started when production's worker was replaced at 07:51 (a rollout). The read was cut off and never reported that it had finished, so System status kept listing it as running. Meanwhile the hourly reads at 08:50 and 09:50 finished normally (08:56 and 10:00). System status only drops a job like that 6 hours after it started, so it would have shown until about 13:50.

On a busy day that's misleading. It looks like a stuck job and hides whether anything is really stuck.

## What people see after the fix
- A job whose worker is no longer online disappears from System status's running list within a couple of minutes, instead of 6 hours later.
- If a worker stops while jobs are running, the running list doesn't count them, and the worker isn't counted as busy.
- Jobs on a worker that is still online are unaffected, however long they run.
- If System status can't tell which workers are online (the queue can't be reached), it keeps today's behaviour rather than dropping jobs it can't vouch for.

## Done when
- [ ] A running job whose worker has stopped sending heartbeats (gone from the online workers) leaves the running list on the next refresh, and the leftover record is cleared.
- [ ] A long job on a live worker stays listed.
- [ ] A worker restarted in place under the same name doesn't keep its old jobs listed (a job started before the worker's current start time is a leftover).
- [ ] When workers online can't be read, nothing is dropped early; the 6-hour backstop still applies.
- [ ] The recorder's samples (running count, busy workers) use the same rule, so the history chart agrees with the screen.
- [ ] Tests cover each case above.

## Notes (technical)
- `core/system_status.py` `_running()` drops an entry from `RUNNING_KEY` (worker telemetry, `core/worker_telemetry.py`) only when older than `_RUNNING_ORPHAN_SECONDS` (6 h). Each entry already carries `worker`. Cross-check it against the online worker set the same call reads (`workers_raw`, with `worker_seen_seconds`); if the worker isn't online, treat it as an orphan and `hdel` it.
- A warm shutdown (pod rollout) may also clear its own entries on the way out (`worker_shutdown` / `worker_process_shutdown` signal). Nice to have, but don't rely on it: a SIGKILL or out-of-memory kill never gets there.
- Restart in place: compare the entry's `started` with the worker's own start time if the telemetry records one. If it doesn't, the heartbeat check alone covers pod rollouts, which is the case seen.
- `core/scheduled_jobs.py` also reads `RUNNING_KEY` to say what's running. Apply the same rule there, or share a helper.
- The 18 Dec evidence (Datadog, compass-prod): `compass-worker-557f945fc5-dg5hh` warm shutdown at 07:51:46, `compass-worker-7c5849c69-sl5gd` started 07:51:45. No "Shared-mailbox sync complete" between 06:54 and 08:56.
