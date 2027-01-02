---
id: 01MBBFM3S1H1F3RYDAT0ER45D5
created: 2027-01-02T15:17:21.825905Z
updated: 2027-01-02T15:17:29.011922Z
type: task
title: 'Inventory: a new "Updates" tab after Discovered lists every suggested value waiting for Update or Discard'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2858
sprint: svc4rgm
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
Steve testing production, 2 Jan 2027: "Create a new tab after discovered called Updates and show them there. Give this tab the standard paged list view."

## Today
A value something reports that differs from a technology asset's own (a shorter name, another model, a different RTO) waits for Update or Discard in the "Waiting updates" panel on that asset's Overview. The only way to find them all is Technology assets ▸ Info = Updates waiting, which doesn't say what is waiting, and each asset has to be opened to settle it. A name suggestion shows nowhere but that panel.

## What people see
- **A new tab, Updates, straight after Discovered** (before Settings), with a count of the values waiting. Like Discovered, the count shows only when something is waiting.
- **The standard list:** frame, filters, result bar, sortable columns and page bar. One row per waiting value, so an asset with two has two rows:
  - **Asset** (name and AST number, opens the asset)
  - **Field** (Name, Make, Model, Serial number, Form, Operating system, RTO, RPO)
  - **Current value** ("—" where empty)
  - **Suggested value**
  - **Suggested by** (the server agent, with the server's name where the asset has several; the business impact analysis and the services; the device; discovery)
  - **Update** and **Discard**, side by side
- **Search** by asset name or AST number. **Filters:** Field, Suggested by, Environment, Owner.
- **Tick several rows** to Update or Discard them together, with a confirmation that says how many. Any that couldn't be settled are named, and the rest still go through.
- A settled row leaves the list and the count drops.
- Nothing waiting reads "No updates are waiting."

## Assumptions (Claude's, not asked of Steve)
- Ticking several rows wasn't in Steve's words; it was in the suggestion Steve was answering. Drop it if it holds the tab up.
- The tab shows only to someone who can Update or Discard (manages the Inventory), as the panel does today. Not in the portal.
- Only technology assets have these; data assets, software assets and devices don't.
- The asset's own panel, the prompts beside its fields, and the Info column and filter all stay.
- What Update and Discard do is unchanged: Discard keeps the asset's value and that value isn't suggested again.

## Technical notes
- Waiting values are worked out at read time, not stored: `core/inventory_updates.py` `waiting()` (the operating-system ones come from `_os_waiting`). The list needs its own paged endpoint and the tab count; filtering, sorting and paging happen on the server. Check the cost on production-sized data: Inventory's counts load on every tab.
- Settle through the existing `update()` / `discard()`, so the activity log and the 409 for a value no longer waiting stay the same. Refuse a bulk request holding two different values for one asset's one field for Update.
- `frontend/src/inventory/inventoryTabs.ts` (its test requires a count on every tab but Overview and Settings); labels from `inventory/waiting.ts`; `WaitingActions` in `WaitingUpdates.tsx` for the buttons.
- Adds to the API, so it is on the chain. Polaris: a read tool for the same list, so "what updates are waiting?" can be answered without opening each asset.

## Done when
- [ ] Updates sits straight after Discovered, with a count that matches its rows
- [ ] Every value waiting on any open technology asset is listed once, and agrees with the asset's own panel
- [ ] Filtering by Field = Name shows only the naming suggestions
- [ ] Update and Discard work on a row and on several ticked rows, and the list, count, asset page and activity log all agree
- [ ] Search, filters, sorting, page and page size work like every other list and are kept in the address
- [ ] Someone who can't manage the Inventory doesn't see the tab
