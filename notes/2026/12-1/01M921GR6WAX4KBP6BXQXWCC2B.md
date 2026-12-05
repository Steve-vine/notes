---
id: 01M921GR6WAX4KBP6BXQXWCC2B
created: 2026-12-05T02:46:18.076784Z
updated: 2026-12-05T02:46:27.676516Z
type: task
title: Vulnerabilities ▸ Unmatched opens and refilters quickly on a company with tens of thousands of findings
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2443
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Fix-forward from COM-2439's pre-UAT (staging 1a762fd52, 5 Dec).**

On staging's Test Company (791 targets, ~79,500 findings) the paged Unmatched list takes 2.4–5.8 s to load, about 6 s on first open and after every filter or sort change; the summary behind the tab count takes ~2 s. The builder measured ~60 ms locally with 20,000 targets but few findings each, so the cost is likely in counting open findings per target over a large findings table. Production has a similar shape (~790 targets, 77k+ findings).

## What people see
- Unmatched (Waiting and Ignored) opens, pages, filters and sorts in under 1 second on a company with ~800 targets and ~80,000 findings. The tab count and the Overview's "N findings on M targets" line come back as quickly.
- Nothing else changes: same rows, counts, sorts and filters.

## Notes
- Find where the time goes with EXPLAIN ANALYZE on staging-shaped data (many findings per target), not just many targets. Count and page in the database; an index (migration) is fine if that's the cure — reserve the next free migration number at build time, and a migration PR is not auto-merged.
- Check the summary/count call used by the tab badge and Overview too.

## Done when
- On staging Test Company, Unmatched opens and each filter/sort change returns in under 1 s (say what you measured, before and after).
- An integration test seeds many findings per target and asserts the query plan uses the intended index or the timing stays bounded.