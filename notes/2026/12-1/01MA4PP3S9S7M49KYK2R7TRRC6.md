---
id: 01MA4PP3S9S7M49KYK2R7TRRC6
created: 2026-12-18T13:50:24.553135Z
updated: 2026-12-18T18:02:34.354196Z
type: task
title: Known-exploited advisories are missed when a source names the product differently (Wing FTP is under four names; CISA's two exploited Wing FTP flaws match nothing)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2621
sprint: szastez
comments:
- id: 01MA4ZP5ZSW3VGKQ1TWMETBYH1
  author: Steve Vine
  at: 2026-12-18T16:27:43.993116Z
  text: |-
    Done: merged to main in PR #2613 (18 Dec, 16:27). It is not on staging yet; it goes out with the rest of sprint 141.

    What changes for people:
    - The Security Feed knows a product by every name its sources use. Wing FTP under its four spellings is one product, so advisories and CISA known-exploited items filed under any of those names reach it.
    - On Security Feed ▸ Products ▸ Product names, a manager can merge two names or undo a merge. If someone undoes a name Compass learned by itself, it stays apart from then on.
    - An item's page shows how each source names the product.
    - For known-exploited items it hasn't read yet, Compass also asks NVD for the product names, so CISA KEV items it used to miss get linked.

    ADR 0199 records this (§1–4). It amends ADR 0139.

    Needs a person on production: Wing FTP (SFT-48 on MPWXPrint) joins up once a manager merges "Wing FTP · Server" with "Wftpserver · Wing FTP Server" on Product names, or once NVD's names for those CVEs are read in.

    Checked: lint, types, a single migration head, the full unit suite (6,056 passed), the product-name, NVD and Security Feed integration tests (41 passed here; 487 in the builder's wider run, including migrations up and down), and the frontend typecheck and lint. CI went green.
- id: 01MA553TZJ1F5SQ1QZMQEQ6E1Y
  author: Steve Vine
  at: 2026-12-18T18:02:34.353966Z
  text: |-
    Pre-UAT on staging (0f011a10d): **Passed** for what can be checked. The Wing FTP case **Couldn't check yet**.

    1. Security Feed ▸ Products ▸ **Product names** opens. It has Merge two names ("This name" / "Is the same product as") and a list of names Compass has learned, each saying how ("Learned from CVE-2025-62593, where two sources named it differently") with Undo. Examples: Ray-Project · RAY → Anyscale · RAY; Cisco · Multiple Products → Cisco · Asyncos. ✓
    2. I didn't merge or undo anything. The Security Feed is shared by every company on staging, not just E2E Test Company.
    3. Wing FTP on staging is still under four names (Wing FTP · Server, Wftpserver · Wing FTP Server, Wing Soft · Wing FTP Server, Wing FTP Server · Wing FTP Server). That's expected for now: Compass asks NVD for the known-exploited items it hasn't read 40 at a time on each two-hourly NVD read, oldest first. CVE-2025-47812 and 47813 should join up within a few days. No E2E server runs Wing FTP anyway.

    On production after the release: Wing FTP joins up once a manager merges the names on Product names, or once NVD's records for those two CVEs are read in. Then SFT-48 on MPWXPrint should show both as affected.

    Screenshot: ~/compass-uat/141/COM-2621/
assignee: steve
label:
- bug
priority: medium
task_status: review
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
