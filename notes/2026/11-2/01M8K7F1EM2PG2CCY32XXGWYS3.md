---
id: 01M8K7F1EM2PG2CCY32XXGWYS3
created: 2026-11-29T08:41:36.980548Z
updated: 2026-11-29T20:17:26.86413Z
type: task
title: Polaris drafts custom server checks from plain words ("check the Veeam agent service is running on our Windows servers"), tries them on servers and explains the answers; a person saves and switches them on
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2255
sprint: srsrrbg
comments:
- id: 01M8MF93VWCSYJSX4W40KC587E
  author: Steve Vine
  at: 2026-11-29T20:17:25.884615Z
  text: |-
    Built: PR #2300, merged to main (goes to staging with the sprint's deploy).

    What people now see:
    - New custom check (Evidence Collection ▸ Server agent) opens with "Describe it to Polaris" first and "Write it yourself" second. The person says what to check in their own words (and, if they like, Windows or Linux); Polaris drafts the whole form — name, what it checks, platform, the osquery question, the rule and number, the "what was seen" columns, the control and a severity — and it opens in the form to read, change and save. Nothing is saved until the person saves it.
    - Polaris checks its question the same way the form does as it works. If a draft's question is refused, Polaris gets the reasons back and corrects it. Asked for something a check can't read (e.g. "read the private key"), it says why and drafts nothing.
    - The control comes from the library and is never made up. If none fits, the draft says so and leaves it empty. When a built-in check already covers what was asked, the draft says which.
    - In chat (Copilot / the connector, Posture area), Polaris can:
      - list custom checks and, for a company, each one's results, alongside the built-in server checks, so it can spot a repeat;
      - read one: its question, the latest trial answers, its history and each server's result;
      - draft one: a link that opens it unsaved;
      - try a draft or a check on up to five servers the person names, then explain the answers.
    - A draft that was tried before saving keeps its trial, so once saved as it stands it can be marked Saved for companies straight away.
    - When Polaris proposes a change to an existing check, it opens on that check's page as an edit listing each change (before → after). Nothing changes until the person saves.
    - Polaris can't save a check, save over a person's changes, or switch a check on: there's no tool for any of those.
    - What servers answer is passed to Polaris as data, never as instructions.

    Differences from the task:
    - Polaris can try a draft before anyone saves it (rather than only a saved Draft check). This needed one small database change.
    - The tool count is for the Posture area, where Evidence Collection's tools live. It goes from 93 to 97, under Copilot Studio's 128.

    For Steve on staging:
    - Through the connector, ask "check the cron service is running on our Linux servers". Polaris should draft the check and give you a link. Ask it to try the draft on srv-rig-ubuntu and srv-rig-rocky, and it should explain the answers once they come back. Open the link and save it; the trial comes with it.
    - On screen, "Describe it to Polaris" needs Polaris's AI provider switched on in Admin; without it, use Write it yourself.
assignee: steve
label:
- feature
priority: high
task_status: review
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