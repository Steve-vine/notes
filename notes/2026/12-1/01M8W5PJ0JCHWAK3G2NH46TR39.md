---
id: 01M8W5PJ0JCHWAK3G2NH46TR39
created: 2026-12-02T20:03:56.05097Z
updated: 2026-12-02T20:03:58.445512Z
type: task
title: 'Choose which columns a list shows: a Columns control on Inventory ▸ Technology (first), saved per person and following them to any browser'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2371
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**On the chain if it stores the choice server-side** (likely a migration or an addition to the person's saved preferences, plus an API change; decide when planned). It's also a new screen convention, so add it to `brief/information-architecture.md` → Screen conventions. Asked for by Steve while testing production, 2 Dec.

## Why
Inventory ▸ Technology has grown enough columns that it no longer fits on a laptop screen: name, kind, environment, form, owner, location, criticality, classification, support, discovered by, information/updates, RTO, review, and the new Vulnerabilities column (COM-2370). Different people care about different ones.

## What Steve wants
- A **Columns** control in the list's toolbar (beside the filters) that lists every column with a tick box. Untick to hide, tick to show. The change takes effect at once.
- The **name** column can't be hidden (it's what you click).
- **Saved per person**, like pinned pages (COM-1743): kept with that person's own preferences, so it follows them to any browser and machine. It doesn't affect anyone else.
- **Reset to default** puts back the standard set. The default is today's columns, so nobody's view changes until they choose.
- **A hidden column's filter still works.** Filtering on something you've hidden is allowed, and the filter chip shows it's applied. If the list is sorted by a column that then gets hidden, it goes back to the default sort.
- Newly added columns (e.g. COM-2370's Vulnerabilities) appear for everyone by default, including people who've already customised, unless marked off by default.
- Built as **one reusable control**, used first on Inventory ▸ Technology. Other wide lists can adopt it later with little work: Software, Vulnerabilities, Vendors, Risks, Discovered ▸ Resources. Say which would benefit most.
- Works on screen widths down to a typical 13–14" laptop. The table still scrolls sideways if someone shows everything.

## Done when
- In E2E Test Company, hiding Form, Location and RTO on Inventory ▸ Technology removes them at once. Signing in from another browser shows the same choice. Another test account still sees every column.
- Reset to default brings them back.
- The name column can't be unticked.
- Filtering and sorting behave as above with hidden columns.
- The screen-conventions test and the Browser smoke still pass. The new convention is written up.