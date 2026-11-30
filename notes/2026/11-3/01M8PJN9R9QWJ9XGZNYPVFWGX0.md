---
id: 01M8PJN9R9QWJ9XGZNYPVFWGX0
created: 2026-11-30T15:54:59.721678Z
updated: 2026-11-30T15:55:40.093363Z
type: task
title: Switching a server check off for a company leaves its vulnerabilities as they are, never "Fixed — confirmed by Server agent"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2321
sprint: srsrrbg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent** (how a check's vulnerabilities are closed; no migration or API change expected). Fix forward for COM-2280 / COM-2254, found in the pre-UAT pass on 30 Nov.

## What's wrong
On staging, the custom check CHC-28 ("the cron service is running") was switched off for the E2E Test Company on 30 Nov. Two minutes later, at 14:29, its open vulnerability VUL-89 on srv-rig-ubuntu was closed as **Fixed**, with the timeline line "Fixed — confirmed by Server agent: it no longer sees it". That isn't true: the server still fails the check, and Compass simply stopped asking. COM-2280 said a check switched off "raises and closes nothing". COM-2299 removed the same false "Fixed" line for exclusions.

## What people see after the fix
- **Switched off:** switching a check (built-in or custom) off for a company leaves its open Misconfiguration vulnerabilities **as they are**. They're no longer updated, and each says so on its page: "Not checked since 30 Nov: CHB-22 was switched off for this company by E2E Admin A." Nobody can mistake it for a fix.
- **Switched back on:** at the next read, the vulnerabilities close as Fixed if the server now passes, or carry on if it still fails.
- **Draft:** a check sent back to Draft by an edit behaves the same (paused, not fixed).
- **Exclusions:** excluding one server keeps COM-2299's behaviour (closed, "the server was excluded… by …: reason").
- **VUL-89 on staging:** reopened by this fix (or by a person), since it was closed by mistake.

## Notes (technical)
- `core/server_agent/misconfiguration.py`: when a check isn't judged for a company (switched off, Draft, not in scope), leave its targets out of the report entirely rather than reporting them as "not seen". Closing only happens "where the source looked" (ADR 0129 §3a), so not looking must mean not reporting.
- Add the "not checked since …" note to the vulnerability's page from the check's state (or as a timeline line written once, when it's switched off).
- A one-off repair for already-closed ones: a migration or command that reopens Misconfiguration vulnerabilities closed with "No longer seen by Server agent" whose check was off at the time. On staging that's VUL-89.

**Done when:**
- In CI, switching a failing check off leaves its vulnerability open; switching it on again with the server now passing closes it as Fixed, and with the server still failing keeps it open.
- On staging, VUL-89 is open again with the "not checked" note, while CHC-28 is off.