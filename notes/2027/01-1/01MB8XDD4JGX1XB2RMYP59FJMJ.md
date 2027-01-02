---
id: 01MB8XDD4JGX1XB2RMYP59FJMJ
created: 2027-01-01T15:20:38.802544Z
updated: 2027-01-02T08:36:02.170792Z
type: task
title: 'Vulnerabilities ▸ Overview: a "Vulnerability SLA by month" bar graph, one bar per SLA each month, like Inventory''s Patching SLA by month'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2835
sprint: svc4rgm
comments:
- id: 01MB9CK6XBGVEVRFDSMFJEATKC
  author: Steve Vine
  at: 2027-01-01T19:45:57.674922Z
  text: |-
    Merged to main (#2806). Not on staging yet.

    Vulnerabilities ▸ Overview has Vulnerability SLA by month: for each of up to twelve months, the share of the vulnerabilities fixed that month that were fixed by their fix-by date. It follows the page's filters, and Polaris gives the same figures. Each fix is recorded as it happens, so reopening one or changing the SLAs doesn't touch a finished month. On time is judged by the day a person marked it fixed.

    Left out: no fix-by date, Informational, Out of support, and those closed only because their server was excluded from a check. Missing updates count here as well as in Inventory's graph.

    The past isn't filled in by the release. A job does that, and needs Steve's go. On a copy of production from this morning it would record 28,604 fixes. December would read: Critical, known exploited and internet-facing 50% (1 of 2), Critical 59% (935 of 1,590), High 70% (11,188 of 15,870), Medium 53% (2,898 of 5,430), Low 67% (3,775 of 5,648). Fixes reopened since are missing from it, and it uses today's severity.
- id: 01MB9DN207A9TCTV3N6R3WZEE1
  author: Steve Vine
  at: 2027-01-01T20:04:26.759783Z
  text: |-
    Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Recorded and fixed two test vulnerabilities: High on time reads 100% (1 of 1), Critical late reads 0% (0 of 1). Reopening the late one left the month unchanged. Looked at in light and dark. Staging has one month only; three and twelve months are covered by tests.

    On production the graph starts with January until past months are filled in, which waits for your go. Dry-run figures for December: Critical, exploited, internet-facing 50% (1 of 2), Critical 59%, High 70%, Medium 53%, Low 67%.
- id: 01MBARMJDGGR9E5ENKXJ98HCG4
  author: Steve Vine
  at: 2027-01-02T08:35:39.568429Z
  text: |-
    Past fixes filled in on production, 2 Jan 2027, with Steve's go: 35,142. That is more than the 28,604 quoted because the kernel and kernel tools on two assets, bstr-production and the Twingate Connectors, were updated around 12:30 on 1 January, after that backup, closing 6,222 at once; updates on devices closed about 250 more.

    December: Critical, known exploited, internet-facing 50% (1 of 2), Critical 59% (935 of 1,590), High 70% (11,187 of 15,869), Medium 54% (2,898 of 5,387), Low 67% (3,775 of 5,648).
    January so far: Critical 1% (4 of 315), High 30% (301 of 994), Medium 98% (5,114 of 5,244), Low 100% (93 of 93).
assignee: steve
label:
- feature
priority: medium
task_status: review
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