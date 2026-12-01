---
id: 01M8RE1TW2YAB1CE85YR7H24MW
created: 2026-12-01T09:12:56.450038Z
updated: 2026-12-01T09:19:58.427526Z
type: task
title: Each company has a list of Locations (beside Business services), and a technology asset picks its Location from it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2332
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**On the chain** (a new per-company list, a field on technology assets, and moving the company scope's typed locations onto it: a migration and an API change). Steve, 1 Dec, testing production: technology assets have no location. Each company should have its own list of locations (e.g. *Wrexham office*, *Azure Prod account*), kept like Business services, and a technology asset should pick its location from that list.

## What's there now
- A technology asset has **Hosting** and a free-text **Hosting detail** (Moneypenny's servers say "WRX Server Room 1"), but no location.
- The only per-company locations are the ones typed into the company's **scope** on Admin ▸ Companies (ADR 0151 §1: name, kind, address, notes). They're for audits, and nothing else can use them.
- Business services (ADR 0178) are the model to follow: a per-company page in the menu's **Exposure** group, managed by whoever can manage the company's Inventory, retired rather than deleted when in use.

## What people see
- **Locations** is a new per-company page in the menu's **Exposure** group, next to **Business services**, laid out the same way: a list of the company's locations, each with a **name**, a **kind** (*Office*, *Data centre*, *Server room*, *Cloud account*, *Other*), an **address** (optional) and **notes** (optional), plus a count of the technology assets at it.
- Whoever can manage the company's Inventory can add, rename and change a location. Whoever can view the Inventory can read the list. A location's name is unique within its company, ignoring case and spaces at the ends.
- **Retire rather than delete**, as for Business services (ADR 0175 §3 / 0178 §1): a location something uses is retired. It stays shown, marked as retired, on the assets and scopes already using it, but isn't offered to choose any more, and it can be brought back. Delete works only for a location nothing uses. Each change is recorded in the activity log ("added Wrexham office to Moneypenny's locations").
- **A technology asset has a Location**, picked from its company's active locations. It's optional, and the picker shows only that company's locations. Each asset's form has a **+ New location** option that adds a location without leaving the form. Location is shown on the asset's page, is a sortable, filterable column on Inventory ▸ Technology, and appears in the export.
- Renaming a location changes the name everywhere it's shown, because each asset links to the location rather than keeping a copy of the name.
- **Company scope uses the same list** (decided, ADR 0151 amendment): the scope's Locations become a pick from the company's Locations list rather than typed in. Every location already typed into a scope is moved onto the list, with its name, kind, address and notes, so nothing is lost and audits look the same. An audit that has already closed keeps its own copy, exactly as now.
- **Polaris**: the Inventory tools list a company's locations, and can add a location and set an asset's location, under the same permission as on screen.
- Out of scope: Collection feeds setting an asset's location, and locations on data or software assets.

**Done when:** on staging, as E2E Admin A in E2E Test Company: Locations appears next to Business services; adding "Wrexham office" (Office) and "Azure Prod account" (Cloud account) lists both; a technology asset can pick Wrexham office, and it shows on the asset's page and in the Inventory ▸ Technology column and filter; renaming the location changes it on the asset; a location in use can be retired (still shown on the asset, marked retired, no longer offered) and brought back, and only an unused one can be deleted; the company's scope offers the same locations and the scope's earlier typed-in locations are still there; and the Browser smoke crawl walks the new page.