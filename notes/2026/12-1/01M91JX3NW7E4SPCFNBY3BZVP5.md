---
id: 01M91JX3NW7E4SPCFNBY3BZVP5
created: 2026-12-04T22:30:54.396119Z
updated: 2026-12-04T22:58:29.15013Z
type: task
title: Vulnerabilities ▸ Unmatched pages, and shows every target instead of stopping silently at 5,000
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2439
sprint: s5b5ggc
blocked_by:
- 01M91JWF348K745JQ1T9YENPDH
assignee: steve
label:
- improvement
priority: medium
task_status: active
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