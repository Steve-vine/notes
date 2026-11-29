---
id: 01M8MJGT961Q6V7P7WA6QXG0QH
created: 2026-11-29T21:14:03.942383Z
updated: 2026-11-29T21:55:54.465255Z
type: task
title: 'A check''s page says "No gap raised: …" once, not "No gap: No gap raised: …"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2300
sprint: srsrrbg
comments:
- id: 01M8MMXD2SWC5ZEKEMJJ14YVVR
  author: Steve Vine
  at: 2026-11-29T21:55:53.561529Z
  text: |-
    Built: PR #2308, merged to main (goes to staging with the next deploy).

    What people now see:
    - On a failing check's page (built-in like CHB-31, or custom like CHC-28), the line saying why no gap was raised reads once: "Gap: No gap raised: END.2 isn't assessed for this company. Assess it, and the next run raises the gap.", with "Assess it" still a link.
    - The same on a collected check's page.
    - The Evidence Collection list's short note ("No gap: control not assessed") is unchanged.

    Tests: a check page with a held-back gap shows "Gap: No gap raised: …" once, with no "No gap" label and the Assess it link.
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent** (screen only). Fix forward for COM-2281. Found in the pre-UAT pass on 29 Nov.

## What went wrong
On a failing check's page in Automation ▸ Evidence Collection (e.g. CHB-31 "SELinux or AppArmor is enforcing", E2E Test Company), the details read:

"Control: END.2
**No gap: No gap raised:** END.2 isn't assessed for this company. Assess it, and the next run raises the gap."

The label and the sentence both start "No gap", so it stutters. The same shows on the custom check CHC-28.

## After the fix
- The line reads once: "Gap: No gap raised: END.2 isn't assessed for this company. Assess it, and the next run raises the gap." (or the sentence on its own, without a label), with "Assess it" still a link.
- The Evidence Collection list's "No gap: control not assessed" note is unchanged.

**Done when:** on staging, CHB-31's page shows the sentence once, with its link.

Screenshot: ~/compass-uat/133/COM-2281/chb31-no-gap.png