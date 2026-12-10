---
id: 01M9EANH1027HH6F7311TZRAXK
created: 2026-12-09T21:17:04.92885Z
updated: 2026-12-10T03:43:27.532453Z
type: task
title: 'Vulnerabilities: two sources reporting the same update missing on the same system (e.g. Automox and Nessus both reporting KB5131090) are one vulnerability with two sightings, not two'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2489
sprint: sb9n123
comments:
- id: 01M9F0RCTPEBGPGBYTYP70BNS7
  author: Steve Vine
  at: 2026-12-10T03:43:07.605901Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2): **Passed** on screen; the rest is in "Couldn't check".

    - A feed into Vulnerabilities now has a "Fixed by" field beside CVE. Its hint reads "The update that fixes it, such as KB5131090: two sources naming the same one on a system are one vulnerability". It's optional ("Left empty" when not mapped).

    Couldn't check:
    - Two sources' findings on one system merging by Fixed by (both sources shown, the CVEs combined, the higher severity, closing only when every source stops seeing it): staging has no second source reporting the same servers. The tests cover each rule.
    - The one-off merge of existing duplicates: nothing to merge on staging.
    - Nessus and Defender filling Fixed by: no Defender on staging, and the Nessus feed belongs to Test Company.
    - On production after release: map Fixed by on the Automox feed (needs your approval), then check that MPATLHVHOST1's KB5131090 shows once.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. Once Automox and Nessus (or Defender) both cover the same servers, a missing patch is counted twice.

Today a finding with **one CVE** is that CVE's issue, so two sources already merge (ADR 0129 §3c). But a finding with **several CVEs**, which is every Windows cumulative or SQL Server update (KB5131090 lists ~600), is keyed on **each source's own check**. So Automox's "KB5131090 is not installed" and Nessus's plugin for the same KB on MPATLHVHOST1 become **two vulnerabilities**: two owners, two fix-by dates, double-counted on the Register, the Security Dashboard and the reports.

## What people see
**The same fix on the same system is one vulnerability:**
- When two sources' findings on one system name **the same update that fixes them** (e.g. KB5131090), they're one vulnerability with a sighting from each.
- It shows "Reported by Automox and Nessus", with each source's own title, severity and where.
- Its CVEs are the union of both.
- Its severity is the higher of the two. A person's own severity change still wins.

**It closes only when every source reporting it no longer sees it** (or a person closes it), as single-CVE issues already do. One source closing it alone leaves it open, with "Automox no longer reports it" on its history.

**Feeds can say which update fixes a finding:** a new optional mapping field **"Fixed by"**, beside CVE.
- Readers that already know it (Nessus's Microsoft KB references, Defender's recommended update) fill it.
- **Without one**, a finding behaves as today.

**Existing duplicates:** a one-off merge after release joins today's pairs, keeping the older vulnerability's reference, owner and fix-by date. The other is closed as "Merged into VUL-n", with a link, its history and comments kept. The merge is listed in the activity log.

## Done when
- [ ] Automox and Nessus findings on one system with the same "Fixed by" are one vulnerability, showing both sources. Without "Fixed by" they stay separate.
- [ ] CVE union, higher severity, closes only when all sources stop reporting, and a person's changes win. Each is tested.
- [ ] "Fixed by" can be mapped and previewed on a feed. Nessus fills it from its KB references, and Defender from its update.
- [ ] The one-off merge joins existing pairs as above, logged. Re-running it changes nothing.
- [ ] On production after release, the Automox feed maps Fixed by (Steve approves). MPATLHVHOST1's KB5131090 then shows once, reported by every source that sees it.

## Notes (implementation)
- Issue key for a multi-CVE finding with a fix reference: `fix:<normalised ref>` (e.g. `fix:kb5131090`), in place of `check:<source>:<id>`. Unique on (company, system, issue key) does the merge, as with `cve:`.
- Automox only carries the KB inside display_name ("… (KB5131090)"). The mapping language may need a **general "extract by pattern"** operation, e.g. `{"from":"display_name","extract":"KB\\d+"}`. This is general, so ADR 0147 §9 is fine; no per-service code.
- **Amends ADR 0129 §3c.** Write the amendment.
- **On the chain:** new slot and issue key; the merge is a data migration or a one-off task. Independent of COM-2484/2485, but they touch neighbouring code, so check for drift.
