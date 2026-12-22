---
id: 01MAEZ9ESPW1AHJNN53AND1BK1
created: 2026-12-22T13:33:11.350155Z
updated: 2026-12-22T14:50:36.952681Z
type: task
title: 'A technology asset linked to its device: the Overview''s "Last seen" tile still reads "Entered by hand"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2692
sprint: shmmcvn
comments:
- id: 01MAF0EYA5678ZAVGWRQTHXH2G
  author: Steve Vine
  at: 2026-12-22T13:53:39.653265Z
  text: |-
    Merged: PR #2680 (feaafeb64). No migration, no API change. Not on staging yet.

    What changed: the Overview's Last seen tile now shows the same thing as the Specification's Last seen just under it. That line already counts the sources of the device the asset is linked to (COM-2691). So on AST-95 the tile will read 21 Dec 2026, with Fake Automox · Devices under it, and no longer "Entered by hand". An approximate sign-in reads "about …" in both places.

    An asset with no device and nothing seeing it still reads "Entered by hand". An asset with sources of its own is unchanged.

    To check after the next deploy: open AST-95 E2E-LT-03 in E2E Test Company. The Last seen tile and the Specification's Last seen should give the same date and source.
- id: 01MAF3Q7GREFHJ6B7TNRJSSGNC
  author: Steve Vine
  at: 2026-12-22T14:50:36.952542Z
  text: |-
    Pre-UAT recheck: Passed. Staging ee8cc745f, 22 Dec, E2E Test Company, signed in as E2E Admin A.

    1. Inventory ▸ Technology assets ▸ AST-95 E2E-LT-03, Overview.
       - The Last seen tile reads "21 Dec 2026", with "Fake Automox (staging test, COM-2502) · Devices" under it.
       - Just below, the Specification's Last seen reads "21 Dec 2026 from Fake Automox (staging test, COM-2502) · Devices". It lists Fake Automox, Fake SentinelOne and Fake Intune, each "seen 21 Dec 2026".
       - The tile and the Specification give the same date and source. "Entered by hand" is gone.
    2. AST-62 "E2E pre-UAT COM-1790 empty asset": no device and nothing seeing it.
       - The Last seen tile still reads "Entered by hand".
       - The Specification's Last seen reads "Not known".

    Screenshots: ~/compass-uat/sprint-144/COM-2692/recheck-01-ast-95-last-seen-tile-and-specification.png, recheck-02-ast-62-entered-by-hand.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT recheck on 22 Dec (staging 83a6c5677), E2E Test Company, while checking COM-2691.

**What happens** (AST-95 E2E-LT-03, linked to its device DEV-990)
- The tiles at the top of the Overview include **Last seen: Entered by hand**.
- Under it, the Specification's Last seen says **21 Dec 2026, from Fake Automox · Devices**, and lists Automox, SentinelOne and Intune, each seen 21 Dec.
- On the History tab, Seen by now says "Seen through its device DEV-990 E2E-LT-03, by Fake Automox …, Fake Intune … and Fake SentinelOne …" (COM-2691).

So one page says the asset was entered by hand and never seen, and also that three sources saw it yesterday.

**Done when**
- On an asset linked to its device, the Overview's Last seen tile shows when its device's sources last saw it (the same date as the Specification's Last seen), not "Entered by hand".
- An asset with no device and no source still reads "Entered by hand".

Screenshot: ~/compass-uat/sprint-144/COM-2691/03-overview-last-seen-entered-by-hand.png