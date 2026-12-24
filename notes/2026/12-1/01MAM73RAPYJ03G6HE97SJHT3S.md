---
id: 01MAM73RAPYJ03G6HE97SJHT3S
created: 2026-12-24T14:26:05.270655Z
updated: 2026-12-24T14:26:07.488886Z
type: task
title: A refused action's message shows twice on rule and asset windows
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2712
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found in pre-UAT of COM-2711 on staging (24 Dec): saving an asset rule the company already has showed "This company already has that rule…" twice for one Save (one request, one refusal).

Every failed action already gets one red message from Compass's shared handler; these windows add a second of their own: Vulnerabilities ▸ Settings asset rules (window, Try again, Remove) and ignore rules (window, Remove), Unmatched's Add as assets and bulk actions, and Inventory's value rules, transient rules and an asset's values card.

**Done when:** each failure on those screens shows its message once, and a test stops a screen adding its own red message on top of the shared one. Independent (no migration, no API change).