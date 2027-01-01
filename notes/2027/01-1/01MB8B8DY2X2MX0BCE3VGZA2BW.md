---
id: 01MB8B8DY2X2MX0BCE3VGZA2BW
created: 2027-01-01T10:03:21.410371Z
updated: 2027-01-01T11:34:48.946468Z
type: task
title: A request still works when the account or group has been moved or renamed in Active Directory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2796
sprint: st5307n
comments:
- id: 01MB8GFSNC3B70TC7TGRJWECQN
  author: Steve Vine
  at: 2027-01-01T11:34:45.676572Z
  text: |-
    Pre-UAT on staging (464fbe4c5), 1 Jan 2027.

    Couldn't check in the browser: it needs a real account moved between OUs just before a request runs. Covered by tests, including ones against a real domain controller in CI: accounts and groups moved after Compass last read them are still found, by their permanent ID.

    For Steve to look at: move a test account to another OU, then run a request for it before the next directory sync. It should go through.

    PR #2770. Not released.
assignee: steve
label:
- bug
priority: high
task_status: review
---
## Why

Compass changes an account in AD by its full address, which includes its OU and its name. Compass reads AD every 5 minutes, so an account moved or renamed since the last read isn't where Compass looks, and the request fails.

Seen on production with ACR-948 (31 Dec): the leaver's account had been moved to the Left Company OU between reads. The request failed and its access stayed until a retry the next morning. Moving a leaver's account by hand just before raising the request is a natural thing to do, so this will happen again.

## What changes for people

Moving or renaming an account or group in AD no longer makes a request fail. Compass finds it wherever it is now and carries on.

## Approach (technical)

- The mirror already holds AD's permanent ID for accounts and groups (`ad_object_guid`), which survives moves and renames. Every write in `core/ad_writer.py` is given `ad_dn` instead.
- Just before a change, look up the object's current address by its `objectGUID` (AD accepts `<GUID=…>` as a search base), use that address, and save it to the mirror.
- Do it in one shared place for every AD change, not only the leaver's disable: enable and disable, account details, move, delete, group membership (the group and the member), and send on behalf.
- An object with no stored ID falls back to the address, as today.

## Where the OU still matters

- **May Compass change it?** Compass manages accounts by OU (`core/ad_scope.py`), so this is checked again against the address just found. If the account is now in an OU Compass doesn't manage, the change becomes a step by hand.
- **Where an account should live:** a joiner is created in an OU, and a move may change it.

## Done when

- An account moved or renamed after the last AD read is still disabled, changed, moved and deleted by a request, without a retry. The same goes for membership of a group that was moved or renamed.
- An account moved into an OU Compass doesn't manage becomes a step by hand, and nothing is written.
- An account deleted from AD still fails with a clear reason.
- The new address shows in Compass straight after the change.

Related: COM-2794 (the real reason was lost when this failed) and COM-2795 (a leaver loses all their access).