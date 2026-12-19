---
id: 01MA6XJ7Y64EHZY8PTRSQWK334
created: 2026-12-19T10:29:06.630167Z
updated: 2026-12-19T11:48:12.319343Z
type: task
title: 'One missing update on one server is one vulnerability: Azure''s "Update … (KB5139772)" recommendation and Automox''s "KB5139772 is not installed" join the same record'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2641
sprint: szastez
comments:
- id: 01MA722PCNW7EH8C1F96MHVJE8
  author: Steve Vine
  at: 2026-12-19T11:48:00.021025Z
  text: |-
    Done: PR #2632 merged to main (40ce27706).

    What changes
    - One missing update on one server is one vulnerability. Azure's "Update … (KB5139772)" and the patch tool's "… (KB5139772) is not installed" become one record, with a sighting from each. It keeps the CVE, so Known exploited still lands on it. It takes the worse severity and the earlier first seen, so the earlier fix-by date, and it closes only when every source stops reporting it.
    - Copies that already exist join the older one, which keeps its VUL number. The other closes as "Merged into VUL-n", its history and comments kept. The more cautious state wins: an open copy reopens one that was accepted or marked a false positive, and the timeline says so.
    - The update is kept as a reference of its own, in full ("KB5139772"), so searching the Register for it finds the record, even where a long package name was cut short.
    - A different update on the same server stays its own vulnerability.
    - No data migration: existing duplicates join at the next read of either source. ADR 0129 amended; change-log lines added.

    Production setting needed after release (not code). The Automox feed "Missing critical and high patches (Windows Servers group)" doesn't fill **Fixed by** today. It needs Fixed by = the package's display name (or name), extracting "KB\d+". Without it, Automox's records don't name the KB and nothing joins. I haven't changed production; I'll ask first.

    Checks: backend unit suite 6168 passed; vulnerability, feed, Security Feed and cloud integration tests 291 passed, including the new ones (patch tool then Azure, Azure then patch tool, existing copies joining with open beating accepted, a different KB staying apart, closing only when both stop); ruff, mypy strict and drift clean.

    Couldn't check on staging: needs real Azure and Automox reads of the same server. On production after release, with the feed setting above: VUL-37150 / VUL-36434 become one, and the other reads "Merged into …".
- id: 01MA7232CZE4R3E5NCC0P8D3DR
  author: Steve Vine
  at: 2026-12-19T11:48:12.319122Z
  text: |-
    Done: PR #2632 merged to main (40ce27706).

    What changes
    - One missing update on one server is one vulnerability. Azure's "Update … (KB5139772)" and the patch tool's "… (KB5139772) is not installed" become one record, with a sighting from each. It keeps the CVE, so Known exploited still lands on it. It takes the worse severity and the earlier first seen, so the earlier fix-by date, and it closes only when every source stops reporting it.
    - Copies that already exist join the older one, which keeps its VUL number. The other closes as "Merged into VUL-n", its history and comments kept. The more cautious state wins: an open copy reopens one that was accepted or marked a false positive, and the timeline says so.
    - The update is kept as a reference of its own, in full ("KB5139772"), so searching the Register for it finds the record, even where a long package name was cut short.
    - A different update on the same server stays its own vulnerability.
    - No data migration: existing duplicates join at the next read of either source. ADR 0129 amended; change-log lines added.

    Production setting needed after release (not code). The Automox feed "Missing critical and high patches (Windows Servers group)" doesn't fill **Fixed by** today. It needs Fixed by = the package's display name (or name), extracting "KB\d+". Without it, Automox's records don't name the KB and nothing joins. I haven't changed production; I'll ask first.

    Checks: backend unit suite 6168 passed; vulnerability, feed, Security Feed and cloud integration tests 291 passed, including the new ones (patch tool then Azure, Azure then patch tool, existing copies joining with open beating accepted, a different KB staying apart, closing only when both stop); ruff, mypy strict and drift clean.

    Couldn't check on staging: needs real Azure and Automox reads of the same server. On production after release, with the feed setting above: VUL-37150 / VUL-36434 become one, and the other reads "Merged into …".
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found with Steve on production, 19 Dec 2026, while looking at the .NET vulnerabilities on the Register.

## What's wrong
The same missing Windows update on the same server shows on the Vulnerabilities register **twice**, from two sources, as two records with different severities and fix-by dates:

| Server | Automox (patch tool) | Azure (Defender for Cloud, system updates) |
|---|---|---|
| MPWXHVHOST3 | VUL-37150 "2026-12 Cumulative Update for .NET Framework 3.5, 4.7.2 and 4.8 for Windows Server 2019 for x64 (KB5139772) is not installed": critical, CVE-2026-142748 (known exploited), fix by 15 Dec, overdue | VUL-36434 "Update 2026-12 Cumulative Update … (KB5139772)": medium, no CVE, fix by 8 Jan |
| MPWXHVHOST4 | VUL-37177 | VUL-36285 |
| MPWXSQLVM1 | VUL-37165 | VUL-33716 |
| MPWXSQLVM2 | VUL-37148 | VUL-32493 |

The same probably applies to other updates Azure recommends and a patch tool or Nessus also reports (KB5139776, KB5137295 and the monthly Windows cumulative updates). People fixing them count one job twice. Fixing the server closes both eventually, but the medium copy hides the fact that this is a critical, known-exploited, overdue item. The open and overdue figures are inflated too.

**Why (technical):** `core/vulnerabilities/sources.py` `issue_key_for()` gives a finding with exactly one CVE the issue `cve:<id>`, and only falls back to `fix:<update>` (COM-2489) when there's no single CVE. Automox names one CVE, so its record is `cve:CVE-2026-142748`. Azure's system-update assessments name **no CVE and no fixing update** (`core/vulnerabilities/clouds/azure.py:294` calls `issue_key_for(SOURCE, key, cves)` without `fixed_by`), so its record is `check:azure:<assessment>`. The two keys never meet. Separately, Automox's reference is cut at 100 characters ("…(KB5"), so the KB number is lost from its references.

## What people see after the fix
- **One missing update on a server is one vulnerability**, whichever tools report it. Each tool is a sighting on it: Automox, Azure, Nessus, the server agent.
- **It carries the most serious view**: the CVE(s) a source names, known exploited if any is, the highest severity, and the earliest fix-by.
- **The update's KB is kept in full** in its references, so it can be searched ("KB5139772").
- **Fixed means fixed by all**: it closes when the update is installed, as each source stops reporting it, the same way sightings close today.
- Records already on the Register that are the same update on the same server are joined into one, keeping the older reference and every decision (Accepted, False positive, comments), with a timeline line saying it was joined.

## Done when
- [ ] On production after release, MPWXHVHOST3, MPWXHVHOST4, MPWXSQLVM1 and MPWXSQLVM2 each have **one** open vulnerability for KB5139772: critical, CVE-2026-142748, with Automox and Azure as sightings. The Azure-only medium copies are joined into them.
- [ ] A new Azure system-update recommendation for a KB that a patch tool already reports on that server joins that record, and so does the reverse.
- [ ] Searching the Register for "KB5139772" finds them. The KB isn't cut off in references.
- [ ] Open and overdue counts drop by the number joined.
- [ ] A decision on either copy (Accepted, False positive, a comment) survives the join. Where the two disagree, the person is told in the timeline and the more cautious state stands (open beats accepted).

## Notes
- Identity is ADR 0129 (one vulnerability per issue per system) plus COM-2489 (fixing update as the issue). This extends COM-2489: a finding that names **both** a single CVE and its fixing update should meet a finding that names only the update. Options: key by the update whenever one is named (with a data migration to re-key `cve:` records that also carry a KB), or match a `fix:` finding to an existing `cve:` record on the same system with the same fixing update. Pick whichever keeps Security Feed raising (`cve:<id>`, COM-2620) joining the same record. That must keep working: Known exploited and Automox on the same CVE stay one record.
- The Azure reader needs to pull the fixing update from a system-update assessment: the KB in its title or in the assessment's details. That's general parsing ("KB" followed by digits), not knowledge of Azure products, and must respect the "no per-service logic" rule where the reader is a Collection definition rather than built-in code. Azure is a built-in cloud reader (`clouds/azure.py`), so it's allowed there.
- Automox's reference cut ("…(KB5") is the 100-character limit on references. Keep the KB, e.g. by storing the fixing update as its own reference.
- Likely **on the chain**: re-keying existing records is a data migration.
- **Don't start yet**: Steve says no coding on new sprint 141 tasks until he gives the word (19 Dec).