---
id: 01MA53GTTY734FJNSW9BFCBDES
created: 2026-12-18T17:34:43.038198Z
updated: 2026-12-18T17:53:23.513648Z
type: task
title: 'Discovered ▸ Software: one product under several names (Microsoft 365 per language, "Rita - 1", "DellOptimizer", "Microsoft Word" / "Word", Adobe''s year editions) is listed once'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2628
sprint: szastez
assignee: steve
label:
- improvement
priority: medium
task_status: active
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
