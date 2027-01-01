---
id: 01MB8B1N04KXPRC71SF47WD8E5
created: 2027-01-01T09:59:39.268331Z
updated: 2027-01-01T11:34:47.371982Z
type: task
title: 'A leaver loses all their access: every group, mailbox and list, not only what a role or rule gave them'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2795
sprint: st5307n
comments:
- id: 01MB8GFP7JK5DF4NCZSPX9HG2S
  author: Steve Vine
  at: 2027-01-01T11:34:42.162876Z
  text: |-
    Pre-UAT on staging (464fbe4c5), 1 Jan 2027, E2E Test Company.

    Passed: the Leaver form and the request page.
    - As the access manager: Access > Requests > New request > Leaver, and chose someone with a lot of access. "What this removes" listed 122 groups, 11 shared mailbox rights (including "can send as" and "can send on behalf of") and 8 groups they own. "Stays after this (54)" opened to each item with its reason. The counts in the side panel matched. Cancelled without submitting.
    - Read the same preview for 80 people: all answered, 36 ms on average.
    - Raised a leaver for the Compass Test person (ACR-405). The request page showed "Losing access" and "Stays after this (7)". Withdrew it; nothing ran.

    Couldn't check: the removals themselves. They need a real leaver, and staging's directory holds real accounts. They are covered by tests only.

    For Steve to look at: run a leaver for a throwaway account that holds a hand-given mailbox "send as", a list right and a group shared with another owner. All should go, and anything Compass can't change should be an urgent to-do.

    To confirm in ADR 0206: (1) ownership goes unless they're the only active owner; (2) no group is exempt, including licensing groups; (3) people who already left keep their leftovers until another leaver is raised for them.

    Screenshots: ~/compass-uat/sprint-146/COM-2795/. PR #2772. Not released.
assignee: steve
label:
- feature
priority: high
task_status: review
---
## Why

A leaver only loses access that some active business role (or membership rule) gives. Anything else stays on the disabled account, and the request reads as carried out without saying so.

Seen on production with ACR-948 (1 Jan): roles grant those mailboxes "full access" only, so that went, and "send as" on five mailboxes and "send on behalf" on one stayed. One of the "send as" entries is the person's own mailbox. If the account were enabled again, all of it would come back.

**Steve's decision, 1 Jan 2027:** a leaver loses all access to groups, mailboxes and so on, not just what was assigned through a rule.

## What changes for people

When a leaver runs, Compass removes everything the person holds directly, whoever gave it and however:

- **Groups:** security groups, Microsoft 365 groups, distribution lists and mail-enabled security groups, in Entra and on-premises AD.
- **Shared mailboxes:** full access, send as and send on behalf.
- **Lists:** send as and send on behalf.
- **Directory roles:** already removed today; no change.

What Compass can't change itself becomes an urgent step by hand, as now. The request lists what was removed and anything left, with the reason.

The leaver form shows everything that will go before it is submitted.

## Can't simply be removed (say so on the request)

- **Dynamic groups:** membership follows the group's own rule, so it ends only when the account stops matching.
- **Access held through a group:** goes when the group does.
- **AD primary group** (normally Domain Users): can't be removed.

## Decision record first

Needs a new ADR, accepted before code. It amends ADR 0076 §2 and ADR 0106 (a leaver loses managed grants only), ADR 0045 §4 (leavers touch managed groups only) and answers the question ADR 0098 left open. To settle in it:

- **Microsoft 365 group owners:** today a leaver stays an owner and the request says so (ADR 0081). Proposed: remove it, unless they are the only owner, which becomes a step by hand.
- **Applications assigned directly:** Compass shows them but doesn't manage them. Proposed: list them on the request as a step by hand.
- **Their own mailbox:** proposed: leave their own entry alone.
- **Groups a disabled account needs to stay in** (for example a litigation hold or retention group): is there a short list a leaver keeps?
- **Groups that grant privileged roles:** the existing approval still applies (ADR 0061 §5, ADR 0183).
- **Several companies:** the directory is shared, so a leaver from one company who still works for another must not lose the other's access.
- **People who have already left:** proposed: a list of disabled accounts that still hold access, cleared only once someone approves it.

## Where it is today (technical)

- `_execute_leaver` in `tasks/access_execute.py`: groups are `current & managed` (`_managed_group_ids`, `_writable_group_ids`); mailboxes are `held & mailbox_grants.managed_grants`; lists are `held_rights & managed_rights`.
- Memberships are read live from Entra; an on-premises group that isn't synced needs its membership from the AD read.
- `_still_owns_notes` covers owners of managed groups only.

## Done when

- A leaver holding groups, mailbox access and list rights that no role grants loses all of them, in Entra, Exchange and AD.
- The form's preview and the finished request both match what actually went, and name anything left and why.
- One refusal doesn't stop the rest (see COM-2794).
- A move still keeps access approved for the person by name; only leavers change.