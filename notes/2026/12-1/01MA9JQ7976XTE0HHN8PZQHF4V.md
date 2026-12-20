---
id: 01MA9JQ7976XTE0HHN8PZQHF4V
created: 2026-12-20T11:17:18.759785Z
updated: 2026-12-20T11:32:59.158213Z
type: task
title: Software found on a server keeps feeding the Security Feed its version after it's moved to another entry, merged into a duplicate, or its whole-product rule is pointed elsewhere
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2649
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found on production, 20 Dec 2026, removing the duplicate SQL Server entries.

## What happened
SFT-157 "SQL Server 2017 Database Engine Services" duplicated SFT-85 "SQL Server 2017". SFT-157 knew each server's build (MPWXDataWH and MPWXDWHTEST on 14.0.1000.169, the unpatched release) and its Security section listed **190 advisories**, two known exploited. It also raised VUL-47815/47816 (CVE-2019-1068, known exploited). To remove the duplicate I:
1. moved "SQL Server 2017 Database Engine Services 14" to SFT-85 (Move to another entry);
2. pointed the whole-product rule "Every version of SQL Server 2017 Database Engine Services" at SFT-85;
3. deleted SFT-157 as a duplicate of SFT-85.

Discovered ▸ Software ▸ In Inventory now says that software counts as SFT-85, and later versions will too. But SFT-85 shows **no build on any server and 0 advisories**. Its only other source, the SQL instance the directory reports, carries no version. The production SQL servers' exposure has disappeared from the Software entry, and nothing would raise a vulnerability for a new known-exploited SQL Server 2017 flaw. The same happened to SQL Server 2016 (SFT-156 merged into SFT-90, on MPWXSQLCLU01/02). For comparison, SFT-94 SQL Server 2019 shows its build (15.0.2000.5) and 204 advisories: it got there through the whole-product decision in Discovered.

VUL-47815/47816 are still open, but they now name a deleted entry (SFT-157).

**Why (technical):** a server's versions for an entry come from `software_filing.counting`, which includes an entry's parts only where `every_version` is true. Only the whole-product decision (`discovered_products._decide`) ever sets it. Moving a match onto an entry (`software_moves`), changing a whole-product rule's target (`inventory_update_software_rule`) and deleting with `duplicate_of` all leave the new entry with `every_version` false. Its parts then count for filing and deployment but not for `installed.on_servers`, so `advisory_match` and the found-on list don't see their versions.

## What people see after the fix
- Software found on servers that counts as an entry, however it got there (matched, moved, merged from a duplicate, or filed by a rule sent to that entry), gives that entry each server's own version. The entry's Security section, its servers' found-on versions and the Security Feed's raising all use it.
- Pointing a whole-product rule at another entry makes that entry cover every version, as making the decision does, and the old entry stops covering it unless another product still sends it there.
- Deleting an entry as a duplicate carries "covers every version" across, and re-points its open vulnerabilities at the entry it duplicated.

## Done when
- [ ] On production after release, SFT-85 SQL Server 2017 shows MPWXDataWH and MPWXDWHTEST on 14.0.1000.169 and lists the advisories SFT-157 had (190 on 20 Dec), CVE-2019-1068 among them. SFT-90 shows MPWXSQLCLU01/02 on 13.3.6300.2.
- [ ] VUL-47815 and VUL-47816 name SFT-85, not the deleted SFT-157.
- [ ] Tests: move a match to a single-version entry → its versions reach the entry's advisories. Retarget a whole-product rule → the new entry covers every version. Delete as duplicate → the kept entry covers every version and the open vulnerabilities move.
- [ ] Check every entry on production with parts it doesn't use (today's re-filing: SFT-62, SFT-65, SFT-241–245) and say which gain versions.

## Notes
- If the fix needs a migration (backfilling `every_version` on entries that already have a retargeted whole-product rule), it joins the chain.
- **Don't start yet**: log-only session; Steve gives the word to build.