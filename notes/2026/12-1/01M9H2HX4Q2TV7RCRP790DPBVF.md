---
id: 01M9H2HX4Q2TV7RCRP790DPBVF
created: 2026-12-10T22:53:00.951822Z
updated: 2026-12-10T23:50:15.963764Z
type: task
title: 'Searching the Vulnerabilities register leaves its filter counts blank: the counts request fails whenever there''s a search'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2528
sprint: sb9n123
comments:
- id: 01M9H2YFN27BJDFE7S9AQYGQ9P
  author: Steve Vine
  at: 2026-12-10T22:59:53.121945Z
  text: 'PR #2520 opened (10 Dec ~23:20 GMT), auto-merge on. It''s independent: no migration, no API change. The search''s subquery into each source''s title now has its own FROM, so the Source counts no longer fail. A new test searches by title, CVE, a source''s title, one letter and a VUL- reference, and checks that every count equals what choosing it lists. It fails on main and passes with the fix. Checks: Register suites 12 passed, unit 5,580 passed, ruff and mypy clean.'
- id: 01M9H5TPYSRWBEJ0HEJRY36A9Z
  author: Steve Vine
  at: 2026-12-10T23:50:15.257843Z
  text: |-
    Pre-UAT: PASSED on staging 1d425355a (Browser smoke green), E2E Test Company, 10 Dec ~23:40 GMT. Screenshots are in ~/compass-uat/sb9n123/COM-2528/.
    - Vulnerabilities ▸ Register, searching CVE-2026-10023:
      - State counts Open 1 and All 1.
      - The Source filter lists every source with a count: "Recorded by hand (1)", the rest 0. Before the fix, the counts request failed and the filters stayed blank.
    - Searching "ssl" (25 of 821 open, in 16 issues):
      - Source counts are Nessus 2, Pen test 1 and Version match 22, which adds up to the 25.
      - Picking Nessus shows "2 of 821 open vulnerabilities match, in 2 issues", the same as its count.
    - No errors in the browser console for the Register's own requests.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in COM-2525's pre-UAT on staging (10 Dec ~22:52 GMT). It isn't caused by COM-2525; it has been there since COM-2438 (5 Dec).**

**What happens:** type anything in Vulnerabilities ▸ Register's search, such as "VUL-842" or a CVE. The list filters correctly, but the request for the filter counts (each filter option's count and the result bar) fails with a server error. The options then show no counts.

**Why (technical):** the search clause in `core/vulnerabilities/register_filter.py` (~line 163) has `exists(select(1).where(VulnerabilitySighting.vulnerability_id == v.id, …))` with no FROM of its own. In `register_page.facets()`, the Source counts query already joins `vulnerability_sightings`, so SQLAlchemy auto-correlates both tables out of the subquery. The error is "returned no FROM clauses due to auto-correlation".

**Done when**
- [ ] Searching the Register by a title word, a VUL- reference or a CVE shows every filter option's count and the result bar, with no error.
- [ ] The Source counts count only the vulnerabilities the search finds.
- [ ] A test calls the counts with a search, including one that matches only a source's title.

**Independent:** no migration, no API change.