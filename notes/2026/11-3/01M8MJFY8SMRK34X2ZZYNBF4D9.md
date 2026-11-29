---
id: 01M8MJFY8SMRK34X2ZZYNBF4D9
created: 2026-11-29T21:13:35.257768Z
updated: 2026-11-29T21:28:27.144805Z
type: task
title: A custom server check reads "Custom" on a control's Evidence tab, not "Built-in"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2297
sprint: srsrrbg
assignee: steve
label:
- bug
priority: low
task_status: active
---
**Independent** (screen only). Fix forward for COM-2254. Found in the pre-UAT pass on 29 Nov.

## What went wrong
On END.2's Evidence tab (Controls ▸ END.2 ▸ Evidence, E2E Test Company), under Automated Collection, the card for the custom server check **CHC-28 "E2E pre-UAT 133: the cron service is running"** carries a **Built-in** pill. Everywhere else it's marked Custom: its own page, the Server agent tab and All checks.

## After the fix
- A custom server check's card on a control's Evidence tab carries **Custom**, as on its own page.
- Built-in checks still read Built-in, and other custom checks (collected evidence) are unchanged.

**Done when:** on staging, END.2's Evidence tab shows CHC-28 with a Custom pill.

Screenshot: ~/compass-uat/133/COM-2254/end2-evidence-chc28-built-in-label.png