---
id: 01MB8BY466DF5VTM07CNY4WKNW
created: 2027-01-01T10:15:12.326339Z
updated: 2027-01-02T08:35:38.753424Z
type: task
title: 'Production: recount past days'' server patches, so Missing patches over time and Patching SLA by month read on one scale'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2797
sprint: svc4rgm
comments:
- id: 01MB8JHKH5972QJD26GREEZ972
  author: Steve Vine
  at: 2027-01-01T12:10:42.085546Z
  text: 'Inventory review, 1 Jan 2027: January needs recounting too. Production already shows 1,486 server patches closed on 1 January (Critical 84, High 1,359, Medium 43), all 100% on time and with no average days for Critical and High, while only 47 are missing now. Likely cause, not proved: rows written one per vulnerability, with no release date, before v0.73.0 was installed that morning. Check that the recount covers 1 January, and that a closed patch with no release date isn''t counted as on time (`on_time` in core/fixed_patches.py does that today).'
- id: 01MB9DNSHJXV0DTMT2XZDYVJZV
  author: Steve Vine
  at: 2027-01-01T20:04:50.866288Z
  text: |-
    The recount is ready (PR #2810) and on staging. Dry run on a copy of production's 1 Jan 02:00 backup: all 15 days from 17 to 31 December can be recounted. Missing patches go from 30,514 to 39 on 30 December and from 28,427 to 42 on 31 December; 6,440 closed records become 104 patches, 2 of them late.

    Stays Active. 1 January also has records kept the old way, from before the upgrade that morning, so it needs the 2 January backup. Once production is on the new release I'll run it, as you agreed on 1 Jan, and post the figures here.
- id: 01MBARMHJDS0GMH27J1ZETABHW
  author: Steve Vine
  at: 2027-01-02T08:35:38.701594Z
  text: |-
    Done on production, 2 Jan 2027, with Steve's go (v0.74.0, using the 2 Jan 02:00 backup; the temporary copy is deleted).

    - All 15 days from 17 to 31 December recounted: 17 Dec 8,154 → 33 missing patches, 30 Dec 30,514 → 39, 31 Dec 28,427 → 42. 1 January was already counted the new way (37).
    - 7,925 closed records became 109 patches, 2 of them late. December now reads Critical 86% on time (12 of 14) and High 100% (43 of 43). January's 1,359 High patches with no release date are gone.
    - The original figures and records are kept beside the new ones.

    To check: Inventory ▸ Overview, the missing patches graph and Patching SLA by month. The patch data copied to g5 (~/compass-patch-history) is deleted once you say the graphs look right.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "The missing patches over time graph now shows much lower values but the historic numbers are very high so all new values not visible due to the scale, was it not possible to get the historic values?"

## What's wrong
It is possible, and built (COM-2782, COM-2783), but it hasn't been run on production. Until then:
- **Missing patches over time, servers:** 17 to 31 December count one per vulnerability (30,514 on 30 December); from the upgrade one per patch (47 on 1 January). Devices were always counted by patch.
- **Patching against targets and Patching SLA by month, servers:** January reads 1,486 patched, all on time (Critical 84, High 1,359, Medium 43), and December 6,440. Production was upgraded at about 09:00 GMT on 1 January, so closures before then were recorded the old way. That is the likely cause; the dry run must confirm it, and anything recorded after the upgrade that still counts per vulnerability is a new bug.

## To do
An operator job, no code expected. It changes production's past records, so **Steve sees the before and after figures first, then says go**.
1. Restore production's early-morning backups of 1 January (holds 31 December's evening) and 2 January (holds 1 January's, needed for closures on 1 January) the way the earlier ones were done: to scratch, one at a time, deleted after. Add their files to ~/compass-patch-history/, which already holds 17 to 30 December.
2. Dry run: `python -m compass_api.cli recount-patch-history <folder>`. Show Steve each day, and December's and January's closed patches, before and after.
3. On Steve's go, the same with `--apply`. Originals are kept beside the new figures.
4. Steve checks the graphs; then delete ~/compass-patch-history/.

## Know before
- Earlier preview: 30 December goes from 30,514 to 39 patches; 6,440 closed records become 102 patches.
- Past days count what Compass's own checks found. Patches only Automox or Azure report count from the upgrade on (ADR 0205), so expect a small step up there.
- A day whose backup doesn't match that night's record is left alone and named, never estimated.
- **Deadline:** read the backups by about 17 January 2027, before they expire.

## Done when
- On production, the servers' graph from 17 December reads in the same range as today's figure.
- December's and January's server figures in Patching against targets and Patching SLA by month count patches.
- Originals are kept, the scratch copies are gone, and Steve has checked it.

Independent. Not started: waiting for Steve. Best from 2 January, once that morning's backup exists, so it is done in one go.