---
id: 01MAJ8N536AW1N3AQDTPEKN02B
created: 2026-12-23T20:14:35.110098Z
updated: 2026-12-23T20:55:13.074663Z
type: task
title: A Software entry's Advisories tab says "Its release line is affected" where the preview says "release line not stated", and a server's Software tab counts only some advisories to check (.NET 10 reads "1 advisory" but opens 8)
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2707
sprint: shmmcvn
comments:
- id: 01MAJAZGZG7VXMMVBRENK7E8TX
  author: Steve Vine
  at: 2026-12-23T20:55:12.111854Z
  text: |-
    Built and merged: PR #2694, merge commit db7667ceb. Not on staging yet.

    What changes
    - Each advisory under To check on a Software entry's Advisories tab now gives the same reason as the inferred-findings preview's Why:
      · "Release line not stated: possible": the advisory doesn't say whether this release line is covered. This used to read "Its release line is affected".
      · "No fix stated for its release line: possible": unchanged.
      · "Renamed product: possible": the advisory names the product under another name. This used to read "Versions can't be compared".
      · "All versions: possible": the advisory says every version, with no range. This used to read "Versions not stated".
      · "Versions can't be compared" and "Versions not stated": unchanged.
    - "Its release line is affected" is gone. It could only come from software the software map doesn't know, judged by its product link alone. There it now reads "Release line may be affected: possible", which is true whichever way it arises.
    - A technology asset's Software tab now judges each piece of software exactly as the entry's Advisories tab does. Its badge counts every advisory not patched on that server, affected or to check, which is what the entry's tab opens on (Not patched). A catalogue entry installed on the server gets a badge too.
    - Configuration only. No product is named in code.

    What E2E should show after deploy (mpwxautomate.moneypenny.local)
    - .NET 10: the badge reads "8 advisories" and opens on Not patched 8 (Affected 0, To check 8). CVE-2026-70194 reads "Release line not stated: possible". The other seven are unchanged: three "Versions can't be compared" and four "No fix stated for its release line: possible".
    - .NET 8: the badge reads "13 advisories" and opens on Not patched 13 (Affected 8, To check 5). CVE-2026-26131, -26127, -69806 and -70194 read "Release line not stated: possible", matching the preview's "4 Possible: release line not stated". CVE-2026-58649 still reads "Versions can't be compared".
    - Known-exploited counts on the badges are unchanged: none of .NET's advisories are known exploited.

    To check on staging: E2E ▸ Inventory ▸ Technology assets ▸ mpwxautomate.moneypenny.local ▸ Software. Compare each .NET badge with the Not patched count it opens, then read the To check reasons against Vulnerabilities ▸ Settings ▸ the preview's Why for 10.0.15 and 8.0.33.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found in the pre-UAT check on 23 Dec (staging a0232cd4c), while checking COM-2706. E2E Test Company, as E2E Admin A. Nothing saved.

**1. The tab's wording says something different from the preview's**
- Vulnerabilities ▸ Settings ▸ the inferred-findings preview ▸ Why on .NET: 8.0.33 has "4 Possible: release line not stated". That means the advisory doesn't say which release lines it covers.
- .NET 8 (SFT-32) ▸ Advisories shows the same four advisories (CVE-2026-26131, -26127, -69806 and -70194) under To check, but it calls them "Its release line is affected". That reads as if Compass knows the line is affected. The preview says the opposite: the line isn't stated.
- On .NET 10 (SFT-31), CVE-2026-70194 ("before 11.0.0-rc.2", fixed in 11.0.0-rc.2, server at 10.0.15) also reads "Its release line is affected". COM-2706's builder expected "No fix stated for its release line: possible" or "release line not stated" there.
- COM-2705 already stopped "No fix stated for this release line" from using this wording. "Release line not stated" still uses it.

**2. A server's Software tab counts fewer advisories than the entry's tab shows**
- Inventory ▸ Technology assets ▸ mpwxautomate.moneypenny.local ▸ Software: .NET 10 reads "1 advisory". .NET 8 reads "12 advisories".
- Click ".NET 10 · 1 advisory" and the entry's Advisories tab opens on Not patched 8 (Affected 0, To check 8). .NET 8 opens on Not patched 13 (Affected 8, To check 5).
- The badge counts Affected plus "Its release line is affected" only. It leaves out "No fix stated for its release line: possible" and "Versions can't be compared". So the number on the server doesn't match the list it opens.

**Done when**
- An advisory the preview calls "release line not stated" says so on the Advisories tab, for example "Release line not stated: possible". It never says "Its release line is affected".
- The server's Software tab badge counts the same advisories that the entry's tab lists under Not patched for that server. Or the badge says what it counts, and the list it opens shows the same number.
- This works through configuration only, with no product named in code.

Screenshots: ~/compass-uat/sprint-144/COM-2706/preuat-01, -03, -04, -06 and -07.