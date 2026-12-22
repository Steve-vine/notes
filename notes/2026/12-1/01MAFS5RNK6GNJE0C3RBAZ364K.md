---
id: 01MAFS5RNK6GNJE0C3RBAZ364K
created: 2026-12-22T21:05:33.363599Z
updated: 2026-12-22T21:47:45.632932Z
type: task
title: 'deps-scan is red on every PR: pypdf 6.21.4 has GHSA-vxwm-8m4v-3m2w (CVE-2026-150312), fixed in 7.2.0 — upgrade to 7.4.2'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2698
sprint: shmmcvn
comments:
- id: 01MAFVK0J5N2P3EG7QDVASZVG8
  author: Steve Vine
  at: 2026-12-22T21:47:44.581463Z
  text: 'Merged in PR #2683 (22d5ab00e) on 22 Dec. It was two new advisories, not one: pypdf (6.21.4 → 7.4.2) and, once that was fixed, es-toolkit (1.52.0 → 1.54.0). es-toolkit comes in through the diagram library, and the new version is still within the range that library accepts. Both were upgraded rather than allowlisted. deps-scan is green, and every PDF and flowchart test passes. Nothing changes on screen. Not on staging; staging deploys are Steve''s call.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found 22 Dec ~21:00 while merging COM-2695 (#2682): the required deps-scan job fails on every PR with "CVE-2026-150312, GHSA-vxwm-8m4v-3m2w in pypdf 6.21.4 (fixed in 7.2.0)". A fixed release exists, so the fix is to upgrade, not to allowlist.

**Done when**
- pypdf is 7.4.2 (pyproject floor and uv.lock); deps-scan is green.
- Every PDF test (packs, trust centre watermark and documents, review PDFs, pen-test import, office PDFs, render) passes on it. Checked locally: 408 passed, mypy clean.
- Nobody notices anything on screen.