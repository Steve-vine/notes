---
id: 01M8PJN9R9QWJ9XGZNYPVFWGX0
created: 2026-11-30T15:54:59.721678Z
updated: 2026-11-30T16:56:35.522565Z
type: task
title: Switching a server check off for a company leaves its vulnerabilities as they are, never "Fixed — confirmed by Server agent"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2321
sprint: srsrrbg
comments:
- id: 01M8PMR2A98F82E39A73J2M17K
  author: Steve Vine
  at: 2026-11-30T16:31:27.561048Z
  text: |-
    Built: PR #2326, merged to main (goes to staging with the next deploy).

    What people see:
    - Switching a server check off for a company (built-in or custom) leaves its open Misconfiguration vulnerabilities as they are. Each gets one line on its timeline: "Not checked since 30 Nov 2026: CHC-28 was switched off for this company by <person>."
    - A custom check sent back to Draft by an edit behaves the same way: "… CHC-28 went back to Draft after a change by <person>." A check that no longer applies to a server (outside its chosen servers) leaves that server's vulnerability as it is too, with a line saying so.
    - Switched back on: "Checked again: CHC-28 is checking this server again." At that read the vulnerability closes as Fixed if the server now passes, and stays open if it still fails.
    - Excluding one server works as before (closed, with who excluded it and why).
    - Repair: a vulnerability that was closed as "No longer seen by Server agent" while its check was off or in Draft is reopened at the next read, as long as the check is still off. Its timeline says "Reopened: it was closed when CHC-28 was switched off for this company, not because it was fixed." No one has to do anything for this.
    - A custom check with no severity still checks its servers. It raises nothing new, and anything it raised before closes once the server passes.

    What to look at on staging, after the deploy and the next read (Read now on the Server agent connection will do):
    - VUL-89 (srv-rig-ubuntu, CHC-28) reopens, with the "Reopened" line and then "Not checked since …: CHC-28 was switched off for this company by …", while CHC-28 stays off for E2E Test Company.
    - Switch CHC-28 back on: VUL-89 stays open while cron is still down, and gets the "Checked again" line.
- id: 01M8PP62Y231MKDPMQ2FAAJ004
  author: Steve Vine
  at: 2026-11-30T16:56:35.522178Z
  text: |-
    **Pre-UAT: Passed** (staging 641925079, 30 Nov ~16:55, E2E Test Company)

    **Steps:** deployed, then pressed Read now on all three servers. CHC-28 ("the cron service is running") is still switched off for the company; it was switched off at about 14:27.

    **Seen on VUL-89** (srv-rig-ubuntu):
    - It's **Open** again. Its reason reads "it was closed when CHC-28 was switched off for this company, not because it was fixed."
    - The timeline keeps the old "Fixed — confirmed by Server agent" line (14:29) and adds two at 16:55:
      - "Reopened: it was closed when CHC-28 was switched off for this company, not because it was fixed."
      - "Not checked since 30 Nov 2026: CHC-28 was switched off for this company by Steve Vine."
    - Its sighting no longer says "no longer seen".

    **Worth knowing:**
    - VUL-89 keeps its old title, which names the server ("srv-rig-ubuntu: E2E pre-UAT 133: …"). Compass now leaves a switched-off check's vulnerabilities alone, title included. It takes the new title ("The cron service isn't running (CHC-28)") the first read after CHC-28 is switched back on.
    - The task's "Reopened by Compass:" wording comes out as "Reopened:", from the reopen used everywhere else. The timeline already shows Compass as the one who did it.
assignee: steve
label:
- bug
priority: medium
task_status: review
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