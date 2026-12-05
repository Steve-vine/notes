---
id: 01M921GR6WAX4KBP6BXQXWCC2B
created: 2026-12-05T02:46:18.076784Z
updated: 2026-12-05T03:59:21.544722Z
type: task
title: Vulnerabilities ▸ Unmatched opens and refilters quickly on a company with tens of thousands of findings
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2443
sprint: s5b5ggc
comments:
- id: 01M923P57SMQPJG316KBWD437F
  author: Steve Vine
  at: 2026-12-05T03:24:12.409818Z
  text: |-
    Built and merged: PR #2443, 5 Dec. Migration 1011_open_findings_index (adds one index; no data changes).

    What people now see:
    - Vulnerabilities ▸ Unmatched (Waiting and Ignored) opens quickly on a company with tens of thousands of findings; every page, filter, words filter and sort change comes back quickly too. The tab's count and the Overview's "N findings on M targets" line come back quickly.
    - Nothing else changes: same rows, totals, findings counts, sorts and filters (checked case by case against the old code). A page past the end (e.g. just after placing the last target on the last page) still shows the right totals. Polaris's Unmatched list and counts are quicker too.

    Cause: every count of a target's open findings read the whole findings table, wide rows and all, once for the summary and twice per list request (total findings, and the "most findings first" sort). Staging's database has 1 CPU, which fits 2.4–5.8 s per list and ~2 s for the summary.
    Fix: an index of open findings only (each count now reads ~2 MB of index), and the list counts once per request.

    Local, staging-shaped (2,430 targets, 243,000 wide findings, 20% closed; database limited to 1 CPU), before → after: most findings first 205 → 17 ms; by name 98 → 17 ms; source filter 153 → 10 ms; words filter 188 → 12 ms; summary 106 → 6 ms.

    **Steve to know:** each source read touches every finding it sees, and until the database tidies up afterwards (normally within minutes) a count falls back to one full pass: still half of today's two (locally 60–115 ms vs 100–224 ms). Removing that entirely would mean keeping a count on each target, which touches many write paths; not done.

    Pre-UAT on staging after deploy: time Unmatched's first open and each filter and sort on Test Company (target under 1 s); tab count and Overview line under 1 s; totals as before (791 targets). Repeat a few minutes later if a source read has just run.
- id: 01M925PGY83M8EVGC9YNRSH7JN
  author: Steve Vine
  at: 2026-12-05T03:59:21.544525Z
  text: |-
    Pre-UAT on staging 1ce6ecd41 (5 Dec): **Passed.**
    Steps (E2E Admin A; Test Company read only): Overview, then Unmatched; fresh load; each column sort both ways; Per page 100/200/500/50; pages 2 and 16; each Kind and Source; words filter ("chinwag", "i-0", nothing-matching, cleared); Ignored and back. Times from the browser's network timings, plus a second sample at 03:58.
    Seen: totals as before: badge "Unmatched 791", Overview "79,518 findings on 791 targets aren't on a technology asset yet.", bar "1–50 of 791"; Kind and Source counts each sum to 791; Ignored "0 of 0".
    Speed (was 2.4–5.8 s list, ~2 s count): first open list 103 ms server / 462 ms click-to-rows, count 80 ms; Overview count 88–143 ms; tab from Overview 62 ms; each sort 45–65 ms (103–154 ms to rows); Per page 44–72 ms; pages 44–46 ms; Kind and Source filters 26–59 ms; words filter 19–63 ms; Ignored 23 ms; second sample 17–71 ms for every call.
    Not caught: the short slow window right after a source read (last AWS read 00:37 UTC, three hours earlier). Steve: open Unmatched just after an AWS read to see it.
    Minor: changing Kind on page 16 sent one extra page-16 request before page 1 (both <30 ms; landed on page 1).
    Screenshots: ~/compass-uat/sprint-136/COM-2443/testco-overview-line.png, testco-unmatched-scrolled.png
assignee: steve
label:
- bug
priority: high
task_status: review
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