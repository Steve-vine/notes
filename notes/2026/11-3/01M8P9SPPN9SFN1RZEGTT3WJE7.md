---
id: 01M8P9SPPN9SFN1RZEGTT3WJE7
created: 2026-11-30T13:20:06.86915Z
updated: 2026-11-30T15:58:15.387774Z
type: task
title: A filter with a long list (System, Owner, Vendor…) has a box at the top of its drop-down to find an option by typing, starting with the Vulnerabilities register's System filter
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2314
sprint: srsrrbg
comments:
- id: 01M8PC45HRKACFDYAH8Y31NWH4
  author: Steve Vine
  at: 2026-11-30T14:00:46.904721Z
  text: |-
    Built: PR #2320, merged to main (goes to staging with the sprint's deploy).

    What people see: any filter on any list whose drop-down has more than 8 options now has a "Find…" box at the top.
    - The cursor is already in the box when the drop-down opens. Typing narrows the list to options containing those letters, in any case and anywhere in the name ("mpwx", "rig-ub").
    - The first match is ready to choose with Enter. ↓ and ↑ move through the list, and the option you're on is shaded as if pointed at.
    - Escape clears what you typed. Pressed again with the box empty, it closes the drop-down.
    - If nothing matches, it says so, e.g. "No system matches 'xyz'".
    - Options you've already chosen stay ticked at the top, even when your words don't match them, so you can always untick them.
    - What you type is never kept in the address, and it's cleared when the drop-down closes. The values you choose stay in the address, as before.
    - Filters with 8 or fewer options (Severity, Kind, State…) are unchanged.

    What differed: nothing from the task as written.

    Steve to check on staging: on Vulnerabilities ▸ Register, open System, type "mpwx" and press Enter. It should choose mpwxautomate. Then try a long filter on another list, such as Owner or Vendor, and a short one like Severity, which should have no box.
- id: 01M8PJV8TV2AZX4Q2ZS21BMVPK
  author: Steve Vine
  at: 2026-11-30T15:58:15.387484Z
  text: |-
    **Pre-UAT: Passed** (staging 10369550b, 30 Nov ~15:56, E2E Admin A, E2E Test Company)

    **Steps:**
    - Opened Vulnerabilities ▸ Register and its **System** filter.
    - Typed "mpwx" without clicking anywhere first.
    - Pressed Enter.

    **Seen:**
    - **On opening:** a "Find…" box (labelled "Find in System") at the top of the drop-down, with the cursor already in it.
    - **Typing:** "mpwx" narrowed the list to the one system, "mpwxautomate.moneypenny.local (4)".
    - **Enter:** chose it. The Register filtered to that system, and the address kept the chosen system.
    - **Short filters** (Kind, Severity) are unchanged, with no box.

    **What to look at:** a long filter elsewhere, e.g. Owner on the Risk register, to see the same box.
assignee: steve
label:
- improvement
priority: medium
task_status: review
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