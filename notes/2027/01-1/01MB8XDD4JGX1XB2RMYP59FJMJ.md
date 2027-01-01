---
id: 01MB8XDD4JGX1XB2RMYP59FJMJ
created: 2027-01-01T15:20:38.802544Z
updated: 2027-01-01T15:20:44.774907Z
type: task
title: 'Vulnerabilities ▸ Overview: a "Vulnerability SLA by month" bar graph, one bar per SLA each month, like Inventory''s Patching SLA by month'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2835
sprint: svc4rgm
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027:** "Create a new 'Vulnerability SLA by month' based on the Inventorys 'Patching SLA by month' but for Vulnerabilities."

**On the chain**: an API change and probably a migration.

## What it shows
The same graph as Patching SLA by month (COM-2786), sharing its component (`inventory/SlaByMonth.tsx`) rather than copying it.
1. Full width, directly below Found and fixed / Open by age (place assumed, told to Steve).
2. Up to the last 12 calendar months, oldest on the left, a gap between months, the current month marked "so far".
3. One bar per SLA: Critical, known exploited, internet-facing; Critical; High; Medium; Low. Same colours as Inventory's.
4. Each bar is the share of the vulnerabilities **fixed that month** that were fixed on or before their fix-by date. Hovering gives "Critical: 85% · 17 of 20".
5. Nothing fixed for an SLA: no bar, and "Nothing fixed" on hover. A real 0% is labelled.
6. It follows the page's Kind and endpoints / systems filters. The graph above's range doesn't change it.
7. Polaris gives the same figures.

## What counts
- Only state Fixed, in the month it was fixed, in Compass's time zone. Accepted, false positive, logged in error, awaiting retest and no longer assessed are left out.
- One with no fix-by date (waiting for a fix, Possible) is left out.
- **Out of support, no fix** has its own target. Assumption: left out, as it isn't one of the five SLAs.
- **Update entries** ("KB… not installed") count here, as they do in the rest of this section. They also count in Inventory's graph, so the two graphs overlap.
- The clock follows COM-2832: one that comes back keeps its original date, except on a new machine.

## The history
- A fixed vulnerability keeps its fix-by date and the day it was fixed, and nothing re-dates it while it stays fixed. So past months can be worked out from what is stored.
- **But reopening overwrites the day it was fixed**, and the earlier fix disappears from its month. So record each fix as it happens (SLA, fix-by date, day fixed, on time or not), as Inventory does in `inventory_fixed_patches`. A later reopening doesn't change a finished month.
- Fill the past once from what is stored, as a one-off job run by an operator. Say where the history starts, and that fixes later reopened are missing from it. The SLA is the one in force when it runs, unless the old target can be told.
- Leave out fixes that were Compass's own corrections, e.g. those COM-2813 and COM-2820 close.
- **Show Steve each month's figures before writing any history on production.**

## Done when
- This month's bars equal a count made from the Register of those fixed this month, by SLA.
- A finished month doesn't change when a vulnerability reopens or an SLA's days are changed.
- Tests: fixed on the fix-by date (on time) and the day after (late), fixed twice, no fix-by date, accepted, each side of midnight at a month's end, a month with nothing fixed.
- Looked at with one, three and twelve months, in light and dark.