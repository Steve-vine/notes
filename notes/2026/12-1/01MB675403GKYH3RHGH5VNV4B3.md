---
id: 01MB675403GKYH3RHGH5VNV4B3
created: 2026-12-31T14:13:09.763057Z
updated: 2026-12-31T17:47:21.291742Z
type: task
title: 'Inventory lists: the Sources column shows each source''s main name only (Automox, Aikido), with the full name in its tooltip'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2788
sprint: svc4rgm
comments:
- id: 01MB6KD3MDYWQGTWW588RNM922
  author: Steve Vine
  at: 2026-12-31T17:47:14.445401Z
  text: |-
    Pre-UAT on staging (0cf94e7a8 is in the 19133ea74 deploy), 31 Dec: PASSED.

    As E2E Admin A in E2E Test Company, Inventory ▸ Technology assets, all environments:
    - Each source shows its main name only, one pill each: "Server agent", "Version match", "Fake Automox (staging test, COM-2502)", even where several of its feeds see the asset.
    - Hovering a pill gives the full feed name ("… · Devices"), what it provides, when it last saw the asset, and that it's current.
    - No page or server errors.

    E2E Test Company has no code or images, so the same column on Code and images is covered by the automated tests only.

    Screenshots: ~/compass-uat/sprint-147/COM-2788/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production, Technology assets):** "Some of the titles under sources are too long e.g. 'Automox · Missing critical and high patches (Windows Servers group)' which make the column very large. Create a task to just keep the main name (Automox, Aikido etc) - Show the full name in a tooltip."

## What's wrong
A source that comes through a Collection feed is named "integration · feed", and its pill shows all of it. The pills in a row don't wrap, so one long name widens the whole column. On AST-177: "Automox · Missing critical and high patches (Windows Servers group)" and "Nessus · Findings (Compass folder)".

## Fix
1. In the list, a pill shows the **main name only**: the integration's name ("Automox", "Nessus"). Sources with no feed keep their name ("Server agent", "Active Directory", "Version match").
2. **The tooltip gives the full name**, then what it provides, when it last saw the asset and its state, as now.
3. **One pill per main name in a row.** Where two feeds of one integration see the asset, they share a pill, coloured by the worst state of the two, and the tooltip lists each feed with its own details. (Assumption, told to Steve.)
4. Screen readers get the full name too.
5. The main name comes from the integration's own record, sent by the server (`core/asset_sources.py`), not by cutting the text at "·", as a name could contain one. Nothing in code names a service (ADR 0147 §9).

**Where:** the Sources column on Technology and on Code and images, which use the same pills (`SourcePillsCell` in `SourcePills.tsx`). Code and images keeps the date in its pill: the latest, where feeds share one.

**Unchanged:** the "Sources and coverage" box on an asset's own page, which has room for full names, and any filter by source.

## Done when
- AST-177's row shows "Automox" and "Nessus", and hovering gives each full name.
- No feed's name changes the column's width, however long.
- An asset seen by two feeds of one integration has one pill for it, listing both on hover; if one is broken, the pill shows broken.
- Tests cover the shared pill and an integration with "·" in its name.

Not in a sprint yet (backlog, Steve). On the chain: a small API change.