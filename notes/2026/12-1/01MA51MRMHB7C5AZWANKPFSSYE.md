---
id: 01MA51MRMHB7C5AZWANKPFSSYE
created: 2026-12-18T17:01:54.705167Z
updated: 2026-12-18T17:38:13.840934Z
type: task
title: 'Device window: Installed software (and Updates) show every row, not the first five: the list scrolls inside its window instead of being cut off'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2626
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
In a device's window, **Installed software** says 129, but the list shows only about five titles, with nothing to scroll and no sign there's more. Every title is actually loaded (the count is the length of the same list). The list is just cut off at a fixed height. Rows with a publisher and "Listed as" line are tall, so about five fit. Typing in "Find installed software" brings back the hidden titles, which is why it looks inconsistent.

The device's update list (missing / installed patches) is built the same way and gets cut off the same way once it's longer than the window.

## What people see after the fix
- Installed software shows every title. The list scrolls inside its own area (still about 320 px tall, so the window stays a sensible size), with a visible scrollbar and the column headings staying put while it scrolls.
- The device's updates list behaves the same way.
- The count and the rows always agree: 129 means 129 rows to scroll through.

## Done when
- [ ] On production, a device listing 129 pieces of software can be scrolled to the last title in its window, with a scrollbar visible
- [ ] The column headings stay in view while scrolling
- [ ] A device with many updates scrolls to the last one in the same way
- [ ] Find installed software still narrows the list
- [ ] Short lists (under the height) show no empty space and no scrollbar

## Notes
- `inventory/devices/DeviceSoftware.tsx` and `inventory/devices/DevicePatches.tsx` both use `<Table.ScrollContainer minWidth={…} mah={320}>`. `mah` puts a max-height on Mantine's ScrollArea root, which has `overflow: hidden`, but the viewport inside is `height: 100%` of a root with no fixed height. It never gets a height to scroll in, so the rows are clipped with no scrollbar. Use the component's own `maxHeight={320}` prop instead (Mantine 8.3: it sets `--table-max-height` and offsets scrollbars on both axes), or `ScrollArea.Autosize mah={320}`. Add `stickyHeader` for the headings.
- Since COM-2501 (#2502, 10 Dec).
- A test that renders more rows than fit can't catch this in jsdom (no layout). A Playwright check in the Browser smoke, or a unit check that the prop is `maxHeight` not `mah`, would. Consider a screen-conventions rule: no `mah` on `Table.ScrollContainer`.
- Frontend only, **independent** (no migration, no API change).
