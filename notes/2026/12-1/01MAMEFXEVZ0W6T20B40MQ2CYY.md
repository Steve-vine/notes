---
id: 01MAMEFXEVZ0W6T20B40MQ2CYY
created: 2026-12-24T16:35:03.771545Z
updated: 2026-12-24T16:37:16.767457Z
type: task
title: Polaris can choose the endpoint baseline and run the inferred-findings preview
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2716
sprint: shmmcvn
assignee: steve
priority: medium
task_status: active
---
Found 24 Dec while planning production setup steps 5 and 8. Both live only on Vulnerabilities ▸ Settings: choosing the endpoint baseline (which source's answers set the baseline for endpoints) and running the inferred-findings preview (what inference would add before it is switched on). Polaris can't read or do either, so a person setting up through Polaris has to switch to the screen.

**Done when:**
- Polaris lists the endpoint baseline choices with what each covers, and shows the current one. It sets one only after the person agrees, with the same right as the screen.
- Polaris starts the inferred-findings preview, reads its result when ready (by asset kind and confidence, with examples), and never switches inference on. That stays a person's choice on screen.
- The tools sit in the Vulnerabilities area. If the area would go over 128 tools, it is split as ADR 0144 allows (in step with the Inventory split task).
- Tested against real Postgres.