---
id: 01M9GGV53Z25K9HF384JATHEKE
created: 2026-12-10T17:43:29.663132Z
updated: 2026-12-10T17:52:07.102282Z
type: task
title: Polaris can't match or place an Unmatched target whose name another source also reports
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2519
sprint: sb9n123
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Found 10 Dec on production.** Steve asked Polaris to accept the "Match with" suggestions on Vulnerabilities → Unmatched. 20 of the 27 Azure (Defender) targets couldn't be named, because Automox reports a server of the same name, differing only in case. For example, 'mpwxsqlvm1' (Azure, 164 findings) and 'MPWXSQLVM1' (Automox · Missing critical and high patches, 3 findings). vulnerabilities_preview_targets, vulnerabilities_accept_suggestions and vulnerabilities_place_target all refuse with "matches more than one target … Name one exactly". Naming it with the exact case doesn't help, and none of the three tools takes a source. The screen has a button per row, so a person can do it; Polaris can't.

Affected on production: mpwxsqlvm1, Saber2, elm, mpwxautomate, mpwxdatadb1, mpwxsqlclu01, mpwxsqlclu02, MPWXDataWH, MPWXDWHTEST, mpwxprint, MPWXFinApps, mpwxsqltest2, mpwxwebconn, mpwxaadc, mpwxhvhost4, MPWXUNIPRINT, mpwxhvhost3, mpatlhvhost1, MPATLHVHOST2, mpwxhvhost6, MPWXHVHOST8.

**Done when**
1. vulnerabilities_preview_targets, vulnerabilities_accept_suggestions, vulnerabilities_place_target and vulnerabilities_ignore_target take an optional **source** (as Unmatched shows it), the way vulnerabilities_preview_match does. A name that fits targets from several sources is settled by it.
2. When no source is given and the same name comes from several sources that are all suggested for (or being placed on) **the same** technology asset, the action covers all of them, and says so with each source's findings. Only a real split, with different assets or no suggestion for one, is refused. The refusal lists each candidate with its source and suggestion, and says to name the source.
3. vulnerabilities_list_unmatched says each target's source in words Polaris can pass back as `source`.
4. Tests: two same-named targets from different sources, suggested to one asset, are both accepted in one call; the same pair with different suggestions is refused, naming both; `source` picks one.

Independent: a Polaris tool change only, no migration or API change, unless the tools share the API's request shapes, in which case it joins the chain.