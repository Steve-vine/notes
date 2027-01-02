---
id: 01MAYHKJSQDV8ARH9253JG793W
created: 2026-12-28T14:41:53.975301Z
updated: 2027-01-02T11:38:32.048934Z
type: task
title: The worker stops running out of memory, and a run lost to a restart says so
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2764
sprint: s027cqc
comments:
- id: 01MAYN2GT4QTA7BDPXEFWF7DH1
  author: Steve Vine
  at: 2026-12-28T15:42:29.188287Z
  text: |-
    Merged 28 Dec ~15:35: PR #2745 → main 7b9e115cd. Independent: no migration and no API change. Deployed to staging at 15:42.

    What drove memory (Datadog, 21–28 Dec)
    - 28 worker OOM kills. Production's worker is pinned at 512Mi/2Gi, idles at about 530 MB, and jumps past 2 GiB within one 15-second sample. That's one big load, not a slow leak.
    - Kills line up with:
      - follow_vulnerability_sources (00:25 nightly);
      - settle_fix_by_dates (hourly);
      - raise_exact_matches / rematch_company;
      - big feed runs.
    - settle and follow_all each loaded all ~67k live vulnerabilities (41.6k open + 25.8k accepted) into one list.

    Changed
    - settle, follow_all and feed fill now work in batches. Measured locally with 20k vulnerabilities:
      - settle 146 → 28 MiB;
      - follow_all 77 → 9 MiB.
      - Before grew with the estate; after stays flat. Same decisions as before.
    - A feed run cut off by a worker restart now reads "The worker restarted while this was running (it ran out of memory). The next run tries again." within about a minute, and raises an Alert. A worker that's gone entirely (a rollout or node loss) reads "The worker stopped while this was running…".
    - System status shows a scheduled job cut off by a restart as failed, with the same wording.
    - A CI check fails if a worker renders without per-child memory recycling (300 MiB, checked after each task).
    - The chart's production preset now matches production's own 512Mi/2Gi. Production's values need no change.

    Not yet bounded: the matching job (raise_exact_matches / rematch_company) and a big feed run's apply still load a whole company at once. If kills continue after release, they're the next cause; raising the worker limit to 3Gi would be the stopgap.

    Done-when "48 hours with no OOM kills on production" can only be checked after release.
- id: 01MAYRGTK9ZAZE5ZY1CSGY0Q2B
  author: Steve Vine
  at: 2026-12-28T16:42:43.689004Z
  text: |-
    Pre-UAT on staging (staging-20261228-1557, main 7b9e115cd), 28 Dec 16:20–16:45 UTC. Read-only checks; nothing changed.

    Passed
    - Deploy, smoke and Browser smoke: 44 of 44 passed.
    - Both the general worker and the figures worker run with max-memory-per-child=307200 (300 MiB).
    - The new build's batched settle_fix_by_dates ran at 16:41. It succeeded in 79.8 s with nothing to move, and the worker pod had 0 restarts over 45 minutes.

    Couldn't check
    - The "worker restarted while this was running" message on a feed run and on System status. Seeing it means deliberately killing the worker mid-run; covered by test_collection_feeds and test_system_status.
    - The 48 hours with no memory kills on production. That needs the next release on production. Then check Datadog (kube_namespace:compass-prod "ran out of memory", kube_container_name:worker) for 48 hours, including two nightly runs and an Intune ▸ Devices run that finishes.

    Still unbounded: the matching job and a big feed run's apply. If kills continue on production, those come next; a 3Gi worker limit is the stopgap.
- id: 01MAZ310W1GW0Z9D0SPS4QCGE5
  author: Steve Vine
  at: 2026-12-28T19:46:20.160797Z
  text: 'Baseline before release: production on v0.68.0 (without this fix) had worker OOM kills at 17:04 and 18:43 UTC on 28 Dec, the same pattern as before. The 48-hour check starts from when this fix reaches production.'
- id: 01MB18WXKAHJV97KMMTHCR4F92
  author: Steve Vine
  at: 2026-12-29T16:07:26.057808Z
  text: |-
    Production on v0.69.0 (worker rolled out 28 Dec ~20:24). First ~19 hours, checked 29 Dec 16:10.

    Out-of-memory kills of the worker container: 3, at 00:25, 12:22 and 12:42. Before the release it was 4–5 a day (28 Dec: 5+).

    What was running each time:
    - 00:25: rematch_company + raise_exact_matches + judge_missing_fixes received at 00:24:04; follow_vulnerability_sources received at 00:25:00, seconds before the kill.
    - 12:42: the same trio. Their task ids were re-received every 20 s from 12:38:49 (waiting on each other), then started again at 12:41:12 with raise_all_exact_matches and settle_fix_by_dates.
    - 12:22: the trio had been re-queued 25 times between 11:30 and 12:09. Nothing at all was received between 12:16 and the kill, so the worker was saturated.

    The batched jobs (settle_fix_by_dates, sources, figures) are no longer the trigger. The remaining trigger is software matching (rematch_company / raise_exact_matches), which this task left unbatched, as noted at build time.

    Also checked:
    - The Aikido set-aside wording is live: VUL-108393 reads "Ignored in Aikido · Issues in clouds: set aside automatically by Aikido".
    - The 26 Dec point has been rebuilt (rebuilt_days 1).

    The 48-hour watch continues. A follow-up to bound software matching's memory is suggested; it waits for Steve.
- id: 01MBB33DQG4JA7T20X9DX8FGSJ
  author: Steve Vine
  at: 2027-01-02T11:38:32.048671Z
  text: |-
    **Production watch result (COM-2768): passed.** From 31 Dec 11:26 to 2 Jan 11:26 GMT, on 0.72.0 to 0.74.0, the main worker had no restarts and no out-of-memory kills. Its highest use was 1,870 of 2,048 MiB (91%), once, while the Devices feed overlapped another feed; later releases peaked at about 1,430 MiB. The first 48-hour attempt, on 0.70.0 and 0.71.0, failed with three kills; COM-2773 followed from that.

    The API's own out-of-memory restart on 1 Jan is separate: COM-2847.
assignee: steve
label:
- bug
priority: high
task_status: review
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