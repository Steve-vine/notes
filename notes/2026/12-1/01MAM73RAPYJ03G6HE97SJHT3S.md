---
id: 01MAM73RAPYJ03G6HE97SJHT3S
created: 2026-12-24T14:26:05.270655Z
updated: 2026-12-27T09:48:58.163114Z
type: task
title: A refused action's message shows twice on rule and asset windows
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2712
sprint: shmmcvn
comments:
- id: 01MAM9AQHX70HVNHQFWF376RHY
  author: Steve Vine
  at: 2026-12-24T15:04:51.00573Z
  text: |-
    **Pre-UAT: Passed** (staging 956cc1556, 24 Dec 15:04, E2E Admin A in E2E Test Company). PR #2700.

    - Vulnerabilities ▸ Settings: I saved the asset rule "uat-com2712/*" → Container image, then saved "UAT-COM2712/*" again. The refusal "This company already has that rule: rule 1, …" **showed once** (on 7e8d2d576 it showed twice). The only other message on screen was the window's own preview note.
    - I removed the test rule ("Rule removed; the 0 assets it made stay."), and E2E is back to no asset rules.
    - The same one-line change was made on the ignore-rule, Add as assets, Stop ignoring, value-rule, transient-rule, asset-values and Access report Duplicate/Delete screens. A screen-conventions test now stops a screen adding its own red message on top of the shared one, and it finds all fifteen on the old code.
    - Screenshot: ~/compass-uat/sprint-144/COM-2712/
assignee: steve
label: null
priority: medium
task_status: done
---
Found in pre-UAT of COM-2711 on staging (24 Dec): saving an asset rule the company already has showed "This company already has that rule…" twice for one Save (one request, one refusal).

Every failed action already gets one red message from Compass's shared handler; these windows add a second of their own: Vulnerabilities ▸ Settings asset rules (window, Try again, Remove) and ignore rules (window, Remove), Unmatched's Add as assets and bulk actions, and Inventory's value rules, transient rules and an asset's values card.

**Done when:** each failure on those screens shows its message once, and a test stops a screen adding its own red message on top of the shared one. Independent (no migration, no API change).