---
id: 01MB8YF1G46TBV5DE0HQ6KEHPV
created: 2027-01-01T15:39:00.996365Z
updated: 2027-01-01T15:39:03.337352Z
type: task
title: 'Vulnerabilities ▸ Register: every column but the title stays on one line, in all three views'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2837
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "On the Register screen can you stop the column contents from wrapping, Ref, First seen and fix by were all wrapped."

**Independent** (screen only). The same rule as Inventory's lists (COM-2791).

## Cause
Inventory's lists carry `data-register`, which keeps every cell on one line unless it is marked `data-wrap` (`index.css`). The Register's three tables in `vulnerabilities/RegisterTab.tsx` don't have it, so on the plain list a long title squeezes every other column. The rows by issue and by fix already mark their title `data-wrap`, which does nothing today.

## Change
1. Add `data-register` to all three tables: the plain list, by issue and by fix.
2. Only the main text column wraps: Title, Issue or Fix. Every other column stays on one line: Ref, Severity, Evidence, Kind, System, Sources, State, Owner, First seen, Fix by, and the counts.
3. Title needs a sensible smallest width, so it doesn't collapse to a word a line.
4. **Several sources** show one per line, each unbroken, never side by side wrapping (`SourceMarks`; by issue's Source column is marked `data-wrap` today).
5. Too wide for the window: the list scrolls sideways, as Inventory's do.
6. The same row is used on a technology asset's Vulnerabilities tab (`RegisterRow`). Make it behave the same there.

## Done when
- At laptop width, VUL references, dates, names and pills are each on one line in all three views, and the title is still readable.
- Column widths a person has set still work.
- A test checks that only the title cell may wrap.