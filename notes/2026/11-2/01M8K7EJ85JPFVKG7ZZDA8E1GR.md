---
id: 01M8K7EJ85JPFVKG7ZZDA8E1GR
created: 2026-11-29T08:41:21.413815Z
updated: 2026-11-29T21:16:41.015313Z
type: task
title: 'Switching a custom server check on for a company: which servers it applies to, its threshold, and each server''s result as evidence on the control, with a gap when one fails'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2254
sprint: srsrrbg
comments:
- id: 01M8MDZJE5QYT5NVKJH2EEPZBK
  author: Steve Vine
  at: 2026-11-29T19:54:44.549639Z
  text: |-
    Built: PR #2297, merged to main (goes to staging with the sprint's deploy).

    What people now see:
    - A saved custom server check now appears in each company's All checks on Evidence Collection (Custom, with its CHC number), Off until a person switches it on. A Draft can't be switched on.
    - On the check's page (Server agent tab ▸ the check) a "For <company>" panel: On/Off, Applies to — every Windows/Linux server (default), the servers behind chosen business services (worked out through Inventory each time it's asked), or servers picked by name — with how many that is now ("1 Linux server picked by name"), and the company's own number where the rule compares with one. Save there runs it at once.
    - Switched on, it's asked with each in-scope server's six-hourly read and on Read now, never on its own schedule. Each answer is judged straight away and kept as the check says.
    - Each server's result is on its asset's Configuration card beside the built-in checks (Pass / Fail / Couldn't tell plus what was seen, e.g. "active_state: failed, id: cron.service") and on the check's page server by server. A server that hasn't answered reads Couldn't tell; an answer to an earlier version is marked so; a server moved out of scope drops out.
    - Like built-in checks: its result is evidence on its control, it fails if any server fails (naming them), a failure raises a gap, and workflows can override the evidence. The Checked / Excluded switch works for it, with a reason, and a failing server raises a Misconfiguration vulnerability at the severity the check's author gave.
    - Editing the check back to Draft pauses it for every company ("Paused" until saved again). Switching off stops asking; results and evidence stay.
    - Polaris has no way to switch one on.

    Differences from the task: the per-company settings live on the check's own page rather than inside the Evidence Collection Settings tab (the All checks Enabled switch also works, applying it to every server). The answer is judged when the server answers, with the company's number at that moment; changing the number takes effect at each server's next read.

    For Steve on staging: open the cron check from COM-2253, in E2E Test Company switch it on, Applies to "Servers picked by name" = srv-rig-ubuntu, Save; press Read now on the server agent; within a few minutes srv-rig-ubuntu's Configuration card shows the cron check as Pass, and the check's evidence shows on its control.
- id: 01M8MJNA3ARF03Y8GGSX0A838N
  author: Steve Vine
  at: 2026-11-29T21:16:31.210011Z
  text: |-
    **Passed**, with three smaller defects logged: COM-2296, COM-2297, COM-2298 (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw, with CHC-28 "the cron service is running" from COM-2253:
    - The check's page has a **For E2E Test Company** panel: On/Off, Applies to (Every Linux server / Behind business services / Servers picked by name), and how many servers that is.
    - Switched it **On**, chose **Servers picked by name** = srv-rig-ubuntu, and pressed Save. The panel then read "Applies now to 1 Linux server picked by name". Its results table dropped srv-rig-rocky and showed srv-rig-ubuntu as "Couldn't tell · It hasn't answered yet".
    - Pressed **Read now** on the server agent. After the read (21:08):
      - srv-rig-ubuntu's Configuration card (AST-69) has a row "**CHC-28 · E2E pre-UAT 133: the cron service is running · Fail · Nothing came back · Checked**", beside the built-in checks.
      - The check's evidence page reads Non-compliant, "1 of 1 servers fail", listing srv-rig-ubuntu. srv-rig-rocky wasn't asked. It says "No gap raised: END.2 isn't assessed for this company" (COM-2281's message), so no gap was raised. That's right, since END.2 isn't assessed.
      - END.2's Evidence tab shows CHC-28's evidence as Non-compliant, "1 of 1 servers fail".
      - A Low **Misconfiguration vulnerability VUL-89** was raised for srv-rig-ubuntu.
    - Fail rather than the Done when's Pass is expected here: the container has no systemd, so there's no cron service to report.
    - Couldn't confirm from Polaris's side that it can't switch a check on: my connector session doesn't list the new custom-check tools at all (see COM-2255).

    Defects:
    - **COM-2296** (medium): VUL-89's title is "**srv-rig-ubuntu: Nothing came back**". It doesn't say which check or what's wrong. It should name the check.
    - **COM-2297** (low): on END.2's Evidence tab, CHC-28's card carries a **Built-in** pill; everywhere else it's Custom.
    - **COM-2298** (low): after pressing Save on the Draft (COM-2253), the company panel still said "A Draft can't be switched on" with the switch greyed out, until I reloaded the page.

    Also noticed, not logged: switching it on for the company didn't appear in the check's own History (only "created" and "Draft → Saved").

    Left as it is: CHC-28 is On for E2E Test Company, scoped to srv-rig-ubuntu.

    Screenshots: ~/compass-uat/133/COM-2254/ (draft-saved, switch-on-before-save, ubuntu-config-card-custom, chc28-evidence-page, end2-evidence-chc28-built-in-label).
assignee: steve
label:
- feature
priority: high
task_status: review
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