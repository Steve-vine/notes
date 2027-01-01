---
id: 01MB8CB4ATHHDCQ16S9XFBJ0M0
created: 2027-01-01T10:22:18.45817Z
updated: 2027-01-01T10:22:21.286278Z
type: task
title: 'Inventory ▸ Technology assets: the Vulnerabilities column becomes "Open vulnerabilities", a pill for each severity, as on Code and images'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2799
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Change the vulnerabilities column on technology assets to look like the Open Vulnerabilities one on Code and Images, rename it the same."

## Today
- **Technology assets ▸ Vulnerabilities:** one pill, the worst severity and how many of it (CRITICAL · 6). The other severities show only on hover.
- **Code and images ▸ Open vulnerabilities:** a smaller pill for every severity with something open, worst first, side by side.

## Fix
1. The column is called **Open vulnerabilities**, in the table and in the Columns picker.
2. It shows a pill for each severity with something open, worst first, exactly as Code and images does. The hover goes, as the pills now say it all.
3. Both tabs draw it with one shared piece, so they can't drift apart: `OpenBySeverity` (CodeAndImagesTab.tsx) moves out and replaces `OpenVulnerabilitiesPill`, used only here.
4. The column widens to hold five pills on one line (COM-2791: only Name wraps).

**Unchanged:** what it counts (COM-2790: missing patches and Possible ones left out), what it opens, its sort, who sees it, a person's saved column choices, and the filter's name ("Vulnerabilities" on both tabs). Missing patches keeps its single pill: Steve asked only for this column.

## Done when
- On production, MPWXSQLVM1 shows a pill for each open severity, and they add up to the list it opens.
- The heading and pills match Code and images side by side, on one line with every severity present.
- An asset with nothing open is an empty cell; someone who can't see vulnerabilities has no column.

Independent: screen only. Not started: waiting for Steve.