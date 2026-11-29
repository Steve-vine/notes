---
id: 01M8M10E8HEDED9CW958STMZF4
created: 2026-11-29T16:08:01.553346Z
updated: 2026-11-29T21:16:07.374849Z
type: task
title: 'A failing check that raised no gap says why: "No gap raised: NES.14 isn''t assessed for this company", with a link to assess it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2281
sprint: srsrrbg
comments:
- id: 01M8M9MYB8GPKSP2WXFDQPH8BW
  author: Steve Vine
  at: 2026-11-29T18:39:01.992476Z
  text: |-
    Built: PR #2291, merged to main (goes to staging with the sprint's deploy).

    What people now see
    - On a check's page in Automation ▸ Evidence Collection (built-in and custom checks), a Non-compliant check with Raise a gap on lists, where its gap would be, each control it holds no gap on and why:
      - "No gap raised: NES.14 isn't assessed for this company. Assess it, and the next run raises the gap." "Assess it" opens the control's assessment.
      - "No gap raised: NES.14 is out of scope for this company (the reason given)."
      - "No gap raised: NES.14 has an approved exception until 31 Jan 2027 (RSK-7)."
      A check on several controls shows the gaps it raised on some and the reason for each of the others.
    - In the Evidence Collection list, such a check shows "No gap: control not assessed" (or out of scope, or excepted) under its Non-compliant pill.
    - Polaris gives the same sentences when asked about the check ("why is there no gap for CHB-22?", "what gaps did CHB-22 raise?").
    - When gaps are raised hasn't changed: the reasons come from the same tests that decide whether to raise one.

    Differences from the task
    - The sentence says "for this company" rather than the company's name: the page is already for one company.
    - The task was planned as independent, but the check's read gained these reasons, so it changed the API and went on the chain (no migration).

    What Steve should look at
    - On staging, E2E Test Company: CHB-22 (TLS 1.0 and 1.1 are off), Non-compliant against NES.14, should say "No gap raised: NES.14 isn't assessed for this company…" with the link, and the list should show "No gap: control not assessed" beside it. Assessing NES.14 and running the check should then raise the gap.
- id: 01M8MJMBVXGDP0BR6K6479B5DR
  author: Steve Vine
  at: 2026-11-29T21:16:00.253381Z
  text: |-
    **Passed**, with one small wording defect logged: COM-2300 (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw:
    - CHB-31 "SELinux or AppArmor is enforcing" fails on both Linux test servers, against END.2, which isn't assessed for E2E Test Company. Its page says, where the gap would be: "No gap raised: END.2 isn't assessed for this company. Assess it, and the next run raises the gap." **Assess it** links to END.2's assessment.
    - The All checks list shows "**No gap: control not assessed**" under the Non-compliant pill for every check in that state: CHB-1, 3, 4, 10, 11, 24, 31 and 34. CHB-13 and CHB-22, whose controls are assessed, show their gaps (GAP-248, GAP-247) instead.
    - The new custom check CHC-28 (COM-2254), failing against END.2, says the same on its page.
    - Polaris (through the staging connector, as your account) gives the same sentence when reading CHB-31 and CHC-28.

    Defect: **COM-2300**. On the check's page the line reads "No gap: No gap raised: END.2 isn't assessed…", because the label and the sentence both start with "No gap".

    I didn't assess END.2 to watch the gap appear.

    Screenshots: ~/compass-uat/133/COM-2281/ (chb31-no-gap, list-no-gap-note).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (screen and assistant wording; no change to when gaps are raised). Steve asked on 29 Nov.

## Why
On staging, CHB-22 (TLS 1.0 and 1.1 are off) and CHB-13 (system drives encrypted) are Non-compliant for mpwxautomate, with "Raise a gap: On", yet no gap exists. Gaps are only raised against a control the company has assessed (not unassessed, out of scope or excepted). NES.14 and KMC.6 were Not assessed for the E2E Test Company, and nothing on the check said so. Steve went looking for GAP numbers that didn't exist.

## What people see
- **A Non-compliant check whose gap is held back says why**, on its page in Automation ▸ Evidence Collection, where the gap would be listed:
  - **Not assessed:** "No gap raised: **NES.14** isn't assessed for E2E Test Company. Assess it, and the next run raises the gap." with a link to the control's assessment.
  - **Out of scope:** "No gap raised: NES.14 is out of scope for this company (<the reason given>)."
  - **Excepted:** "No gap raised: NES.14 has an approved exception until <date> (<ref>)."
  - **A check linked to several controls** says which got a gap and which didn't, and why.
- **The Evidence Collection list:** a check in this state shows a small "No gap: control not assessed" note beside its Non-compliant pill, so it can be found without opening each check.
- **Polaris:** "why is there no gap for CHB-22?" or "what gaps did CHB-22 raise?" gives the same reason.

## Notes (technical)
- The gap-raising code already decides "skip: unassessed / out of scope / excepted". Return that reason with the check's read (`posture_get_check` / the check page API) instead of an empty `gaps` list.
- Nothing about when a gap is raised changes.

**Done when:** in CI, a failing check against an unassessed control reports "not assessed" with the control's ref, one against an out-of-scope control its reason, and an excepted one its exception. On staging, a failing server check against an unassessed control shows the message and the link.