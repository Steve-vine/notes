---
id: 01M9XY0T0S5A65QE1WCHEP7ZV1
created: 2026-12-15T22:43:54.009432Z
updated: 2026-12-16T00:03:04.299953Z
type: task
title: 'Software asset: Deployed on in the standard list layout with the fixed page bar, and Devices as its own tab when there are any'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2573
sprint: szastez
blocked_by:
- 01M9XXC1QAJJ4ZVJKNCE9YVHS1
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
