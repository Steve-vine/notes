---
id: 01MAEPBJT96ZQGAQENTN0DFCJD
created: 2026-12-22T10:57:03.817943Z
updated: 2026-12-22T10:57:53.244516Z
type: task
title: 'Raise inferred findings: the preview would raise 136,170 Confirmed on 33 E2E machines (about 4,000 each), far more than Confirmed should allow'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2689
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found in the pre-UAT pass on 22 Dec (staging d8ad002dc), E2E Test Company, while checking COM-2676.

**What happens**
On Vulnerabilities ▸ Settings, the preview for **Raise inferred findings** says it would raise **136,170 Confirmed** findings across **33 machines**, about 4,000 per machine. Nothing was saved.

**Why it matters**
Under ADR 0203 §4, Confirmed means the product, the release line and the standard version all agree with the advisory. Few apps on a machine should meet that bar, and nothing it covers should be inferred at all (§3). Thousands per machine suggests one of these:
- inference is judging products a detecting source already covers;
- an advisory's range is being read as "every version";
- findings are counted per CVE where §9 says one per asset and product;
- or the E2E software fixtures are unrealistic.

Switching this on anywhere at this volume would undo what the sprint is for.

**Done when**
- The cause is found and stated. If it's the E2E fixtures, say so, show a breakdown (top products and advisories behind the count), and show what the same preview gives on a realistic machine.
- If it's a matching fault: it's fixed, a benchmark case guards it (ADR 0203 §10), and the preview's count on E2E is plausible and broken down by product, so a person can judge it before switching on.
- The preview shows its top products and advisories, so a large number can be understood before saving.