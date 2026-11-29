---
id: 01M8K7E2VCJMZJRBNPDB74DZKY
created: 2026-11-29T08:41:05.644366Z
updated: 2026-11-29T21:16:22.607845Z
type: task
title: 'Writing a custom server check by hand: a question, a simple pass rule and a control, saved to the shared check library and tried on real servers before it can be switched on'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2253
sprint: srsrrbg
comments:
- id: 01M8MC2863X9ACYFDZF509MVQQ
  author: Steve Vine
  at: 2026-11-29T19:21:15.203704Z
  text: |-
    Built: PR #2293, merged to main (goes to staging with the sprint's deploy).

    What people now see:
    - Automation ▸ Evidence Collection has a new Server agent tab listing the custom server checks, each marked Custom with its CHC number and Draft or Saved. Whoever manages Evidence Collection gets New custom check.
    - The form: name, what it checks, Windows or Linux, the osquery question (with the tables it may read listed beside it, searchable), when it passes (nothing back / something back / every answer's column is, isn't, is at least, is at most), up to three "what was seen" columns, the control from the library, and the severity of the vulnerability a failing server will raise (used by COM-2254).
    - The question is checked as you type, and refused with the reason: anything but one SELECT; network, file-sending and content-scanning tables; tables that can bring back secrets (environment variables, shell history, key rings); event tables the agent doesn't collect; a table from the other platform. The registry and augeas can be read only by naming the keys or files, and never the SAM, LSA secrets, a stored sign-in password, shadow passwords or private keys.
    - Try it: pick up to five reporting servers in the current company. They're asked at their next check-in alongside their own questions. Each answer is shown exactly as it would be kept, with Pass / Fail / Couldn't tell / Didn't answer. Nothing from a trial becomes evidence.
    - A check is a Draft until a trial of its current version has come back and someone presses Save. Changing its question, rule or shown columns takes it back to Draft (the edit form warns first); its name, wording, control and severity don't. Every change is in the check's History and Activity.

    Differences from the task:
    - CHC numbering (not CHB), as asked. Because the check is shared, its number comes after every company's own CHC numbers, and later company checks number after it, so one CHC never names two checks.
    - "The SQL parser Compass uses" is SQLite itself (osquery's own dialect): the question is prepared against an empty copy of osquery 5.24.1's tables, taken from osquery's published schema.
    - A rule about "every answer" fails when nothing comes back (otherwise a missing service would pass).

    For Steve on staging: write "The cron service is running" for Linux (SELECT id, active_state FROM systemd_units WHERE id = 'cron.service', passes when active_state is 'active'), try it on srv-rig-ubuntu, and within five minutes see its answer and Pass; then Save. Also try a refused one, e.g. SELECT * FROM curl.
- id: 01M8MJN1PFES4NP3D5AY7PP0ZH
  author: Steve Vine
  at: 2026-11-29T21:16:22.607598Z
  text: |-
    **Failed**: one defect logged, COM-2295 (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - Automation ▸ Evidence Collection has a **Server agent** tab ("0 custom server checks" at first) with **New custom check**. The form opens with "Describe it to Polaris" first and "Write it yourself" second.
    - **Refused as you type:**
      - `SELECT * FROM curl …` → "curl fetches from the network: a check only reads what's on the server".
      - `SELECT pid, key, value FROM process_envs` → "process_envs can bring back secrets: programs keep passwords and keys in their environment".
      - Save as draft stays greyed out while a question is refused or a required field is empty.
    - **Wrote the cron check by hand:** name "E2E pre-UAT 133: the cron service is running", Linux, `SELECT id, active_state FROM systemd_units WHERE id = 'cron.service'`, passes when every answer's active_state is 'active', what was seen: id, control END.2, severity Low. The tables list sits beside the question and is searchable. The column pickers offered the question's own columns.
    - **Save as draft** made **CHC-28**, marked Custom and Draft: "Try it on a server, then save it…".
    - **Try it** on srv-rig-ubuntu and srv-rig-rocky: both read "Waiting for its next check-in", then within a minute **Fail · Nothing came back · 0 rows**. That's expected: the test containers have no systemd, so there's no cron unit to find.
    - **Save** after the trial: Draft → Saved, recorded in the check's History with who and when.
    - **Edit:** changing the question shows "Changing its question, its rule or what was seen takes it back to Draft for every company until it's tried and saved again…". I cancelled, to keep it switched on for COM-2254.

    Defect: **COM-2295**. `SELECT name, env_variables FROM docker_containers` is **accepted** ("Its answers have the columns name, env_variables"). That column carries each container's environment, where passwords and keys usually live. process_envs is refused for exactly that reason. A check saved with it would collect secrets from every Docker host.

    Screenshots: ~/compass-uat/133/COM-2253/ (refused-curl, env-variables-accepted, form-filled, draft-saved, trial-answers, edit-warns-draft).
assignee: steve
label:
- feature
priority: high
task_status: review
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