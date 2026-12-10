---
id: 01M9EAP56CRPRVYJQGZEXYY42T
created: 2026-12-09T21:17:25.580632Z
updated: 2026-12-10T03:43:27.978033Z
type: task
title: 'Security Dashboard: an Unmatched findings card shows how many findings by severity aren''t on any technology asset, linking to the Unmatched tab'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2491
sprint: sb9n123
comments:
- id: 01M9F0R3BXV7FWKSXA9VV4TEC4
  author: Steve Vine
  at: 2026-12-10T03:42:57.917628Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed**

    - The Security Dashboard's Vulnerabilities area has an "Unmatched findings" card: "3 findings on 2 targets", High 1, Medium 2.
    - That equals the Unmatched tab: preuat-2484-ipnamed has 2 findings (1 high, 1 medium) and 10.20.0.5 has 1 (medium).
    - "High 1" opens Unmatched filtered to Severity High, with 1 of 2 targets. The total links to Unmatched.

    Couldn't check:
    - The movement against 30 days ago: Unmatched had no history before today on staging.
    - The empty state, and the card hidden from someone without Vulnerabilities: I only used the admin account, and Unmatched isn't empty. The tests cover both.

    Screenshot: ~/compass-uat/sb9n123/COM-2491/2491-card.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. A finding that isn't on a technology asset has no owner and no fix-by date. For SOC 2 that's the point: every vulnerability has an asset and an owner. Today the Security Dashboard counts only vulnerabilities on assets, so the 36,262 findings on 1,076 targets waiting on Unmatched are invisible there.

## What people see
A new card in the Vulnerabilities block of the **Security Dashboard**: **Unmatched findings**.
- **The headline:** findings waiting on Unmatched, with the number of targets under it ("36,262 findings on 1,076 targets").
- **By severity:** critical, high, medium and low, in the colours the vulnerability cards already use. **Critical and high lead.**
- **Movement:** the change since the dashboard's comparison period, as other cards show it. Fewer is good.
- **Clicking through:** clicking the card, or a severity, opens **Vulnerabilities ▸ Unmatched** filtered to that severity. The list shows exactly that many.
- **What doesn't count:** ignored targets, as on Unmatched today.
- **When it's empty:** with nothing unmatched, the card reads "Every finding is on a technology asset".
- **Who sees it:** like every Security Dashboard block, it's only there for people who can view Vulnerabilities.

## Done when
- [ ] The card's figures equal the Unmatched tab's totals, overall and by severity (same calculation, per ADR 0193: "every figure is the area's own").
- [ ] Clicking a severity opens Unmatched filtered to it, with matching counts. Unmatched gains a severity filter if it lacks one.
- [ ] Movement over the period, and the empty state, both work.
- [ ] Hidden for people who can't view Vulnerabilities.
- [ ] Polaris's dashboard and figures answers include it.
- [ ] On production: the card shows the current figure. It drops as COM-2484 and the clean-up task take effect.

## Notes (implementation)
- `core/security_dashboard.py`: add to `vulnerability_figures` from the same counts `vulnerabilities_list_unmatched` uses (open findings on unmatched, not-ignored targets, by severity). The period change comes from the existing snapshot/what_changed pattern.
- **On the chain** (response shape → OpenAPI / schema.d.ts). Small; can go any time.
