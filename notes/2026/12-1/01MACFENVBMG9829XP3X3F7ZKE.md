---
id: 01MACFENVBMG9829XP3X3F7ZKE
created: 2026-12-21T14:17:56.331228Z
updated: 2026-12-22T10:55:33.872983Z
type: task
title: '[5.1] Inference fills only what no tool covers, decided once per advisory and product, with Possible and its reason where it can''t be sure'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2676
sprint: shmmcvn
blocked_by:
- 01MACFD7N6SHRXD7ZV2YZFB6YB
- 01MACFCHYCVF5F8QXGTVZCDT18
- 01MACFDFQ0Q9PX4DAWK63TWB9E
- 01MACFDTR1AGW4HSBA22JXH9HD
comments:
- id: 01MACJXTMMMDYJDJVH56EWN70M
  author: Steve Vine
  at: 2026-12-21T15:18:38.484108Z
  text: 'End of route (stages 5–7): one session, started once both tracks are finished. Not yet assigned.'
- id: 01MADMHV6BRZFWXVABXC7A6722
  author: Steve Vine
  at: 2026-12-22T01:06:17.419377Z
  text: |-
    Merged: PR #2668, db5759bd5 on main. Not on staging and not released. Migration 1070_inference.

    What it does: Compass now raises advisories against installed software only where no tool checks that product on that machine. Each finding says how it's known:
    - Confirmed: the installed version is definitely affected.
    - Possible: Compass can't be sure, and it says why. Possible findings are listed but count nowhere.

    Where a tool starts covering a product, Compass's own inferred finding steps back and becomes No longer assessed, never Fixed. A person can settle an advisory once for a product (affected, or not affected) in the software map, and that decision holds everywhere the product is installed.

    Settings: none to apply on deploy. Raising inferred findings has its own switch in Vulnerabilities ▸ Settings, off by default. Switching it on shows a preview first (how many machines, Confirmed, Possible, Known exploited, and how many it leaves to the tools), and nothing is raised until someone saves. Turn it on for production only after you've looked at that preview.

    Calls I made: Windows and SQL Server on servers stay with Version match (Microsoft's own fixed builds), so inference doesn't judge them there. Settling an advisory needs the right to decide the software map.
- id: 01MAEP8TZGP3H3F1RE33JRGPNV
  author: Steve Vine
  at: 2026-12-22T10:55:33.872597Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed for the preview. I didn't save the switch on.

    Steps and what I saw:
    - Vulnerabilities ▸ Settings has the switch "Raise vulnerabilities inferred from installed software", with its explanation (Confirmed raised as Inferred from software or Known exploited, only where a fix exists; Possible raised for someone to confirm and counted nowhere; a tool's answer stands).
    - Turning it on, without saving, showed "Saved now, it would raise: 136170 Confirmed vulnerabilities, 459 Known exploited and 21705 Possible ones to confirm, across 33 machines (one per CVE per machine), and 0 Out of support, no fix. 0 are left to the tools that check the software, and 0 Confirmed ones have no fix yet, so isn't raised."
    - I switched it back off and left the page without saving.

    For Steve: 136,170 Confirmed across 33 E2E machines is a lot, roughly 4,000 per machine. That's worth a look before turning it on anywhere. Run the same preview on production first.

    Screenshots: ~/compass-uat/sprint-144/COM-2676/
assignee: steve
label:
- feature
priority: high
task_status: review
---
**Route stage 5: inference rebuilt.** Needs [3.1], [3.2], [4.1] and [4.2]. On the chain.

**Done when**
- For each asset and product, the Security Feed infers only where no detecting source covered that product there recently ([3.1], [3.3]). Where a tool covers it, the tool's answer stands, and inference is used only as a cross-check.
- Each judgement uses the product map ([4.1]) and the version table ([4.2]):
  - **Confirmed** when the product, release line and standard version all agree with the advisory's fixed versions.
  - **Possible**, with the reason, otherwise: "release line not stated", "all versions", "can't compare this version", "renamed product".
- **Decided once per advisory and product, and remembered.** Polaris proposes; a person confirms or rejects, and the answer applies to every machine and every future sighting. A new build of a product already judged is automatic. Only new products, new numbering and unclear advisories reach a person (estimated 2–3 a week after the one-off fixes).
- Inferred findings are raised on the asset, servers and endpoints alike, as Confirmed or Possible ([3.2]).
- The Software entry's Advisories tab and the register agree, because they're one judgement.