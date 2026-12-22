---
id: 01MAFS5RNK6GNJE0C3RBAZ364K
created: 2026-12-22T21:05:33.363599Z
updated: 2026-12-22T21:05:37.549451Z
type: task
title: 'deps-scan is red on every PR: pypdf 6.21.4 has GHSA-vxwm-8m4v-3m2w (CVE-2026-150312), fixed in 7.2.0 — upgrade to 7.4.2'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2698
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found 22 Dec ~21:00 while merging COM-2695 (#2682): the required deps-scan job fails on every PR with "CVE-2026-150312, GHSA-vxwm-8m4v-3m2w in pypdf 6.21.4 (fixed in 7.2.0)". A fixed release exists, so the fix is to upgrade, not to allowlist.

**Done when**
- pypdf is 7.4.2 (pyproject floor and uv.lock); deps-scan is green.
- Every PDF test (packs, trust centre watermark and documents, review PDFs, pen-test import, office PDFs, render) passes on it. Checked locally: 408 passed, mypy clean.
- Nobody notices anything on screen.