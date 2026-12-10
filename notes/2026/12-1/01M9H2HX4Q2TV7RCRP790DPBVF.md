---
id: 01M9H2HX4Q2TV7RCRP790DPBVF
created: 2026-12-10T22:53:00.951822Z
updated: 2026-12-10T22:53:02.74912Z
type: task
title: 'Searching the Vulnerabilities register leaves its filter counts blank: the counts request fails whenever there''s a search'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2528
sprint: sb9n123
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Found in COM-2525's pre-UAT on staging (10 Dec ~22:52 GMT). It isn't caused by COM-2525; it has been there since COM-2438 (5 Dec).**

**What happens:** type anything in Vulnerabilities ▸ Register's search, such as "VUL-842" or a CVE. The list filters correctly, but the request for the filter counts (each filter option's count and the result bar) fails with a server error. The options then show no counts.

**Why (technical):** the search clause in `core/vulnerabilities/register_filter.py` (~line 163) has `exists(select(1).where(VulnerabilitySighting.vulnerability_id == v.id, …))` with no FROM of its own. In `register_page.facets()`, the Source counts query already joins `vulnerability_sightings`, so SQLAlchemy auto-correlates both tables out of the subquery. The error is "returned no FROM clauses due to auto-correlation".

**Done when**
- [ ] Searching the Register by a title word, a VUL- reference or a CVE shows every filter option's count and the result bar, with no error.
- [ ] The Source counts count only the vulnerabilities the search finds.
- [ ] A test calls the counts with a search, including one that matches only a source's title.

**Independent:** no migration, no API change.