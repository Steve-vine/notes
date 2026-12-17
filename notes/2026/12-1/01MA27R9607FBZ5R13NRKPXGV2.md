---
id: 01MA27R9607FBZ5R13NRKPXGV2
created: 2026-12-17T14:50:58.112021Z
updated: 2026-12-17T19:15:04.787354Z
type: task
title: Adding or removing a role's holders, editing a role's groups or changing a membership rule raises a request that approves itself, for someone allowed to approve their own
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2595
sprint: s7jttha
comments:
- id: 01MA2F8V6YMP17J7DR5YJYW8VJ
  author: Steve Vine
  at: 2026-12-17T17:02:20.894382Z
  text: |-
    Built and merged: PR #2583.

    - Adding or removing a role's holders, changing what a role grants, and saving, changing, switching, deleting or catching up a membership rule now approve themselves for someone who holds "Approve their own requests", exactly as the request forms do. The request is marked self-approved with who and when, and runs straight away.
    - Without that permission it waits, as before. A privileged change still needs the privileged right, and one Compass would make itself always waits for someone else.
    - After saving, the screen says "ACR-n: approved and running" or "ACR-n: waiting for approval". The wording before you save matches what you're allowed to do. Polaris says the same.
    - The Membership rules card says "ACR-n is running" while one runs, so nobody raises it twice.
    - Requests that were already waiting are left as they are.

    Tests cover every route with and without the permission, plus the privileged cases. Not on staging yet: it goes with the rest of sprint 142.
- id: 01MA2PVWEKEVB7DWDRN68EB2KP
  author: Steve Vine
  at: 2026-12-17T19:15:04.787146Z
  text: |-
    Pre-UAT on staging (39a49677d), 17 Dec, E2E Test Company.

    PASSED: someone who approves their own requests. As E2E Admin A, added the test person to a temporary role that grants nothing. The window said "You approve your own requests, so this one runs as soon as you raise it, unless it touches privileged access that somebody else has to approve." ACR-327 was approved and applied straight away and is marked self-approved.

    PASSED: someone who doesn't. As the E2E access manager, removed the same person. The window said "Nothing reaches Entra until somebody else approves the request — you cannot approve your own." ACR-328 waited for approval until E2E Admin A approved it, then applied.

    COULDN'T CHECK: a request raised by a membership rule, as staging has no membership rules, and a request that touches privileged access. Both are covered by the automated tests.

    Cleaned up: the test person is off the role and the role is deleted. ACR-327 and ACR-328 stay in the history.
    Screenshots: ~/compass-uat/sprint-142/COM-2595/
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve on production, 17 Dec 2026.

## What's wrong
Someone holding **Approve their own requests** should have their standard requests approved the moment they raise them (ADR 0179 §1). That happens only when the request is raised from the request forms (joiner, mover, leaver, group and membership changes). A request raised from the **Role matrix** or from **Membership rules** always waits as Pending approval, whoever raised it.

Production, all raised by J Passey on 17 Dec by adding people to a role:
- ACR-320 (UK - MSG - Standard User, 20 people): raised 14:35, approved by hand by J Passey 14:48.
- ACR-321 (UK - MSG - Managing Director): raised 14:36, approved by hand by J Passey 14:43.
- ACR-322 (UK - MSG - Head of Operations): still Pending approval.
- ACR-323 (UK - MSG - Retentions & Growth Advisor): still Pending approval.

J Passey does hold the permission: ACR-319, raised from the mover form on 15 Dec, was approved by them within a tenth of a second.

ACR-46 and ACR-47 (8 Dec, a role's groups changed) came from the Role matrix too and are still waiting.

## What people see after the fix
- Someone who can approve their own requests adds or removes a role's holders, changes what a role grants, or changes a membership rule: the request is approved as it is raised, reads **Self-approved**, and runs straight away. It never waits on the Requests tab, and nobody is emailed or given an action to approve it.
- Everyone else: no change, it waits for a second person.
- Privileged changes keep today's rules: one touching privileged access needs the privileged right too, and one Compass makes itself always needs another Access Privilege Approver.
- The message after saving says which happened: "Approved and running" or "Waiting for approval", with the request's reference.
- Requests already waiting are left as they are (ADR 0179 §1); their raiser can still approve them by hand.

## Done when
- [ ] Adding holders to a role, and removing them, self-approves and runs for someone holding Approve their own requests.
- [ ] Changing a role's groups, shared mailboxes or list rights does the same for the request that brings its holders in line.
- [ ] Saving, changing or deleting a membership rule, and raising a membership catch-up by hand, do the same.
- [ ] Without the permission, each of those still waits for a second person.
- [ ] A privileged change without the privileged right still waits, and so does one Compass would make itself, even for someone who can approve their own.
- [ ] The request is marked Self-approved with who and when, as one from the mover form is.
- [ ] The role and rule screens, and Polaris, say whether it was approved or is waiting; none of them says a second person must approve when that isn't so.
- [ ] Integration tests cover each route, with and without the permission.

## Notes
- **Cause:** `_approves_own` (`api/v1/access_requests.py`) is called only from `create_request`. Three other places build an `AccessRequest` straight into `pending_approval`:
  - `api/v1/business_roles.py` holder change (~1153)
  - `api/v1/business_roles.py` `_raise_catch_up` (~738)
  - `core/membership_rule_catchup.py` `raise_request` (~326), called from `api/v1/membership_rules.py` (~186 and ~430)
- Move the decision into one shared helper in `core/` that every route uses (decide, set status / `decided_by` / `decided_at` / `self_approved`, then run it). Queue `execute_access_request` only **after** the commit: the role edit and its request are one transaction.
- `membership_rule_catchup` also replaces an earlier request the rules raised while it waits. Check that still behaves when the earlier one has already been approved or run.
- Docstrings in those three places still say the person who raised it can't approve it. That stopped being true with ADR 0179: the approve route already lets them, which is how ACR-320 and 321 went through.
- Wording to correct: the assistant's `access_roles.py` (~289, 328, 593, 783, 799) and `access_admin.py` (~613, 652, 698, 725).
- Follows ADR 0179 as written, so no new ADR. No migration expected. If route docstrings change, regenerate the OpenAPI schema.
