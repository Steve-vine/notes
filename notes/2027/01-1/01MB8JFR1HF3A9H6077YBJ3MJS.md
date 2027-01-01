---
id: 01MB8JFR1HF3A9H6077YBJ3MJS
created: 2027-01-01T12:09:41.169538Z
updated: 2027-01-01T20:04:40.924272Z
type: task
title: 'Exchange servers: a patched server isn''t judged on its old version, and Subscription Edition isn''t given Exchange 2019''s flaws'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2816
sprint: svc4rgm
comments:
- id: 01MB8RYPVWMAM24AJSZVYQ4WHY
  author: Steve Vine
  at: 2027-01-01T14:02:42.940431Z
  text: |-
    Merged in #2774.

    Windows lists one Exchange install twice: once at the version first put on, and once at the version it was updated to. Compass judged both, so patched servers read as open to CVE-2026-42897, and one was told to install Exchange 2016's update.

    What changes:
    - One Exchange per server: only the newest version listed is judged.
    - The advice names only what fixes the version installed, never another release's update.
    - 2019 and Subscription Edition share version 15.2 and are now told apart by build.
    - An entry raised on the old title closes as Compass's own False positive, not as Fixed. A real update from now on closes as Fixed.

    After the release, the three patched servers' entries should close within the hour. No migration.

    Tests: full CI green (patched, behind, updated, wrongly raised and linked-entry cases).
- id: 01MB9DNFTW1RTPA49XKDH3NVN3
  author: Steve Vine
  at: 2027-01-01T20:04:40.924107Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: no Exchange server on staging. Covered by tests. Look at the Exchange servers after production is upgraded.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Related to COM-2813 (same matching code); do them together or one after the other.

## What's wrong
1. **Judged on an old version.** AST-119, AST-171 and AST-177 each report two Exchange titles: "Microsoft Exchange Server" 15.2.2562.17 and "Microsoft Exchange Server Subscription Edition" 15.2.2562.58. CVE-2026-42897 is fixed in 15.02.2562.043, so .58 has it, but it is open, critical and overdue on all three (VUL-47262, VUL-47322, VUL-47818).
2. **Wrong advice.** VUL-47818 also says "Update … to 15.01.2507.069 or later", which is Exchange 2016's build.
3. **Another release's flaws.** SFT-97 (Subscription Edition) lists Exchange 2019 advisories. The review counted 68 not patched, 19 of them known exploited.

## Cause
- `installed_links` in `core/security_feed/advisory_match.py` keeps every version a server reports of a product, unless the product is marked as one copy.
- The advice takes the first fixed version, whichever release it belongs to.
- `core/security_feed/releases.py` maps Exchange 2019 to all of "15.2", which Subscription Edition (15.2.2562) shares.

## Fix
1. Settle which of the two reported versions is the installed one; where both titles are the same single install, judge the newest.
2. Advice names only the fixed version for the release installed.
3. Exchange 2019 and Subscription Edition are told apart by build.

## Done when
- The three entries close by themselves on the next read, and SFT-97 lists no advisory that is only for Exchange 2019.
- A server really on 15.2.2562.17 is still reported.