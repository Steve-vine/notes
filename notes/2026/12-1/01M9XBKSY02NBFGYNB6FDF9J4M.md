---
id: 01M9XBKSY02NBFGYNB6FDF9J4M
created: 2026-12-15T17:22:13.568272Z
updated: 2026-12-15T17:22:17.582179Z
type: task
title: 'Devices: ticking devices always offers something to do, or says why not; never just "Clear selection"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2561
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: todo
---
Found by Steve testing Technology Assets, 15 Dec 2026, comparing the Devices tab with Technology assets.

## What's wrong
Every Entra ID device on Inventory › Devices has a tick box. Ticking one opens the selection bar ("Decide for the selection"), but often the only thing in it is **Clear selection**. The tick boxes exist only to decide a device's link to a technology asset, and the bar shows a button in just two cases:
- **Accept suggestions**, when a ticked device isn't linked and Compass has a suggested asset for it.
- **Move to another asset** / **Unlink**, when exactly one linked device is ticked. With several linked devices ticked the bar only says "Choose one linked device to move or unlink it".

Tick a device that isn't linked and has no suggestion (most of the fleet) and nothing happens, with no word of why. Technology assets has no tick boxes, so the two tabs also feel different.

## What people see
- The bar says what the tick boxes are for: **"Link to technology assets"** (not "Decide for the selection").
- **Not linked, with a suggestion:** Accept suggestions, as now.
- **One device that isn't linked:** **Link to an asset…** opens the same asset picker as Move to another asset, and links the device to the asset chosen ("by person", with who and when, like any other link made by hand).
- **One linked device:** Move to another asset / Unlink, as now.
- **Several linked devices:** **Unlink** unlinks them all, after a confirm that names how many. Moving stays one at a time.
- **Anything else** (for example several devices not linked and with no suggestion): the bar says why there's nothing to do, in one line, e.g. "None of these has a suggested asset. Choose one device to link it to an asset."
- A tick box shows only where a link can be decided, as now (a device only feeds have seen has none). Its header has a tooltip: "Tick devices to link them to technology assets".
- People who can't decide links see no tick boxes, as now.

## Done when
- [ ] No combination of ticked devices leaves the bar with only Clear selection: there's always a button or a line saying why not.
- [ ] Link to an asset… links one unlinked device to a chosen asset. The device's Linked asset column and the asset's own page show it straight away, and the activity log records it.
- [ ] Unlink works for several linked devices, after a confirm.
- [ ] Accept suggestions, Move to another asset and the single Unlink work as before.
- [ ] Tests for each case: one unlinked without a suggestion; several unlinked without; a mix with suggestions; one linked; several linked; linked and unlinked together.

## Notes
- Linking one device to a chosen asset already exists (Polaris's "link Entra device" does it), so this should need no API change. If it does, it joins the chain.
- Code: the `selection` passed to the result bar in `inventory/devices/DevicesTab.tsx`; the asset picker is the `move` decision's dialog (`DeviceLinkParts`).
