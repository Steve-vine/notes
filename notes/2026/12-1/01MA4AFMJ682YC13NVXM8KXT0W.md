---
id: 01MA4AFMJ682YC13NVXM8KXT0W
created: 2026-12-18T10:17:09.446269Z
updated: 2026-12-18T12:29:58.752885Z
type: task
title: 'A person''s window in Access Control shows their activity: last sign-in, last background sign-in, last AD logon, days inactive and password last changed'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2612
sprint: s7jttha
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
