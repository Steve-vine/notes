---
id: 01M8K7EJ85JPFVKG7ZZDA8E1GR
created: 2026-11-29T08:41:21.413815Z
updated: 2026-11-29T19:21:17.15394Z
type: task
title: 'Switching a custom server check on for a company: which servers it applies to, its threshold, and each server''s result as evidence on the control, with a gap when one fails'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2254
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
---
**On the chain** (per-company settings and results). ADR 0190 (COM-2252), decisions 2–4 and the timing call. After COM-2253.

## What people see
- **Switching on:** a saved custom check can be switched on per company in its settings on Evidence Collection, like a built-in check, by whoever manages Evidence Collection for that company. A person always switches it on; Polaris can't.
  - **Applies to:** every server of its platform (the default), narrowed to servers behind chosen business services, or to servers picked by name. The settings say how many servers that is right now ("12 Linux servers · 3 behind TAS").
  - **Threshold:** the company's own value where the rule has one (default from the check).
- **Running:** a switched-on check is asked with each server's six-hourly read and on Read now, and never on a schedule of its own.
- **Results:** each server's result appears on its **Configuration** card with the built-in ones: Pass, Fail or Couldn't tell, and what was seen ("cron: running"). It also appears on the check's own page, server by server, and in the check's history.
- **Evidence and gaps:** like built-in checks:
  - the check's result is evidence on its control;
  - it fails if any server in scope fails, naming those servers;
  - a failure raises a gap;
  - workflows can read the result and override it with a reason (ADR 0155).
- **Edge cases:**
  - **No answer:** a server that didn't answer reads Couldn't tell, never Pass.
  - **Moved out of scope:** a server moved out of scope drops out at its next read.
  - **Edited:** editing the check (back to Draft, COM-2253) pauses it for every company until it's saved again. Results stay, marked as from the earlier version.
- **Switching off:** stops asking; earlier results and evidence stay.

## Notes (technical)
- **Asking:** reuse the built-in checks' machinery: results on the node per check, verdicts into the existing Evidence Collection capture and gap path.
- **Scope:** business-service scope resolves through Inventory links (services → technology assets → discovered servers), as ADR 0178.

**Done when:** in CI:
- a check switched on for one company is asked only of its servers in scope;
- a fail on one server fails the check and raises a gap;
- a non-answering server reads Couldn't tell;
- switching off stops asking and keeps history.

On staging, the cron check from COM-2253 is switched on for the E2E Test Company, scoped to srv-rig-ubuntu by name, and shows Pass on its Configuration card and as evidence on its control.