---
id: 01MB5RHF6PEJGGZC7YKNSQXCER
created: 2026-12-31T09:57:45.81488Z
updated: 2026-12-31T12:35:49.861306Z
type: task
title: 'Inventory ▸ Overview: fill the 26 December gap in "Missing patches over time" with that night''s real figures'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2777
sprint: svc4rgm
comments:
- id: 01MB5XJG7XE2BAB18A87VDKARX
  author: Steve Vine
  at: 2026-12-31T11:25:42.524794Z
  text: 'Do this with COM-2782, which restores the same backups to recount every past day''s server figures as patches. For 26 Dec, take the device figures from the row described here, and the server figures by COM-2782''s rule. COM-2782''s time limit is earlier: about 17 January 2027.'
- id: 01MB60YJ2STNA4VH7RQA6XXQYA
  author: Steve Vine
  at: 2026-12-31T12:24:43.353535Z
  text: |-
    Done on production, 31 Dec 2026 (approved by Steve before starting).

    - Restored compass-postgres-nightly-20261227020000 to a throwaway database in compass-prod. Nothing of Compass was started against it.
    - Its 27 Dec row was created and last updated at 00:02:02 UTC on 27 Dec, so it is 26 Dec's late run, as expected.
    - Added it to production as 26 Dec, only because that day had no row: servers 37,433 (critical 1,020, high 10,317, medium 886, low 1, not rated 25,209; 5,552 overdue), devices 4,611 (critical 587, high 90, medium 2, not rated 3,932; 497 overdue).
    - The other 13 kept days are unchanged: same fingerprint before and after.
    - The scratch database and its disk are gone.

    26 Dec's server figure is counted the way production counts today. COM-2782 recounts it as patches with every other day at the release.

    To check: production, Inventory > Overview, "Missing patches over time" has no gap at 26 Dec under All, Servers and Devices. I checked the data, not the screen.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "In the inventory 'Missing patches over time graph' there is still a gap on 26th December where a job failed, can that data be filled in to remove the gap?"

**Time limit: do this before about 26 January 2027.** Production's backups are kept 30 days, and the 27 Dec one is the source.

## What happened
The job didn't fail, it ran late. From production's logs (Datadog, `kube_namespace:compass-prod`):

- 26 Dec 23:50:00 UTC: Beat sent `take_inventory_patch_snapshots`.
- 27 Dec 00:02:11: it finished, held up behind a long job, and by the code then live was filed under **27 Dec**.
- 27 Dec 23:50:03: that night's normal run replaced the 27 Dec row. So 26 Dec has no row, and 27 Dec is right.

COM-2763 stops this recurring (a late run files under the day it was due), and filled 26 Dec only for figures that can be rebuilt. Missing patches can't be: `inventory_patch_snapshots` has no rebuild, because server fixes are replaced whole at each judgement and old device patch lists aren't kept. Drawing a line between the 25th and 27th would be a guess: server figures rose from 5,561 (21 Dec) to 37,404 (28 Dec).

## Fix
The real figures should be in the scheduled backup `compass-postgres-nightly-20261227020000` (02:00 to 02:10 UTC on 27 Dec, completed). Its `inventory_patch_snapshots` row for `observed_on = 2026-12-27` should be the 00:02 run, i.e. 26 Dec's figure.

1. Restore that backup to a scratch database, following `docs/runbooks/restore-scheduled-backup.md`. Never over production's, and start no Compass app or worker against it.
2. Read the one row (Moneypenny, `observed_on` 2026-12-27). Check its created/updated time is about 00:02 UTC on 27 Dec. If not, stop and report.
3. Add its `servers` and `devices` to production as 26 Dec, only if 26 Dec still has no row. Change no other day.
4. Remove the scratch database.

Decide when building how step 3 is written: a one-off insert, or a small command that adds a missing day and refuses to replace a kept one.

**Needs Steve's approval first:** the scratch restore in the production cluster (or wherever it runs) and the write to the production database.

## Done when
- On production, Inventory ▸ Overview's "Missing patches over time" has a 26 Dec point for All, Servers and Devices, and no gap.
- 25 and 27 Dec, and every other kept day, are unchanged.
- The figures match the backup's row, recorded in a comment here.
- The scratch database is gone.

Independent: no migration or API change expected.