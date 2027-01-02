---
id: 01MB8JGNZYYHMDMXN4D2S1C1HE
created: 2027-01-01T12:10:11.838524Z
updated: 2027-01-02T08:35:40.625653Z
type: task
title: 'Inventory ▸ Overview: every number matches the list it opens (never confirmed accurate, not checked yet, waiting for a patch, out-of-support software, awaiting a decision)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2821
sprint: svc4rgm
comments:
- id: 01MB95DW9TSQPNSEWD1SC73AKY
  author: Steve Vine
  at: 2027-01-01T17:40:42.938145Z
  text: |-
    Done (PR #2794, merged). Every number on Inventory ▸ Overview now counts what the list it opens lists: unverified code and images have their own line, "Not checked yet" opens exactly those devices or servers, "Waiting for a patch" and "Carrying out-of-support software" match their lists, and "Discovered, by where found" opens its own source's items.

    After the release, on production: the seven Intune compliance settings in Discovered come from the Inventory feed on the Intune integration, not from code. To leave them out as agreed (64 to 57), discard the seven and/or switch that feed off. I haven't done either. Not yet on staging.
- id: 01MB9DMV8S2D2GAYHYNGDH9P8V
  author: Steve Vine
  at: 2027-01-01T20:04:19.865204Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Clicked every number on Inventory ▸ Overview: each opens a list with that many rows. The exception is by design: "Available patches" and "Overdue patches" count patches and open the servers missing them (5 patches, 3 servers). The change-log line now says so (COM-2839''s PR).'
- id: 01MBARMKEHT2FD1430HSX69745
  author: Steve Vine
  at: 2027-01-02T08:35:40.625476Z
  text: 'The seven Intune compliance settings are discarded on production (2 Jan 2027, with Steve''s go): Discovered awaiting a decision went from 64 to 57. They can be restored from the Discarded list.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
1. **Never confirmed accurate.** Images (61) and repositories (113) open an empty list; Technology's 450 opens about 276. The link always opens the Technology assets tab, which leaves out images, repositories and cloud accounts. Review overdue has the same link (0 today).
   `F/inventory/overviewLinks.ts` `reviewLink`; also `InventorySummaryTile.tsx`.
2. **Not checked yet, devices: 143 opens 183.** The list adds stale devices. `TargetsPanel.tsx` link against `answerFits`.
3. **Not checked yet, servers: 26 is too low.** The review found AST-35, AST-36 and AST-242 say "Not checked yet" on their own page but aren't in the 26. `inventory_figures.py` counts only `missing_fixes.candidates` (an agent or a package list); the asset page includes every cloud server.
4. **Waiting for a patch: 18 opens 17.** The figure includes an Informational one the list leaves out.
5. **Carrying out-of-support software: 81** opens a list that includes decommissioned assets (AST-46 at least). The link lacks the in-use filter.
6. **Discovered awaiting: 64, but by where found adds up to 57.** The other 7 were found by a Collection feed and the breakdown drops them. They are Intune compliance settings. Ask Steve whether those belong in Discovered at all.

(F = `app/frontend/src`.)

## Fix
Each figure and its list use the same rule. Where a figure spans several tabs, split the link by tab.

## Done when
- On staging, clicking each number on Overview opens a list with exactly that many rows.
- A test for each pair, figure against list, on the same data.