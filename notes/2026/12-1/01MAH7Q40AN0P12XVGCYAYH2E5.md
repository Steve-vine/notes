---
id: 01MAH7Q40AN0P12XVGCYAYH2E5
created: 2026-12-23T10:38:56.522766Z
updated: 2026-12-23T12:53:36.164707Z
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
- id: 01MAHFDP94HA7XKCHKZC487KFW
  author: Steve Vine
  at: 2026-12-23T12:53:36.164498Z
  text: |-
    Pre-UAT check, 23 Dec, staging 9fa84e54e, as E2E Admin A. Looked at only, nothing saved.

    Result: Passed. One label problem found on the way is logged as COM-2704 (below).

    Test Company. The card reads "176 technology assets · 0 data assets · 4 software assets", with "7 systems", "8 applications", "2 datastores", "12 container images", "122 code repositories", "25 cloud accounts", "32 with no owner", "15 out of support" and "2 software out of support". The plurals are right, and the kinds add up to 176. I pressed each one, and every list showed the card's number:
    - 7 systems, 8 applications, 2 datastores and 25 cloud accounts: Technology assets, Kind set, All environments, "N technology assets match", the same number of rows.
    - 122 code repositories: Code and images ▸ Code repositories, "122 code repositories", 1–50 of 122.
    - 12 container images: Code and images ▸ Container images, "12 container images", 12 rows, all Container image.
    - 32 with no owner: Owner: No owner, Status: In use (not decommissioned), "32 technology assets match", all Unassigned.
    - 15 out of support: Support: Out of support, Status: In use, "15 technology assets match", 1–15 of 15.
    - 2 software out of support: Software assets ▸ Out of support, Deployment: Deployed, 2 rows (SQL Server, Windows Server).

    E2E Test Company. "44 technology assets · 4 data assets · 23 software assets". Systems 42 = 42 rows. Applications 2 = 2. No owner 2 = 2. Out of support 43 = 43. Software out of support 5 = 5, all Out of support. Software support unknown 7 = 7, all Support unknown. Over-allocated licence 1 = 1 ("Over-allocated 2 of 1"). "Holding card or health data, no recertification" 2 = 2, and "Holding restricted data, no recertification" 2 = 2, each with its Recertification filter. I also glanced at Demo: same behaviour.

    Couldn't check: the two "overdue for review" badges (technology and data). No company on staging has an overdue review (Test Company, E2E and Demo all show none), so the badges don't appear.

    Found, logged as COM-2704 (low): "N out of support" includes technology assets whose support is Not recorded. The Out of support filter does the same. In Test Company, only 1 of the 15 reads Out of support (AST-11); the other 14 read "Not recorded". In E2E, 4 of the 43 do. The link and the count agree; the label overstates. Software already has this split since this task.

    Note, no task: "32 with no owner" counts Technology assets only. The unowned code repositories on Code and images aren't included, though they're part of the 176.

    Screenshots: ~/compass-uat/sprint-144/COM-2701/11-e2e-inventory-card.png, 12-test-company-inventory-card.png, 13-test-company-15-out-of-support-list.png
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