---
id: 01MB8JFR1HF3A9H6077YBJ3MJS
created: 2027-01-01T12:09:41.169538Z
updated: 2027-01-01T12:10:34.785593Z
type: task
title: 'Exchange servers: a patched server isn''t judged on its old version, and Subscription Edition isn''t given Exchange 2019''s flaws'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2816
sprint: svc4rgm
assignee: steve
label:
- bug
priority: high
task_status: backlog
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