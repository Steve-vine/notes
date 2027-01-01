---
id: 01MB8VDBDMWDHZVPGJPH8KV8FG
created: 2027-01-01T14:45:39.892666Z
updated: 2027-01-01T20:04:24.558575Z
type: task
title: 'Vulnerabilities ▸ Register by fix: name the newest update that closes everything, and show one upgrade as one row'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2829
sprint: svc4rgm
comments:
- id: 01MB9CK6QWF3RN9W063T3NKK6C
  author: Steve Vine
  at: 2027-01-01T19:45:57.500051Z
  text: |-
    Merged to main (#2803). Not on staging yet.

    Register by fix shows one job as one row:
    - Windows updates: everything a machine is missing in one Windows release is under the newest update it needs. Advice that names a build instead of a KB joins the same row.
    - Upgrades: one row for each product and installed version, naming the lowest release that closes everything in it.
    - "To X or later": on one machine the highest version named covers the lower ones.
    - A Possible finding never replaces one the machine is known to need.

    Links kept from the old wording still open the whole row. On staging's wordings, 828 separate lines become 458 upgrades.

    After the release, check MPWXHVHOST4 and PHP 8.3.36.
- id: 01MB9DMZVESPQ48TB37X447FD9
  author: Steve Vine
  at: 2027-01-01T20:04:24.558407Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed for Windows: one row, "Install KB5143582", closing 692 on 2 systems. Staging has no PHP with several advisories, so check MPWXHVHOST4 and PHP 8.3.36 after production is upgraded.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Vulnerabilities review, 1 Jan 2027 (production, v0.73.0).** Related to COM-2815, which fixes the same mistake on an asset's Patching tab. Reuse its rule for the newest build.

## What's wrong
1. **An older Windows update is listed above the newer one that replaces it.** MPWXHVHOST4 (Windows Server 2019) has "Install KB5134640" closing 653 and, separately, "Install KB5143582" closing 2. Both are December cumulative updates, and KB5143582 is the later one, so it should close all 655. Across the estate "Install KB5134640" (13 systems, 3,273 vulnerabilities) is at the top of the list.
2. **One upgrade is split across rows by wording.** PHP 8.3.36 has separate rows: "to 8.2.36,  8.3.37,  8.4.28,  8.5.13" (101 open), "to 8.2.37,  8.3.38,  8.4.29,  8.5.14,  8.6.1" (107 open) and "to 8.3.37,  8.4.28,  8.5.13" (11 open). Moving to 8.3.38 closes all of these. phpseclib and CakePHP split the same way. The text also has double spaces and lists releases for versions that aren't installed.

"Which five fixes close the most?" is therefore answered wrongly.

## Cause
`core/vulnerabilities/fix_keys.py`: the key is the KB named, or the advice text itself. Nothing knows that one update replaces another, or that two texts are the same upgrade.

## Fix
1. Windows: group what a machine is missing in one Windows release under the newest cumulative update it needs. Confirm with the builds that the later update includes the earlier one. Updates for .NET Framework and SQL Server stay separate.
2. Libraries and runtimes: for one product and installed version, show one row, naming the lowest release on the installed version's own line that closes all of them. If that line has no fix, name the next line that has one.
3. General rules only: no source or service is named in code (ADR 0147 §9).
4. The row still opens exactly the vulnerabilities it counts, here, in bulk changes and through Polaris.

## Done when
- MPWXHVHOST4 shows one Windows Server row, naming KB5143582, that opens every vulnerability it closes.
- PHP 8.3.36 shows one "Upgrade PHP 8.3.36 to 8.3.38" row for these three.
- Tests cover a replaced update, two separate products on one machine, and a line with no fix.