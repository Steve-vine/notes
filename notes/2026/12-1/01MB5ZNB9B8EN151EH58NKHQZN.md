---
id: 01MB5ZNB9B8EN151EH58NKHQZN
created: 2026-12-31T12:02:12.907951Z
updated: 2026-12-31T14:32:46.908903Z
type: task
title: A server patch's deadline always runs from its release date, not from when Compass first saw it missing
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2785
sprint: svc4rgm
comments:
- id: 01MB625ZQSEMMN2XVKNF1VQG73
  author: Steve Vine
  at: 2026-12-31T12:46:15.289413Z
  text: |-
    Built: PR #2757 (ADR 0204). One rule for every screen; a test holds the Patching tab's database version to it.

    **What changes on production at the release** (read from production 31 Dec, counting patches as COM-2782 does, one per product or package per server):
    - Overdue server patches: 14 now, 16 after. All are critical; high, medium and low stay at 0.
    - Assets with one: 11 now, 13 after.
    - The two that become overdue, so their server patching check will start to fail: **DATADOGMONITOR** (its kernel) and **bstr-production** (its linux tools or gnupg packages).
    - Already overdue and staying so: MPWXDataWH, MPWXDWHTEST, mpwxexchange, MPWXFinApps, MPWXHVHOST3, 4, 6 and 8, MPWXSQLCLU01, MPWXSQLVM1 and 2.

    Closed patches already recorded are re-judged with COM-2783's regrouping.
- id: 01MB6891HWG444R4QAMXETA071
  author: Steve Vine
  at: 2026-12-31T14:32:46.908702Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company: Passed.
    - mpwxautomate ▸ Patching: Critical patches released 8 Dec are due 15 Dec (7 days from release) and Overdue. The Overview's Overdue patches and Patching against targets count the same server.
    - The "released 90 days ago, first seen today" and "no release date" cases are covered by automated tests; staging has no such data to look at.
    Screenshot: ~/compass-uat/sprint-147/COM-2785/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "Patches should count towards the monthly total at the point at which they close, so a critical patch closed on the 1st of the month that's been available for 90 days would count as failed."

Asked whether a server patch's clock should always start from its release date or stay as it is: "Always start from the release date." He was told that a newly added server would be overdue straight away for every old patch it's missing, and that overdue figures would probably rise.

## What's wrong
A server patch's clock starts on the later of its release and the day Compass first saw that server missing it (ADR 0196 §2). A critical patch out for 90 days, first seen missing 5 days ago, isn't overdue, and counts as on time if it's installed now.

## Fix
1. A server patch's deadline is its **release date plus the target** for its severity. When Compass first saw it no longer matters.
2. The same everywhere a server patch's deadline is read. Today the rule is written three times: `patch_level.due_of`, `fixed_patches.server_start` and the database version in `asset_fixes.Due._start`. Make it one, or test that they agree. It covers the asset's Patching tab, Behind, the server patching check, the Overview's overdue figures and Patching against targets, and Polaris.
3. One with **no known release date** is still never overdue (COM-2403).
4. Where several updates are one patch, COM-2782's rule holds: the clock is the earliest of what it closes, now by release date.
5. `first_seen` is still recorded.
6. Text that explains the old rule changes with it, Help included.
7. A new ADR amends ADR 0196 §2 for server patches.

**Not changed:**
- **Devices:** a device patch already runs from the date its source gives.
- **The Vulnerabilities section:** its fix-by dates still run from first seen, or from when a fix came out if later (`vulnerabilities/fix_clock.py`). So the same flaw can be overdue as a patch in Inventory and not yet as a vulnerability. Steve has been told; ask before changing it.

**Results already recorded:** each closed patch in `inventory_fixed_patches` kept its old clock start. Those in the month this goes live should be re-judged from the release date, so that month's on-time figure follows one rule. The record doesn't hold the release date, so take it from the advisory it names. Do it with COM-2783's regrouping. **Changing production's records needs Steve's approval.**

**Before release, give Steve the change on production:** overdue server patches, and assets with one, before and after, by severity. The server patching check may start to fail on servers that pass today: list those too.

## Done when
- A critical patch released 90 days ago and first seen missing today is overdue today, on every screen that says so.
- Installed tomorrow, it counts in this month's Patching against targets as failed.
- One with no release date is never overdue.
- The asset's Patching tab, the Overview, the server check and Polaris agree on the same server.
- Device patch figures and Vulnerabilities' fix-by dates are unchanged.

Before COM-2782 and COM-2783, which use the rule. No API change or migration expected.