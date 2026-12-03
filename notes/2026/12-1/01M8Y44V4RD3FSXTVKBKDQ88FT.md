---
id: 01M8Y44V4RD3FSXTVKBKDQ88FT
created: 2026-12-03T14:15:15.864284Z
updated: 2026-12-03T14:15:38.020835Z
type: task
title: 'PROPOSED: the Security Dashboard can show all companies at once: one row per company you can see, worst first, with the same headline figures, each company opening its own dashboard'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2415
sprint: sy55wsa
assignee: steve
label:
- feature
priority: low
task_status: backlog
---
**Proposed: Steve to decide** whether it's in sprint 137 or later. It would be **on the chain** (a new cross-company API). Stacks on COM-2414. Raised while planning on 3 Dec. Mock-up: https://claude.ai/artifact/2NBMf8HvVJDY9bbxbtWzVG (idea 7, the "All companies" board).

## Why
Today everything in Compass is one company at a time. Someone looking after security for the whole group has to switch companies to find the one in trouble.

## What people see
- A **This company / All companies** switch in the Security Dashboard's header.
- **All companies:** a table with a row per company the person can see. Its columns are Needs attention, Open P1 / P2 incidents, Notifications due, Critical & high open, Vulnerabilities overdue, Secrets overdue or expired, and Known exploited affecting us.
- Sorted by **Needs attention** (the most first). Every column can be sorted, and bad numbers are tinted red or amber.
- A company's name opens its own Security Dashboard and sets the top-bar company to it.
- A column shows only for an area the person can see.

## Notes (technical)
- A first cross-company endpoint, so it needs an ADR note: which companies a person "can see" (their company access). It must stay cheap with 10+ companies: one grouped query per area, never one call per company.
- Reuses the per-area counts from COM-2410 and the attention rules from COM-2411.

**Done when:** on staging, an admin with access to E2E Test Company and at least one other sees both rows. The numbers match each company's own dashboard, and clicking a company opens its dashboard with the top bar switched. The Browser smoke is green.