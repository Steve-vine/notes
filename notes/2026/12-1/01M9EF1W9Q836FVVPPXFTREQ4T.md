---
id: 01M9EF1W9Q836FVVPPXFTREQ4T
created: 2026-12-09T22:33:43.991223Z
updated: 2026-12-09T22:35:04.508523Z
type: task
title: The Collection mapping language can summarise a list (count, count where, earliest, latest, any) and a follow-on read can attach its answers to its parent, for any service
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2499
sprint: sajrxtp
blocked_by:
- 01M9EF1JF54CA0SN5A8TNN1PQ2
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
ADR 0195 §5, amending ADR 0147 §3 and ADR 0148 §1. Found while reviewing Automox: a device's missing patches are a list (each with a severity and a date). The Devices area wants one item per device, carrying "**3 critical or high missing, oldest from 12 Oct**". Today a mapping can read one value but can't count anything. Software per device (Intune's detected apps, Automox's software) has the same shape.

## What people see
On a feed's mapping, a slot can be filled by **summarising a list** in the item:
- **Count** the entries, or those matching a condition ("severity is critical or high", "installed is false"), using the same conditions a read's choose already takes;
- the **earliest** or **latest** date in the list, optionally where a condition holds;
- **any** or **all** match a condition (yes/no).

A **follow-on read** can be set to **attach to its parent**: its items become a list on the parent item (named, e.g. `packages`) rather than replacing it. The feed keeps one item per device, and the summaries above work on that list.

Both are general, as every Collection capability must be. Polaris knows them and proposes them.

## Done when
- [ ] Count, count where, earliest, latest, any and all, as mapping rules, with tests over nested lists and empty lists.
- [ ] A follow-on read can attach to its parent as a named list; follow-on limits (ADR 0148 §1) still apply.
- [ ] Preview shows the summarised values.
- [ ] Polaris's feed proposals and the "what's missing" list know both.
- [ ] The no-service-code test (COM-1696) still passes.
- [ ] ADR 0147 §3 and ADR 0148 §1 carry amendment notes.

## Notes (implementation)
- Mapping evaluator in `core/feeds` (rules: path/fixed/first/join + map/date/case); add a `summarise` rule {from: list path, op: count|earliest|latest|any|all, where: condition}. Follow-on `attach_as: <name>` in `core/collection/client.py` follow-on reads.
- Feed definition schema changes → OpenAPI. **On the chain.** Blocked by the one-row-per-device task (chain order only; no data dependency).
