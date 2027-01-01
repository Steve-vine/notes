---
id: 01MB8JG9YEA9G1YX9EFPVS2320
created: 2027-01-01T12:09:59.502149Z
updated: 2027-01-01T12:10:37.093277Z
type: task
title: 'Devices: a patch replaced by a newer one isn''t counted as patched'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2819
sprint: svc4rgm
assignee: steve
label:
- bug
priority: high
task_status: backlog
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