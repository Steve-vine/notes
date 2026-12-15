---
id: 01M9XBKSY02NBFGYNB6FDF9J4M
created: 2026-12-15T17:22:13.568272Z
updated: 2026-12-15T21:12:31.567245Z
type: task
title: 'Devices: no linking to technology assets on the tab (no tick boxes, Linked asset column, link filters or Suggested match switch), as on Data and Software assets'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2561
sprint: szastez
comments:
- id: 01M9XJQ3XDBVRZK7PRXJDHY4VW
  author: Steve Vine
  at: 2026-12-15T19:26:22.125485Z
  text: |-
    Done: merged to main in PR #2553. Front end only, no API change.

    What people see on Inventory › Devices now:
    - No tick boxes, no "Select all" and no selection bar, so Accept suggestions, Move to another asset, Unlink and Clear selection are gone from the tab.
    - No Linked asset column, so no suggestion buttons on a row and no "No Entra ID device to link". It's gone from the Columns list too. A saved layout that had it opens without it.
    - No Linked asset or How linked filters, no Suggested match only switch, and no "Nothing here has a suggested match" message.
    - The yellow "Serial numbers aren't read" notice is gone.
    - An old link carrying dlinked, dhow or dsuggested opens the full list, not an empty one.
    - Unchanged: the views, search, other filters and columns, paging, the device window, Merge / Same device? and Mark as a server. On a technology asset's own page the Entra ID device section (Link / Change / Unlink) is as before.

    Checked: tests for a manager and a reader confirm none of the linking shows, including in the Columns list, and that an old link opens unfiltered. The asset page's Entra ID device tests are untouched and pass. 1773 tests passed across Inventory, Access, pages and components; tsc, eslint and prettier are clean. No Browser smoke step used the removed pieces.
- id: 01M9XRSG2FAG9N2XE9NV8AXWW7
  author: Steve Vine
  at: 2026-12-15T21:12:31.567035Z
  text: |-
    Pre-UAT: Passed, with one point Couldn't check. Staging 2df0f59e8, Browser smoke green, E2E Test Company, as E2E Admin A.

    - Devices tab: no tick boxes, no selection bar, no Suggested match only switch, and no serial-number notice. Columns are Ref, Device, Kind, OS, Serial number, Sources, Managed, Compliant, Encrypted, EDR, Patch status, Missing patches, Last seen. The Columns list has no Linked asset.
    - An old link with dlinked=linked&dhow=person&dsuggested=1 opened the full list (36 devices), with no filter set.
    - A technology asset's Entra ID device section (AST-85, CND1335C81) still shows Change device and Unlink. Change device opens "Link AST-85 to its Entra ID device" with the current device marked "Linked to this asset". I closed it without changing anything.
    - Merge with another device opens its picker (find the device, Reason). I cancelled rather than merge test data.
    - The Same device? filter lists 4 devices: the two pairs E2E-LT-09 and E2E-LT-27.
    - Couldn't check "This is a server…": it shows only on a device with an Entra ID source, and none of E2E Test Company's devices has one (staging's directory devices belong to Test Company). Steve: open any directory device on Devices in a company with Entra ID and check the button is still there.

    Screenshots: ~/compass-uat/sprint-141/COM-2561/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Technology Assets, 15 Dec 2026, comparing the Devices tab with Technology assets.

## What's wrong
Every Entra ID device on Inventory › Devices has a tick box. Ticking one opens a selection bar ("Decide for the selection") that usually holds only **Clear selection**: its buttons are only for linking a device to a technology asset. The tab also carries a Linked asset column, Linked asset and How linked filters, and a "Suggested match only" switch, all for the same linking.

**Steve's decision (15 Dec):** all of it goes. A device is never really linked to a technology asset unless it was categorised wrongly. Technology assets, Data assets and Software assets have no tick boxes or linking of this kind, so Devices shouldn't either.

## What people see
- **No tick boxes**, no "Select all", and no selection bar. Accept suggestions, Move to another asset, Unlink and Clear selection all go from the tab.
- **No Linked asset column** (and so no suggestion buttons on a row, and no "No Entra ID device to link" text). It goes from the column picker too.
- **No Linked asset or How linked filters**, and no **Suggested match only** switch, nor its "Nothing here has a suggested match" empty message.
- The yellow **"Serial numbers aren't read"** notice goes. It only explains how devices are suggested for linking.
- A link to the tab that still carries one of the removed filters (an old bookmark) opens the list without it, not an empty list.
- Unchanged: the views, search, the other filters, the other columns, the result bar, paging, the device window, **Merge** / **Same device?**, and **Mark as a server** (the way out for a device that really belongs among assets: it goes to Discovered with a suggested asset there).
- On the **technology asset's own page**, the **Entra ID device** section (Link / Change / Unlink) stays as it is. Links Compass makes by itself (same name and serial number) keep happening and show there.
- Worth knowing: suggestions Compass doesn't act on by itself are no longer shown anywhere on screen. Polaris can still list and accept them.

## Done when
- [ ] The Devices tab has no tick boxes, selection bar, Linked asset column, Linked asset / How linked filters, Suggested match only switch or serial-number notice, for every role.
- [ ] Saved column layouts that included Linked asset open cleanly, without it.
- [ ] Old links with `dlinked`, `dhow` or `dsuggested` in the address open the list unfiltered.
- [ ] Link, Change and Unlink on an asset's Entra ID device section still work.
- [ ] Merge, Same device? and Mark as a server still work.
- [ ] Tests updated: the linking and selection tests on the tab go; the asset page's Entra ID device tests stay. The Browser smoke still passes on Devices.

## Notes
- Independent: front end only. No API change, no migration. Leave the fleet API's link fields, the suggestion filter and the accept/move/unlink endpoints in place; Polaris and the asset page use some of them. Removing them is a later clean-up if ever wanted.
- Code: `inventory/devices/DevicesTab.tsx`: the selection column and `selected`; `selection` on the result bar; the `asset` column, its sort and `WRAPPED` entry; `linked`, `how` and `suggested` (with `useFleet`'s suggested flag); the `serials_unavailable` alert; the `decision` modals. `DeviceLinkParts.tsx` / `deviceLinkHooks.ts` may then be used only by tests: delete what nothing uses. The asset page's card is `inventory/EntraDeviceCard.tsx` (unchanged).
- Lands alongside COM-2560 (filters behind More filters), which now has 13 filters, not 15. Either order works; the second to merge takes the other's change.
