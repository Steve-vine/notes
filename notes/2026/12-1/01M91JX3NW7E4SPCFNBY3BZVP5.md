---
id: 01M91JX3NW7E4SPCFNBY3BZVP5
created: 2026-12-04T22:30:54.396119Z
updated: 2026-12-05T02:47:05.067893Z
type: task
title: Vulnerabilities ▸ Unmatched pages, and shows every target instead of stopping silently at 5,000
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2439
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
comments:
- id: 01M91S629T8QT6P648DD0NEJNN
  author: Steve Vine
  at: 2026-12-05T00:20:39.353542Z
  text: |-
    Built and merged: PR #2437 (2cf2381e6), 4 Dec 23:43 UTC. No migration.

    What people now see:
    - Unmatched (Waiting and Ignored) pages with the standard page bar frozen at the bottom: "1–50 of 505", Previous / Next, page numbers, Per page 50 / 100 / 200 / 500.
    - No silent ceiling: the old hidden stop at 5,000 targets is gone; every target is reachable.
    - Filters, the words filter (name, other names, address, the address Compass matches on; capitals ignored), and the Target / Source / Findings / First seen sorts work across every target, done by the server. "Most findings first" stays the default. A new Kind filter (Host, Repository, Image, Cloud resource…), as the tab had none.
    - The page is in the address (its own key, so it doesn't clash with the Register's paging).
    - Placing, ignoring, saving a rule or making an asset from a target keeps you on the page and refreshes; an emptied page steps back to the last page there is.
    - Selecting several to place or ignore works within the page ("Select all" ticks that page). The tab's count, the Overview's "N findings on M targets…" line, and COM-2436's "why it's unmatched" note are unchanged.
    - Polaris's Unmatched list shows the 100 targets with most findings and says "showing 100 of N" with the true total; placing or ignoring by name finds a target however far down it is.

    Notes and choices:
    - No "Select all N that match": bulk place/ignore takes a list of chosen targets (up to 5,000), not filters. The task allowed this.
    - **Steve to say:** the bar reads "1–50 of 505", without the word "targets" the task's example had (the count line above the rows is gone, per the bar's rule). Adding a noun would be a small change to the shared bar.
    - Speed: 20,000 targets for one company, whole request ~60 ms; default sort 22 ms in the database. Counting and paging in the database; existing indexes suffice.

    Pre-UAT on staging after deploy: paging, Per page, filters and sorts with the totals right; last row on the last page placed or ignored steps back a page; tab badge and Overview line still agree; Polaris says "showing 100 of N".
- id: 01M921J63BYD4T0ZK86EASWB2A
  author: Steve Vine
  at: 2026-12-05T02:47:05.067632Z
  text: |-
    Pre-UAT on staging 1a762fd52 (5 Dec): **Passed, except one part Couldn't check; slow on a large company (fix-forward COM-2443).**
    Steps (E2E Admin A): Test Company (read only) Unmatched ▸ Waiting: badge vs Overview line; Kind, Source, words filter from page 3; every sort both ways; every Per page, last page, refresh. Polaris unmatched list. E2E: Waiting and Ignored.
    Seen: "1–50 of 791"; badge 791; Overview "79,518 findings on 791 targets"; Kind and Source breakdowns each sum to 791. Filters → page 1; "staging"/"STAGING" both 54. Target, Source, Findings, First seen sort right both ways. Per page 50/100/200/500; at 200 page 4 "601–791 of 791", Next greyed; refresh keeps page and size. Polaris "showing 100 of 791 targets, most findings first".
    Slow: on Test Company the list takes 2.4–5.8 s, ~6 s on first open and after every filter or sort; the summary ~2 s. Logged as COM-2443 (high) to bring it under 1 s.
    Couldn't check: stepping back a page after placing/ignoring the last row on the last page (E2E has one Waiting target and nothing Ignored). Steve: try it on a company with more than 50 targets.
    Screenshots: ~/compass-uat/sprint-136/COM-2439/testco-unmatched-last-page-scrolled.png, e2e-ignored.png
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve, 4 Dec.** Part of paging every long list with the standard page bar.

## Today
- `UnmatchedTab.tsx:128` loads every target (`useTargets`, `sourceHooks.ts:23-33` → `GET /api/v1/vulnerability-targets?company_id&state`), filters and sorts in the browser (:140-151) and renders every row (:273).
- The API (`api/v1/vulnerability_targets.py:239-256`) has no limit, offset or total, and a **silent `.limit(5000)`**. A company with more targets than that never sees the rest, and nothing says so.

## What people see
- **Unmatched pages with the standard page bar,** frozen at the bottom: "1–50 of 505 targets", Previous / Next, page numbers, per page.
- **Its filters (source, kind, state: waiting / ignored…), search and sorts work across every target,** done by the server. "Most findings first" stays the default.
- **No silent ceiling:** every target is reachable.
- **Placing, ignoring or making a rule from a target** leaves you on the same page, with the list refreshed. If the page empties, go to the previous page.
- **Selecting several targets to place at once** works within the page, plus "Select all N that match" if bulk placing supports it today. If it doesn't, the page is enough; say so in the PR.
- The tab's badge count and the Overview's "N findings on M targets…" line (COM-2435) stay right.

## Notes
- API: `{items, total}` with limit, offset and the sorts. This changes the API shape, so it joins the chain.
- Polaris `vulnerabilities_list_unmatched` already says "showing 100 of N"; keep it working.
- Blocked by the standard page bar task.

## Done when
- On staging, with more than 5,000 targets seeded, every one is reachable by paging. Filters and sorts are right across all of them, and the totals match.
- Tests cover server paging and totals past 5,000 (integration) and the tab's paging (Vitest).