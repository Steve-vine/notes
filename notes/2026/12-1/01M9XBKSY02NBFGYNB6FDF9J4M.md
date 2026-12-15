---
id: 01M9XBKSY02NBFGYNB6FDF9J4M
created: 2026-12-15T17:22:13.568272Z
updated: 2026-12-15T17:26:16.598335Z
type: task
title: 'Devices: no tick boxes and no selection bar; a wrong link is fixed on the asset''s own page'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2561
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: todo
---
Found by Steve testing Technology Assets, 15 Dec 2026, comparing the Devices tab with Technology assets.

## What's wrong
Every Entra ID device on Inventory › Devices has a tick box. Ticking one opens a selection bar ("Decide for the selection"), but usually the only thing in it is **Clear selection**. Its only buttons are for linking a device to a technology asset (Accept suggestions, or Move / Unlink for exactly one linked device). Technology assets has no tick boxes.

**Steve's decision (15 Dec):** the tick boxes go. A device is never really linked to a technology asset unless it was categorised wrongly, so a list-wide selection for it isn't worth its place.

## What people see
- No tick box on any device row and no "Select all" in the header. The table starts with the device's name, as Technology assets starts with its Ref.
- No selection bar under the filters ("Decide for the selection", Accept suggestions, Move to another asset, Unlink, Clear selection all go).
- A suggested asset can still be accepted or dismissed on that device's own row, with the buttons in the Linked asset column, as now.
- A device linked by mistake is moved or unlinked from the technology asset's own page, in its **Entra ID device** section (Link / Change / Unlink), as now. Nothing about linking changes there.
- Everything else on the tab (views, search, filters, columns, result bar, paging, the device window) is unchanged.

## Done when
- [ ] The Devices tab shows no tick boxes and no selection bar, for every role.
- [ ] Accepting and dismissing a suggestion from a row still works.
- [ ] Change and Unlink from an asset's Entra ID device section still work, and the Devices list shows the result.
- [ ] The column picker, sorting and saved column layouts still work without the selection column; a layout saved before the change opens cleanly.
- [ ] Tests updated: the selection tests go, and the row's suggestion buttons and the asset's Entra ID device section keep theirs. The Browser smoke still passes on Devices.

## Notes
- Independent: front end only. No API change, no migration. Leave the bulk accept and move endpoints in place; Polaris uses them.
- Code: in `inventory/devices/DevicesTab.tsx`, remove the selection column, `selected`, `selection` on the result bar, and the `decision` modals (`AcceptDeviceSuggestionsModal`, `DeviceChangeModal`) if nothing else uses them. `DeviceSuggestionButtons` on the row stays. The asset page's card is `inventory/EntraDeviceCard.tsx`.
- Related: COM-2560 (Devices filters behind More filters).
