---
id: 01MAHFCHP3SKGPDTWDB8XJF7ZQ
created: 2026-12-23T12:52:58.691179Z
updated: 2026-12-23T13:30:25.077136Z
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
assignee: steve
label:
- bug
priority: low
task_status: active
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