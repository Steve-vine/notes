---
id: 01MB31V8J0V5M9TJWKPF8Y1A1C
created: 2026-12-30T08:42:40.576532Z
updated: 2027-01-02T11:38:34.70041Z
type: task
title: Software matching stops running the worker out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2765
sprint: s027cqc
comments:
- id: 01MB3GXMB7XN28EQ2X2AYDAGV1
  author: Steve Vine
  at: 2026-12-30T13:06:06.823546Z
  text: |-
    Pre-UAT on staging be8bb12b8, 30 Dec 13:06 UK: **Passed**

    **Deploy:** Helm upgrade, rollout and smoke check green.
    - First Browser smoke: journeys 12/13. Journey 4's vendor invite email arrived 3 s after the test's 1-minute limit.
    - Cause: three matching jobs queued on the general lane before the deploy ran there one last time. A raise_exact_matches held a general slot 12:31–12:36, and a 99 s Security Feed read held the other.
    - Transitional only: from 12:48 no matching job reached the general worker.
    - Standalone Browser smoke rerun: journeys 13/13, screens 44/44.

    **Checks:**
    - **Containers:** the worker pod runs eight (worker, worker-execution, worker-status, worker-interactive, worker-figures, worker-agent, worker-matching, twingate). All have 0 restarts and there are no errors.
    - **worker-matching ran:**
      - raise_exact_matches 17.8 s and 257 s;
      - judge_missing_fixes 5–6 s, and 128 s (27);
      - each runs one at a time, beside the general lane, which kept taking other jobs.
    - **Results agree:** the last run on the old path (general, 12:31, 341 s) and the batched runs both raised 0 new vulnerabilities, as expected with no changes.
    - **Memory:** worker-matching idles at 340 Mi and the general worker at 714 Mi.

    **After release (production):**
    - Expect the same one-off: jobs already queued on the general lane run there once.
    - Watch for 48 h with no worker OOM kills, and for the general lane never showing Stuck while matching runs.
- id: 01MBB33GACXCAJWEBAZYV6HC6C
  author: Steve Vine
  at: 2027-01-02T11:38:34.700209Z
  text: '**Production watch result (COM-2768): passed.** From 31 Dec 11:26 to 2 Jan 11:26 GMT, on 0.72.0 to 0.74.0, software matching had no restarts and peaked at 754 of 1,536 MiB (49%), down from 1.35 GB (84%) on 0.70.0 and 0.71.0. It is well clear of the 10% margin that would call for a follow-up. The main worker had no restarts either.'
assignee: steve
label: null
priority: medium
task_status: review
---
## Why

COM-2764 (v0.69.0) batched the jobs that worked through every vulnerability. On production, the worker still ran out of memory 3 times in its first 19 hours: 29 Dec at 00:25, 12:22 and 12:42. All three were during software matching, the part COM-2764 left unbatched. Each kill cuts off whatever else the worker is doing, such as a feed run, which then says so and tries again.

## What changes for people

Nothing visible. Software matching raises and closes the same findings as before, but within the worker's memory, so other work isn't cut off.

## Done when

- Software matching works through a company in batches. Its memory stays roughly flat as the estate grows, measured locally at production's size, like COM-2764's before/after figures.
- Matching decides exactly as before: same findings raised, updated and closed (tests compare).
- After release, production goes 48 hours with no worker out-of-memory kills. The 48 hours include two nightly runs and an Intune ▸ Devices run that finishes. This also closes COM-2764's open done-when.

## Scope (implementation)

Independent: no migration, no API change expected.

Both tasks take the feed's general-lane slot.
- `tasks/security_feed.py` raise_exact_matches calls, each for the whole company: version_match.raise_for_company, advisory_match.raise_for_company, inferred.raise_for_company and baseline.raise_for_company.
- rematch_company calls core/security_feed/company_matches.rematch_company (12 months of feed items against the company's watch lists).
- Profile each at production scale (about 170 servers, 1,800 workstations, ~40k open + ~26k accepted vulnerabilities, ~1,900 product titles mapped) and batch the ones that load everything at once. Stream rows, process per server/device or per item chunk, and expunge between batches.
- Also look at the 20-second retry loop: tasks waiting on the lane re-queue every 20 s. That's harmless, but say whether it adds load.
- Fallback if anything stays unbounded: say so, and say whether a 3 GiB worker limit is still needed.