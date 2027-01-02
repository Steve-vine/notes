---
id: 01MB8W1DRS9KJZS1DSHBSAFS5Y
created: 2027-01-01T14:56:37.657886Z
updated: 2027-01-02T08:35:38.811193Z
type: task
title: 'Vulnerabilities: one that comes back keeps its original clock, unless it comes back on a new machine in the asset'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2832
sprint: svc4rgm
comments:
- id: 01MB9CK6V63YK74W4FQDPMTNRR
  author: Steve Vine
  at: 2027-01-01T19:45:57.606286Z
  text: |-
    Merged to main (#2805). Not on staging yet.

    A vulnerability that comes back keeps its original clock, unless it is back only on machines that joined its asset after it was fixed. Then the clock starts the day it was seen there. The timeline and the page say which. First seen and the history don't change.

    Existing ones aren't changed by the release. A job lists them first: on a copy of production from this morning, 7 would move, all on the US production Deepgram node pool (VUL-4441, 4445, 4460, 4466, 4479, 4493, 4498). All 7 are overdue today and none would be. It needs Steve's go before it changes them.

    Limit: a machine that joined just before the earlier one's fix was noticed counts as already there, so it keeps the original clock.
- id: 01MB9DN8ZZ1K2PHJSREQ53RTKP
  author: Steve Vine
  at: 2027-01-01T20:04:33.918873Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed for the ordinary case: one fixed and reopened kept its first-seen date (10 Dec) and fix-by date (17 Dec). Couldn''t check a comeback on a new machine, which needs a real cluster; the five cases are covered by tests. The 7 already on production wait for your go.'
- id: 01MBARMHNVGV57FA23D916NMB2
  author: Steve Vine
  at: 2027-01-02T08:35:38.811033Z
  text: 'Done on production, 2 Jan 2027, with Steve''s go: the 7 that came back on new machines (VUL-4441, 4445, 4460, 4466, 4479, 4493, 4498) now start from 29 December. Fix by 12 January (High) or 28 January (Medium); none is overdue. Each one''s timeline says why.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027:** "I don't think the clock should restart when a vulnerability comes back, with one exception, it's on a new device assigned to an asset, e.g. new karpenter nodes."

Probably **on the chain**: the clock's start may need storing apart from first seen.

## Today
The clock never restarts. A reopened vulnerability keeps its earliest first-seen date, even where that came from a machine that has since gone (`core/vulnerabilities/sources.py` `_follow` takes the earliest over every finding, gone ones included). So a new Karpenter node can be overdue the day it starts.

## The rule
1. **Back on a machine that had it before:** the clock carries on from the original date. It can be overdue at once.
2. **Back only on machines that are new to the asset since it was fixed:** the clock starts the day the vulnerability was first seen on the new machine. The fix-by date, age and days to fix all follow it.
3. **Never went away:** if any other machine in the asset still has it when the new one joins, nothing has come back and the clock carries on.
4. **Back on both an old machine and a new one:** the original clock.
5. If Compass can't tell which machine it is on, or whether that machine is new, the original clock.

"New" means the machine itself joined the asset after the vulnerability was fixed. The same machine renamed, re-read, or seen by another source for the first time isn't new.

## What people see
- The timeline says which happened: "Reopened: seen again by AWS. Clock continues from 24 Jun 2026" or "Reopened on a new machine, <name>. Clock starts 1 Jan 2027".
- The earlier history and the earlier fix stay on the page.

## Settle while building
- Each source's date for the new machine: use when it was seen on that machine, not the age of the flaw.
- An earlier fix must still count in the month it happened, and past days' kept figures don't change.
- Existing open vulnerabilities: work out how many would move before changing any, and show Steve the figures first.

## Done when
- Tests cover each of the five cases, a renamed machine, and a second source seeing it for the first time.
- Overdue, Open by age, Average days to fix and the fix-by date all use the same clock.