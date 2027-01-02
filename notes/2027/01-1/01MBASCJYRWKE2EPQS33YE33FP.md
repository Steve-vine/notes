---
id: 01MBASCJYRWKE2EPQS33YE33FP
created: 2027-01-02T08:48:46.552038Z
updated: 2027-01-02T08:48:48.945744Z
type: task
title: 'Inventory ▸ Overview: unrated patches are in the Assets with missing patches tile but not on the Missing patches over time graph'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2841
sprint: svc4rgm
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Steve, 2 Jan 2027 (production, v0.74.0):** "The Assets with missing patches tile shows 1233 assets, but there are only 674 missing patches on the missing patches over time graph for today."

## What's wrong
The tile counts an asset missing any patch. The graph draws only Critical, High, Medium and Low, and leaves out patches their source gave no severity. Production on 2 January, servers and devices together: 582 critical + 79 high + 12 medium + 1 low = 674 on the graph, and 3,426 not rated, all on devices, so 4,100 in all. Nothing on the screen says so.

## To do
1. **Missing patches over time:** add a Not rated line, after Low, which can be switched off like the others, so the graph's total is every missing patch. Each day's not rated count is already kept, so the line goes back to 17 December 2026. The note under the graph says "4 severities": reword it.
2. **Assets with missing patches tile:** keep the total, and add a line splitting it into assets missing a rated patch and those missing only unrated ones. Each number opens exactly those it counts.

Polaris gives the same split.

## Know before
- A patch counts once per machine: one missing from 5 devices is 5.
- Unrated patches have no target, so they are never overdue. Overdue figures, Patching against targets and Patching SLA by month don't change.
- The graph's drawing is shared with Vulnerabilities ▸ Overview's Known vulnerabilities over time, which must not gain a Not rated line.
- The split and its two lists probably need an API change, so plan it on the chain.

## Done when
- With every line on, today's point adds up to all missing patches, for Servers, for Devices and for both together.
- The tile's two parts add up to its total, and each opens a list of that size.
- Known vulnerabilities over time looks as it did.