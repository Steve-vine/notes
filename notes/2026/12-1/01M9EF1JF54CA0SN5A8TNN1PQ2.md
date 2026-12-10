---
id: 01M9EF1JF54CA0SN5A8TNN1PQ2
created: 2026-12-09T22:33:33.925078Z
updated: 2026-12-10T14:20:08.512857Z
type: task
title: 'One row per device: sightings from Entra ID, Intune, Automox and SentinelOne join on certainty (ID, serial, unique name), anything less is a "Same device?" suggestion, and merge or split has a reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2498
sprint: sajrxtp
blocked_by:
- 01M9EF16RJN4NJZ6FHV49FJKT3
comments:
- id: 01M9G4P55EB552MEDP1T2X5WTD
  author: Steve Vine
  at: 2026-12-10T14:11:02.958228Z
  text: |-
    Staging check, 10 Dec ~14:12 GMT, on staging 9e400f309 (deploy and Browser smoke green). E2E Test Company, Inventory ▸ Devices, All kinds, searching "E2E-LT":
    - The 12 test laptops show as 13 rows, each laptop once. E2E-LT-09 has two rows because its SentinelOne sighting gives the placeholder serial "To Be Filled By O.E.M.", which contradicts the real one. Both rows say "Same device as E2E-LT-09?". That is the one suggestion.
    - E2E-LT-10 is joined across Intune, Automox and SentinelOne. Its Encrypted cell reads "Disagree". That is the one disagreement.
    Screenshot: ~/compass-uat/sprint-140/COM-2498/staging-rows.png. The last Done-when is ticked.
- id: 01M9G56SY01GXWMXYT63CA60QP
  author: Steve Vine
  at: 2026-12-10T14:20:08.51266Z
  text: |-
    Pre-UAT, 10 Dec 14:14–14:17 GMT, staging 9e400f309, E2E Test Company — **Failed** on how a row looks. The joining itself works. Fix forward: **COM-2509**.

    Works:
    - **Rows.** Searching "E2E-" gives 14 rows for 13 machines; only E2E-LT-09 is in two rows.
    - **The suggestion.** Both of E2E-LT-09's rows say "Same device as E2E-LT-09?", and the menu says why: "the same name, but different serial numbers".
    - **The reason windows.** Not the same, Merge and Split off each need a reason and say it's kept in Activity.
    - **Merge** (13 rows; SentinelOne reads "By hand"), then **Split off** (14 rows again). Both are in Activity with the reason and e2e-admin-a.
    - **Disagreement.** E2E-LT-10's Encrypted reads Disagree.
    - **Not in.** The filter lists each source with a count. Not in SentinelOne gives E2E-LT-04, E2E-LT-08 and the Intune/Automox half of E2E-LT-09.
    - **Gone and Entra.** The Gone filter is there (0 gone in the fixture). Entra rows say "Disabled in Entra ID" where they are.
    - **Polaris.** inventory_list_devices, merge, not_same and split are registered on main. My connection predates the deploy, so I didn't call them.

    Failed, in COM-2509:
    - Sources prints full source names, so each row is about 300 px tall. The task asked for an icon per source with last seen on hover.
    - Feed-only devices show the raw OS build.
    - The merge, split and not-same titles read "E2E-LT-09 into E2E-LT-09".
    - The Gone default is labelled "All".
    - Feed-only rows have no address.

    Also: once a pair is split or called Not the same, nothing on screen can join it again (COM-2511, waiting for Steve's yes). My test used up E2E-LT-09's suggestion; COM-2510 puts it back for Steve.

    Screenshots: ~/compass-uat/sajrxtp/COM-2498/.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
ADR 0195 §3. A laptop is reported by up to four sources. The Devices tab shows it **once**, with what each source says.

## What people see
- **Joined automatically only when certain**, in this order:
  1. an ID one source gives for another's record (Intune gives the Entra ID device ID);
  2. the serial number, ignoring case and spaces;
  3. the name, when it belongs to one device only and no serial number contradicts it.
- **Anything less is a suggestion:** "Same device as MP-00055?" on both rows. A person **merges** them or says **Not the same**, with a reason. A merged device can be **split** again. Every merge, split and refusal is a line in Activity. Compass never merges on a guess.
- **A row:** name, kind, primary user, OS and release with its support (ADR 0150), make, model, serial number, linked asset, **Sources** (icons for each source, with that source's last-seen date on hover), and the coverage columns (Managed, Compliant, Encrypted, EDR, Patches, Last seen). The standard list view applies: filters, sortable columns, Columns button, export.
- **Disagreement is shown.** If Intune says encrypted and another source says not, the cell says "Disagree" and the pop-up says which source said what.
- **Missing from a source is a filter:** "Not in SentinelOne", "Not in Automox", and so on, by each source the company has. That's the quickest way to find a laptop without EDR.
- **Gone:** a device all of whose sources have dropped it leaves the default view, kept under a Gone filter. A device disabled or deleted in Entra ID says so.
- **Polaris** lists suggestions, merges and splits with a reason, and answers "which laptops aren't in SentinelOne?".

## Done when
- [x] Automatic joins on ID, serial and unique name, with tests for each, and none on name alone where serials differ.
- [x] Same device? suggestions, merge, not the same and split with a reason, all in Activity.
- [x] One row per device, with Sources, disagreement and the Not in <source> filters.
- [x] The Gone filter; Entra ID disabled and deleted shown.
- [x] Polaris tools for suggestions, merge, split and the not-in-source question.
- [x] Staging: test device sources produce one row per laptop, one suggestion and one disagreement in E2E Test Company.

## Notes (implementation)
- Reuse the name/alias/serial key helpers from COM-2484/2492/2494 (matching model). A `devices` table (company) owning sightings; an Entra device is a sighting too, so all sources join the same way. Store how each join was made (ID / serial / name / by hand) as COM-2484 does.
- Merge suggestions computed after each feed run and directory sync.
- **On the chain** (migration + API). Blocked by the Devices feed area task.
- As built (PR #2496, 9e400f309): migration `1023_fleet_devices` (fleet devices, their members, and pairs a person said are not the same). Joining runs after each Devices feed run, after the directory sync and when the tab is opened. Polaris: `inventory_list_devices` (filters: kind, not in a source, suggestions only, gone, name), `inventory_merge_devices`, `inventory_not_same_devices`, `inventory_split_device`, each change needing a reason.
