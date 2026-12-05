---
id: 01M92QPTD2MQQEVC703ZTJ611M
created: 2026-12-05T09:14:05.60221Z
updated: 2026-12-05T10:38:20.328135Z
type: task
title: Inventory and the Security feed use the standard filter bar
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2447
sprint: s5b5ggc
blocked_by:
- 01M92QP7VRMSKYS7HTRF3RCF99
assignee: steve
label:
- improvement
priority: medium
task_status: active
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