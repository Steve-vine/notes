---
id: 01MA4PP3S9S7M49KYK2R7TRRC6
created: 2026-12-18T13:50:24.553135Z
updated: 2026-12-18T13:52:05.421074Z
type: task
title: Known-exploited advisories are missed when a source names the product differently (Wing FTP is under four names; CISA's two exploited Wing FTP flaws match nothing)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2621
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
The Security Feed files the same product under whatever vendor and product names each source uses. Wing FTP Server appears as four different products:
- "Wing FTP · Server" (recent NVD items)
- "Wftpserver · Wing FTP Server" (older NVD items)
- "Wing Soft · Wing FTP Server"
- "Wing FTP Server · Wing FTP Server" (CISA's known-exploited list)

SFT-48 Wing FTP Server (7.3.7 on MPWXPrint) is tied to only the first. The result:
- **CVE-2025-47812** (known exploited, likelihood of exploitation 94%, remote code execution, fixed in 7.4.4) shows **systems: 0** and nothing for the company. So does **CVE-2025-47813** (known exploited).
- CVE-2026-44403 (authenticated RCE, before 8.1.3) and CVE-2026-105420 (Critical 9.4) don't match either.
- Only the "Wing FTP · Server" items match, and those read "Possibly affects us".

The items Compass most needs to catch (CISA's known-exploited list) are exactly the ones whose naming least often lines up with NVD's.

## What people see after the fix
- **One product, one name.** An item names the product as the feed already knows it, whichever source it came from. Wing FTP's four spellings are one product, and so is any other product a source spells differently.
- **Known-exploited items match like any other.** CVE-2025-47812 and CVE-2025-47813 show MPWXPrint as affected (7.3.7, fixed in 7.4.4).
- **A source's own name is kept** on the item ("CISA calls this Wing FTP Server · Wing FTP Server") so nothing is lost.
- **Security Feed ▸ Products** lets a manager say two products are the same, for a spelling Compass didn't catch. It then applies to every past and future item.

## Done when
- [ ] CVE-2025-47812 and CVE-2025-47813 match MPWXPrint as affected on production, after re-matching existing items
- [ ] All Wing FTP items on the feed show one product
- [ ] A manager can merge two product names from Security Feed ▸ Products, and past items re-match
- [ ] No per-vendor code: aliases are data, not an `if vendor == …` branch

## Notes
- `core/security_feed/naming.py` (`tidy_product`, `fold_release`) and `remerge.py` / `retidy.py` are where product names are normalised and re-merged. CISA KEV items carry vendorProject/product as free text, not a CPE, which is why they drift.
- Consider matching a KEV item to an existing NVD item for the same CVE, and taking the NVD product. The CVE is the join, and that fixes most KEV naming at once.
- After the fix, re-run matching over the 12 months of kept items, so old known-exploited items surface.
- Companion to the task "A Software entry shows the vulnerabilities and security advisories that affect it". This bug is the reason the Wing FTP example in that task is currently invisible.
