---
id: 01MAH7Q40AN0P12XVGCYAYH2E5
created: 2026-12-23T10:38:56.522766Z
updated: 2026-12-23T12:05:28.366908Z
type: task
title: 'Dashboard''s Inventory card: "122 code repositorys", and its links (e.g. "15 out of support") open Inventory ▸ Overview instead of the filtered list'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2701
sprint: shmmcvn
comments:
- id: 01MAHCNJ5EPY60QQQVFSX96YHB
  author: Steve Vine
  at: 2026-12-23T12:05:28.366682Z
  text: |-
    Built and merged: PR #2687, merge commit a77ddeb78. It isn't on staging yet; that comes with the next deploy.

    What changes on the Dashboard's Inventory card:
    - Each kind reads with its own plural: "122 code repositories", "1 container image", "2 cloud accounts". A new kind can't be added without its plural.
    - Every count opens the list it counts, and the list shows the same number:
      - A kind opens Technology assets for that kind with All environments. Code repositories and container images open Code and images.
      - "N out of support" opens Technology assets with Support: Out of support, Status: In use, All environments.
      - "N with no owner" opens Technology assets with Owner: No owner, Status: In use.
      - The two "no recertification" badges open Technology assets with the new Recertification filter.
      - Overdue reviews are now two badges, "N technology assets overdue for review" and "N data assets overdue for review", each opening its own register's Review overdue filter. One link can't open two lists.
      - The software badges open Software assets on Deployed. "Software out of support" now means support that has ended, as the Software tab's filter does. Software whose support isn't known has its own badge, "N software support unknown". This number used to be folded into "out of support", so expect that badge to drop.
    - Technology assets has three new filters: Status "In use (not decommissioned)", Owner "No owner", and Recertification (card or health data, or restricted data, with no recertification).

    The server counts each figure with the same filters as the list its link opens, so the card and the list can't disagree. Decommissioned assets count as neither out of support nor unowned, as before.

    To check: on the Dashboard in Test Company, the Inventory card says "code repositories", and pressing "15 out of support" (or whatever it now shows) opens Technology assets listing that many.
assignee: steve
label:
- bug
priority: low
task_status: review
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