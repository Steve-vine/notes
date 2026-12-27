---
id: 01MAVCZ71Q9S9V1H4F64HGY8EP
created: 2026-12-27T09:23:08.983064Z
updated: 2026-12-27T11:22:29.672801Z
type: task
title: A vendor's readable range wins over another source's unreadable one for the same advisory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2735
sprint: shmmcvn
comments:
- id: 01MAVH1KJJD4DCFF60NRK0ZXZK
  author: Steve Vine
  at: 2026-12-27T10:34:21.65004Z
  text: |-
    PR #2724 https://github.com/RootCause-IT/compass/pull/2724 (independent: no migration, no API change; auto-merge on).

    What changes:
    1. When one source's range for an advisory and product can be read and another source's can't (runs backwards, or no rule reads its versions), the advisory is judged by the readable one, the vendor's own ranges first. The unreadable range is set aside and shown beside the finding ("set aside: 5.0.0.0 to before 3.0.1 (can't compare: ...)"). With no other source to read, an unreadable range still leaves the machine Possible (never a guess).
    2. Why "before 3.0.1" read "release line not stated": Confirmed needed the range's fix to be on the machine's own release line. Every product without its own version-table rule gets its lines from the shared rule (first two numbers), so 2.5 vs 3.0 counted as different lines. That rule was meant for products that backport (OpenSSL 1.1.1 vs "before 3.0.14", macOS), but it caught every product. Now a range with only an upper bound covers every earlier version unless something says the product is fixed line by line: the advisory names fixes on more than one line, the product's earlier advisories gave fixes on several lines at once, or the version table keeps lines for that product (macOS, .NET, Python, SQL Server, Windows...). WSL has none of these.

    Tests: the Done-when case passes (vendor "before 3.0.1" + NVD's backwards range: 2.5.10 Confirmed naming "before 3.0.1", 3.0.5 not affected). Inference gives Confirmed rather than Exact, because Exact is Version match's tier. The WSL cases are added to the benchmark. Unit suite and the relevant integration files are green locally.

    Moneypenny's WSL laptops should read this way after the next inference run once it's released. That's not checked on production yet.
- id: 01MAVKSPZ4GC17FY3WJN8171KV
  author: Steve Vine
  at: 2026-12-27T11:22:28.708321Z
  text: |-
    Pre-UAT on staging e4add2029 (deploy, smoke check and Browser smoke green), E2E Test Company — **Passed (as far as staging allows)**.
    The software benchmark on staging runs 206 cases with no breaks, including the two new WSL judgement cases taken from production (Microsoft's "before 3.0.1" plus NVD's backwards range: 2.5.10 Confirmed naming Microsoft's range, 3.0.5 not affected).
    Couldn't check on staging: E2E has no Windows Subsystem for Linux installs. Still to do (Done when, point 2): after the release carrying COM-2735, confirm Moneypenny's WSL laptops read this way after the next run, with no hand decision.
    Worth knowing for the release: "before X" now covers earlier lines for products not known to keep release lines, so more findings move from Possible to Confirmed (and count) once inferred findings are on.
assignee: steve
label: null
priority: medium
task_status: review
---
**Found on production, 27 Dec 2026 (Moneypenny, WSL on 32 laptops).** CVE-2026-102204 and CVE-2026-105730 each carry two ranges for Windows Subsystem for Linux:
- **Microsoft's:** "before 3.0.1" (fixed in 3.0.1) and "before 3.0.5" (fixed in 3.0.5). Both are readable.
- **NVD's:** "5.0.0.0 to before 3.0.x", filed under the product name "WSL wsl2", which maps to the same product. These run backwards and can't be compared.

As a result:
- the 2 laptops on **3.0.5.0** read *Possible: can't compare the advisory's versions*, although Microsoft's range says they're fixed;
- the 30 laptops on **2.x** read *Possible: release line not stated*, although "before 3.0.1" plainly covers them.

The per-product advisory decision can't fix this. Deciding "affected" would mark the 3.0.5 laptops Confirmed, which is wrong, and deciding "not affected" would close the 30 that really are affected.

**Investigate, then fix** (ADR 0203: never a guess):
1. When one source's range for an advisory and product can be read and another's can't, judge by the readable one, preferring the vendor's own. Show the unreadable one beside it, as now.
2. Find out why "before 3.0.1", with no lower bound, reads "release line not stated" on a product with release lines. A range with only an upper bound should cover every earlier version unless the vendor states release lines. If release lines are deliberate here (backports), say why in the judgement and leave it.

**Done when**
- In a test: one advisory with a vendor range "before 3.0.1" and a backwards NVD range for the same product. 2.5.10 is Exact (affected), 3.0.5 is Not affected, and the judgement names the vendor's range.
- Moneypenny's WSL laptops read this way after the next run, with no hand decision.
- Note in the PR whether this is independent (no migration, no API change).