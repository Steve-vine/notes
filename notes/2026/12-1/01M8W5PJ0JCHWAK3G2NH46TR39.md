---
id: 01M8W5PJ0JCHWAK3G2NH46TR39
created: 2026-12-02T20:03:56.05097Z
updated: 2026-12-03T02:59:07.947732Z
type: task
title: 'Choose which columns a list shows: a Columns control on Inventory ▸ Technology (first), saved per person and following them to any browser'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2371
sprint: s5b5ggc
comments:
- id: 01M8WS5MA2NRBJGVX4J7BKYDNP
  author: Steve Vine
  at: 2026-12-03T01:44:12.866605Z
  text: |-
    Merged: PR #2397 (89428eb1b), 3 Dec 01:44. Migration 0994_user_list_columns (one nullable column on users, after the other session's 0993); the API gains the saved choice on the signed-in person and a way to save it.

    What people now see
    - Inventory ▸ Technology has a Columns button at the right-hand end of the filter row, beside the count. It reads "Columns: Standard" until someone changes it, then "Columns: 13 of 19" in the accent colour.
    - It lists every column with a tick box, in the list's order. Unticking hides a column at once; ticking shows it again. Name is ticked and greyed out, so it can't be hidden.
    - Saved with the person, like pinned pages: the same columns in any browser, and nobody else's view changes.
    - Reset to default brings back the standard set. The default is today's columns, so nobody's view changes until they choose.
    - Form, Make, Model and Serial number stay off until ticked. This button replaces the old "Columns" filter that used to add them.
    - Vulnerabilities (COM-2370) is one of the columns, offered only to people who can see vulnerabilities, and shown by default even for people who've already made a choice. New columns appear for everyone unless marked off by default.
    - A hidden column's filter still works and its filter button keeps showing the value. If the list is sorted by a column that then gets hidden, it goes back to its own order.
    - The convention is written up in Screen conventions ("A wide list lets each person choose its columns"), and the control is built once for reuse.

    For Steve
    - Form is off by default because today's default doesn't show it; the Done-when step that hides Form needs it ticked on first. Making it on by default is a one-word change.
    - Below about 992px wide, the list still drops Kind, Environment, Location, Support, RTO, Last verified and Discovered by whatever is ticked, as before. A 13–14" laptop is wider than that.
    - Old links that added columns through the address are now ignored: columns come from the person's saved choice.
    - Other lists that would benefit most, in order: Vulnerabilities register, Software assets, Discovered ▸ Resources, Vendors, Risks, and custom registers' Entries tab (which has its own columns setting that could move onto this).
- id: 01M8WXET1BPZTJVRDB5KSMDK6X
  author: Steve Vine
  at: 2026-12-03T02:59:07.947517Z
  text: |-
    Pre-UAT: **Passed** (staging 89428eb1b, E2E Test Company, as E2E Admin A and E2E Admin B)

    - **The control:** a "Columns: Standard" button sits at the right-hand end of the filter row, beside the count. It lists all 20 columns with tick boxes. Name is ticked and greyed out, so it can't be unticked.
    - **Hide at once:** Form is off by default (the build comment explains why), so I ticked it on first. It appeared at once and the button read "17 of 20". Then I unticked Form, Location and RTO one by one. Each column left the table the moment I unticked it, with no reload, and the button read "14 of 20" in the accent colour.
    - **Sort, then hide:** I sorted by RTO (the address showed sort=rto, and the 4-hour assets came first), then hid RTO. The sort dropped back to the list's own order (Name).
    - **Filter on a hidden column:** with Location hidden, Location = "COM-2332 pre-UAT Wrexham HQ" still filters to its one asset (E2E pre-UAT COM-1790 empty asset), and the button keeps showing the location.
    - **Another browser:** I closed the browser and signed in again as Admin A in a fresh session with nothing stored locally. Same 14 columns, "14 of 20".
    - **Another account:** E2E Admin B still sees the standard set, "Columns: Standard", with Location and RTO there.
    - **Reset to default:** back as Admin A, Reset to default brought Location and RTO back. Form went off again, as the default has it. The button reads "Standard", Reset greys out, and it's still Standard after a reload. Admin A is back on the default. I didn't change Admin B's columns.

    For Steve (from the build comment, not defects): Form is off by default; old links that added columns through the address are now ignored.

    Screenshots: ~/compass-uat/sprint-136/COM-2371/ (01-hidden-form-location-rto, 02-filter-on-hidden-location, 03-fresh-browser-same-choice, 04-admin-b-standard-columns, 05-reset-to-default-after-reload).
    Left in E2E Test Company: nothing.
assignee: steve
label:
- feature
priority: medium
task_status: review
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