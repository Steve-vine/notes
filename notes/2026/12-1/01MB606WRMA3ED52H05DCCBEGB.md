---
id: 01MB606WRMA3ED52H05DCCBEGB
created: 2026-12-31T12:11:47.860883Z
updated: 2026-12-31T14:32:50.476458Z
type: task
title: 'Inventory ▸ Overview: a "Patching SLA by month" bar graph under Patching against targets, one bar per SLA each month'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2786
sprint: svc4rgm
blocked_by:
- 01MB5XCAQDDGRKP422PT1402C9
comments:
- id: 01MB64J4481YP2TQEE43T7XS7E
  author: Steve Vine
  at: 2026-12-31T13:27:50.152643Z
  text: |-
    Built, PR #2762. Patching SLA by month sits directly below Patching against targets: a group of bars per month, up to twelve, one bar per target. The current month uses the table's own figures, so the two can't differ. Nothing patched has no bar; a real 0% is a labelled sliver. Percentages are written over the bars for up to three months; past that, hover for them.

    Looked at in a browser with one, three and twelve months, light and dark: ~/compass-uat/sprint-147/COM-2786/.
- id: 01MB68951C62XWMXQXAGKWMJAZ
  author: Steve Vine
  at: 2026-12-31T14:32:50.476264Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company: Passed, with one look defect.
    - One group, "Dec 2026, from 17 Dec, so far". Its percentages equal the table's for Servers, Devices and All. Hovering gives "Critical: 38% · 8 of 21", and "Nothing patched" for the internet-facing row, which has no bar.
    - The panel touched the table above it: fixed with COM-2789.
    - Staging has one month of history. Three and twelve months were looked at on a scratch page.
    Screenshots: ~/compass-uat/sprint-147/COM-2786/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "Next add a new graph directly below called "Patching SLA by month". Show a bar graph with the historic figures for each month. Each month has a bar for each SLA category showing the percentage, with a gap between months."

"Directly below" is below Patching against targets (COM-2783).

## What it shows
1. A panel titled **Patching SLA by month**, directly below Patching against targets, full width.
2. **A group of bars per calendar month**, oldest on the left, with a clear gap between months. In each group, one bar per SLA in the table's order: Critical, known exploited, internet-facing; Critical; High; Medium; Low; and any other with a target.
3. **Each bar is the percentage patched on time**, 0 to 100%: the table's Patched on time figure for that month, by the same rule and code. A patch counts in the month it closes, against the SLA in force that day.
4. The **current month is included**, marked "so far", and equals the table (assumption, told to Steve).
5. **Nothing closed for an SLA that month: no bar**, and hovering says "Nothing patched". A real 0% must look different from that, e.g. by its label.
6. Hovering over a month gives each SLA's percentage and counts: "Critical: 85% · 17 of 20".
7. It follows the Servers / Devices / All choice, like the table. The Missing patches over time range doesn't change it.
8. Up to the **last 12 months** (assumption, told to Steve). Older records are kept.
9. One colour per SLA, the same every month, with a legend. The severities use the colours they have elsewhere in Inventory; the internet-facing one must be easy to tell from Critical. Readable in light and dark.
10. Polaris gives the same monthly figures.

## The history
- Records of closed patches (`inventory_fixed_patches`) begin on **17 Dec 2026**, so the first group is December, from the 17th only. Say so on that month ("from 17 Dec"). Months before can't be shown. Nothing deletes the records, so it builds from there.
- Records made before COM-2783 and COM-2785 count vulnerabilities on servers, and start the clock at first seen. **Every past month shown must follow the new rules**: one record per patch, judged from its release date. So the regrouping and re-judging in those tasks covers every record since 17 Dec, not only the go-live month's. If some can't be converted, say how many before deciding what to show. **Changing production's records needs Steve's approval.**

## Done when
- The graph is directly below the table with a visible gap between months, and the current month's bars equal the table's percentages for Servers, Devices and All.
- A month closes with its final figure and doesn't change afterwards, even if an SLA's days are changed later.
- An SLA with nothing closed has no bar; one with everything late reads 0%.
- One month of history, and twelve, both look right, at laptop width too.
- Tests: a patch closed on the 1st after 90 days is in the new month, as late; months split in Compass's time zone; a month with nothing closed at all still takes its place.

After COM-2783 (its counting, and the monthly figures its table no longer shows). On the chain: an API change.