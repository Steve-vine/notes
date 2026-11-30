---
id: 01M8PKGRBAZ4EHT2WMBB7T223K
created: 2026-11-30T16:09:59.402638Z
updated: 2026-11-30T20:14:46.836988Z
type: task
title: A custom server check can be deleted if it has never been switched on, or archived (with a reason) if it has, keeping its evidence
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2323
sprint: sx39tkg
comments:
- id: 01M8PP8795YJAE7SNZ9Q5R4F82
  author: Steve Vine
  at: 2026-11-30T16:57:45.509495Z
  text: |-
    Built: PR #2334 (migration 0983_server_check_archive), stacked on COM-2324.

    What people now see:
    - Delete shows only on a check never switched on anywhere. It asks once ("Delete CHC-12 for good? It's never been used, so nothing else goes with it."), then the check goes with its trials. The activity log keeps who and when.
    - Archive shows on a check that has been switched on. It asks for a reason, in the same look as archiving evidence, and names any companies that still have it on, saying archiving switches it off for them too. Switching off goes through the same path as the panel, so vulnerabilities read "Not checked since …" (COM-2321).
    - An archived check is off everywhere, never asked of a server, can't be switched on, edited or tried, and is out of the list. Its results and evidence stay and still name it.
    - Show archived lists archived checks with the reason, who and when. Restore brings one back, Off for every company.
    - Polaris can't delete, archive or restore.
    - A CHC number is never reused, even after the newest check is deleted.

    "Ever switched on" means any of: on now for a company; a result recorded for it; evidence filed from it; a server's answer kept; or the activity log showing it switched on.

    Judgement calls:
    - A company that had it switched on still sees an archived check in its All checks list, shown Off, so its evidence and history stay named. Switching it on there says to restore it first.
    - A check archived while still a Draft comes back as a Draft when restored (its current version was never tried). One archived while Saved comes back Saved.

    ADR 0191 amended.
- id: 01M8Q1GMV2E35VKAJ0C3GM8EP9
  author: Steve Vine
  at: 2026-11-30T20:14:35.874392Z
  text: |-
    Pre-UAT: Passed, with one display defect logged as COM-2325 (staging ed8bc253f, E2E Admin A, E2E Test Company).
    - "E2E pre-UAT 30 Nov delete me" (CHC-31), left a Draft: its page offered Delete, not Archive; Delete asked once ("Delete CHC-31 for good? It's never been used…") and it was gone from the list.
    - "E2E pre-UAT 30 Nov archive me" (CHC-32): tried on srv-rig-ubuntu, saved, switched on for E2E Test Company. After reopening, its page offered Archive, not Delete.
    - Archive asks for a reason (button disabled until given) and says "It's switched on for E2E Test Company: archiving switches it off for that company too."
    - After archiving it's off the list; Show archived lists it with "Archived 30 Nov 2026 by E2E Admin A: <reason>". Restore brought it back as Saved and OFF. Archived again ("pre-UAT clean-up"), and that window rightly left out the switched-on sentence.
    Defect (COM-2325): right after switching a never-used check on and saving, its page still said Delete until reopened. Fixed in PR #2336.
    Screenshots: ~/compass-uat/sprint-135/COM-2323/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (archiving needs a migration and new API actions). Steve, 30 Nov: there's no way to get rid of a custom server check (Evidence Collection ▸ Server agent). Today it can only be switched off company by company, and it stays in the list for good.

## What people see
Whoever can write custom checks (manages Evidence Collection) sees, on the check's page:

- **Delete**, on a check that has **never been switched on** for any company. That includes every Draft, and a Saved check nobody has used.
  - It asks once ("Delete CHC-12 for good? It's never been used, so nothing else goes with it."), then the check is gone.
  - Its trial runs go with it.
  - The activity log keeps a line saying who deleted it and when.
- **Archive**, on a check that **has been switched on** somewhere. It has results and evidence, so it can't simply vanish.
  - It asks for a reason, as archiving a piece of evidence does (COM-1738).
  - If any company still has it switched on, the window names them and says archiving switches it off for them too.
  - Once archived:
    - it isn't asked of any server again;
    - it leaves the Server agent list;
    - it can't be switched on.
  - Its **results and evidence stay** where they are, still naming the check (CHC number and name), so an auditor sees what collected them.
  - **Show archived** on the Server agent list brings archived checks back into view, marked Archived, with the reason, who and when.
  - **Restore** on an archived check brings it back as Saved and switched off everywhere, ready to switch on again.
- A deleted or archived check's CHC number is never given to another check.
- Polaris can't delete or archive a check (as it never switches one on, ADR 0191).
- ADR 0191 gets an amendment saying so.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- A new Draft custom check can be deleted and is gone from the list.
- A check switched on for E2E Test Company offers Archive, not Delete. Archiving it asks for a reason and names the company it's on for.
- After archiving, it's off the list and no longer asked; its evidence is still there and names it.
- Show archived lists it with the reason. Restore brings it back as Saved and Off.