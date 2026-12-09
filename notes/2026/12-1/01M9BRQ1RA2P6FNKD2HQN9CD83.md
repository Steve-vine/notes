---
id: 01M9BRQ1RA2P6FNKD2HQN9CD83
created: 2026-12-08T21:24:51.594059Z
updated: 2026-12-09T00:14:55.345622Z
type: task
title: Every built-in check that lists accounts shows a Kind column (Member, Guest, Shared mailbox), and CHB-2's exclusions show Group or Directory role for what isn't an account
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2477
sprint: sb9n123
comments:
- id: 01M9BTFW9X6Z0XXJQ2W8X8ZCQZ
  author: Steve Vine
  at: 2026-12-08T21:55:53.789555Z
  text: 'Merged as PR #2470. CHB-1, 2, 3, 5 and 6 show a Kind column first among their columns: Member, Guest or Shared mailbox, using the shared rule No dormant accounts uses. On CHB-2 an excluded group reads Group and a role reads Directory role. CHB-4 is unchanged. Kind is in Export CSV, in the filed evidence (as the run found it) and in Polaris''s check answers, since all of them carry any item column. No API change was needed. Each check is tested. Guests must use MFA (COM-2476, PR #2473) shows Kind too. Goes to staging with the rest of this batch; pre-UAT follows.'
- id: 01M9C2EEBHGF1QBWFWDHZP292H
  author: Steve Vine
  at: 2026-12-09T00:14:55.345387Z
  text: |-
    Pre-UAT: Passed. Staging cea7f28b6, E2E Test Company, E2E Admin A, 9 Dec 00:12–00:15.
    The results stored before the deploy had no Kind, because a check keeps a new result only when its findings change or on the day's first run. So after midnight I pressed Run now on CHB-1, 2, 3, 5 and 6 to get today's first results.
    Seen:
    - CHB-1: Kind is the first of its columns. Its 158 items read Member 141 and Shared mailbox 17. The Kind filter offers "Shared mailbox (17)", and choosing it gives "17 of 158 items match", all Shared mailbox.
    - CHB-2: its 3 items (MailRelayAccount, Entra ID GA Break Glass, S Vine) read Member. No group or role is excluded on staging, so Group / Directory role can't be seen here; tests cover them.
    - CHB-3 (4 items) and CHB-6 (5 items) read Member. CHB-5 and CHB-36 list nothing on staging, so no Kind is visible; tests cover them.
    - Same rule as CHB-4: 120 accounts are listed by both CHB-1 and CHB-4, and every one has the same Kind on both, including 16 shared mailboxes.
    - CHB-1's Export CSV has a Kind column. CHB-4 is unchanged (Member 162, Guest 1, Shared mailbox 18).
    Filed evidence and Polaris answers carry every item column, and Kind is one of them. Not opened separately here.
    Steve to check on production after release: CHB-1's Kind for a known shared mailbox and a known member.
    Screenshot: ~/compass-uat/sb9n123/COM-2477/.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 8 Dec, using production. COM-2468 added a **Kind** column to No dormant accounts (CHB-4), which makes it easy to see which listed accounts are shared mailboxes or guests. Steve wants it on every check that lists accounts.

## What people see
A **Kind** column on each of these checks' item lists, with the same values and wording as CHB-4: **Member**, **Guest**, **Shared mailbox**.
- **CHB-1** Everyone has MFA registered
- **CHB-2** Conditional Access requires MFA. Its items are whatever is left out of the MFA policy, so Kind also reads **Group** or **Directory role** for an excluded group or role.
- **CHB-3** Admins have MFA
- **CHB-5** Leavers are disabled
- **CHB-6** Top admin roles are few
- **Guests must use MFA** (COM-2476), when it lands

Kind is also included:
- in Export CSV
- in the evidence each run files, as the run found it (filed evidence keeps the Kind it had at the time)
- in Polaris's check answers

The column sits after the name and address and before the Note column. Note still appears only when some item has one (COM-2470). The exception columns from COM-2471 and COM-2472 are unchanged.

## Done when
- [ ] CHB-1, 2, 3, 5 and 6 show Kind for each item: Member, Guest or Shared mailbox for accounts, and Group or Directory role on CHB-2. Each is tested.
- [ ] A shared mailbox reads "Shared mailbox" on every one of these checks exactly as it does on CHB-4 (same rule, shared code).
- [ ] Export CSV, filed evidence and Polaris answers include Kind.
- [ ] CHB-4 is unchanged.
- [ ] COM-2476's check shows Kind too: whichever of the two tasks lands second adds it.
- [ ] On production after release, CHB-1's Kind column reads correctly for a known shared mailbox and a known member.

## Notes (implementation)
- Independent if the items' extra columns are already open-ended (CHB-4 carries Kind as a column value on each item, `core/checks/directory.py` `_dormant_item`, ~line 365). If adding them needs an API or schema change, it goes on the chain.
- Better than five copies: work out Kind once for any directory-account item (`USER` kind), using the same function as CHB-4 (`dormancy.KIND_LABELS`, with shared mailbox from the Exchange data), and add it where check items are built or viewed. Group and role items on CHB-2 (`GROUP`, `ROLE` kinds, ~line 264) map to "Group" and "Directory role".
- `app/frontend/src/checks/CheckItemsTable.tsx` already renders CHB-4's extra columns. Confirm it picks Kind up for the others with no per-check code.
