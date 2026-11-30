---
id: 01M8P8NFGHDPJR2XAYXHAV81RJ
created: 2026-11-30T13:00:19.85707Z
updated: 2026-11-30T15:57:45.466866Z
type: task
title: .NET shows its real version on a server ("8.0.33", "10.0.15"), not the installer's internal number ("64.132.61667"), so .NET security fixes can be matched
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2310
sprint: srsrrbg
comments:
- id: 01M8PFX1X4ARBZEF6MTN8GRAWY
  author: Steve Vine
  at: 2026-11-30T15:06:48.100072Z
  text: |-
    Built: PR #2323, merged to main (goes to staging with the sprint's deploy).

    What people see:
    - .NET shows its real release on a server. mpwxautomate's .NET 8 reads 8.0.33 and .NET 10 reads 10.0.15, where they read 64.132.61667 and 80.60.61788 (the installer's internal numbers).
    - The ".NET Host" and ".NET Host FX Resolver" rows fold into their release's .NET entry. There are no separate host rows with a major of 64 or 80 any more.
    - With the release as its version, a .NET advisory ("fixed in 8.0.34") can be judged against the server's 8.0.33, and that is the version shown.

    How it works, in general (not only for .NET): when a program's name ends in a release of three or more parts ("Microsoft .NET Host - 8.0.33", "Acme Agent 3.2.1 (x64)") and the installer's version starts with a different number, Compass keeps the release from the name. Programs whose name and version agree don't change: "Python 3.12.1" stays as installed. A product's own two-part number ("Web Deploy 4.0") is never taken for a release. A program with no version doesn't get one made up.

    What differed: nothing material. Cloud discovery's software lists (Systems Manager, Change Tracking) are read by the same rule, so they're fixed the same way. Management Studio (COM-2308, already merged) reads its version from its name too, and this rule gives the same answer.

    What Steve should look at: after the deploy and mpwxautomate's next read, Discovered ▸ Software shows .NET 8 (8.0.33) and .NET 10 (10.0.15), and no "Microsoft .NET Host" or "Host FX Resolver" rows.
- id: 01M8PJTBKTHQ28T60AV250DNXB
  author: Steve Vine
  at: 2026-11-30T15:57:45.466596Z
  text: |-
    **Pre-UAT: Passed** (staging 10369550b, 30 Nov ~15:55)

    **Steps:** after the deploy and a fresh read, looked at mpwxautomate's software list.

    **Seen:**
    - **Two .NET entries:** **.NET 8.0.33** (major 8) and **.NET 10.0.15** (major 10). The "64.132.61667"-style versions have gone, and the Host / Host FX Resolver rows folded into them.
    - **.NET 8 end of support:** VUL-79 ("… runs .NET 8, which stopped being supported on 10 November 2026") is still open, as it should be.
    - **Still separate:** "Microsoft .NET Core SDK Uninstall Tool" 4.96.657 stays its own entry. It's a separate small tool and its version is real.

    **What to look at:** that 8.0.33 and 10.0.15 match what `dotnet --list-runtimes` shows on the VM.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (how a Windows program's version is read; no migration or API change expected). Follows COM-2205 and COM-2212. Found reviewing mpwxautomate's software list on 30 Nov.

## What's wrong
The Windows programs list gives the installer's version, which for .NET is an internal number, not the release:

| Program as installed | Version stored | Major | Real version |
|---|---|---|---|
| Microsoft .NET Host - 8.0.33 | 64.132.61667 | 64 | 8.0.33 |
| Microsoft .NET Host FX Resolver - 8.0.33 | 64.132.61667 | 64 | 8.0.33 |
| Microsoft .NET Host - 10.0.15 | 80.60.61788 | 80 | 10.0.15 |
| Microsoft .NET Host FX Resolver - 10.0.15 | 80.60.61788 | 80 | 10.0.15 |
| ".NET" (8) | 64.132.61667 | 8 | 8.0.33 |
| ".NET" (10) | 80.60.61788 | 10 | 10.0.15 |

.NET security fixes are published against the release ("fixed in 8.0.34"), so with the internal number Compass can't tell whether a server has the fix. Its "8"/"10" support dates line up only by luck of the major. The host rows even get a major of 64/80.

## What people see after the fix
- **The real version:** .NET runtimes, hosts, ASP.NET Core and Windows Desktop runtimes show the release ("8.0.33") as their version, taken from the program's own name when the installer's version is the internal number. Their major is the release's (8, 10).
- **One entry per release:** the host and FX resolver rows fold into that release's .NET entry rather than standing as products of their own.
- **Matching:** a .NET feed item ("fixed in 8.0.34") then matches the server at 8.0.33 as possibly affected, and the server's own version is shown (COM-2212).
- **Other programs:** where the installer's version is the real one (almost everything else), nothing changes.
- **SQL Server Management Studio** has the same pattern (18.12.1 in the name, 15.0.18424.0 as its version); that's covered by COM-2308.

## Notes (technical)
- Agent path: `core/server_agent/inventory.py` (`software_from`, the programs → discovered software mapping) and wherever program names are normalised (the ".NET" entry comes from there). Rule: when a program's name ends in a version-shaped release ("- 8.0.33") and the installer's version doesn't start with that release's major, take the name's version. Keep it general, not a .NET-only special case, so other vendors whose MSI versions are internal benefit too.
- Check whether cloud discovery (Azure Change Tracking, SSM) has the same .NET rows and fix them the same way.

**Done when:**
- In CI, "Microsoft .NET Host - 8.0.33" with installer version 64.132.61667 reads .NET 8.0.33, major 8, and folds into the .NET 8 entry; a program whose name and version agree is unchanged.
- On staging after mpwxautomate's next read, its list shows .NET 8.0.33 and .NET 10.0.15 with no separate host rows.