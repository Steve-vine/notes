---
id: 01MA53GTTY734FJNSW9BFCBDES
created: 2026-12-18T17:34:43.038198Z
updated: 2026-12-18T20:05:35.652918Z
type: task
title: 'Discovered ▸ Software: one product under several names (Microsoft 365 per language, "Rita - 1", "DellOptimizer", "Microsoft Word" / "Word", Adobe''s year editions) is listed once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2628
sprint: szastez
comments:
- id: 01MA59S7904HB8XTEPG559JDXC
  author: Steve Vine
  at: 2026-12-18T19:24:09.37669Z
  text: |-
    Done in PR #2620, merged as d30745452 and on staging (Browser smoke 43/43). No migration: keys don't change, so nothing decided moves.

    What people see:
    - One product, however it was listed. A language ("- en-us", "(pt-BR)"), a copy's number ("Rita - 1"), whose install it is ("(current user)"), a Mac's second copy ("Windows App 2"), spacing and punctuation ("DellOptimizer", "Dell Command | Update", "8x8NetworkUtility", "LogiPluginService", "MySQLWorkbench") and a maker's name in front ("Microsoft Word", "Microsoft OneDrive", "Adobe Creative Cloud") don't make another product. Nor do CultureAISensor and Brave Browser, which are on a two-name list.
    - The year is the release: Adobe Illustrator (and InDesign, Photoshop and the rest) is one product with 2026 and 2027 as its versions.
    - The device count covers every name, each device once: Microsoft 365 Apps for enterprise is one row across all languages.
    - The product row says "Listed as:" with each name it arrived under, one per line, so a person can see why they were put together. Polaris's list carries the same names.
    - Look-alikes stay apart: Teams classic vs Teams, DBeaver CE vs DBeaver Enterprise, Notepad++ vs Notepad, 1Password for Safari vs 1Password, and OneNote for Windows 10 vs OneNote.
    - Siblings follow decisions. A version under another name is counted as part of the entry its product already has (same edition and version), so a match of Rita takes Rita - 1. A whole-product decision (Add, Match or Discard on the product) takes a version under another name that was already waiting. What a person took off with Undo, or brought back with Restore, stays where they put it.

    Two things to know:
    - On production, names are re-tidied as each device's list is next read. So the grouping is immediate (it's worked out when the list is shown), but the shorter names and the version-by-year show after the next Devices feed run.
    - A version that was discarded one version at a time (not as a whole product) doesn't pull its siblings into Discarded. They show as the same product, with "1 discarded" beside it, waiting for a decision.

    Not built: "A person can split a wrong grouping" needs something stored. It's logged as COM-2630 (To do, this sprint).

    Checks: a new end-to-end test (languages counted once, Illustrator years, Rita and Dell Optimizer both following their entries, a whole-product discard taking a waiting sibling, Restore holding), unit tests for 15 groups and 7 look-alike pairs, 188 related integration tests, the unit suite (6,118) and 440 inventory frontend tests all pass, and ruff, mypy, tsc and eslint are clean.
- id: 01MA5A1X0HFJW2AZMKEYGSZGDW
  author: Steve Vine
  at: 2026-12-18T19:28:53.777459Z
  text: |-
    Pre-UAT: Passed for what E2E's data can show; the grouping itself couldn't be checked on staging. Staging d30745452 (Browser smoke 43/43), E2E Admin A, E2E Test Company.

    Steps:
    1. Ran Fake Intune ▸ Devices on E2E, so each laptop's list was re-tidied.
    2. Opened E2E-LT-01's window.
    3. Opened Inventory ▸ Discovered ▸ Software ▸ Found in: Devices only.

    Seen:
    - E2E-LT-01 lists "Microsoft 365 Apps for enterprise", with "Listed as Microsoft 365 Apps for enterprise - en-gb".
    - Discovered ▸ Software shows one row, "Microsoft 365 Apps for enterprise 16", Listed as … - en-gb, on 23 devices, without the language in its name.
    - Nothing already in Inventory moved: In Inventory is still 7, and Windows 11 still has 1 version in Inventory.

    Couldn't check: several names folding into one product (languages, "Rita - 1", DellOptimizer, Word / Microsoft Word, Illustrator 2026/2027) and siblings following a decision. E2E's fake devices list each product under one name only. The new end-to-end test covers it.

    Steve, on production after the next Devices feed run:
    - Devices only shows one Microsoft 365 Apps for enterprise and one OneNote, each with "Listed as:" naming every language.
    - Rita, Dell Optimizer and Dell Command Update each show once.
    - Adobe Illustrator shows 2026 and 2027 as versions.

    Screenshot: ~/compass-uat/sprint-141/COM-2628/.
- id: 01MA5C5394CDYZHK73QJ4XJE4E
  author: Steve Vine
  at: 2026-12-18T20:05:35.652685Z
  text: 'Note from the other sprint 141 session: I also picked this up from To Do and built it in parallel (PR #2621, with a migration re-keying stored decisions). #2620 merged first and covers the same Done when without a migration, so I closed #2621 unmerged. Nothing of mine is on main for this task. Its branch, feature/com-2628-one-product-many-names-v2, is kept in case its extra tests (49 grouping cases, migration tests) are ever wanted.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18. The full read of moneypenny's Devices only list found about 35 groups, roughly 110 products, that are one product under several names. Each has to be decided separately, and a rule written for one name misses the others.

## What's wrong
The same product is listed several times because the name differs slightly:

- **One row per language:** Microsoft 365 in 25 rows (en-us, en-gb, fr-fr, de-de, nl-nl, it-it, es-es, pt-br…), and OneNote in 15.
- **Numbered copies of an installer:** Rita / Rita - 1 / Rita - 2; Billing / Billing - 1 / Billing - 3; Claims Manager - 1 / - 2; Fred / Fred - 1; Sage 200 Administration ×3.
- **Spacing and punctuation:** Dell Optimizer (662) / DellOptimizer (317); Dell Command Update (725) / Dell Command | Update; 8x8 Network Utility / 8x8NetworkUtility; Logi Plugin Service / LogiPluginService; MySQL Workbench / MySQLWorkbench.
- **"Microsoft" or the maker's name in front or not:** OneDrive / Microsoft OneDrive; Word / Microsoft Word; Excel / Microsoft Excel; Outlook / Microsoft Outlook; Creative Cloud / Adobe Creative Cloud; Brave / Brave Browser; CultureAI Endpoint Sensor / CultureAISensor.
- **The year in the name:** Adobe Illustrator / Illustrator 2026 / Illustrator 2027, and the same for InDesign, Photoshop, After Effects, Media Encoder and Premiere. Each year is a release of one product, not a different product.
- **"(current user)", "2" and similar suffixes:** DBeaver / DBeaver CE / DBeaver (current user); Windows App / Windows App 2; Docker / Docker Desktop / Docker 2.

## What people see after the fix
- Each of these shows **once** in Discovered ▸ Software, as one product with its versions inside, with the device count covering every name it arrived under:
  - "Microsoft 365 Apps for enterprise" on about 1,150 devices, not 25 rows;
  - "Rita" on about 840, not 3;
  - "Dell Optimizer" on about 980, not 2.
- The names it arrived under are shown on the product (one per line), so a person can see why they were put together.
- A language, a copy number, the maker's name in front, or a "(current user)" suffix never makes a separate product. For Adobe's yearly apps, the year becomes the version, the way "Python 3.12" already does.
- A rule written for the product ("every version of Dell Optimizer") takes every name it arrived under.
- Different products with similar names stay apart: Teams classic vs Teams, DBeaver CE vs DBeaver Enterprise, 1Password for Safari vs 1Password. A person can split a wrong grouping (as "Not the same" works for devices).

## Done when
- [ ] On production, Devices only shows one Microsoft 365 Apps for enterprise and one OneNote, each with every language's devices counted once.
- [ ] Rita, Billing, Claims Manager, Fred and Sage 200 Administration each show once.
- [ ] Dell Optimizer, Dell Command Update, 8x8 Network Utility, Logi Plugin Service and MySQL Workbench each show once.
- [ ] Word / Microsoft Word, OneDrive / Microsoft OneDrive and CultureAI Endpoint Sensor / CultureAISensor each show once.
- [ ] Adobe Illustrator shows once, with 2026 and 2027 as its versions.
- [ ] Anything already added, matched or discarded under one of the names stays decided, and its siblings follow that decision (a match of "Rita" to its entry takes "Rita - 1" too).
- [ ] Polaris's list agrees with the screen.

## Notes
- Grouping keys come from `core/discovery/installed.py` (`_row` key `app:{publisher}:{listed}:{major}`) and `software_names.py`. Language and copy suffixes need stripping in the name used for the key (`" - en-us"`, `" - 1"`, `" (current user)"`), with whitespace/punctuation folded and a leading publisher word dropped when it equals the publisher.
- Adobe's year: like `_NAME_GRAIN` for Python, take a trailing 4-digit year in a name as the version grain.
- Changing keys moves existing discovered rows to new keys. Decisions filed against an old key must carry over: check `software_rules.py` and the "filed" records, and how COM-2598 handled renamed keys (its digest rewrite). **Probably needs a data migration** to re-key existing decisions, so likely **on the chain**.
- Applies to servers' software as well as devices', since they share the same naming.
- Related: the task logged alongside this one (hiding built-in apps, phone apps, websites and code-only Store apps), and COM-2598.
