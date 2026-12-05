---
id: 01M9358T9RRAE3P8Z1CSNSTS3B
created: 2026-12-05T13:11:06.80826Z
updated: 2026-12-05T15:13:52.069974Z
type: task
title: Filter-bar finishing touches found in pre-UAT (Discovered Software's Polaris panel, Clear filters, small wording)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2456
sprint: s5b5ggc
comments:
- id: 01M937JYWXE6F2EGANF9CJFVJ1
  author: Steve Vine
  at: 2026-12-05T13:51:36.349869Z
  text: |-
    Built and merged: PR #2454 (squash 841a0ef05). Frontend only, no migration. Every check green.

    What people now see:
    1. Discovered ▸ Software: Polaris's suggested rules sit under the views, above the filters. The result bar is the table's top edge again, and the bulk bar no longer touches the panel. The panel is capped at 40% of the window and scrolls on its own past that.
    2. Clear filters, on every list: a filter added from More filters goes back behind More filters (no more "Age All" or "Form All").
    3. Multi-choice filters, on every list, read in the list's order ("High, Medium +1"), whatever order they were clicked; the address keeps that order.
    4. Bulk bar, on every list: "50 selected · Select all 121".
    5. Security feed search: "Search words, CVE or advisory id", which fits the box. Quoted phrases still work.
    6. Unmatched ▸ Ignore with one target: "Its 1 finding stays… It can be brought back"; several still read "Their N findings stay". The Place on Technology asset window got the same fix.
    7. The "PART OF ONE" pill: the "chosen" row was really the row under the pointer, and a light grey pill matched the hover grey exactly. Fixed in the theme, so every light grey pill on a hovered row keeps a slightly stronger grey, app-wide, in light and dark.

    Both kit rules (2, 3) are added to the IA brief's filter-bar section.
    Not changed: on Discovered ▸ Software, the "Showing the first N of M" notice still sits between the result bar and the table (not in this task).

    Pre-UAT: after the next staging deploy, light and dark.
- id: 01M93C9JY5Y1J3QKJ9G7KYG8SS
  author: Steve Vine
  at: 2026-12-05T15:13:52.069794Z
  text: |-
    Pre-UAT on staging 37dca109a (5 Dec, E2E Admin A): PASSED, all seven, light and dark.
    1. Discovered ▸ Software: Polaris's panel is under the views, above the filters; the result bar meets the table (0 px); the bulk bar no longer touches the panel.
    2. Clear filters takes Age (Vulnerabilities, ?age=30-90) and Form (Technology) back behind More filters.
    3. Picking Low then Critical reads "Severity Critical, Low"; the address is severity=critical,low.
    4. "50 selected · Select all 130".
    5. Feed search hint "Search words, CVE or advisory id" fits (about 252 of 280 px).
    6. Unmatched Ignore with one target: "Its 1 finding stays out of the register… It can be brought back"; Place reads "Its 1 finding becomes…". Both cancelled.
    7. "PART OF ONE" keeps its own grey on a hovered or ticked row in light and dark (subtle but visible).
    Screenshots: ~/compass-uat/sprint-136/COM-2456/recheck-*.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Fix-forward on COM-2446/2447**, found in pre-UAT on staging 850b3a4af (5 Dec).

## Fix
1. **Discovered ▸ Software:** Polaris's saved "Rules ✦ Polaris suggests / Worth a look" panel sits between the result bar and the table, so the result bar isn't the table's top edge, and with a row chosen the bulk bar touches the panel's heading. Move the panel above the filter rows (under the views), so the result bar sits on the table as on every other list.
2. **Clear filters** should also take a filter added from More filters back out of the row. Today it stays as "Age All" (Vulnerabilities) or "Form All" (Technology).
3. **A multi-choice dropdown** lists its choices in the options' order, not click order: "High, Medium +1", not "Medium, Low +1".
4. **The bulk bar** reads "50 selected · Select all 121" (the "·" is missing).
5. **The Security feed's search placeholder** is clipped ("…a CVE or ac"). Shorten it so it fits 280 px.
6. **Unmatched ▸ Ignore window:** "Their 1 finding stay" should read "Its 1 finding stays" for one, and keep "Their N findings stay" for several.
7. **Discovered:** a chosen row's "PART OF ONE" pill loses its background. It should keep it.

## Done when
- On staging each of the seven reads as above, in light and dark.
- The screens' Vitest is updated and passes.

Independent; frontend only, no migration.