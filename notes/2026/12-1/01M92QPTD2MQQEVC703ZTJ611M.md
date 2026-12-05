---
id: 01M92QPTD2MQQEVC703ZTJ611M
created: 2026-12-05T09:14:05.60221Z
updated: 2026-12-05T13:11:40.337375Z
type: task
title: Inventory and the Security feed use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2447
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
comments:
- id: 01M930R84WR8W6RQD2BEF1PNQB
  author: Steve Vine
  at: 2026-12-05T11:52:09.628352Z
  text: |-
    Built and merged: PR #2448 (squash 3c254e7ad). Frontend only, no migration. Rebased twice to sit beside COM-2448 and COM-2449.

    What people now see:
    - Inventory ▸ Technology: the Environment chips are views (All, Production, Non-production) with counts. The row has Kind, Status, Support, Vulnerabilities (only for people who can see them) and Location. Form, Discovered by, AI, Continuity, IP address, Needs completing and Info sit behind "More filters (7)"; a set filter always shows in the row. The result bar reads "12 production technology assets" / "… match", with Columns at the far right. Clear filters keeps the environment.
    - Inventory ▸ Data and Software: the Controlled data and Support chips are views; search and filters in row 2; the count in words. On Software, Clear filters puts Deployment back on Deployed.
    - Discovered ▸ Resources: Resources | Software, a divider, then Awaiting a decision / In Inventory / Discarded / Rules with counts. A new "Search name or ID", then Found in, Kind, Region, Runs, Filed by. The result bar reads "221 resources awaiting a decision" and becomes the bulk bar (Add to Inventory, Discard…) with rows chosen.
    - Discovered ▸ Software: the same top row (Polaris's Suggest rules at its right end). Search, Type, Found in, Filed by, Technology asset. "Known support dates only" and "Hide operating-system packages" are switches; the bulk actions sit in the result bar.
    - Security feed: Affects us | Everything are views. Search, "Published Any ▾", Severity, Score, Exploitation, Likelihood; Source, Status, Watch list, Updated, Vendor and Product sit behind More filters. The result bar reads "2 items, 1 unread", with a Mark all as read link and Exploit published / Unread only switches. Choosing items gives "Mark N as read"; a new header tick picks the page, then "Select all N" → "Mark all N as read". Export CSV is in the page header.
    - Every filter keeps its address parameter, so saved links still work.

    Decisions for Steve:
    - Discovered ▸ Resources filter counts show only in the Awaiting view (the server counts only what awaits a decision).
    - Technology, Data and Software say "N … match" without "of N": the server doesn't send a pre-filter total, so adding one would be an API change.
    - Clear filters doesn't reset "Hide operating-system packages" (it's a default, not a narrowing).
    - Published/Updated read "Any" (was "Any time"). The unread count moved from a button into the result bar's words.

    Pre-UAT on staging: light/dark, wide and narrow windows (Discovered and the feed especially), Export CSV from the header and "Mark all N as read" with real data.
- id: 01M9359V1HMECWJQEJECB1PHQC
  author: Steve Vine
  at: 2026-12-05T13:11:40.337126Z
  text: |-
    Pre-UAT on staging 850b3a4af (5 Dec, E2E Admin A): PASSED, with one layout issue and nits logged as COM-2456.

    - Technology: All 36 · Production 34 · Non-production 2. Row 2: Kind, Status, Support, Vulnerabilities, Location, then More filters (7). "34 production technology assets", Columns at the far right. Form = Virtual → "1 production technology asset matches", and the views update. Import CSV and New technology asset are in the header. Dark and 1100 px fine.
    - Data and Software: views, search, dropdowns and counts correct; dark and narrow fine.
    - Discovered ▸ Resources matches the board. E2E "Resources 3 | Software 46 | Awaiting a decision 3 · In Inventory 3 · Discarded 0 · Rules 0". Test Company shows Runs and "221 resources awaiting a decision". Bulk bar: Add to Inventory / Add to an existing asset / Discard / Always do this…; Add to Inventory opened and closed.
    - Discovered ▸ Software: "46 pieces of software, 278 operating-system packages hidden", with the two switches; bulk bar Add each to Software / Match all to an entry / Discard / Make a rule from these.
    - Security feed: Export CSV in the header. Row 2: search, Published, Severity, Score, Exploitation, Likelihood, More filters (6). "3,310 items, 3,303 unread · Mark all as read", with the switches. Source Microsoft → "3,183 items match", and the CSV has 3,183 rows. Bulk bar: 1 selected → Mark 1 as read; page tick → Select all 3,183 → "Mark all 3,183 as read" (not pressed). Mark 1 as read works, and the Feed badge drops by one. At 1100 px row 2 wraps cleanly.

    Issue → COM-2456: on Discovered ▸ Software, Polaris's saved suggestions panel sits between the result bar and the table (and the bulk bar touches its heading).
    Nits → COM-2456: the feed's search placeholder is clipped; Clear filters leaves "Form All" in the row; a chosen row's "PART OF ONE" pill loses its background.
    Left as is: the feed's views have no counts, and the filtered feed count has no "of 3,310".
    Test data left: one feed item (CVE-2026-118227) marked read by E2E Admin A.
    Screenshots: ~/compass-uat/sprint-136/COM-2447/ (01–24).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve, 5 Dec.** This rolls out the standard filter bar from COM-2446 to these screens. The design, the rules and Steve's four decisions are on COM-2446; the design is https://claude.ai/code/artifact/a76eb7fb-a3f6-4d35-a179-dbae5d1f6834, whose Discovered board shows Inventory.

## Screens
**Inventory ▸ Technology** (`pages/InventoryPage.tsx`)
- Today:
  - Environment quick chips above the bar.
  - Search.
  - **12 filters:** Kind, Form, Status, Support, Vulnerabilities, Location, Discovered by, AI, Continuity, IP address, Needs completing, Info.
  - The Columns button.
- Changes:
  - The chips become Row 1 views.
  - Row 2 shows the most-used filters (about 5); the rest go behind "More filters (n)", and a filter that's set always shows.
  - Columns moves to the far right of the result bar.
  - "Import CSV" and "New … asset" stay in the page header.

**Inventory ▸ Data and Software**
- The Controlled data chips (Data) and the Support chips (Software) become views.
- Search and filters go in Row 2.

**Inventory ▸ Discovered ▸ Resources** (`inventory/DiscoveredRegister.tsx`): exactly the design's Discovered board.
- Row 1: Resources | Software, a divider, then Awaiting a decision / In Inventory / Discarded / Rules, with counts.
- Row 2 **gains a search box** ("Search name or ID"), then Found in, Kind, Region, Runs, Filed by.
- Row 3: "221 resources awaiting a decision". With rows selected, it becomes the bulk bar (Add to Inventory…).

**Inventory ▸ Discovered ▸ Software** (`inventory/DiscoveredSoftware.tsx`)
- The same Row 1.
- Row 2: search plus Type, Found in, Filed by, Technology asset.
- The checkboxes "Known support dates only" and "Hide operating-system packages" become switches in the result bar.
- The bulk group moves into the result bar.

**Security feed** (`securityFeed/feed/FeedTab.tsx`)
- Row 1: Affects us | Everything.
- Row 2:
  - search;
  - the date as a dropdown ("Published: Any ▾");
  - Severity, Score, Exploitation, Likelihood, Source, Status, Watch list, with "More filters" past about 5.
- The result bar:
  - shows the count in words;
  - "Exploit published" and "Unread only" become switches;
  - "Mark N as read" / "Mark all as read" sit in it, as the bulk bar.
- "Export CSV" moves to the page header.

## Notes
- Check that the facet counts in each Inventory tab's views and options come from the server (COM-2440 pages these on the server).
- If an Inventory filter needs to accept several values on a server-paged list, that's an API change and joins the chain. Otherwise this is frontend only.
- Blocked by COM-2446.

## Done when
- On staging, every screen above uses the three rows, in light and dark.
- More filters works on Technology and the Security feed.
- No checkbox, Export or bulk button is left in a filter row.
- The screens' Vitest is updated and passes.