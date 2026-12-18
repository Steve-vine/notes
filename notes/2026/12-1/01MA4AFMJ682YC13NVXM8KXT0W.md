---
id: 01MA4AFMJ682YC13NVXM8KXT0W
created: 2026-12-18T10:17:09.446269Z
updated: 2026-12-18T15:33:11.279607Z
type: task
title: 'A person''s window in Access Control shows their activity: last sign-in, last background sign-in, last AD logon, days inactive and password last changed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2612
sprint: s7jttha
comments:
- id: 01MA4N609EX41CNTQ7TTZJ1TMJ
  author: Steve Vine
  at: 2026-12-18T13:24:08.110597Z
  text: |-
    Built and merged: PR #2605 (on the chain: the person's details gain an activity block; no migration).

    What changes: opening a person in Access Control shows an **Activity** section under their identity facts:
    - **Last sign-in** and **Last background sign-in**, each with how long ago it was ("3 days ago")
    - **Last AD logon**, for accounts AD holds, with the note that AD updates it only every 9 to 14 days
    - **Days inactive**: the same figure as the Inactive users report, worked out the report's own way, so the two can't disagree
    - **Password last changed**: AD's date where AD holds the account, Entra's otherwise
    - When sign-ins were last read

    Not known is never "never":
    - *Never signed in*: read, and no sign-in.
    - *Not known yet*: not read yet.
    - *Not known*, with Microsoft's reason: the tenant refused the read. If a read worked before the refusal, those dates show, with a note that they may be behind.
    - *Doesn't apply*: an account only in on-premises AD.

    "Last logon" moves out of the AD account details, so it shows once. Polaris answers "when did X last sign in?" the same way.

    Tests: each state on the person's details; days inactive equals the report's figure; an AD-only account and an AD logon read as never; Last logon shown once; Polaris's answer; and five screen states. Unit suite, tsc, eslint, prettier and vitest are green.

    Check on staging: open a person in E2E Test Company under Access Control ▸ Users.
- id: 01MA4WJ9ZFY073QMPN6S6R3HQV
  author: Steve Vine
  at: 2026-12-18T15:33:11.279438Z
  text: |-
    Pre-UAT, 18 Dec 15:22, staging 15e47d1c6, E2E Test Company, signed in as E2E Access Manager: **Passed**, with one fix-forward (COM-2624).

    Steps:
    - Access Control ▸ Users, opened Aaron Eagles (on-premises, enabled).

    The window's Activity section shows, one per line:
    - Last sign-in: Dec 17, 11:44 am · 1 day ago
    - Last background sign-in: Dec 17, 5:00 pm
    - Last AD logon: Dec 15, 7:58 am · 3 days ago, with "Approximate — Active Directory updates this only every 9 to 14 days."
    - Days inactive: 0
    - Password last changed: Nov 11, 7:49 am · 37 days ago
    - Footer: "Sign-ins read Dec 18, 2026, 2:25 pm"

    "Last logon" no longer appears in the account facts.

    Defect: the background sign-in read "· today" though it was yesterday evening, because the label counted 24-hour periods rather than calendar days. Logged as COM-2624 and fixed (PR #2611, merged). It goes out with the next staging deploy.

    Screenshot: ~/compass-uat/sprint-142/COM-2612/activity-aaron-eagles.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (API change; no migration expected, the data is already held). Raised by Steve, 18 Dec 2026.

## What's wrong
When you open a person in Access Control, you can't see when they last signed in. Compass already reads this every hour. It's a column in the users report, and reports use it to find dormant accounts. The window shows only Active Directory's "Last logon" in the account facts, and only for accounts that come from on-premises AD. Most people's activity isn't visible.

## What people see after the fix
A new **Activity** section near the top of the window, with:
- **Last sign-in**: the person's last interactive sign-in to Microsoft 365 / Entra.
- **Last background sign-in**: the last sign-in an app or device made for them, without them typing anything.
- **Last AD logon**: approximate, with the existing note that Active Directory updates it only every 9 to 14 days. Shown only for accounts AD holds.
- **Days inactive**: days since the most recent of the three, the same figure the reports use.
- **Password last changed**.

Each date carries how long ago it was ("3 days ago").

Unknown and never are different answers:
- **Never signed in**: Compass has read the account and Microsoft has no sign-in for it.
- **Not known yet**: Compass hasn't read this account yet.
- **Not known, with the reason**: Microsoft refused the read (for example, the tenant's licence doesn't include sign-in activity).
- An account held only in on-premises AD has no cloud sign-ins, so the window says that instead of "Never signed in".

"Last logon" moves out of the AD account facts into Activity, so it isn't shown twice.

## Done when
- [ ] An active person's window shows a recent Last sign-in and Last background sign-in, the same dates the users report gives for them.
- [ ] A synced person shows Last AD logon, marked approximate. A cloud-only person doesn't show it.
- [ ] Days inactive agrees with the report's Days inactive for the same person.
- [ ] An account Compass has read that has never signed in reads Never signed in. An account not read yet reads Not known yet, never "Never".
- [ ] If Microsoft refuses the sign-in read, the window says Not known and gives the reason.
- [ ] An AD-only account says cloud sign-ins don't apply to it.
- [ ] Last logon appears once, in Activity, not also in the AD account facts.
- [ ] Polaris gives the same activity when asked about a person ("when did X last sign in?").
- [ ] Tests cover each answer above.

## Notes (technical)
- Data: `DirectoryUser.last_sign_in`, `last_non_interactive_sign_in`, `sign_in_observed_at` (null = not read, so not the same as never), `last_password_change`, filled by `tasks/sign_in_sweep.py`. `DirectorySyncStatus.sign_in_activity_available` and `sign_in_activity_reason` say whether Microsoft allowed the read. AD: `lastLogonTimestamp` in `ad_details`, via `filetime()` in `core/account_facts.py`.
- Days inactive: reuse the report catalogue's definition (`core/dormancy.py`, the `days_inactive` field) so the window and reports can't disagree.
- API: add an `activity` block to `DirectoryUserDetailOut` (`api/v1/schemas.py`, route `GET /directory/users/{user_id}` in `api/v1/directory.py`). Regenerate the OpenAPI contract and `schema.d.ts`.
- Screen: `access/UserDetailModal.tsx`, using the existing `Fact` and `DateTimeText`. Drop "Last logon" from `_ad_state` in `core/account_facts.py`, or filter it out there.
- Polaris: `access_get_user` in `assistant/tools/access_directory.py`.
