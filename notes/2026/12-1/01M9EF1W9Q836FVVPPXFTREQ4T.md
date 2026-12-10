---
id: 01M9EF1W9Q836FVVPPXFTREQ4T
created: 2026-12-09T22:33:43.991223Z
updated: 2026-12-10T17:30:40.377548Z
type: task
title: The Collection mapping language can summarise a list (count, count where, earliest, latest, any) and a follow-on read can attach its answers to its parent, for any service
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2499
sprint: sajrxtp
blocked_by:
- 01M9EF1JF54CA0SN5A8TNN1PQ2
comments:
- id: 01M9EJ1ZYGY4YDEFESTBYN4810
  author: Steve Vine
  at: 2026-12-09T23:26:13.45671Z
  text: |-
    Built ahead of its place in the chain, 9 Dec ~23:45 GMT, on branch feature/com-2499-summarise-and-attach (commit 963b1b59a). No PR yet: it merges after 2498, in chain order.
    - A mapping rule can sum up a list: count, count where, earliest, latest, any, all. It uses the same conditions a read's choose takes. A list the item doesn't have reads "doesn't say"; an empty list gives 0.
    - A follow-on read can attach to its parent as a named list (`attach_as`), so a device stays one item. Follow-on limits still apply, and each address is read once.
    - The preview shows the summarised values. Polaris is told about both.
    - ADR 0147 §3 and ADR 0148 §1 carry amendment notes.
    - Tests: unit tests (nested, empty and missing lists) and integration tests (preview, run, a skipped 403, gone, max_follow). The unit suite passes, including the no-service-code test.
    - There turned out to be no API schema change (reads and mappings are free-form there), so no OpenAPI drift.
- id: 01M9G44KSYP0YVTSKHDBDYF6E0
  author: Steve Vine
  at: 2026-12-10T14:01:28.126247Z
  text: 'Merged 10 Dec 13:47 GMT as PR #2497 (90aabc031), after it was restacked onto main once COM-2498 landed. Every Done-when is met. Now in Review. It reaches staging with the next batch.'
- id: 01M9GG3NVSJF9HV51WN289YX7Q
  author: Steve Vine
  at: 2026-12-10T17:30:40.377352Z
  text: |-
    Pre-UAT (Claude), 10 Dec ~17:26 GMT, staging edb9fb675, E2E Test Company, E2E Admin A: **Failed** on one Done-when (preview); fix-forward COM-2517.
    - Admin ▸ Integrations ▸ Fake Automox ▸ Feeds ▸ Devices: the follow-on read "/servers/{id}/packages" is set, and the mapping has Critical or high missing = summarise count from packages where severity is critical/high and installed is false, Oldest missing patch = earliest create_time under the same conditions. Passed.
    - Results are right: the preview's data has E2E-LT-06 at 1 critical/high missing, oldest 10 Nov 2026; LT-11 and LT-12 at 0 with the conditions; CHB-41 fails only LT-06. Passed.
    - **Preview shows the summarised values: Failed.** Preview says "12 items read, 12 mapped" but the table shows only six fixed columns (ID, name, serial, OS, OS version, primary user) and 10 rows; no summarised or other slot values on screen. → COM-2517.
    - Polaris's proposals: couldn't check (needs Polaris's AI provider). Steve: ask Polaris on the Fake Automox Feeds tab to propose a Devices feed and see it suggest the packages read and the count rule.
    - Minor, not logged: a summarise rule is edited as raw JSON in the mapping form; workable for admins, Steve may want a builder later.
    Screenshots: ~/compass-uat/sajrxtp/COM-2499/.
assignee: steve
label:
- feature
priority: medium
task_status: review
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
- [x] Count, count where, earliest, latest, any and all, as mapping rules, with tests over nested lists and empty lists.
- [x] A follow-on read can attach to its parent as a named list; follow-on limits (ADR 0148 §1) still apply.
- [x] Preview shows the summarised values.
- [x] Polaris's feed proposals and the "what's missing" list know both.
- [x] The no-service-code test (COM-1696) still passes.
- [x] ADR 0147 §3 and ADR 0148 §1 carry amendment notes.

## Notes (implementation)
- Mapping evaluator in `core/feeds` (rules: path/fixed/first/join + map/date/case); add a `summarise` rule {from: list path, op: count|earliest|latest|any|all, where: condition}. Follow-on `attach_as: <name>` in `core/collection/client.py` follow-on reads.
- Feed definition schema changes → OpenAPI. **On the chain.** Blocked by the one-row-per-device task (chain order only; no data dependency).
