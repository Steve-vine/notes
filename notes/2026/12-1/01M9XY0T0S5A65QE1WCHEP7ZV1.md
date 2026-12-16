---
id: 01M9XY0T0S5A65QE1WCHEP7ZV1
created: 2026-12-15T22:43:54.009432Z
updated: 2026-12-16T02:32:01.151124Z
type: task
title: 'Software asset: Deployed on in the standard list layout with the fixed page bar, and Devices as its own tab when there are any'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2573
sprint: szastez
blocked_by:
- 01M9XXC1QAJJ4ZVJKNCE9YVHS1
comments:
- id: 01M9Y4MJZ33578W34NYHXF9X2R
  author: Steve Vine
  at: 2026-12-16T00:39:33.603738Z
  text: |-
    Done — merged in PR #2562. Not on staging yet; it goes with the rest of the sprint.

    What people see on a software asset's page: the tabs are now Overview · Deployed on · Devices · Relationships · History.
    - **Deployed on**: the technology assets it's installed on, in the standard list layout. The header, tabs, views and search stay put; the rows scroll under sticky headings; the page bar is fixed at the bottom ("1–50 of 58", page numbers, Per page). Views All · Production · Non-production (counted), search by reference or name, every heading sorts, and a row opens the technology asset. The tab is always there: installed on none, it still says it isn't checked for vulnerabilities, or "Devices list it" with a link to the Devices tab.
    - **Devices** (new, shown only when a device lists it): the devices with the version on each, search by device name, sortable headings, the same page bar; a row opens the device as Inventory ▸ Devices does.
    - The two counts add up to the old single Deployed on count. Each tab keeps its page, view, search and sort in the address; changing anything but the page goes back to page 1. Old ?tab=deployed links still land on Deployed on. Data assets: no change.

    One thing left out, for you to decide: the task asked for the source that listed each device. The devices read only gives the device and version, so the Devices tab has Device and Version columns. Showing the source needs an API change; say if you want a follow-up task.

    Checks: 4 new page tests (counts split and add up; no Devices tab; the frame with paging, views, search and sort on 58 assets; "Devices list it" with its link). Software asset, conventions, kit, Discovered and Inventory tests pass (281); typecheck, lint and format clean; CI green. IA brief updated.
- id: 01M9YB2GBZMJ7HA7ZRSXXZ7MX3
  author: Steve Vine
  at: 2026-12-16T02:32:01.150924Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed, apart from one Couldn't check.**
    - Ubuntu 24.04 (SFT-35) ▸ **Deployed on 1** is a list in the register frame:
      - Environment views All 1 · Production 1 · Non-production 0;
      - columns Ref / Name / Kind / Environment / Version found / Licences, showing AST-69 srv-rig-ubuntu, Production, 24.04.5, marked Discovered;
      - "1–1 of 1 technology assets" in the page bar.
    - No Devices tab on Ubuntu or Windows 11 Pro, because no device lists them. That's right: the tab shows only when a device does.
    - **Couldn't check:** the Devices tab itself. On staging the fake laptops belong to Test Company, not E2E, so nothing in E2E's Software register is listed by a device. The page tests cover it; look at e.g. Google Chrome on production.
    Screenshot: ~/compass-uat/sprint-141/COM-2573/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026: "apply the same tab changes to Data and Software assets". This applies the technology asset tab changes (COM-2570, 2571, 2572) to the other two asset pages.

## What applies where
- **Software assets: this task.** The **Deployed on** tab holds two lists stacked in cards: the technology assets it's installed on, and the devices that list it. It's treated like the technology asset's Security tab: each list gets its own tab in the standard list layout.
- **Data assets: no change.** Their tabs, Overview, Privacy, Relationships, Access and History, are all cards (processing, DPIA, transfers, risks, services, access holders, recertification), not lists. They stay as they are, as the technology asset's own Relationships and Access do.
- Already covering all three pages: **COM-2567** (no Needs attention) and **COM-2569** (tab bar under the header, fact tiles only on Overview).

## What people see
On a software asset (e.g. SFT-32 SentinelOne Agent 26):
- **Tabs:** Overview · **Deployed on** · **Devices** · Relationships · History.

### Deployed on tab
- It's the technology assets the software is installed on, in the standard list layout (COM-2570): the header, tabs and search **stay put**, the rows **scroll** under sticky column headings, and the page bar is **fixed at the bottom** ("1–50 of 58", page numbers, Per page).
- **Views:** All · Production · Non-production, by the asset's environment, with counts.
- **Search:** reference or name.
- **Columns:** Ref, Name, Kind, Environment, Version found, Licences, as now. The headings sort.
- A row opens the technology asset.
- Still always shown. Installed nowhere, it says, as now, that it isn't checked for vulnerabilities, and "Devices list it" where devices do.
- Its count is the technology assets only.

### Devices tab
- It's the devices whose Devices feeds list the software, with the version on each, moved off Deployed on.
- **It shows only when any device lists the software.** Its count is the devices.
- Same layout: search by device name; columns Device, Version (and the source that listed it); the fixed page bar.
- A row opens the device, as on Inventory ▸ Devices.

Page, search, view and sort are kept in the address, each tab under its own key, and changing any goes back to page 1.

## Done when
- [ ] On production, a widely installed software asset (e.g. SFT-32, SFT-29 .NET 10) shows Deployed on paging its technology assets with the fixed bar, and a Devices tab paging its devices.
- [ ] Software on no device shows no Devices tab. Software installed nowhere still shows Deployed on, with its message.
- [ ] The counts on the two tabs add up to today's single Deployed on count.
- [ ] Links into Deployed on (`?tab=deployed`, the Software register's installed count) still land there.
- [ ] `brief/information-architecture.md` (*An asset page*) updated. `screen-conventions` and the Browser smoke pass.

## Notes
- **Independent**, front end only, if the existing reads are enough (`deployed_on` on the software asset; the devices read behind `SoftwareDevicesCard`). Paging the devices on the server, if they can run to thousands, may need a paged read, which would put the task on the chain.
- Stacks on **COM-2570** (a list tab in the fixed-bar frame) and **COM-2569** (tiles only on Overview).
- Code: `pages/SoftwareAssetDetailPage.tsx` (tabs, `DeployedOnCard`, the `deployed` tab panel), `inventory/SoftwareDevicesCard.tsx`.
