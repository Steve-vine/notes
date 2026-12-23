---
id: 01MAHFCHP3SKGPDTWDB8XJF7ZQ
created: 2026-12-23T12:52:58.691179Z
updated: 2026-12-23T15:33:29.232796Z
type: task
title: 'Dashboard''s Inventory card: "N out of support" counts technology assets whose support isn''t recorded (Test Company: 15, of which 1 is out of support; E2E: 43, of which 4 are)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2704
sprint: shmmcvn
comments:
- id: 01MAHHFTJF5723G6HRQ8SRDD5B
  author: Steve Vine
  at: 2026-12-23T13:29:43.246927Z
  text: '**Steve''s decision, 23 Dec: give it its own figure.** A technology asset whose support is Not recorded no longer counts as "out of support". It gets its own "support unknown" count and filter, as software does since COM-2622 and COM-2701. "Out of support" means support has ended. This replaces the code''s deliberate "Out of support takes Not recorded with it".'
- id: 01MAHKPGHXDR43WVMRPJJNCA4T
  author: Steve Vine
  at: 2026-12-23T14:08:19.51765Z
  text: |-
    Built and merged to main (PR #2690, 631bfa6d3). Not deployed yet.

    What you'll see:
    - The Dashboard's Inventory card: "N out of support" now counts only technology assets whose support has ended. Beside it, a new orange badge, "N technology support unknown", counts the ones with nothing recorded. Each opens Technology assets (In use, every environment) on its own Support filter, and shows exactly as many rows as the badge says.
    - Technology assets ▸ Support filter: a new "Support unknown" choice. "Out of support" now lists only what has ended, as on the Software tab. The pill on an asset still reads "Not recorded".
    - Polaris's Inventory summary gives both figures. Asked to list technology assets out of support, it lists only those that have ended. Asked for support unknown, it lists the rest.
    - Code repositories, images and cloud accounts still read "Doesn't apply" and are never counted in either figure.

    Expected numbers once deployed (from the staging check on 23 Dec):
    - Test Company: 15 out of support becomes 1 out of support and 14 technology support unknown.
    - E2E Test Company: 43 out of support becomes 4 out of support and 39 technology support unknown.

    Left as they were, on purpose:
    - The "Software is in support" check still fails on an asset with no support recorded, because not knowing isn't evidence of support. It now says the two apart, e.g. "1 technology asset is out of support; 2 technology assets have no support recorded".
    - A workflow's "supported" test still treats only In support and Extended support as supported, unless someone ticks Not recorded.
    - An asset whose own support is marked "Unknown" still reads Out of support.
    - Inventory ▸ Overview is unchanged: it counts software, and never counted Not recorded.

    ADR 0150 has an amendment recording the decision.
- id: 01MAHRJEGGTNKQAY4K5T7CV8N4
  author: Steve Vine
  at: 2026-12-23T15:33:29.232597Z
  text: |-
    Pre-UAT check, 23 Dec, staging 67478bbe9, signed in as E2E Admin A. Only looked, nothing saved: **Passed**.

    E2E Test Company
    - The Dashboard's Inventory card reads "44 technology assets". The badges read "4 out of support" and, beside it, "39 technology support unknown". The software badges are still there ("5 software out of support", "7 software support unknown").
    - "4 out of support" opens Technology assets with Status: In use and Support: Out of support. It shows "4 technology assets match": AST-37, AST-36, AST-95 and AST-71, each reading OUT OF SUPPORT.
    - "39 technology support unknown" opens the same list with Support: Support unknown. It shows "39 technology assets match", 1–39 of 39, and every row reads "Not recorded". AST-76, for example, is in it.
    - The Support filter offers All, In support, Extended support, Out of support and Support unknown.
    - With every status shown, the 44 are 4 out of support, 39 Not recorded and 1 Extended support, so nothing is counted twice. E2E has no code repositories or images (Code and images 0).

    Test Company (looked at only)
    - The card reads "176 technology assets": 7 systems, 8 applications, 2 datastores, 12 container images, 122 code repositories and 25 cloud accounts. The badges read "1 out of support" and "14 technology support unknown".
    - "1 out of support" opens a list of 1 match: AST-11 MPUSASQLDS, OUT OF SUPPORT.
    - "14 technology support unknown" opens a list of 14 matches, all Not recorded. They are systems, applications and datastores only.
    - The 25 cloud accounts all read "Doesn't apply". The 134 code repositories and images are on the Code and images tab, which has no Support column. Neither appears in either figure.
    - Polaris's Inventory summary gives the same figures: technology out of support 1, technology support unknown 14.

    Screenshots: ~/compass-uat/sprint-144/COM-2704/01–07.
assignee: steve
label:
- bug
priority: low
task_status: review
---
Found in the pre-UAT check on 23 Dec (staging 9fa84e54e), while checking COM-2701 (looked at only, nothing saved).

**What happens**
- In Test Company, the Dashboard's Inventory card reads "15 out of support". Pressing it opens Technology assets with Support: Out of support, Status: In use, All environments, and "15 technology assets match", so the link itself is right. But in the Support column only AST-11 reads Out of support. The other 14 read "Not recorded".
- In E2E Test Company, the card reads "43 out of support" out of 44 technology assets. The list shows 4 Out of support (AST-36, -37, -71, -95) and 39 Not recorded. For example, AST-76 "COM-2370 pre-UAT accepted-only host" has no software, and its Lifecycle reads "Support: Not recorded".
- The Technology assets Support filter has only All, In support, Extended support and Out of support. "Out of support" quietly includes Not recorded, and there's no way to list Not recorded on its own.
- COM-2701 already split software the right way: "N software out of support" (ended only) sits beside "N software support unknown".

**Why it matters**
The card tells a reader that 43 of 44 systems are out of support when 4 are. The Out of support filter on the list says the same.

**Done when**
- The card's "N out of support" counts only technology assets whose support has ended. A separate badge, "N technology support unknown" or similar, counts Not recorded, and each opens its own list.
- The Technology assets Support filter gets a "Support unknown" (Not recorded) choice, and "Out of support" means ended only, as on the Software tab.
- The Inventory Overview tile, Polaris's figures and anything else that relied on "out of support includes Not recorded" read the same way, or say why they don't.

Screenshots: ~/compass-uat/sprint-144/COM-2701/11-e2e-inventory-card.png, 12-test-company-inventory-card.png, 13-test-company-15-out-of-support-list.png