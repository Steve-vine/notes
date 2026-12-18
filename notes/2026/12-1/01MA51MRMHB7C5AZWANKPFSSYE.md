---
id: 01MA51MRMHB7C5AZWANKPFSSYE
created: 2026-12-18T17:01:54.705167Z
updated: 2026-12-18T19:28:42.647201Z
type: task
title: 'Device window: Installed software (and Updates) show every row, not the first five: the list scrolls inside its window instead of being cut off'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2626
sprint: szastez
comments:
- id: 01MA55F0BB5GMCWZJP9XPZ59ZR
  author: Steve Vine
  at: 2026-12-18T18:08:40.298901Z
  text: |-
    Done in PR #2617, merged.

    What changed: a device's Installed software and Updates lists now scroll inside their own area, still about 320 px tall, with a visible scrollbar. The column headings stay in view while you scroll. A list of 129 titles shows all 129. A short list has no empty space and no scrollbar. Find installed software still narrows the list.

    Cause: both lists capped their scroll area in a way that clipped the rows instead of scrolling them (`mah` on Mantine's Table.ScrollContainer). They now use the container's own maxHeight, plus a sticky header. A screen-conventions rule now refuses `mah` on a Table.ScrollContainer, so this can't come back. These were the only two lists affected.

    Checks: the inventory device tests and the conventions test pass, and tsc and eslint are clean. The test runner can't show scrolling (no layout), so I'll check it in the browser on staging.
- id: 01MA5A1J4QJXH52R3MFGTEP5S1
  author: Steve Vine
  at: 2026-12-18T19:28:42.647054Z
  text: |-
    Pre-UAT: Passed. Checked on staging d30745452 (Browser smoke 43/43) as E2E Admin A, E2E Test Company.

    Steps: Inventory ▸ Devices ▸ E2E-LT-20 (DEV-1002), which has 8 missing patches, then Missing patches in its window.

    Seen:
    - The list stops at about 320 px and scrolls inside the window.
    - Scrolled to the bottom, the header (Patch · Severity · Missing for) stays in place and the last row, Visual Studio Code 1.96.0, shows in full. All 8 can be reached.

    Couldn't check on staging: a long Installed software list. E2E's devices list at most 3 programs each, so that list never reaches its cap here. It uses the same capped, scrolling list and header as Missing patches. Steve: on production, open a laptop with dozens of programs and scroll its Installed software to the last row.

    Screenshots: ~/compass-uat/sprint-141/COM-2626/.
assignee: steve
label:
- bug
priority: medium
task_status: review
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
