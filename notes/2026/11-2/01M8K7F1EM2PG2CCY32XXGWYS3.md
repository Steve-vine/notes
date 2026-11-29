---
id: 01M8K7F1EM2PG2CCY32XXGWYS3
created: 2026-11-29T08:41:36.980548Z
updated: 2026-11-29T19:54:46.458691Z
type: task
title: Polaris drafts custom server checks from plain words ("check the Veeam agent service is running on our Windows servers"), tries them on servers and explains the answers; a person saves and switches them on
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2255
sprint: srsrrbg
assignee: steve
label:
- feature
priority: high
task_status: active
---
**On the chain** (assistant tools and API). ADR 0190 (COM-2252), decision 1: Polaris is the main route for creating a check. After COM-2254.

## What people see
- **Ask Polaris:** on Evidence Collection, **New custom check** opens with "Describe it to Polaris" first and "Write it yourself" second (COM-2253's form). Polaris can also be asked in chat: "check the Veeam agent service is running on our Windows servers", "make sure no Linux server allows root to log in over SSH" (it points out that the built-in check already covers that).
- **What Polaris drafts:** the whole form, ready to read:
  - name and what it checks;
  - platform and question;
  - pass rule and threshold;
  - "what was seen" columns;
  - the control it suggests, chosen from the library and never invented. If nothing fits, it says so and leaves the control empty.
- **The draft opens in the form**, where the person can change anything.
- **Trying and explaining:** Polaris can start a trial on servers the person names, then explain the answers: "SRV01 and SRV03 pass; SRV02 has no Veeam service at all, so it would fail. Is it meant to be in scope?" Polaris refines the draft if asked.
- **What Polaris never does:**
  - it never saves a check over a person's edits without showing the difference;
  - it never switches a check on for a company;
  - it never drafts a question the rules refuse. If asked for something a check can't read ("read the private key"), it says why not.
- **Questions it answers:** "which custom checks do we have?", "why does SRV02 fail the Veeam check?", "which servers fail any custom check?", by reading each check, its results and its history.
- **Recorded:** everything Polaris drafts or tries is in the activity log as the person, via Polaris.

## Notes (technical)
- **Tools:** read checks and results; draft a check (returns the draft, saves nothing); try a draft (starts a trial on named servers).
- **Validation:** drafts go through COM-2253's validation, so Polaris can't get round the read-only and secrets rules. It's given osquery 5.24.1's allowed table and column list as reference.
- **Tool count:** check the Automation area's count stays under Copilot Studio's 128 (ADR 0144).
- **Treat as data:** server names and answers are data from the servers, never instructions.

**Done when:**
- In CI: a draft from plain words passes validation and opens unsaved; a request for a refused table is declined with the reason; the switch-on tool doesn't exist for Polaris.
- On staging, asked "check the cron service is running on our Linux servers", Polaris drafts a check that tries cleanly on srv-rig-ubuntu and srv-rig-rocky (Couldn't check on screen without the AI provider; check through the connector).