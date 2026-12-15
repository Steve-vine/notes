---
id: 01M9XBCB2WM841ENBB75P4G4PJ
created: 2026-12-15T17:18:08.988071Z
updated: 2026-12-15T17:20:15.605821Z
type: task
title: 'Devices: five filters in the row, the rest behind "More filters (n)", as on Technology assets'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2560
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Found by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
Inventory › Devices shows all 15 filters in one row: Not in, Linked asset, How linked, OS, Managed, Compliant, Why not compliant, Encrypted, EDR, Patch status, Enabled, Last seen, Same device?, Fails a check and Gone. The row wraps and is hard to scan. Technology assets shows five (Kind, Status, Support, Vulnerabilities, Location) and puts the rest behind "More filters (n)".

## What people see
- After the search box, the row shows **five filters**: **OS, Managed, Compliant, Encrypted, EDR**. These are the fleet coverage questions people ask most.
- The other ten sit behind **"More filters (10)"**, in today's order: Not in, Linked asset, How linked, Why not compliant, Patch status, Enabled, Last seen, Same device?, Fails a check, Gone.
- Choosing one from More filters adds it to the row and opens it straight away. A filter that's set always shows in the row, including when the page is opened from a link or you come back to it.
- Clear filters takes the added filters back out of the row, as on Technology assets.
- The Workstations / Servers / … views above the row, the search box, the result bar and "Suggested match only" don't change.

## Done when
- [ ] On arrival the Devices tab shows exactly five filter dropdowns, and "More filters (10)" counts the rest.
- [ ] More filters behaves exactly as on Technology assets: it uses the same shared filter bar, not a copy.
- [ ] A link that sets a hidden filter (for example from a check's failing devices, or Patch status = Out of support) shows that filter in the row with its value.
- [ ] Clear filters puts the row back to the five.
- [ ] Narrow screen: the row wraps tidily, with no sideways scroll.
- [ ] Tests updated. The Browser smoke still passes on Devices.

## Notes
- I chose the five filters; this is a one-line change if Steve wants others in the row (Patch status or Fails a check are the obvious alternatives).
- Independent: front end only. No API change, no migration.
- Code: the `FilterBar` in `inventory/devices/DevicesTab.tsx` passes everything as children. Move the ten into `more` (`MoreFilter[]`), as `pages/InventoryPage.tsx` does (COM-2446/2447).
