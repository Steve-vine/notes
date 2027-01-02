---
id: 01MB8JG9YEA9G1YX9EFPVS2320
created: 2027-01-01T12:09:59.502149Z
updated: 2027-01-02T08:35:38.783398Z
type: task
title: 'Devices: a patch replaced by a newer one isn''t counted as patched'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2819
sprint: svc4rgm
comments:
- id: 01MB8VKSGVJYJ5ZB6NXJQKZ6S6
  author: Steve Vine
  at: 2027-01-01T14:49:10.939705Z
  text: |-
    Built and merged (PR #2779), for staging with the rest of sprint 147.

    What changed:
    - When a device's patch tool swaps one Windows or app update for a newer one, the old one is no longer recorded as patched: the device was never patched, only the name changed.
    - A device's Windows patch is recorded as patched when its own build rises past what it lacked. A Windows update its tool simply stops listing records nothing where the build can judge it.
    - Past device figures can be recounted by an operator with "recount-device-patches". By default it only says what it would change; nothing has been run on production.

    Checked: 12 unit and 3 integration tests for replaced, dropped and installed patches; device feeds, figures and missing patches; full test suite green.

    Still owed to you before any release: the recount's figures for production, from a temporary copy of a backup. December reads now: Critical 2,746 patched, 33% on time; High 93, 72% on time.
- id: 01MB9DNKDNAR4VE9QKAPS0M28W
  author: Steve Vine
  at: 2027-01-01T20:04:44.597686Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: needs a month''s update to replace another on real devices. Covered by tests. Dry run on a copy of production: 359 records were replaced, not patched, taking December''s Critical from 2,746 to 2,390. Correcting production''s past records waits for your go.'
- id: 01MBARMHMZ7R148EG66EWM330H
  author: Steve Vine
  at: 2027-01-02T08:35:38.783206Z
  text: 'Production''s past device patches corrected, 2 Jan 2027, with Steve''s go: 359 records were replaced by a later update, not patched, and no longer count (they are kept). December now reads Critical 2,390 patched, 38% on time (was 2,746, 33%); High 90, 74% (was 93, 72%); Medium unchanged.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent. Affects Patching against targets and Patching SLA by month, for devices.

## What's wrong
When a newer monthly update replaces an older one a laptop never installed, the old one leaves the source's list. Compass records it as patched that day, on time or late. Nothing was installed.

December's device figures (Critical 2,746 patched, 33% on time; High 93, 72%) include these. How many isn't known.

## Cause
`core/fixed_patches.py` `record_devices` compares yesterday's and today's patches by name only. Servers already guard against this: `core/reported_patches.py` `record_closed` uses `_family`.

## Fix
1. A device patch that disappears while a newer one of the same family is still missing is replaced, not patched: nothing is recorded, and its start date carries to the newer one only if ADR 0204 says so for servers.
2. Share the servers' family rule; don't write a second one.
3. Work out whether December's device records can be recounted, as COM-2797 does for servers. Show Steve the figures before changing any.

## Done when
- A test: November's update replaced by December's records nothing; installing December's records one patch.