---
id: 01MB8HYP2G67HX8QHJ5HS003BJ
created: 2027-01-01T12:00:22.096782Z
updated: 2027-01-01T20:04:17.336838Z
type: task
title: 'Technology asset: show open vulnerabilities as Software flaws and Configuration separately'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2814
sprint: svc4rgm
comments:
- id: 01MB9CK6KDPKTHZACEQTF93HRJ
  author: Steve Vine
  at: 2027-01-01T19:45:57.357696Z
  text: |-
    Merged to main (#2799). Not on staging yet.

    A technology asset shows its open vulnerabilities as Software flaws and Configuration, each with its worst severity and count, in the facts row and in Security health. "Other" shows only where there is another kind, so the figures always add up to the total. Each opens the Vulnerabilities tab on exactly its own entries.

    Two things to know: software Compass finds out of support counts under Configuration, and the figure says so on hover. The Vulnerabilities tab's own count stays the total.
- id: 01MB9DMRSR9PEHVMVJTQAE8JPW
  author: Steve Vine
  at: 2027-01-01T20:04:17.336642Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed on three assets. Software flaws and Configuration read 654 and 5, 90 and 4, 41 and 1; each opens exactly that many and they add up to the tab''s total.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve, 1 Jan 2027, testing production (v0.73.0) on AST-2 MPATLHVHOST2.

## Why
The asset shows one number for open vulnerabilities, 190, which reads as 190 software flaws. On that server 148 are configuration and support findings (142 Azure recommendations, 3 failed Configuration checks, 3 .NET versions out of support). The other 42 are software flaws, all false (COM-2813).

## What to build
On a technology asset's detail page, wherever open vulnerabilities are counted, show two figures, each with its own count and worst severity:
- **Software flaws**
- **Configuration**

Each opens the asset's Vulnerabilities tab filtered to those entries, and the number matches the list it opens.

## To settle when building
- The register has other kinds too (code weakness, exposed secret, out of support, other). Nothing may drop out: the figures shown must add up to the asset's total, so show a further figure where an asset has any of those.
- The .NET out-of-support entries from Compass checks are recorded as Misconfiguration today, so they'd count under Configuration. Say so, or move them, but don't leave them looking like a failed check on the Configuration tab.

## Not in this task
The lists' Open vulnerabilities column (COM-2799, COM-2800), the Inventory Overview, and how anything is raised or counted in the Vulnerabilities register.

## Done when
- AST-2 shows the two figures, they add up to its total, and each opens exactly its own entries.
- An asset with only one kind doesn't show an empty second figure as if something were wrong.
- Decommissioned assets and possible (unconfirmed) findings are treated as the total treats them today.
