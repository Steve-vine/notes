---
id: 01M8SNRPMDQDNG8EJN9MZ5CQED
created: 2026-12-01T20:47:00.237078Z
updated: 2026-12-02T02:19:50.998602Z
type: task
title: Automation ▸ Scripts hides retired scripts by default and gets a search, filters and sortable columns, like other Compass lists
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2356
sprint: s5b5ggc
comments:
- id: 01M8T1TFZE0QP3HV0T9ZFFM8CE
  author: Steve Vine
  at: 2026-12-02T00:17:41.870149Z
  text: |-
    Built and merged: PR #2368 (0f38369db on main). Screen only, no migration or API change.

    What people now see on Automation ▸ Scripts:
    - **Retired scripts are hidden by default.** Status chips, each with its count: **Published and draft** (the default), **Published**, **Draft**, **Retired**, **All**.
    - **Search** finds a script by name or description.
    - **Filters:**
      - Runs against: the action integration, or Not chosen
      - Language
      - Owner: Anyone, a person, or No owner when some script has none
      - an **Unpublished changes** tick box, for published scripts with changes not yet published
    - **Every column sorts:** Script, Runs against, Owner, and Published (drafts first, then by version, retired last). The list is by name until someone chooses otherwise.
    - Status, search, filters and sort stay in the page address, so a filtered list survives a refresh and can be shared.
    - When filters hide everything: "No script matches these filters." with **Clear filters**. If every script is retired: "Every script is retired." with **Show retired**.
    - The count reads "n scripts". A retired script still opens from a workflow, a run or a link.

    Decisions:
    - The default chip is named "Published and draft".
    - Unpublished changes is a tick box (like Registers' Archived) rather than a drop-down, since it's on or off.
    - The "Every script is retired" message is an addition.

    Covered by vitest; the staging steps come with the pre-UAT pass.
- id: 01M8T8T5APZH1DVK7YEX716TG3
  author: Steve Vine
  at: 2026-12-02T02:19:50.998392Z
  text: |-
    Pre-UAT: **Passed.** Staging 958a8994e, as E2E Admin A in E2E Test Company. The list had 9 published scripts, 2 drafts and 1 retired. I used E2E Admin B, who has the Script Manager role, to make one test script.

    1. **Default:** the list opens on "Published and draft (11)" with "11 scripts". The retired one ("Built from pieces (UAT 134, refused)") is hidden. The chips read Published 9, Draft 2, Retired 1, All 12.
    2. **Retired** shows just that script; it still opens from its link, marked RETIRED.
    3. **Search** "display name" finds 3 scripts by name or description, and it survives a refresh.
    4. **Filters:**
       - Runs against "Not chosen" shows 3 scripts.
       - Language "SQL" shows 3.
       - Owner offers Anyone and E2E Admin B (every script has an owner, so no "No owner").
       - Each filter goes into the page address and survives a refresh.
    5. **Unpublished changes:** at first nothing matched, which was right: no published script had a pending change. So, as E2E Admin B, I made "COM-2356 pre-UAT unpublished changes", published it as version 1 and edited its script without publishing. Ticking the box then showed just that script, with "Version 1 · unpublished changes". Editing only the description doesn't count as an unpublished change; the script itself has to change.
    6. **Sorting:**
       - Script sorts both ways.
       - Runs against groups by integration, with Not chosen last.
       - Published puts drafts first, then by version, with retired last. Retired stays last when the order is reversed too.
       - Owner sorts.
       - The sort is in the address and survives a refresh.
    7. **Empty filters:** SQL + E2E Admin B + Unpublished changes gives "0 scripts" and "No script matches these filters." with **Clear filters**, which returns to the default list of 11.

    Test data: I **retired** the test script afterwards, so the list now shows Retired 2 and All 13. It's kept with its versions, as retired scripts are.

    Screenshots: ~/compass-uat/sprint-136/COM-2356/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen only: the list already returns every script, so no API change or migration). Steve, 1 Dec, testing production.

## Why
A script can't be deleted, only retired (and restored), so its runs and history stay. That's fine. But **Automation ▸ Scripts** is one flat table by name, with no search, no filters and no sorting. Retired scripts sit among the live ones and the list only grows. The table was left without sorting because it was "by name, and a short list", which no longer holds.

## What people see
- **Retired scripts are hidden by default.** A **Status** filter offers Published, Draft and Retired, with counts. The default is everything except Retired, and "Retired (n)" is one click away. A retired script still opens from a workflow, a run or a link, as now.
- **Search** by name or description.
- **Filters**, as on other Compass lists: **Runs against** (the action integration, or Not chosen), **Language**, **Owner**, and **Unpublished changes** (published scripts with changes not yet published).
- **Every column sorts**: Script, Runs against, Published (Draft, then by version, Retired last), Owner. It's by name until someone chooses otherwise.
- Filters, search and sort live in the page address, so a filtered list can be shared and survives a refresh, as on other lists.
- When the filters hide everything, the list says so ("No script matches these filters") with **Clear filters**, rather than "No script has been written yet".

## Technical (for the PR)
`scripts/ScriptsPage.tsx`: drop the `no-sort-table` opt-out and use `SortableTh`. Use the kit `FilterBar`/`FilterButton`/`QuickChips` with `useQueryState` (COM-792). Filter on screen over `useScripts()`. Keep the screen-conventions test green.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with at least one published, one draft and one retired script: the list opens without the retired one and shows its count; choosing Retired shows it; search, each filter and each column sort work and survive a refresh; an empty filtered list offers Clear filters; and vitests cover the default, a filter and a sort.