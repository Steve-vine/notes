---
id: 01MAVCZ71Q9S9V1H4F64HGY8EP
created: 2026-12-27T09:23:08.983064Z
updated: 2026-12-27T10:14:12.555078Z
type: task
title: A vendor's readable range wins over another source's unreadable one for the same advisory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2735
sprint: shmmcvn
assignee: steve
label: null
priority: medium
task_status: active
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