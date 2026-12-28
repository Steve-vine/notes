---
id: 01MAXZGFJ9DZVK46WXNV064DKC
created: 2026-12-28T09:25:37.993964Z
updated: 2026-12-28T11:47:41.951724Z
type: task
title: Switch off all 257 earlier software rules once v0.67.0 is on production
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2753
sprint: shmmcvn
blocked_by:
- 01MAXWWK9EKD2BV1KKG1DD4KQH
comments:
- id: 01MAY4Y6MAD0PW2XQZVET2XDFP
  author: Steve Vine
  at: 2026-12-28T11:00:30.474514Z
  text: |-
    Checked on production after Steve switched the rules off (28 Dec, about 11:05). I checked only; I changed nothing.
    - Earlier software rules: 257 in all, 0 on, none holding anything for a person to confirm.
    - Systems' support is unchanged from this morning: In support 28 · Extended 30 · Not recorded 41 · Out of support 87.
    - Software register: 347 entries (339 deployed).
    The rules only ever decided software as it was newly found, so the real test is the next agent and directory reads. I'll compare again after tonight's reads.
assignee: steve
label:
- chore
priority: high
task_status: done
---
**Why:** since v0.66.0 the earlier software rules can't be edited, but while switched on they still file software as discovery reads it. Production has 257 of them (250 on). Of those:
- 151 have already moved into the new model;
- 78 needed nothing;
- 28 are left.

**Wait for:** COM-2745 (in v0.67.0). Until then, switching a rule off would lose three things:
- a server's support badge would miss software without a Software entry;
- known-exploited vulnerabilities would be missed while inferred findings are off;
- discarded titles would reappear under "Not in Software register".

**What to do** (after v0.67.0 is on production and Claude has checked it): go to Inventory ▸ Discovered ▸ Products ▸ Earlier rules and switch each rule off. Polaris can no longer change them.

**Done when:** all 257 read Off. Then tell Claude, who checks that nothing has changed: support badges, known exploited, the Not in Software register list, and the benchmark.