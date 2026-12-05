---
id: 01M9358T9RRAE3P8Z1CSNSTS3B
created: 2026-12-05T13:11:06.80826Z
updated: 2026-12-05T13:11:17.838969Z
type: task
title: Filter-bar finishing touches found in pre-UAT (Discovered Software's Polaris panel, Clear filters, small wording)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2456
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: low
task_status: active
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