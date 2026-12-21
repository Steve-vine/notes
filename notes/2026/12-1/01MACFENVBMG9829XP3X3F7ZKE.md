---
id: 01MACFENVBMG9829XP3X3F7ZKE
created: 2026-12-21T14:17:56.331228Z
updated: 2026-12-21T22:55:13.123893Z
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
assignee: steve
label:
- feature
priority: high
task_status: active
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