---
id: 01MAMDNEZQSP90RZE44MMTAE6P
created: 2026-12-24T16:20:36.983558Z
updated: 2026-12-27T09:49:03.07334Z
type: task
title: A value rule overwrites an owner, criticality or environment typed by hand before value rules existed
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2714
sprint: shmmcvn
comments:
- id: 01MAMGDA45T269DV16YJR06J6B
  author: Steve Vine
  at: 2026-12-24T17:08:35.589045Z
  text: |-
    Merged 24 Dec 17:06 (#2701, 0df9583b1). On staging next.

    What changes:
    - Some technology-asset values were typed by hand before value rules existed: owner, criticality, location, and an environment of Non-production. When a value rule that fits reaches one, it counts as a person's.
      - The preview lists it as held.
      - The rule never changes it.
      - The asset's "Values and who set them" card says "Set by hand, over the rules: Rule N would set …", with Hand back.
    - Hand back works as for any edit.
    - Assets an asset rule made (images, repositories, cloud accounts, or anything holding a target an asset rule placed) keep nothing back.
    - Devices and business services are unchanged.

    Choices made:
    - Environment "Production" isn't held: every asset starts as Production, so it says nothing about a person's choice.
    - An owner given when an asset was added by hand, including "whoever added it", counts as set by hand. A broad owner rule won't replace it until someone hands it back.
    - A typed value equal to what the rule would set reads "Set by hand" but isn't counted as held back.

    Tests: two new integration tests against real Postgres; one existing test adjusted.
- id: 01MAMK3HFFFVRCWP46NWEJ3ZEK
  author: Steve Vine
  at: 2026-12-24T17:55:41.167571Z
  text: |-
    Pre-UAT: **Passed**. Staging c2fdd94c3, E2E Test Company, as E2E Admin A, 24 Dec 17:55.

    Steps:
    1. Added AST-255 "E2E pre-UAT COM-2714 hand-set server", criticality Critical and environment Non-production typed when it was added.
    2. Previewed a value rule (name "E2E pre-UAT COM-2714*" → Low, Production). Both values were listed as held, 2 held of 2.
    3. Saved the rule as Rule 1. AST-255 kept Critical and Non-production.
    4. On History ▸ Values and who set them, each reads "Set by hand, over the rules: Rule 1 would set Low" (and "…Production"), with Hand back to the rules.
    5. Clicked Hand back on Criticality. It changed straight away to Low, "Set by value rule 1". Environment stays held.

    Screenshots: ~/compass-uat/sprint-144/COM-2714/
assignee: steve
label: null
priority: high
task_status: done
---
Found 24 Dec while preparing production's value rules (setup step 3).

**What happens:** Compass only knows a value was set by a person if it was edited after value rules arrived (v0.56.0). Everything typed earlier counts as unclaimed: on Moneypenny's servers that means 79 Critical, 21 High, 32 Medium and 26 Low, plus every owner and environment. A rule that fits those assets replaces them. For example, "Kind System → Criticality Medium" would turn all 79 Critical servers into Medium. The Add window's preview does list each one as "(was Critical)", but nothing holds it back the way a person's later edit is held.

**Done when:**
- A value an asset already holds when value rules first reach it, and which no rule set, counts as a person's. A rule that fits shows it as held, exactly as a person's edit is shown, and never changes it.
- The person can hand it back to the rules on the asset, as with any edit.
- Assets made by an asset rule (images, repositories, cloud accounts) are not held: their owner and criticality came from the rule's window and stay open to value rules.
- Tested on seeded hand-set and rule-made assets; checked on staging.