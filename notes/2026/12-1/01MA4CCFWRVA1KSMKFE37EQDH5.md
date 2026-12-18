---
id: 01MA4CCFWRVA1KSMKFE37EQDH5
created: 2026-12-18T10:50:23.512559Z
updated: 2026-12-18T15:33:26.137641Z
type: task
title: 'A failed access request says exactly what AD refused: which step, which object and where it was, from and to for a move, AD''s own error, and what to check'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2614
sprint: s7jttha
comments:
- id: 01MA4PYKPA8RKPNKYK8YYSZKC1
  author: Steve Vine
  at: 2026-12-18T13:55:02.986713Z
  text: |-
    Built and merged: PR #2606 (on the chain: migration 1048 and an API change).

    What changes: when part of a request fails in on-premises AD, the person's line leads with one sentence naming the step and the things involved:
    - ACR-380's case: "Couldn't add Adam Hughes to M365 - E3 Full: AD has no account at the address Compass holds for Adam Hughes"
    - ACR-326's case: "Couldn't move S Pitcher from UK to GRC Admins: Compass's AD account lacks the right to create user accounts in the destination and delete them in the source (a move is both)"

    Under it is a **Details** section, closed until opened, with **Copy**. It shows:
    - the step, and each object by name and full AD address, with "AD couldn't find this" on the missing one. Compass now asks AD directly which address is missing, because the person and the group usually share every parent, so AD's own hint can't always say.
    - AD's own result, error code and text (e.g. No such object · 0000208D), and the deepest address AD matched
    - the domain controller that answered and the account Compass signed in as
    - for a refusal, the right that was missing, in the setup notes' words ("Create and delete user accounts", "Change membership (write member)"…), and that it belongs in the single delegation on the domain, not on one OU
    - what to check, by the kind of failure: not there (moved or renamed; Compass reads AD every 5 minutes), no rights, already exists, AD won't (unwilling), or a value AD refused
    - when it was tried

    Also:
    - A to-do raised because AD refused Compass for lack of a right gets the same Details, so whoever does it by hand knows exactly what and where.
    - Each failed or refused AD step writes one Warning to Admin ▸ Event log about the request, with the person and the headline.
    - Polaris gives the same details when asked why a request failed.
    - A failure from before this change shows its old sentence, with no empty Details.
    - The Details never hold passwords or an account's personal details, only names and AD addresses (tested).
    - Entra and Exchange failures keep their wording.

    One gap: a leaver's scheduled account deletion keeps its single sentence (now naming the account) and its Event log Warning, but has no Details panel.

    Tests: the person missing vs the group missing; no rights on a move and on a membership change; already exists; AD unwilling; end to end through a request (ACR-380's stale address), covering the headline, both addresses, the code, the Warning and Polaris; a refusal's to-do getting the details; an old failure with no details; the migration; and the screen (closed, then opened; Copy; to-do).

    Check on staging: needs a real AD refusal, so it's for Steve to check against the real domain, or on production after a release. Retrying ACR-380 or ACR-326 there is the obvious case.
- id: 01MA4WJRFSM0CN65V48MAQ7G7F
  author: Steve Vine
  at: 2026-12-18T15:33:26.137326Z
  text: |-
    Pre-UAT, 18 Dec: **Couldn't check.** It needs AD to refuse a real write, and staging has no AD that Compass writes to. There are no failed AD steps in E2E Test Company to open.

    What Steve should look at on production after release:
    - The next request whose AD step fails (or a waiting manual step after an AD refusal). It should say exactly what AD refused: the step, each object by name with its address, AD's own answer and code, the server and account, and what right to check.
    - Details opens the full list, and Copy the details puts it on the clipboard.
    - The same appears as a warning in Admin ▸ Event log, and Polaris can read it from the request.

    Covered in the PR by stubbed refusals for every step and three end-to-end tests.
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**On the chain** (API change, and probably a migration to keep the details: see Notes). Raised by Steve, 18 Dec 2026, after ACR-380 and ACR-326 on production.

## What's wrong
When part of a request fails in on-premises AD, the request shows one short sentence. It isn't enough to find the cause:
- **ACR-380**: "AD could not add the member: the object is not there". It doesn't say which object was missing (the person or the group), which group it was adding them to, or the address Compass used. It took an investigation to find that Compass had used the person's old OU (COM-2613).
- **ACR-326**: "AD refused to move the account: Compass's account has no rights there". It doesn't say where the account was moving from or to, which right was missing, or which account Compass was using.

## What people see after the fix
A failed part of a request still leads with one plain sentence, now naming the step and the things involved. For example:
- "Couldn't add Adam Hughes to M365 - E3 Full: AD has no account at the address Compass holds for Adam Hughes."
- "Couldn't move S Pitcher from UK to GRC Admins: Compass's AD account lacks the right to create user accounts in the destination."

Under it, a **Details** section (closed until opened, with a Copy button) gives what someone troubleshooting needs:
- **Step**: move account, add to group, remove from group, set details, enable or disable, create account, delete account, send on behalf.
- **The objects involved**, each by name and full AD address: the account, the group, and for a move the **From** and **To** OUs.
- **Which one AD couldn't find**, where AD says so (AD reports the deepest part of the address it could match).
- **AD's own answer**: its result (e.g. "No such object"), its error code and text exactly as AD gave them, and the domain controller that answered.
- **Compass's AD account**: the account it signed in as.
- **What to check**, one line chosen by the kind of failure:
  - Not there: "The account may have moved or been renamed since Compass last read AD. Check where it is now and retry; Compass reads AD every 5 minutes."
  - No rights: the right that was missing, in the same words as the domain-root setup notes (for example "Create and delete user objects" for a move), and that it belongs in Compass's single domain-root delegation, not on one OU.
  - Already exists, not allowed, or protected account: what that means and the usual fix.
- **When** it was tried.

The same details:
- are on the request page and in the person's part of it (subject row);
- come back from Polaris when asked why a request failed;
- go to Admin ▸ Event log as a Warning about the request, so failures across a batch can be read in one place.

A by-hand to-do raised because Compass lacked a right (ADR 0182) gets the same Details, so whoever does it by hand knows exactly what to change and where.

Entra and Exchange failures keep their current wording in this task. They get the same Step / object / service's own answer layout only where Compass already has those facts to hand.

## Done when
- [ ] ACR-380's case (person not at the address Compass held) names the person and the group, shows both addresses, says it was the person's address AD couldn't find, and shows AD's code and text.
- [ ] ACR-326's case (no rights to move) names the person, From and To OUs, the missing right in the setup notes' words, and Compass's AD account.
- [ ] Each AD step listed above produces a headline that names the step and the objects.
- [ ] Details are closed by default, copy as plain text, and never show passwords, one-time passwords or personal details beyond names and AD addresses.
- [ ] Polaris's answer about a failed request includes the details.
- [ ] Each failed AD step writes one Warning to Admin ▸ Event log about the request, with the person and the headline.
- [ ] A failure from before this change still shows its old sentence, with no empty Details section.
- [ ] Tests cover not there (person vs group), no rights (move and member change), already exists, and unwilling to perform.

## Notes (technical)
- Today: `core/ad_writer.py` `_refused(what, exc)` maps `LDAPNoSuchObjectResult` / `LDAPInsufficientAccessRightsResult` to a bare sentence and drops `exc.result`, `exc.description`, `exc.message` (AD's text, which carries the `0000208D` / `00002098` code and the problem) and `exc.dn` / matchedDN. `move()` doesn't pass the source or target DN into the message. `tasks/access_execute.py` `_ad_run` turns it into `GraphError(str(exc))` / `AdRefused`, and the subject's `outcome_detail` keeps only that text.
- Proposal: give `ActiveDirectoryError` structured fields (step, objects with DNs, from/to, LDAP result, AD message, matched DN, server, bind account) and carry them through `_ad_run` to a new `outcome_details` JSON on the request subject (keep `outcome_detail` as the headline). That probably needs a migration (JSONB column), so expect this task to carry one. Decide in the PR.
- Matched DN: AD's `matchedDN` on no-such-object tells person from group (it's the deepest existing parent). When it's the group's own DN for a member add, the member is what's missing.
- Missing right: map each step to the right named in the domain-root dsacls block on COM-969 (see the `ad-account-central-delegation` decision: one domain-root delegation, never per-OU).
- Event log: `core/event_log` (ADR on Admin ▸ Event log), about = `access_request`.
- Polaris: `access_get_request` in `assistant/tools/access_*`. Screen: the request page's subject outcome (`access/RequestDetail*`). Error text uses adaptive colours.
- Related: COM-2613 (the cause of ACR-380).
