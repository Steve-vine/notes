---
id: 01M8WG2XVCZ0MZ35BZKESF4SM8
created: 2026-12-02T23:05:27.148257Z
updated: 2026-12-02T23:05:30.478881Z
type: task
title: 'Vulnerabilities ▸ Unmatched: tick several targets and place them all on one technology asset, or ignore them all with one reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2390
sprint: s5b5ggc
blocked_by:
- 01M8WC701BV3CH5A489FK0996K
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**On the chain**: it needs bulk place and bulk ignore in the API, since today each is one target at a time (`/vulnerability-targets/{id}/place`, `/ignore`). **Stacked on COM-2383** (text and Source filters), so "filter, then select all shown" works. Use COM-2384's wording ("Technology asset"). Asked for by Steve while testing production, 2 Dec.

## Why
Aikido alone has 203 unmatched targets, e.g. ten `chinwag-v2/…` images that all belong on Chinwag. Placing or ignoring them one row menu at a time is slow. Wildcard rules (COM-2382) handle what's still to come; this handles the backlog in one go, with no rule needed.

## What Steve wants
- **A checkbox on each row**, and a **select-all checkbox** in the header that selects every row shown, i.e. the filtered list, not hidden rows.
- With any selected, a bar shows **"N selected"** and two actions:
  - **Place on Technology asset…**: one window to choose the asset (searchable, as the single placing window), listing the targets it will place (first few, plus "and N more") and their findings' total. Place puts every selected target on that asset, and their findings follow, as placing one does today.
  - **Ignore…**: one window asking for a reason (required, as today), listing the targets. Ignore puts them all on Ignored with that reason.
- On **Ignored**, the same checkboxes offer **Un-ignore** for several at once.
- **All or nothing:** if any selected target can't be placed or ignored (e.g. someone else just placed it), nothing changes and the window says which one and why.
- When done:
  - a confirmation says how many were placed or ignored, and how many findings moved;
  - the selection clears;
  - the rows leave the list.
- Selection survives sorting, and clears when the Unmatched / Ignored switch or a filter changes.
- Needs the same right as placing or ignoring one target. Without it, no checkboxes show.
- **Activity log:** one entry per target, as for single actions, each noting it was done as part of a batch of N.
- **Polaris:** its place and ignore tools accept several targets at once and preview them first (how many, which asset, and how many findings move).

## Done when
- In E2E Test Company, filtering Unmatched to one source, selecting all and placing them on one technology asset moves every one and its findings.
- Selecting three and ignoring them with a reason puts all three on Ignored with that reason.
- Un-ignoring two from Ignored brings them back.
- A batch with one target already placed by someone else changes nothing and names it.
- Polaris can do the same.