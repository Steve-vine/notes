---
id: 01MAN57QEDKSMM87NEVK8ZWR0D
created: 2026-12-24T23:12:32.717254Z
updated: 2026-12-24T23:16:57.403305Z
type: task
title: A Windows Server build from the directory or Azure names its release but is never guessed as its first update
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2721
sprint: shmmcvn
assignee: steve
priority: high
task_status: active
---
Found 24 Dec reviewing COM-2720 before it went to staging. COM-2720 reads the directory's "10.0 (17763)" and Azure's "Microsoft Windows NT 6.3.9600.0" as each release's *first* build (10.0.17763.0). Neither source gives the update revision. So a server known only from the directory or Azure would read as missing every fix since release, and inference would raise Exact or Confirmed findings for all of them. That's a guess, which ADR 0203 forbids ("Can't compare" is never a guess).

**Done when:**
- These forms name their release line (17763 → 2019, 9600 → 2012 R2, and so on, every build COM-2720 lists) and read as Can't compare, with the reason that the source gives the build but not its update. This matches a release's year ("2019") since COM-2720.
- An Azure version with a real, non-zero revision ("Microsoft Windows NT 10.0.17763.6532") still reads as that build.
- The benchmark cases change to match, and every other case still passes.
- No change for Windows 10/11 or any other product.