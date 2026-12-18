---
id: 01MA4C793B1CCMBGAPD82DYRGK
created: 2026-12-18T10:47:32.715327Z
updated: 2026-12-18T15:33:34.356685Z
type: task
title: After Compass moves an account to another OU, the cloud read no longer puts its old AD location back, so the next request finds it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2613
sprint: s7jttha
comments:
- id: 01MA4N5R8XQSMV1MJ22DSWAR56
  author: Steve Vine
  at: 2026-12-18T13:23:59.900713Z
  text: |-
    Built and merged: PR #2601 (independent, no migration, no API change).

    What changes: once the AD read has met an account, only the AD read says where it lives in AD (its OU and its logon name). The hourly cloud read no longer writes Entra's older copy of that over the top. That stale copy is what sent ACR-380 to Adam Hughes's old OU. Until the AD read has met an account, Entra still fills in where it is, as before. A setup without the AD read is unchanged.

    Tests:
    - An account moved in AD after Entra last heard keeps its new OU and logon name through a cloud read.
    - Entra still supplies the location until the AD read meets the account.
    - Without the AD read, Entra supplies it as before.
    - The directory and AD read suites all pass (137), as does the unit suite.

    Not done: the optional "retry by objectGUID when AD says the object isn't there". COM-2614 now names the exact address in a failure, and this change stops the stale address being stored in the first place.

    Check on staging: a hybrid account moved between OUs in AD keeps its new OU on the person's window after the next hourly read.
- id: 01MA4WJKJXPN4Y4RC4CCMKE0YK
  author: Steve Vine
  at: 2026-12-18T15:33:21.117434Z
  text: |-
    Pre-UAT, 18 Dec: **Couldn't check.** This needs the real AD read and the cloud read to meet the same account, which staging's E2E Test Company doesn't have.

    What Steve should look at on production after release: an account that has moved OUs in AD. After the next cloud read, its "Location in AD" should keep the new OU, not go back to the old one.

    Covered in the PR by tests of the order: AD read, then cloud read, then the location stays the same.
- id: 01MA4WK0GM1GZ3ACZPRDG1K3KH
  author: Steve Vine
  at: 2026-12-18T15:33:34.35647Z
  text: |-
    Pre-UAT, 18 Dec: **Couldn't check.** This needs the real AD read and the cloud read to meet the same account, which staging's E2E Test Company doesn't have.

    What Steve should look at on production after release: an account that has moved OUs in AD. After the next cloud read, its "Location in AD" should keep the new OU, not go back to the old one.

    Covered in the PR by tests of the order: AD read, then cloud read, then the location stays the same.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (no migration, no API change expected). Found on production, 18 Dec 2026, in ACR-380.

## What happened
- 09:42: ACR-356 gave about 420 PAs "UK - PA" as their first primary role. Compass moved each one into the UK OU, and every move worked ("moved in AD to UK").
- 10:12: ACR-380 added "UK - Department - Rygor" to Adam Hughes, Alan Wick and Aaron Eagles. Alan's part went through. Adam's and Aaron's failed: "AD could not add the member: the object is not there". The group was fine, because Alan's add to it worked. The account address Compass held for Adam and Aaron was out of date.
- Later, Compass's record showed the UK OU again for both.

This isn't ACR-326's failure ("AD refused to move the account: Compass's account has no rights there"). There the move itself was refused. Here the move worked and Compass lost track of where it had put the account.

## Why
Two reads both record where an account sits in AD:
- **The AD read** (every 5 minutes). It reads AD directly, but only accounts that changed in AD since the last read.
- **The cloud read** (every 15 minutes). It copies the AD address Entra reports. Entra only learns of a move when Entra Connect next syncs, which can take up to 30 minutes. A slow cloud read can also save details it collected before the move. Today's bulk changes made both more likely.

So after a move, a cloud read can put the old address back. The AD read doesn't correct it, because the account doesn't change again in AD. Any request in that window fails for that person.

## What people see after the fix
- After Compass moves an account, every later request uses the new location straight away, however busy Compass is and whenever Entra Connect next runs.
- A request straight after a bulk primary-role change no longer fails with "the object is not there".
- Where AD is read directly, the account's location in the person's window is AD's own answer, never Entra's older copy.

## Done when
- [ ] A cloud read reporting an older AD location for an account the AD read covers doesn't change Compass's record of where it sits.
- [ ] An account moved by a mover can be changed again by a request straight away, before Entra Connect has synced the move (test: move, then a cloud read still reporting the old location, then add a group; it succeeds).
- [ ] A cloud read that collected details before a move and saves them after it doesn't undo the move.
- [ ] Where AD isn't read directly (cloud-only setups, or before the AD read has met the account), the cloud read still supplies the AD location as it does today.
- [ ] Groups follow the same rule.
- [ ] Production: once released, retry ACR-380 for Adam Hughes and Aaron Eagles and confirm both apply. (Retrying it today, before the fix, should work too, now that the address is right again.)

## Notes (technical)
- Writer of the stale value: `_apply_entra_anchors` in `tasks/directory_sync.py` sets `record.ad_dn` from `onPremisesDistinguishedName` whenever Graph returns it (user line ~2819; groups use the same function). The AD read (`tasks/ad_sync.py` `_apply_user` / `_apply_group`) and the mover (`_move_with_primary` in `tasks/access_execute.py`, via `ad_writer.move`) also write it.
- `ad_sync.py`'s docstring already says the AD read owns "where the object lives" for records Entra also holds. Make the Entra pass honour it: when AD is part of the directory setup and the record has an `ad_object_guid` (the AD read has met it), leave `ad_dn` alone. Fill it from Entra only when it's empty or AD isn't read.
- The AD read is incremental by `uSNChanged`, so it won't heal an overwrite. That's why the stale value lasted until Entra Connect caught up.
- Belt and braces, optional: in `access_execute`, if an AD write on a person fails with no-such-object, look the account up by objectGUID (`<GUID=…>` DN or a search), refresh `ad_dn` and retry once. Decide in the PR. The main fix is the ownership rule above.
- Tests: `tests/test_directory_sync*` for the anchor rule, and a mover → Entra pass → membership change sequence against a fake AD.
