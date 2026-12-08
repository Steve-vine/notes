---
id: 01M9BR1FAJG450NA8P9ZN6N3WC
created: 2026-12-08T21:13:04.59456Z
updated: 2026-12-08T23:35:48.301839Z
type: task
title: 'No dormant accounts (CHB-4): an account held only in on-premises AD shows its Entra sign-ins as "Not in Entra", not "Unknown"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2475
sprint: sb9n123
comments:
- id: 01M9BTFT26EC0M169TCEB9KWZA
  author: Steve Vine
  at: 2026-12-08T21:55:51.494779Z
  text: 'Merged as PR #2469. On No dormant accounts, an account held only in on-premises AD now reads Not in Entra in its Entra sign-in columns. Before, it read Never. An account Entra holds but hasn''t been read yet still reads Unknown. Covered by test_dormancy.py. The Inactive users report''s sign-in columns are dates, so it is unchanged. Goes to staging with the rest of this batch; pre-UAT follows.'
- id: 01M9C06TADJS2TXYDVQWHTF4MF
  author: Steve Vine
  at: 2026-12-08T23:35:48.301626Z
  text: |-
    Pre-UAT: Passed. Staging ba2a75e94, E2E Test Company, E2E Admin A, 8 Dec 23:36.
    Steps: opened No dormant accounts (CHB-4) after its 23:28 result, searched "healthmailbox", exported CSV with that search, and checked the evidence piece filed with that result.
    Seen: all 28 HealthMailbox accounts (AD only) read "Not in Entra" in both Entra sign-in columns, on screen and in the CSV. The evidence piece filed at 23:28:50 is that same result. Across all 181 items the only non-date values in those columns are "Never" and "Not in Entra"; none reads "Unknown".
    Steve to check on production after release: the HealthMailbox accounts read "Not in Entra" (from CHB-4's first new result after the release).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Steve, 8 Dec, checking COM-2468 on production after the release. Fix forward for COM-2468.

## What's wrong
CHB-4 now judges accounts held only in on-premises AD. Production lists 28 Exchange "HealthMailbox-…" accounts like this. Their **Last interactive sign-in** and **Last non-interactive sign-in** read **Unknown**. "Unknown" means Compass hasn't been able to read the date yet, which isn't true here: these accounts aren't in Entra at all, so there's no Entra sign-in to read. The AD column already handles the same case for cloud-only accounts, which read "Not in AD".

## What should happen
- An account that isn't in Entra shows **Not in Entra** in both Entra sign-in columns, on screen, in the filed evidence and in Export CSV.
- An account that is in Entra but not yet read by the sign-in sweep still shows **Unknown**.
- An account in Entra that has never signed in still shows **Never**.

## Done when
- [ ] On CHB-4, an AD-only account's two Entra sign-in columns read "Not in Entra". A test covers AD-only, in-Entra-unread, in-Entra-never and in-Entra-with-a-date.
- [ ] Filed evidence and Export CSV say the same.
- [ ] On production after release, the HealthMailbox accounts read "Not in Entra".
- [ ] Inactive users report: if its Last sign-in / Last non-interactive sign-in columns can show "Not in Entra" for an AD-only account without a new field type, do the same there. If not, say so in the PR and leave the report as it is (it shows Unknown for any null date).

## Notes (implementation)
- Independent: no migration and no API change. The items' column values are text.
- `app/backend/src/compass_api/core/checks/directory.py`, `_sign_in()` (~line 349) returns "Unknown" whenever `sign_in_observed_at` is None. Check first whether the account is in Entra at all (it has an Entra/Graph id, e.g. `graph_id is None` → "Not in Entra"), mirroring `_ad_logon()`'s `ad_object_guid` test for "Not in AD".
- Evidence already filed keeps "Unknown". Only new runs change, so there's no backfill.
