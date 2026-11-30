---
id: 01M8P9SPPN9SFN1RZEGTT3WJE7
created: 2026-11-30T13:20:06.86915Z
updated: 2026-11-30T13:23:10.440858Z
type: task
title: A filter with a long list (System, Owner, Vendor…) has a box at the top of its drop-down to find an option by typing, starting with the Vulnerabilities register's System filter
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2314
sprint: srsrrbg
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (screen only; no migration or API change). Steve asked on 30 Nov while testing sprint 133.

## Why
On Vulnerabilities ▸ Register, the **System** filter's drop-down lists every system with a vulnerability, in one long list with no way to type. With dozens of servers, finding one means scrolling. The same shared filter button is used by about 64 lists across Compass (owners, vendors, controls, sources…), and none of its drop-downs can be searched.

## What people see after the fix
- **A find box:** any filter whose drop-down has **more than 8 options** shows a **Find…** box at the top. Typing narrows the list to options containing those words, ignoring case, matching anywhere in the name ("mpwx", "rig-ub", "AST-71").
- **Typing straight away:** the box has the cursor when the drop-down opens. ↓/↑ and Enter choose an option, and Escape clears the box, then closes.
- **Nothing matches:** "No system matches 'xyz'".
- **Already chosen:** options already chosen stay ticked and are listed first, even when the words don't match them, so a choice can always be undone.
- **Short lists:** a filter with 8 or fewer options (Severity, Kind, State…) is unchanged.
- **Leaving the box:** the typed words aren't kept in the address and are cleared when the drop-down closes. The chosen filter values are kept in the address, as now.

## Notes (technical)
- `app/frontend/src/components/kit/filters.tsx`: `FilterButton` (a Mantine `Menu`). Add the box inside the dropdown, shown when `options.length > 8`, filtering the rendered `Menu.Item`s. Mind Mantine Menu's keyboard handling in jsdom (see memory `mantine-menu-jsdom-quirks`): keep focus in the box, and handle arrow keys over the filtered items.
- Every list using `FilterButton` gets this for free. Check `screen-conventions.test.ts` and a few list tests still pass, and add a test on the shared button plus one on the Vulnerabilities System filter.

**Done when:**
- In CI, a FilterButton with 20 options shows the box and narrows to "mpwx", while one with 5 doesn't.
- On staging, the Vulnerabilities register's System filter finds mpwxautomate by typing "mpwx".