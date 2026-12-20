---
id: 01MA9JQ7976XTE0HHN8PZQHF4V
created: 2026-12-20T11:17:18.759785Z
updated: 2026-12-20T15:16:13.080657Z
type: task
title: Software found on a server keeps feeding the Security Feed its version after it's moved to another entry, merged into a duplicate, or its whole-product rule is pointed elsewhere
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2649
sprint: szastez
comments:
- id: 01MA9R2R7ZE5D0649026J1PBPH
  author: Steve Vine
  at: 2026-12-20T12:50:59.455574Z
  text: |-
    Built and merged: PR #2636 (squash 9f957ea4d), 20 Dec.

    What changed:
    - Software a person matched or moved onto an entry that already holds software of its own now counts as that entry on each server and device, at the version it runs there. The same goes for software Compass found is the same product, edition and version. Deployed on, the device count, found-on versions, Security advisories and known-exploited raising all see it.
    - Pointing an "Every version of …" rule at another entry makes that entry cover every version, as deciding the whole product does. The entry it left stops covering every version unless another product's rule still sends versions there. Adding such a rule on Rules does the same; removing one takes it back.
    - Deleting an entry as a duplicate carries "covers every version" across and moves its open vulnerabilities to the entry it duplicates. Closed ones keep their old name. A vulnerability naming a deleted entry is renamed the next time its source reports it.
    - A part filed by an ordinary rule (the Visual C++ Minimum Runtime under the Redistributable) still counts only where the entry covers every version. ADR 0197 has an amendment saying so.
    - A migration marks the live entries an "Every version of …" rule points at today (SFT-85 and SFT-90 on production) and takes nothing away.

    One behaviour change to know: matching software to an entry now adds that server to the entry's Deployed on. For example, matching Windows Server 2022 (Azure) to the 2019 Datacenter entry lists that server under it. The entry's own software and support dates don't change.

    Tests: new tests cover the three Done-when cases, removing a rule taking coverage back, and the migration. ~120 related integration tests and the unit suite (6,172) pass.

    What to check (production, after release):
    - SFT-85 SQL Server 2017 lists MPWXDataWH and MPWXDWHTEST on 14.0.1000.169, with advisories (CVE-2019-1068 among them). SFT-90 lists MPWXSQLCLU01/02 on 13.3.6300.2. Advisories appear after the next Security Feed rematch.
    - VUL-47815 is already Fixed and keeps naming the deleted SFT-157 (closed records keep their name); VUL-47816 is probably the same.
    - SFT-62 (VC++ 2015-2022) lists the extra servers and devices where the matched 2015-2019 / 2022 copies run. SFT-65 should behave the same way.
- id: 01MAA0CNMRBRCXB77PZANKJYDQ
  author: Steve Vine
  at: 2026-12-20T15:16:13.08034Z
  text: |-
    Pre-UAT on staging (0ebcb9987, 20 Dec): **Couldn't check**. The done-when is about production's SQL Server entries (SFT-85, SFT-90, SFT-157), which E2E Test Company doesn't have, and staging's migration had nothing of E2E's to mark. On staging:
    - The deploy and its migration ran cleanly.
    - E2E's Software pages (Deployed on, Advisories, Vulnerabilities) load and show each server's version, e.g. SFT-32 .NET 8 at 8.0.33.
    - The three cases (move to an entry, retarget a whole-product rule, delete as duplicate) are covered by the new integration tests.
    What Steve should look at on production, after release and the next Security Feed rematch:
    - SFT-85 SQL Server 2017 lists MPWXDataWH and MPWXDWHTEST on 14.0.1000.169, with advisories including CVE-2019-1068.
    - SFT-90 lists MPWXSQLCLU01/02 on 13.3.6300.2.
    - SFT-62 lists the extra servers and devices where the matched VC++ 2015-2019 / 2022 copies run.
assignee: steve
label:
- bug
priority: high
task_status: review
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