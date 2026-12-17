---
id: 01MA2EAWK3K0W0PR4XH8JDD62N
created: 2026-12-17T16:45:59.267773Z
updated: 2026-12-17T22:58:38.264988Z
type: task
title: 'Discovered ▸ Software: one row and one decision per product, with its versions inside, instead of a row for every version'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2599
sprint: szastez
comments:
- id: 01MA2VWZEE9FFC21KSTYSQFSPT
  author: Steve Vine
  at: 2026-12-17T20:43:03.502012Z
  text: |-
    Done. Merged in PR #2596 (0cfe80ff2).

    What changed
    - Discovered ▸ Software lists one row per product, with its versions inside, one per line. A product is its title, whoever is said to publish it, so a title listed under several publishers is one row with the publishers on it.
    - The row says how many versions there are and from which to which, and shows the ones out of support without opening it. A product with one version reads as that version.
    - Search, filters, sorting, paging and every count work on products. The bar also says how many versions are listed. Searching for a version finds its product.
    - Add to Software, Match to an entry and Discard work for a whole product or for the versions you tick.
    - When whole products are chosen, the window asks what the decision covers: every version and any found later, or only the versions there now. It says what will happen to a later version before you decide, and the row says it afterwards.
    - Adding an application makes one entry for every version. A database, operating system or runtime, or anything whose versions have support dates, still gets an entry for each version.
    - An entry made or matched for a whole product lists everywhere any version is installed, and vulnerability matching uses each server's or device's own version.
    - A suggestion is now the same product in the nearest version, or nothing.
    - Polaris lists by product and can decide about whole products.
    - Existing entries, matches, discards and rules are unchanged.

    Worth knowing
    - A whole-product decision is an ordinary software rule, named "Every version of X". It is listed under Rules, where it can be switched off, changed or deleted. Undo or Restore for the whole product removes it too.
    - The Actions row for discovered software now counts products, not versions, so its number drops.

    Technical: ADR 0197, migration 1047.
- id: 01MA33N7HRN99SEXNZQC5SA5TJ
  author: Steve Vine
  at: 2026-12-17T22:58:38.26479Z
  text: |-
    Pre-UAT: Passed on staging, E2E Test Company, 17 Dec 2026. First tested on 0cfe80ff2; its fix-forwards COM-2607 and COM-2610 were checked on 4e41ec407 and 84458e2ad.

    1. Discovered > Software shows one row per product with its versions inside: macOS, osquery (under two publishers, still one product), Windows 11, .NET, 7-Zip. The foot counts "48 products, 52 versions".
    2. A version out of support shows on the row without opening it. Searching "24H2" finds Windows 11.
    3. The Discard, Match and Add windows each say what happens to versions found later. An application starts on "Every version, and any found later"; Windows 11 starts on "Only these 3 versions".
    4. Added the whole of 7-Zip: SFT-54 was made (Approved Yes), version 23 its own and 19 counted as part of it, on 4 devices. Rules lists "Every version of 7-Zip", and the In Inventory row says what a later version will do.
    5. Undo removed the rule and kept the entry. Discarding and restoring only macOS 14 left macOS 15 alone.

    Found and fixed forward:
    - Suggestions named another release or product: Windows 10 and 11 were offered Windows Server 2019, and the SQL Server drivers were offered SQL Server 2016. Fixed in COM-2607, with SQL Server Management Studio fixed in COM-2610.
    - Windows 11 showed two "24H2" dates without saying which edition each was for. COM-2607 names the edition.
    - Undo's wording now mentions devices (COM-2607).

    Couldn't check: a later version arriving on its own, as no later version can be produced on staging. The automated tests cover it.

    Screenshots: ~/compass-uat/sprint-141/COM-2599/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve after a review of production's Discovered software, 17 Dec 2026. Third of three related tasks; best done after the other two, which change what is listed and how it is named.

## What's wrong
Every major version of a product is its own row and needs its own decision. In production, Google Chrome takes 37 rows and Microsoft Teams more than 50 under two names. OneDrive's sync app takes 29 and Intel Management Engine 16. Of the device titles reviewed, about 3,175 rows come down to about 2,330 products.

For software that updates itself, deciding version by version never ends: a new row arrives with every release.

## What people see after the fix
- One row per product: "Google Chrome", with how many versions, and how many technology assets and devices have it.
- Opening the row lists its versions, one per line, each with its own count and support dates.
- A decision can be made once for the whole product (including versions found later), or for a single version where the version matters, such as SQL Server 2012 and SQL Server 2022.
- Old versions still in use stay easy to see. Chrome 125 on a laptop matters even when Chrome as a whole is approved.

## Done when
- [ ] The list shows one row per product, with its versions inside, one per line
- [ ] Versions with their own support dates (databases, operating systems, runtimes) still show those dates, and an out-of-support version is visible without opening the row
- [ ] Add, match and discard work for the whole product and for chosen versions
- [ ] A decision for the whole product also covers versions found later, and says so before it is made
- [ ] Adding a product whose version matters still makes one register entry per version, as today
- [ ] Existing register entries, matches, discards and rules are unchanged by the new layout
- [ ] Search, filters, sorting and paging work on products; searching for a version finds its product
- [ ] Counts say whether they count products or versions, and agree wherever they appear
- [ ] The same title listed under slightly different publishers is one product (Intel Chipset Device Software 10, SQL Server Reporting Services 15, Jabra Direct 6, TeamViewer 15)
- [ ] Polaris lists and decides by product in the same way

## Notes
- Titles are grouped by name and major version in `core/discovery/software_view.py`. Rules (ADR 0192) already match on name with an optional version range, and have an "add as a new version" outcome, so a whole-product decision could be a rule made from the row rather than something new.
- **Suggested matches need a look in the same place.** 104 items have a suggested register entry and some are wrong: Windows Server 2025 suggests Windows Server 2003, and Edge 158 suggests WebView2 rather than SFT-52 Edge 158. A suggestion should prefer the same product and the nearest version, or say nothing.
- Follow the standard list layout, and Steve's rule that several values show one per line, never joined by commas.
- Probably on the chain (API change). Consider an ADR: it changes what a decision covers.
