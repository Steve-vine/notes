---
id: 01M9GGV53Z25K9HF384JATHEKE
created: 2026-12-10T17:43:29.663132Z
updated: 2026-12-10T18:50:25.538568Z
type: task
title: Polaris can't match or place an Unmatched target whose name another source also reports
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2519
sprint: sb9n123
comments:
- id: 01M9GM0NK9881RT20FQ08TJYBF
  author: Steve Vine
  at: 2026-12-10T18:38:56.105053Z
  text: |-
    Merged as PR #2512 (main 62484856e). On staging 62484856e since about 18:35 GMT on 10 Dec. Pre-UAT through Polaris on staging, as Steve Vine, in E2E Test Company only.

    1. PASSED: all four tools take a source.
       - vulnerabilities_preview_targets (accept_suggestions) for preuat-2484-ipnamed with source "Nessus": 1 target, 2 findings, onto 1 asset.
       - With source "Automox" (which E2E Test Company doesn't have): refused, "No source matches 'Automox'."
       - vulnerabilities_accept_suggestions, vulnerabilities_ignore_target and vulnerabilities_place_target (two targets, onto "COM-2494 UAT spare laptop") all took source "Nessus" and found their targets. I gave each a deliberately wrong findings count, so each refused with the right number ("moves 2 findings, not 0", "has 2 open findings, not 0", "These 2 targets have 3 open findings, not 0"). Nothing was changed.
    2. COULDN'T CHECK on staging: the same name from two sources, both suggested for one asset, accepted in one call; or refused, naming both, when they're suggested for different assets. E2E Test Company has no second vulnerability source. Its fake Automox only feeds Devices, and I didn't add a Vulnerabilities feed to that shared test fixture. The integration tests cover it: tests/test_assistant_vulnerability_same_name.py, the Azure mpwxsqlvm1 / Nessus MPWXSQLVM1 pair (both accepted in one call), elm from both sources with no shared suggestion (refused, listing each source, its findings and suggestion), and `source` picking one.
       Steve, on production after the release: ask Polaris to accept the suggestions for the 20 targets listed above (mpwxsqlvm1, Saber2, elm …). Each Azure/Automox pair suggested for the same asset should go in one call, with both sources' findings named.
    3. PASSED: vulnerabilities_list_unmatched gives each target's source in words ("source": "Nessus"), and that same word is accepted as `source`.
    4. Tests: 3 new and 21 existing Polaris vulnerability tests pass; unit suite 5,551 passed.

    Not released.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Found 10 Dec on production.** Steve asked Polaris to accept the "Match with" suggestions on Vulnerabilities → Unmatched. 20 of the 27 Azure (Defender) targets couldn't be named, because Automox reports a server of the same name, differing only in case. For example, 'mpwxsqlvm1' (Azure, 164 findings) and 'MPWXSQLVM1' (Automox · Missing critical and high patches, 3 findings). vulnerabilities_preview_targets, vulnerabilities_accept_suggestions and vulnerabilities_place_target all refuse with "matches more than one target … Name one exactly". Naming it with the exact case doesn't help, and none of the three tools takes a source. The screen has a button per row, so a person can do it; Polaris can't.

Affected on production: mpwxsqlvm1, Saber2, elm, mpwxautomate, mpwxdatadb1, mpwxsqlclu01, mpwxsqlclu02, MPWXDataWH, MPWXDWHTEST, mpwxprint, MPWXFinApps, mpwxsqltest2, mpwxwebconn, mpwxaadc, mpwxhvhost4, MPWXUNIPRINT, mpwxhvhost3, mpatlhvhost1, MPATLHVHOST2, mpwxhvhost6, MPWXHVHOST8.

**Done when**
1. vulnerabilities_preview_targets, vulnerabilities_accept_suggestions, vulnerabilities_place_target and vulnerabilities_ignore_target take an optional **source** (as Unmatched shows it), the way vulnerabilities_preview_match does. A name that fits targets from several sources is settled by it.
2. When no source is given and the same name comes from several sources that are all suggested for (or being placed on) **the same** technology asset, the action covers all of them, and says so with each source's findings. Only a real split, with different assets or no suggestion for one, is refused. The refusal lists each candidate with its source and suggestion, and says to name the source.
3. vulnerabilities_list_unmatched says each target's source in words Polaris can pass back as `source`.
4. Tests: two same-named targets from different sources, suggested to one asset, are both accepted in one call; the same pair with different suggestions is refused, naming both; `source` picks one.

Independent: a Polaris tool change only, no migration or API change, unless the tools share the API's request shapes, in which case it joins the chain.