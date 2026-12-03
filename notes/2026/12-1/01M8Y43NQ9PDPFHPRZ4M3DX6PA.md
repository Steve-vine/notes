---
id: 01M8Y43NQ9PDPFHPRZ4M3DX6PA
created: 2026-12-03T14:14:37.545265Z
updated: 2026-12-03T20:14:45.017061Z
type: task
title: 'Vulnerabilities and Incidents panels on the Security Dashboard: open by severity, open and overdue over 90 days, and the most exposed systems; where open incidents are, incidents by category, and notifications, reviews and corrective actions'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2412
sprint: sy55wsa
comments:
- id: 01M8YKPBMKK0G8JE9GRNMKHTNC
  author: Steve Vine
  at: 2026-12-03T18:46:58.451574Z
  text: |-
    Merged to main in PR #2420 (c4d1e3515). Not on staging yet; it goes there with the rest of sprint 137.

    What's there: Vulnerabilities and Incidents panels on the Security Dashboard.
    - Every number is the area's own figure, worked out the same way as on its own page.
    - Each number opens the list it counts.
    - A panel shows only if the reader can see that area. One panel alone fills the row, and on a phone the panels stack.

    Pre-UAT pass on staging to follow.
- id: 01M8YRQ2RSRQ2PDR2MXJR1AHZT
  author: Steve Vine
  at: 2026-12-03T20:14:45.016881Z
  text: |-
    Pre-UAT on staging (7ea6c59ad), 3 Dec, E2E Test Company: **Passed**.

    - **Vulnerabilities panel against Vulnerabilities ▸ Overview:** the same 119 open, 50 critical & high, 2 overdue. Severity chips 9 / 41 / 59 / 10 each open the register at that severity. The same three most-exposed systems: srv-rig-rocky 3 + 12, srv-rig-ubuntu 2 + 13, COM-2384 app server 2 + 5.
    - **Incidents panel:** each stage count opens the register at that stage (6 Reported, the rest 0). Categories by month; notifications on time 1 of 1; reviews overdue 0.
    - **E2E Analyst (Incidents only):** sees just the Incidents panel, filling the row.
    - **At 390 px wide:** the four panels stack, each full width, with no sideways scroll.
    - Browser smoke green.

    Screenshots: ~/compass-uat/137/COM-2412/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Independent of the chain** (screen only: it reads figures Vulnerabilities and Incidents already produce; no migration, no API change). It stacks on COM-2410 for the page. Sprint 137 "Security Dashboard", planned with Steve on 3 Dec. Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (idea 4, the Vulnerabilities and Incidents panels).

## What people see
Below "Needs attention now", one panel per area in a two-across grid (one across on a phone). Each panel shows only to people who can see that area, and ends with "Open Vulnerabilities →" or "Open Incidents →".

- **Vulnerabilities**
  - Open count, then **open by severity** as one bar with critical / high / medium / low chips.
  - **Open and overdue over 90 days**: two lines, from the nightly history Vulnerabilities already keeps.
  - **Most exposed systems**: the top 3 systems by critical and high open, each opening that system's vulnerabilities.
- **Incidents**
  - Open count and how many are waiting for triage.
  - **Where open incidents are**: a count at each stage (Reported, Investigating, Contained, Eradicated, Recovered, In review). Each count opens the register filtered to that stage.
  - **Reported by category, 6 months**: stacked monthly bars.
  - Three small figures: notifications on time / late, reviews overdue, and corrective actions open of total.

**Assumption (my call):** the panels follow the period switch (COM-2413) where a figure depends on a period; until that lands, they use 90 days for Vulnerabilities and 6 months for Incidents, matching each area's own overview.

## Notes (technical)
- Reuse `GET /vulnerability-figures` and `GET /incidents/overview`, or the per-area blocks in COM-2410's response if they already carry them. Either way, no new endpoint here.
- Charts: `@mantine/charts` (already used in vulnerabilities/OverviewTab and incidents/IncidentOverview), so they match those pages. Lift shared bits rather than copying them.
- Panel component in the kit if a second dashboard panel shape repeats (Secrets and Feed in COM-2414 use it too).

**Done when:** on staging in E2E Test Company both panels show figures matching the Vulnerabilities and Incidents overview tabs, and each link and stage count opens the right filtered list. A test account without Incidents sees only the Vulnerabilities panel, filling the row. At 390px wide the panels stack. The Browser smoke is green.