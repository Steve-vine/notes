---
id: 01MB8CB4ATHHDCQ16S9XFBJ0M0
created: 2027-01-01T10:22:18.45817Z
updated: 2027-01-01T20:04:05.614454Z
type: task
title: 'Inventory ▸ Technology assets: Vulnerabilities becomes "Open vulnerabilities", and it and Missing patches show a pill for each severity, as on Code and images'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2799
sprint: svc4rgm
comments:
- id: 01MB9173Q2WW8P5A7PTC1W9TGE
  author: Steve Vine
  at: 2027-01-01T16:27:06.850154Z
  text: |-
    Built and merged (PR #2787), for staging with the rest of sprint 147.

    Technology assets shows a pill for each severity under Open vulnerabilities and Missing patches, each with its count, and the overdue number on hover. Sorting puts the worst first.

    Checked: 117 Inventory screen tests passed, full suite green.
- id: 01MB9DMDBE6FDYP326A74V83Q1
  author: Steve Vine
  at: 2027-01-01T20:04:05.614278Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. Open vulnerabilities and Missing patches show a pill for each severity; AST-71 shows Critical 62, High 595, Medium 2. Screenshot: ~/compass-uat/sprint-147/COM-2799/.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Change the vulnerabilities column on technology assets to look like the Open Vulnerabilities one on Code and Images, rename it the same." Then, asked about the column beside it: "Yes, change Missing patches to match as well".

## Today
- **Technology assets ▸ Vulnerabilities and Missing patches:** one pill each, the worst severity and how many of it (CRITICAL · 6). The other severities show only on hover.
- **Code and images ▸ Open vulnerabilities:** a smaller pill for every severity with something open, worst first, side by side.

## Fix
### Open vulnerabilities
1. The column is called **Open vulnerabilities**, in the table and in the Columns picker.
2. A pill for each severity with something open, worst first, exactly as Code and images does. The hover goes, as the pills now say it all.

### Missing patches
3. Keeps its name. A pill for each severity with a patch missing, worst first, in the same size and style, including Not rated. They still open the asset's Patching tab.
4. The hover keeps only what the pills don't say: how many are overdue, and anything Compass couldn't check.
5. "None missing", "Not checked" (with why on hover) and the empty cell stay as they are.

### Both
6. One shared piece draws the pills here and on Code and images, so they can't drift apart: `OpenBySeverity` (CodeAndImagesTab.tsx) moves out and replaces `OpenVulnerabilitiesPill`; the list's Missing patches cell uses it too.
7. Each column widens to hold every severity on one line (COM-2791: only Name wraps).

**Unchanged:** what each counts (COM-2790), what each opens, their sorts, who sees them, a person's saved column choices, and the filter's name ("Vulnerabilities" on both tabs). The Missing patches fact at the top of an asset's own page keeps its single large pill.

## Done when
- On production, MPWXSQLVM1 shows a pill for each open severity, adding up to the list it opens, and a pill for each severity of missing patch, adding up to its Patching tab.
- The pills match Code and images side by side, on one line with every severity present.
- An asset with nothing open is an empty cell; one with no patches missing, or not checked, reads as it does now.
- Someone who can't see vulnerabilities has no Open vulnerabilities column.

Independent: screen only. Not started: waiting for Steve.