---
id: 01M9XBCB2WM841ENBB75P4G4PJ
created: 2026-12-15T17:18:08.988071Z
updated: 2026-12-15T21:12:26.464297Z
type: task
title: 'Devices: five filters in the row, the rest behind "More filters (n)", as on Technology assets'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2560
sprint: szastez
comments:
- id: 01M9XKWCETB68E5HQ12PXAK9SW
  author: Steve Vine
  at: 2026-12-15T19:46:43.290545Z
  text: |-
    Done: merged to main in PR #2554. Front end only.

    What people see on Inventory › Devices:
    - After the search box, the row has five filters: OS, Managed, Compliant, Encrypted, EDR.
    - The other eight sit behind "More filters (8)", in the old order: Not in, Why not compliant, Patch status, Enabled, Last seen, Same device?, Fails a check, Gone.
    - Choosing one from More filters adds it to the row, already open, and the count drops to (7). A filter that's set always shows in the row, including when the page is opened from a link (for example a check's failing devices).
    - Clear filters puts the row back to the five.
    - It uses the same shared filter bar as Technology assets, so it behaves the same, wrapping on a narrow screen included.

    Checked: new tests for the five-filter row and the eight behind More filters, choosing one then Clear filters, and a link that sets a hidden filter. Devices: 74 passed. Full front end: 6337 passed, plus one canvas timing test that failed only under load and passes alone. tsc, eslint and prettier are clean. Also checked combined with COM-2562 (DEV-n), whose PR touches the same tab: 105 passed.

    The five are a one-line change if you'd like different ones in the row.
- id: 01M9XRSB30EQZQ3QFC3J3HCW9V
  author: Steve Vine
  at: 2026-12-15T21:12:26.464144Z
  text: |-
    Pre-UAT: Passed. Staging 2df0f59e8, Browser smoke green, E2E Test Company, as E2E Admin A.

    - Inventory › Devices (All) opens with exactly five filters after the search box: OS, Managed, Compliant, Encrypted, EDR, plus "More filters (8)".
    - I chose Patch status from More filters. It joined the row, already open with its values (Up to date 18, Patches due 2, Patches overdue 2, Out of support 5, Not seen for 7 days 3, Unknown 9), and the count dropped to (7).
    - A link with Patch status = Out of support opened with "Patch status: Out of support" in the row and 5 devices.
    - Clear filters put the row back to the five and "More filters (8)", with 36 devices.
    - At 820 px wide the row wraps, with no sideways scroll.

    Screenshots: ~/compass-uat/sprint-141/COM-2560/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
Inventory › Devices shows every filter in one row. The row wraps and is hard to scan. Technology assets shows five (Kind, Status, Support, Vulnerabilities, Location) and puts the rest behind "More filters (n)".

Today there are 15: Not in, Linked asset, How linked, OS, Managed, Compliant, Why not compliant, Encrypted, EDR, Patch status, Enabled, Last seen, Same device?, Fails a check and Gone. **COM-2561 removes Linked asset and How linked** (Steve, 15 Dec), leaving 13.

## What people see
- After the search box, the row shows **five filters**: **OS, Managed, Compliant, Encrypted, EDR**. These are the fleet coverage questions people ask most.
- The other eight sit behind **"More filters (8)"**, in today's order: Not in, Why not compliant, Patch status, Enabled, Last seen, Same device?, Fails a check, Gone.
- Choosing one from More filters adds it to the row and opens it straight away. A filter that's set always shows in the row, including when the page is opened from a link or you come back to it.
- Clear filters takes the added filters back out of the row, as on Technology assets.
- The Workstations / Mobile / Other / All views above the row, the search box and the result bar don't change.

## Done when
- [ ] On arrival the Devices tab shows exactly five filter dropdowns, and "More filters (8)" counts the rest (once COM-2561 is in; "(10)" before it).
- [ ] More filters behaves exactly as on Technology assets: it uses the same shared filter bar, not a copy.
- [ ] A link that sets a hidden filter (for example from a check's failing devices, or Patch status = Out of support) shows that filter in the row with its value.
- [ ] Clear filters puts the row back to the five.
- [ ] Narrow screen: the row wraps tidily, with no sideways scroll.
- [ ] Tests updated. The Browser smoke still passes on Devices.

## Notes
- I chose the five filters; this is a one-line change if Steve wants others in the row (Patch status or Fails a check are the obvious alternatives).
- Independent: front end only. No API change, no migration.
- Code: the `FilterBar` in `inventory/devices/DevicesTab.tsx` passes everything as children. Move the rest into `more` (`MoreFilter[]`), as `pages/InventoryPage.tsx` does (COM-2446/2447).
- Touches the same filter row as COM-2561: either order works, and the second to merge takes the other's change.
