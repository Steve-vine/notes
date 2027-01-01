---
id: 01MB8YF1G46TBV5DE0HQ6KEHPV
created: 2027-01-01T15:39:00.996365Z
updated: 2027-01-01T20:04:29.058444Z
type: task
title: 'Vulnerabilities ▸ Register, Unmatched, Matches and imports: every column but the main one stays on one line'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2837
sprint: svc4rgm
comments:
- id: 01MB9CK71DD9QCZ6PZCARA7ZHC
  author: Steve Vine
  at: 2027-01-01T19:45:57.805764Z
  text: |-
    Merged to main (#2808). Not on staging yet.

    In the Register (each one, by issue, by fix), Unmatched and its window, Matches, Imports, and the Vulnerabilities tabs of a technology asset and a Software entry, every column but the main one stays on one line. The main column never gets narrower than 300px, and a list too wide for the window scrolls sideways. Several sources show one to a line.
- id: 01MB9DN482V275GERMBJ94Z84Z
  author: Steve Vine
  at: 2027-01-01T20:04:29.058287Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed at 1280 wide. In Each one, By issue and By fix only the title, issue or fix wraps; Unmatched, Matches and Imports were looked at too. Screenshots: ~/compass-uat/sprint-147/COM-2837/.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "On the Register screen can you stop the column contents from wrapping, Ref, First seen and fix by were all wrapped." Then yes to including the Unmatched, Matches and imports lists.

**Independent** (screen only). The same rule as Inventory's lists (COM-2791).

## Cause
Inventory's lists carry `data-register`, which keeps every cell on one line unless it is marked `data-wrap` (`index.css`). None of the lists in Vulnerabilities has it, so a long title squeezes every other column. The Register's rows by issue and by fix already mark their title `data-wrap`, which does nothing today.

## Change
1. Add `data-register` to:
   - the Register's three tables (`RegisterTab.tsx`): the plain list, by issue and by fix;
   - Unmatched (`UnmatchedTab.tsx`): the list, and the findings table in a target's window;
   - Matches (`MatchesTab.tsx`);
   - the imports list (`ImportsTab.tsx`).
2. Only the main text column wraps: Title, Issue or Fix on the Register; the finding in a target's window; on the others, the one column that holds long text, if any. Every other column stays on one line: references, severity, pills, names, sources, states, owners, dates and counts.
3. The wrapping column needs a sensible smallest width, so it doesn't collapse to a word a line.
4. **Several values** show one per line, each unbroken, never side by side wrapping or comma-joined: sources (`SourceMarks`; by issue's Source column is marked `data-wrap` today) and the places in a target's window.
5. Too wide for the window: the list scrolls sideways, as Inventory's do.
6. The Register's row is also used on a technology asset's Vulnerabilities tab (`RegisterRow`). Make it behave the same there.

## Done when
- At laptop width, references, dates, names and pills are each on one line in every list above, and the main column is still readable.
- Column widths a person has set still work.
- A test for each list checks that only its main cell may wrap.