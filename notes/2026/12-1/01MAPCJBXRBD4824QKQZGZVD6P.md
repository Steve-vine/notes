---
id: 01MAPCJBXRBD4824QKQZGZVD6P
created: 2026-12-25T10:39:55.832996Z
updated: 2026-12-27T09:48:58.882359Z
type: task
title: A Visual C++ Redistributable version given as its major number names its release
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2723
sprint: shmmcvn
comments:
- id: 01MAPJQMGMKWRXPMVHSNYB0N3C
  author: Steve Vine
  at: 2026-12-25T12:27:39.924168Z
  text: 'Pre-UAT: **Passed** on staging b752705f7, E2E Test Company. I ran the benchmark through Polaris (security_feed_run_benchmark): 202 cases, none broken. That includes the six new cases "Visual C++ given as its major number N is release L", covering 8→2005, 9→2008, 10→2010, 11→2012, 12→2013 and 14→v14. E2E has no Visual C++ entries, so the move itself will be seen on Moneypenny after the release: SFT-63/64/65/239/240 should become release lines of the Visual C++ catalogue entry.'
assignee: steve
label: null
priority: medium
task_status: done
---
Found 25 Dec in the production software move dry run for Moneypenny on v0.59.0. "Microsoft Visual C++ 2013 Redistributable" (version 12), 2012 (11), 2010 (10), 2008 (9) and 2005 (8) can't become release lines of the Visual C++ catalogue entry: "can't tell which release line its version (12) is on". COM-2718's release rows are keyed "12.0", "11.0" and so on, so a bare major number doesn't match.

**Done when:**
- A version of 8, 9, 10, 11, 12 or 14 (and every longer build of each, as today) reads as 2005, 2008, 2010, 2012, 2013 or v14.
- Benchmark cases cover each, and every existing case still passes.
- After the release, Moneypenny's dry run makes those five entries release lines of SFT-62.