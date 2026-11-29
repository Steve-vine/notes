---
id: 01M8K7E2VCJMZJRBNPDB74DZKY
created: 2026-11-29T08:41:05.644366Z
updated: 2026-11-29T18:17:46.185588Z
type: task
title: 'Writing a custom server check by hand: a question, a simple pass rule and a control, saved to the shared check library and tried on real servers before it can be switched on'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2253
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
---
**On the chain** (new tables and API). ADR 0190 (COM-2252), decisions 1–2 and the read-only and secrets calls. After COM-2252.

## What people see
- **Automation ▸ Evidence Collection**: the Server agent group gains **New custom check**, for whoever manages Evidence Collection. A custom check shows a **Custom** pill beside the built-in ones (CHB-n numbering continues).
- **The form:**
  - **Name** and **what it checks** (plain words, shown on results);
  - **Platform:** Windows or Linux;
  - **The question:** an osquery query, with the tables and columns it may use listed beside it;
  - **Pass when** one of:
    - nothing comes back;
    - something comes back;
    - every answer's [column] is / isn't [value];
    - every answer's [column] is at least / at most [number], the number being the per-company threshold, with a default;
  - **What was seen:** up to three columns to show in each server's result;
  - **The control** it's evidence for, picked from the library.
- **Refused as you type, with the reason:**
  - a question that reads a refused table (network fetches, file sending or content scanning, anything switched off on the agent);
  - a question that would bring back secret material, e.g. "private keys can't be read by a check";
  - anything that isn't a single read.
- **Try it:** pick up to five reporting servers. They answer at their next check-in, within five minutes, as with Read now. The trial shows each server's answer exactly as it would be stored, with the verdict the rule gives it. Nothing from a trial becomes evidence.
- **States:** a check is a **Draft** until it has been tried at least once and saved. It can then be switched on for companies (COM-2254). Editing the question or the rule takes it back to Draft for every company, saying so.
- **History:** every change is in the check's history and the activity log.

## Notes (technical)
- **The question:** parse it with the same SQL parser Compass uses elsewhere, never string checks:
  - a single SELECT;
  - tables checked against a per-platform allow-list taken from osquery 5.24.1's schema;
  - refused: curl, curl_certificate, carves, yara, the file content tables, and the Windows credential and protected-registry paths.
- **Sent to servers** through the existing distributed-read path as a named question (ADR 0187 §5), never ad hoc.
- **Size limits:** answers are capped in rows and characters. Only the rule's column and the "what was seen" columns are kept.

**Done when:** in CI:
- a check is saved, tried and its trial answers come back;
- a refused table or secret column is refused with its reason;
- editing takes the check back to Draft.

On staging, a hand-written Linux check ("the cron service is running") is tried on srv-rig-ubuntu and shows its answer.