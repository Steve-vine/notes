---
id: 01MB31V8J0V5M9TJWKPF8Y1A1C
created: 2026-12-30T08:42:40.576532Z
updated: 2026-12-30T08:43:21.587322Z
type: task
title: Software matching stops running the worker out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2765
sprint: s027cqc
assignee: steve
priority: medium
task_status: active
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