---
id: 01M9ZXMXBSWHGS457CF4V7NFTR
created: 2026-12-16T17:15:53.081631Z
updated: 2026-12-17T03:02:01.770566Z
type: task
title: 'Asset Software tab: Instance and Source filters count 0 and find nothing for software not yet in the Software register (all of Twingate Connectors'' 8)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2579
sprint: szastez
comments:
- id: 01MA0E4X1SJWMEKAJTW5JSZ2WE
  author: Steve Vine
  at: 2026-12-16T22:04:14.264799Z
  text: |-
    Done — merged in PR #2571 (8b4d69551).

    What people now see, on a technology asset of several machines ▸ Software:
    - A row not in the Software register says which machines it was found on in Found on, each with its version ("billing (AWS · eu-west-2) · 1.1.1w", or "2 instances" with each on hover), as register rows already did.
    - Instance counts and finds every row on that machine; Source every row a source reported. Whole system holds only what a person typed.
    - A choice with nothing behind it isn't offered; a filter left with no choices isn't shown.
    - Gone machines are never named, offered or counted (COM-2578's rule): software found only on a gone machine reads "Not known" and matches no machine.
    - A single-machine asset is unchanged: no Found on, no filters.

    How: the tab now asks the same read Discovered ▸ Software uses when you open a row, which already says each machine and version (fix (a), front end only, no API change).

    Checks: a new page test (software not in the register on two machines, one found only on a gone machine, register rows, Whole system, an idle machine and its source not offered, choosing a machine, Source counts); the COM-2575 test updated for the version now shown; type check, lint and format; the full front-end suite; CI green.
- id: 01MA0Z65SA28MFYKK8C307AKZV
  author: Steve Vine
  at: 2026-12-17T03:02:01.770309Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company): **Couldn't check**, except that a single-machine asset is unchanged.

    - **What I saw:** AST-71 is one machine. Its Software tab is as before: register rows say where they run, unregistered rows don't, and there are no Instance or Source filters. That's as designed for a single machine. ✔
    - **Why I couldn't check the rest:** the fix applies to an asset of several machines, and E2E Test Company has none. Its discovered assets are 3 agent servers and 2 CRM accounts.
    - **For you on production after release:** open AST-183's Software tab. Each "Not in Software register" row should say Found on (machine · version), and every Instance and Source option should count and find its rows. No option should show 0.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve testing v0.49.0, 16 Dec 2026 (COM-2575).

## What happens
Inventory ▸ Technology ▸ **Twingate Connectors** (AST-183) ▸ **Software** shows 8 items. Open the **Instance** or **Source** filter: every option reads **0**, and choosing any of them shows **no rows**.

## Why
None of AST-183's 8 items is in the Software register yet (the asset has no register entries installed). They are all "Not in Software register" rows: software discovery found them, but nobody has added them to the register.
- The tab only knows which machines a **register** row was found on. For a row not in the register it reads "found on nothing", so the row matches no instance, no source and not even Whole system.
- That's in `foundOn` in `inventory/SoftwareTab.tsx`: `if (r.kind === 'unregistered') return []`, commented "Software not in the register yet doesn't say which machines it is on".
- The read behind those rows (`DiscoveredSoftwareOut`: name, versions, found_in, counts) carries no list of machines. The asset's own discovered-software read (`ContainerDiscoveredSoftwareOut`, COM-1087) does carry `places`: each machine that runs it, with the exact version there.

So on any multi-machine asset whose software isn't registered yet, which is most cloud fleets, the new filters are useless, and the Found on column is blank for those rows.

## What people see after the fix
- Every row, in the register or not, says which machines it was found on (Found on column), with the version on each.
- The **Instance** filter counts and finds every row on that machine. The **Source** filter counts and finds every row a source reported (AWS, Azure, Server agent…).
- **Whole system** holds only what a person typed for the asset as a whole.
- A filter option with nothing behind it isn't offered. If none have, the filter isn't shown.
- On AST-183: choosing a live connector shows the items found on it. Choosing AWS shows those AWS reported, and Azure those Azure reported.

## Done when
- [ ] On production, AST-183's Software tab: the Instance and Source counts are above 0, add up sensibly against the 8 rows, and each choice lists the matching rows.
- [ ] The Found on column fills in for rows not in the register.
- [ ] A single-machine asset is unchanged (no filters).
- [ ] With COM-2578's rule, gone machines aren't offered and don't count.
- [ ] Tests: a row not in the register on two machines; a register row; a typed row (Whole system); an option with no rows isn't offered.

## Notes
- Two ways in:
  - (a) Have the tab's unregistered rows come from, or be joined to, the asset's discovered-software read that already carries `places` (front end only, **independent**).
  - (b) Add `places` (resource id and version) to the rows the tab uses. That's an API change, so **on the chain**.
  Prefer (a) if it gives the same rows.
- Same rule as COM-2578: offer and count **live** machines only.
- Code: `inventory/SoftwareTab.tsx` (`foundOn`, `machinesOf`, the filter options and counts), `inventory/installedSoftware.ts` (`SoftwareTabRow`), the discovered-software reads (`core/discovery/software_view.py`).
