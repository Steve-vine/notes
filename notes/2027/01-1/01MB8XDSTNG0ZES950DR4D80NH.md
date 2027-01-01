---
id: 01MB8XDSTNG0ZES950DR4D80NH
created: 2027-01-01T15:20:51.797291Z
updated: 2027-01-01T20:04:27.815878Z
type: task
title: 'Vulnerabilities ▸ Overview: "Known vulnerabilities over time" full width, with "Found and fixed, by week" and "Open by age" side by side beneath it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2836
sprint: svc4rgm
comments:
- id: 01MB9CK704B4DQDNWM1R4GFP8S
  author: Steve Vine
  at: 2027-01-01T19:45:57.76388Z
  text: |-
    Merged to main (#2807). Not on staging yet.

    Vulnerabilities ▸ Overview, under the cards: Known vulnerabilities over time (was Open over time) at full width; Found and fixed, by week beside Open by age; Vulnerability SLA by month; Systems with the most critical and high, Open by source and Overdue by owner, three across; then Coverage. In a narrow window they stack in that order. Only the graph's name changes, not what it counts.
- id: 01MB9DN317YA1KNEV6BFF0SPZC
  author: Steve Vine
  at: 2027-01-01T20:04:27.815616Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Order and widths are as asked at 1440 and 1920 wide; at 1100 the cards stack in the same order and no number wraps.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027:** "Rename the 'Open over time' graph to 'Known vulnerabilities over time', then make it full width. Put 'Found and fixed, by week' on the next line down and move 'Open by age' up next to it."

**Independent** (screen only: `app/frontend/src/vulnerabilities/OverviewTab.tsx`).

## The new order, under the cards
1. **Known vulnerabilities over time** (was Open over time): full width. It still shows what was open each day; only the name changes.
2. **Found and fixed, by week** | **Open by age**, side by side, equal width.
3. Vulnerability SLA by month, full width, when its own task (COM-2835) lands.
4. **Systems with the most critical and high**, **Open by source** and the overdue by owner card. Moving Open by age leaves three here: three across on a wide screen, with no empty space (assumption, told to Steve).
5. Coverage, as now.

On a narrow screen everything stacks in this order.

## Done when
- The order and widths are as above, with no gap left where Open by age was, at laptop and wide sizes.
- Open by age's columns all fit in half the width without the numbers wrapping.
- The new name is used wherever the graph is named (Help, tests).