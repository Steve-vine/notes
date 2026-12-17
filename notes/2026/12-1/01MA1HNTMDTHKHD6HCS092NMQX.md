---
id: 01MA1HNTMDTHKHD6HCS092NMQX
created: 2026-12-17T08:25:09.005139Z
updated: 2026-12-17T19:15:11.042046Z
type: task
title: Validation names the person behind a PIM role change, and the reason they gave, instead of "MS-PIM"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2594
sprint: s7jttha
comments:
- id: 01MA2J9S3VFAYMPA0C3YG0FTJ3
  author: Steve Vine
  at: 2026-12-17T17:55:17.243518Z
  text: |-
    Built and merged: PR #2585.

    - A role change made through PIM now names the person behind it, whether they activated it, assigned it, or it ended on its own, with the reason and ticket they gave. It carries a "Through PIM" badge.
    - When Compass can't name the person it says why: still looking, no matching record in Entra's log, or too old (Entra keeps 30 days).
    - Changes already waiting are filled in at the next directory sync if they are under 30 days old.
    - Polaris gives the same answer, and you can find a change by the person's name.

    To check on staging: the activity names come from Microsoft's published list and a public sample of real log entries. That sample had no expiry, deactivation or ticket entries, so those need confirming against the real tenant's log.

    Not switched on: trusted accounts (ADR 0180) don't apply to the person behind a PIM change, so a trusted person's admin role changes still wait for a decision. Steve to say if he wants that.
- id: 01MA2PW2J2J25H9WMF8YQ1YRP2
  author: Steve Vine
  at: 2026-12-17T19:15:11.041858Z
  text: |-
    Pre-UAT on staging (39a49677d), 17 Dec, as E2E Admin A, on Access Control ▸ Validation ▸ Unrequested changes.

    PASSED on real PIM changes: an activation names the person and their reason; an assignment names who made it; a role ended early names who ended it; one that ran out reads "Ended on its own". December's PIM changes now show an answer; older ones say that Entra keeps its log for 30 days.

    FAILED, one case: the Resdiary role's end read "Ended by Azure AD PIM" when it had simply run out. Fixed in COM-2605, to be checked once that is on staging.

    WORTH KNOWING: two changes from 20 November read "no matching PIM record". The old matching had tied both to the same log entry, so Compass leaves them unnamed rather than guess.

    COULDN'T CHECK: a change with a ticket number, as none has been recorded on staging; and Polaris's answer, which needs the AI provider. Steve, ask "who activated a directory role this week?"

    Screenshots: ~/compass-uat/sprint-142/COM-2594/
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**On the chain** (migration + API). Raised by Steve on production, 17 Dec 2026, from HubSpot gaining Cloud Application Administrator for 17 minutes on 9 Dec.

## What's wrong
When someone gains or loses a directory role through PIM, Validation says **Changed by: MS-PIM, service**. That is the service that carried it out, not who asked for it. The person validating can't judge the change without searching PIM's audit history in Entra. Nearly every role change waiting on production on 17 Dec reads this way.

## What people see after the fix
On a role change made through PIM, **Changed by** names the person and how it came about:
- **Activated by** the holder: they were eligible and switched the role on
- **Assigned by** an admin: someone gave them the role for a limited time
- **Ended by** a person: it was switched off or removed early
- **Ended on its own**: the time ran out, so there is nobody to name

With it:
- **Reason**: what the person typed in PIM, or "None given".
- **Ticket**: the ticket number, if PIM was given one.
- **Through PIM** stays visible, so it's clear which route was used.

If PIM's record can't be found or read, it keeps saying MS-PIM and adds why the person isn't known. It never guesses.

## Done when
- [ ] A role someone activates themselves names them, with their reason.
- [ ] A role an admin assigns to someone else through PIM names the admin, not the holder.
- [ ] A role that runs out says it ended on its own.
- [ ] A role ended early names who ended it.
- [ ] A change with no PIM record found still reads MS-PIM, with why.
- [ ] A role change made outside PIM reads as it does today.
- [ ] Items still waiting that say MS-PIM are looked up again, as far back as Entra's log goes.
- [ ] Polaris's list of unrequested changes gives the same person and reason.
- [ ] Tests cover each case above, and two PIM changes to the same person and role close together.

## To settle when building
- **Trusted accounts** (ADR 0180) match on who made the change. Once the person is known, a trusted person's PIM changes would go to Recorded changes instead of waiting for validation. Ask Steve whether he wants that for admin roles before switching it on.

## Not part of this task
- Raising an item when someone is made **eligible** for a role. Compass reads who is eligible but only raises active roles on Validation.

## Notes (technical)
- Today: `_AUDIT_ACTIVITIES`, `_best_audit_match` and `_actor_from` in `tasks/directory_sync.py` match only the Core Directory entries ("Add member to role"), whose initiator is the app MS-PIM.
- PIM writes its own entries to the same `auditLogs/directoryAudits`, with the real initiator and the justification. **Check the exact activity names, and where the reason and ticket sit, against the tenant** before mapping them, as COM-400 did (`scripts/entra/audit_activity_names.py`, which covers only user and group categories today). Confirm the existing audit permission covers them.
- Match on both the role and the holder, nearest in time to the Core Directory entry, so one activation is never credited with another's.
- Store the person beside the service, with the reason, ticket and route (new columns). The reason is free text typed by a person: show it as text.
- Entra normally keeps this log for 30 days: the HubSpot (9 Dec) and Resdiary Booking (8 Dec) entries go around 7 to 8 Jan 2027.
- Screen: `access/ValidationPage.tsx`. Polaris: `assistant/tools/access_validation.py`.
