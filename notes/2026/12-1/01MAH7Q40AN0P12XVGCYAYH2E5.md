---
id: 01MAH7Q40AN0P12XVGCYAYH2E5
created: 2026-12-23T10:38:56.522766Z
updated: 2026-12-23T11:14:19.020642Z
type: task
title: 'Dashboard''s Inventory card: "122 code repositorys", and its links (e.g. "15 out of support") open Inventory ▸ Overview instead of the filtered list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2701
sprint: shmmcvn
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found in the pre-UAT check on 23 Dec (staging 3b575cf50), while checking COM-2697.

**What happens**
- On the Compliance Dashboard in Test Company, the Inventory card reads "122 CODE REPOSITORYS". It should say "repositories".
- Pressing "15 out of support" on that card opens Inventory on its Overview tab, not a list. The address has the filter (/inventory?support=out_of_support&environment=), but no tab, so nothing lists the 15. The same happens in E2E Test Company ("43 out of support"). The card's other links (the kind counts, "with no owner", the "no recertification" ones) also go to /inventory without a tab.
- Technology assets ▸ Support "Out of support" with All environments does list the 15, so only the link is wrong.

**Done when**
- Plurals on the card read correctly ("code repositories", and any other kind with an irregular plural).
- Each link on the card opens the tab and filter it counts: out of support and kind counts on Technology assets (or Code and images for repositories and images), with the same number shown as the card.

Screenshots: ~/compass-uat/sprint-144/COM-2697/01-dashboard-15-out-of-support.png, 13-dashboard-link-lands-on-overview.png