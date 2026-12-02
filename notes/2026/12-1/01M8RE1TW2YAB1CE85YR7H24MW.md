---
id: 01M8RE1TW2YAB1CE85YR7H24MW
created: 2026-12-01T09:12:56.450038Z
updated: 2026-12-02T01:16:34.54816Z
type: task
title: Each company has a list of Locations (beside Business services), and a technology asset picks its Location from it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2332
sprint: s5b5ggc
comments:
- id: 01M8SSAS3MMK4KGNFV5KJX5KZA
  author: Steve Vine
  at: 2026-12-01T21:49:18.323832Z
  text: |-
    Built and merged: PR #2355 (abfc1ed72 on main). Migration 0989_company_locations (after 0988).

    What people now see:
    - **Locations** is a new page in the menu's Exposure group, right after Business services. It lists the company's locations: name, kind (Office, Data centre, Server room, Cloud account, Other), address, notes, how many technology assets are at it (a link to Inventory ▸ Technology filtered to it), and a note when the company's scope lists it. Filters: search, Kind and Status (opens on Active).
    - Whoever can manage the Inventory can add, edit, retire and bring back a location; Delete is offered only when nothing uses it. Anyone who can view the Inventory can read the list. Names are unique within the company, ignoring case and end spaces. Every change is in the activity log.
    - **A technology asset has an optional Location**, picked from the company's active locations. The form has **+ New location**, which adds one without leaving the form. A retired location the asset already has stays, marked "(retired)", but can't be chosen again.
    - The asset's page shows the location in its Hosting and supplier card. **Inventory ▸ Technology** has a sortable Location column and a Location filter (including "No location"), with Info still last.
    - Renaming a location changes it on every asset and in the scope.
    - **The company's scope** on Admin ▸ Companies now picks its locations from the Locations list. Every location already typed into a scope was moved onto the list, so nothing is lost. A retired one stays in the scope, marked on screen but not shown to auditors. Audits that already ended keep their own copy.
    - **Polaris** can list, add and update (rename, change, retire, bring back) locations, set or clear an asset's location, and list the assets at a location. Deleting stays on screen.

    Decisions:
    - **No page per location.** Edit, Retire, Bring back and Delete are on each row, so there's no History card; the activity log has the changes.
    - **Delete is permanent, and only when nothing uses it.** "In use" includes decommissioned assets and the scope.
    - **On the company page,** "Add location" picks an existing active location and points to the Locations page for new ones. The scope's own Edit button is gone.
    - **Typed scope locations with the same name** in one company became one location (the first's kind, address and notes kept).
    - **The owner's portal** shows the location as plain text, not editable.
    - ADR 0151 has an Amended block superseding its call 4.

    Not covered: Inventory ▸ Technology has no export today, so there was nothing to add Location to (it's in the API, Polaris and the backup comparison).
- id: 01M8T569VM4209F1V524866KYP
  author: Steve Vine
  at: 2026-12-02T01:16:34.547919Z
  text: |-
    Pre-UAT: **Passed** (staging 958a8994e, E2E Admin A, E2E Test Company).

    - **The menu: Passed.** Exposure lists Locations right after Business services: "The company's offices, data centres, server rooms and cloud accounts."
    - **The page: Passed.** It already held "E2E Test Server Room" (Server room, 1 Test Street, Testville, marked "In the company's scope"): the scope's earlier typed-in location, carried over.
    - **Adding: Passed.** I added "COM-2332 pre-UAT Wrexham office" (Office, with an address) and "COM-2332 pre-UAT Azure Prod account" (Cloud account), and both were listed. Adding the Wrexham name again in different case with extra spaces was refused: "This company already has a location called …".
    - **An asset's Location: Passed.** On AST-62's Edit, the Location picker offers only this company's active locations plus "+ New location". "+ New location" opened Add a location over the form, and the new one was selected without leaving the form. I chose Wrexham office and saved. It shows in the Hosting and supplier card, in Inventory ▸ Technology's Location column, and the Location filter (All / Wrexham / No location) narrowed the list to AST-62. The column sorts.
    - **Renaming: Passed.** I renamed it to "COM-2332 pre-UAT Wrexham HQ", and the asset showed the new name.
    - **Retiring a location in use: Passed.** It offers only Edit and Retire (no Delete). Once retired, it left the Active list and appeared under Status ▸ Retired with "Bring back". AST-62 still shows it marked RETIRED, and its own picker lists it as "(retired)". Another asset's picker doesn't offer it. Bring back made it active again.
    - **Delete: Passed.** It's offered only on unused locations. I deleted the form-added one, with the message "Nothing uses it, and its history stays in the activity log".
    - **Company scope: Passed.** On Admin ▸ Companies ▸ E2E Test Company, Locations · 1 still shows E2E Test Server Room. "Add location" picks from the Locations list: it offered the two COM-2332 locations (not the one already in scope) and points to Locations for new ones.
    - Browser smoke on this build is green, and walks the new page.
    - The viewer can't open Locations (no Inventory permission), as designed.

    Left in E2E Test Company: locations "COM-2332 pre-UAT Wrexham HQ" (on AST-62) and "COM-2332 pre-UAT Azure Prod account".

    Screenshots: ~/compass-uat/sprint-136/COM-2332/
assignee: steve
label:
- feature
priority: medium
task_status: review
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