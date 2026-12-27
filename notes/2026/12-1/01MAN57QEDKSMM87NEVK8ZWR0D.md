---
id: 01MAN57QEDKSMM87NEVK8ZWR0D
created: 2026-12-24T23:12:32.717254Z
updated: 2026-12-27T09:48:56.350002Z
type: task
title: A Windows Server build from the directory or Azure names its release but is never guessed as its first update
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2721
sprint: shmmcvn
comments:
- id: 01MANB1RESMTKDKH09XX3NMXEJ
  author: Steve Vine
  at: 2026-12-25T00:54:08.601522Z
  text: |-
    Merged as #2708 (a4460d508). Pre-UAT, staging e0aabd5f5 (25 Dec, ~00:35). **Passed.**
    - Test Company's maintenance queue lists Windows Server "10.0 (17763)" (Directory, 2 machines) and "Microsoft Windows NT 6.3.9600.0" (Azure, 1 machine) as Can't compare, with the reason "The source gives the build but not its update". Neither is read as a release's first build any more, so neither can raise a finding on a guess.
    - The benchmark pins each build's release line (17763 → 2019, 9600 → 2012 R2, and the rest). It also pins that an Azure version with a real update number ("Microsoft Windows NT 10.0.17763.6532") still reads as that build.
    - Locally before merge: the version, benchmark, move and inference tests (257) passed, plus the whole unit suite (6,526).
assignee: steve
label: null
priority: high
task_status: done
---
Found 24 Dec reviewing COM-2720 before it went to staging. COM-2720 reads the directory's "10.0 (17763)" and Azure's "Microsoft Windows NT 6.3.9600.0" as each release's *first* build (10.0.17763.0). Neither source gives the update revision. So a server known only from the directory or Azure would read as missing every fix since release, and inference would raise Exact or Confirmed findings for all of them. That's a guess, which ADR 0203 forbids ("Can't compare" is never a guess).

**Done when:**
- These forms name their release line (17763 → 2019, 9600 → 2012 R2, and so on, every build COM-2720 lists) and read as Can't compare, with the reason that the source gives the build but not its update. This matches a release's year ("2019") since COM-2720.
- An Azure version with a real, non-zero revision ("Microsoft Windows NT 10.0.17763.6532") still reads as that build.
- The benchmark cases change to match, and every other case still passes.
- No change for Windows 10/11 or any other product.