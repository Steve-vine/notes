---
id: 01MACFGDKCB9TTT0MNS6FBMCH2
created: 2026-12-21T14:18:53.420613Z
updated: 2026-12-28T08:29:55.839835Z
type: task
title: '[7.1] Retire what the new model replaces: the Discovered ▸ Software queue, software rules, Unmatched as a work queue and manual device links'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2682
sprint: shmmcvn
blocked_by:
- 01MACFBJSS8F0VMQQJHBQCJQ16
- 01MACFBQHJC28K6XDWA90AA42W
- 01MACFEBFHMSVTEYD77YYBR2YY
- 01MACFENVBMG9829XP3X3F7ZKE
- 01MACFFN3VMV4NNSX9AP3E5TGZ
comments:
- id: 01MACJYBFGS3N235WNCYZ7RRJZ
  author: Steve Vine
  at: 2026-12-21T15:18:55.728142Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADM6EAP8ARAJF3WKVEZ9GR6
  author: Steve Vine
  at: 2026-12-22T01:00:03.798107Z
  text: 'Held, not started (end-of-route session, 22 Dec). This task''s own condition is that 2.2, 2.3, 4.4, 5.1 and 6.1 are live on production and checked by you. None of the end-of-route work is released yet: 5.1 (COM-2676) and 6.1 (COM-2679) are still going through review. Removing the Discovered ▸ Software queue, software rules, manual device links and the old Advisories judgement before then would take away the screens people use today, with nothing proven to replace them. Start it after the release that carries COM-2676 to COM-2681, once production has run Automox''s device feed and you''ve checked the new model.'
- id: 01MAWJH5HKD7WK160SG2XZA529
  author: Steve Vine
  at: 2026-12-27T20:19:34.578948Z
  text: |-
    Started 27 Dec ~20:40 on Steve's go. Its hold condition is met: 2.2, 2.3, 4.4, 5.1 and 6.1 are live on production (v0.65.0), and the real Software move ran on Moneypenny at 20:15. It left 28 old rules that need nothing (titles the map never sees, or held by map rules, checked 27 Dec) and SFT-208, which Steve keeps on its Python link.

    On the chain: it removes API routes and Polaris tools. Data is kept: no table or row is dropped, every SFT- reference and its history stay, and old links redirect.
- id: 01MAWPPKVSG9DRD559SCR1QQMV
  author: Steve Vine
  at: 2026-12-27T21:32:27.384856Z
  text: |-
    PR #2735: https://github.com/RootCause-IT/compass/pull/2735 (on the chain, no migration, auto-merge on).

    What changed:
    - Discovered ▸ Software is gone as a queue. Installed software is kept automatically; old links to it open Discovered ▸ Products (the software map). The "software awaiting a decision" action no longer raises.
    - Software rules can't be added or changed. The earlier ones are on Discovered ▸ Products ▸ Earlier rules, read-only, each with Switch off/on and its held additions. Rules still switched on keep deciding newly found software, because a "new version" rule adds an entry with its own support dates, which the catalogue doesn't yet do by itself. Switch off the 28 that need nothing; SFT-208 stays on.
    - Link device / Change device are gone. A machine links by itself when Compass is certain. Otherwise you accept a likely device or say Not this one. Unlink stays. A device you unlinked or said Not this one to is listed under "Kept apart from AST-n" with the reason and Link again. Without that, any Unlink would have been permanent.
    - Vulnerabilities ▸ Unmatched now sits after Matches and is worded as "targets Compass couldn't identify". The page and its actions are unchanged.
    - The Software entry's Advisories tab is KEPT. Inferred findings are still off on production, so it's the only place advisories against installed software show.
    - The matching Polaris tools are removed. The briefs (information architecture, data model), the Polaris instructions and the change log are updated.

    No data dropped: every SFT- reference, rule, discard, keep-apart and device link stays readable, with its history.
- id: 01MAWSMQGQ2HSSQWBSMYS6VQHA
  author: Steve Vine
  at: 2026-12-27T22:23:51.319456Z
  text: |-
    **Pre-UAT: Passed.** Staging 3c7fd217c, 27 Dec ~22:35, E2E Test Company, as E2E admin A. Screenshots are in ~/compass-uat/shmmcvn/COM-2682/.

    - **Old links redirect.** Discovered ▸ Software opens Discovered ▸ Products. Its Rules view opens Products ▸ Earlier rules, and In Inventory opens Products. No error shows on any of them.
    - **The Discovered tab counts resources only** ("Discovered 2: 2 resources awaiting a decision"). The Products views are To map, Versions to read, Products, Waiting for approval and Earlier rules.
    - **Earlier rules are read-only:** both E2E rules are listed with what they decided and how many titles they filed, each with Switch off, under a note that rules can no longer be added or changed.
    - **Assets AST-85, AST-77 and AST-37:** Link device and Change device are gone, and Unlink stays where a device is linked (AST-85). The Software tab has no Match, Other… or Add to register.
    - **Vulnerabilities tabs:** Overview, Register, Imports, Matches, Unmatched, Settings. Unmatched now comes after Matches.
    - **Benchmark:** 217 cases, 0 breaks. The software move's dry run is unchanged.

    Browser smoke on this deploy failed 1 of 44. That test still walked the retired Discovered ▸ Software views, so it is a test defect, not a product one. It is fixed forward in COM-2744.
- id: 01MAXWAFQZVZG2EARAKZKMAHT8
  author: Steve Vine
  at: 2026-12-28T08:29:55.839615Z
  text: |-
    **Production check: Passed.** v0.66.0 on compass.moneypenny.uk, 28 Dec 08:30, Moneypenny.

    - **Retired Polaris tools are gone** from production's list: the software suggestion, filing and rule tools, and the Entra device list and accept tools.
    - **Discovered counts resources only:** 64 awaiting a decision, 213 in Inventory, 40 discarded. Both the old and new Discovered addresses load.
    - **Earlier rules read back read-only:** 257 rules, 250 on.
    - **Benchmark:** 217 cases, 0 breaks.
    - **Software move dry run, unchanged from before the release:**
      - 346 entries already moved.
      - Rules: 151 already moved, 78 needed nothing, 28 left.
      - 0 links to carry.
      - 29 problems: SFT-208, which Steve keeps on its Python link, and the 28 rules.

    For Steve: switch off the 28 rules the move lists on Discovered ▸ Products ▸ Earlier rules. Polaris can no longer change rules.
assignee: steve
label:
- chore
priority: low
task_status: review
---
**Route stage 7: retire.** Needs [2.2], [2.3], [4.4], [5.1] and [6.1], all live on production and checked by Steve.

**Done when**
- The screens, Polaris tools and API routes the new model replaces are removed, with old links redirecting to their replacement:
  - Discovered ▸ Software as a decision queue, replaced by product mapping ([4.1]);
  - Software rules, replaced by the map and catalogue rules ([4.3]);
  - the manual technology asset ↔ Entra device link, replaced by automatic joins ([2.2]);
  - Unmatched as the main home for scanner targets, replaced by rules ([2.3]); it stays for genuinely unidentified targets;
  - the Software entry's separate Advisories judgement, now one with the register ([5.1]).
- The briefs (information architecture, data model) and the Polaris instructions describe the new model.
- The change log tells people what moved and where.