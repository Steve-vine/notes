---
id: 01MAMEFXEVZ0W6T20B40MQ2CYY
created: 2026-12-24T16:35:03.771545Z
updated: 2026-12-24T17:17:09.533227Z
type: task
title: Polaris can choose the endpoint baseline and run the inferred-findings preview
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2716
sprint: shmmcvn
comments:
- id: 01MAMGX00XK7YXJM18XW0K2RG0
  author: Steve Vine
  at: 2026-12-24T17:17:09.533076Z
  text: |-
    Merged 24 Dec (#2702, 86e0bbecb). On staging next.

    New Polaris tools, all in the Vulnerabilities area (65 tools now, under 128):
    - **Show the endpoint baseline:** the seven workstation checks, what each tests, what a failing device is raised as and how serious, and which are chosen.
    - **Set the endpoint baseline:** always asks first, needs the same right as the screen, and leaves the other settings as they were. An unknown check is refused, with the valid choices named.
    - **Start the inferred-findings preview:** gives back a preview already running rather than starting another.
    - **Read the inferred-findings preview:** progress while it runs ("500 of 11,024 advisories judged"); when done, totals by Confirmed, Known exploited and Possible, split by workstations and servers, with example products and advisories. It never switches inference on: only a person can, on screen.

    Small API additions: the preview now counts findings by kind of machine, and each baseline choice says what its check tests. Both are additive, and the Settings screen is unchanged.

    Tests: a new integration file against real Postgres, plus the inference tests updated.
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