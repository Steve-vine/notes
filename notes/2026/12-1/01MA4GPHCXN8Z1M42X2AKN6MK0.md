---
id: 01MA4GPHCXN8Z1M42X2AKN6MK0
created: 2026-12-18T12:05:47.037737Z
updated: 2026-12-18T13:52:02.977767Z
type: task
title: '.NET Core 2.x/3.x and .NET Framework show support dates: they''re filed by the release Microsoft publishes support for, not by the first number alone'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2618
sprint: szastez
assignee: steve
label:
- bug
priority: medium
task_status: active
---
Found by Steve testing Inventory on production (v0.52.0), 2026-12-18.

## What's wrong
Three .NET entries in the Software register read **Support: Not recorded**, though Compass holds their dates:

| Entry | What's actually installed | Where | Real support |
|---|---|---|---|
| SFT-79 ".NET 2" | .NET Core 2.0.3 and 2.2.4 | AST-56 MPWXWebApp01, AST-29 MPLonServWebVM | 2.0 ended 2018-10-01, 2.2 ended 2019-12-23 |
| SFT-80 ".NET 3" | .NET Core 3.0.0 and 3.0.1 | the same two servers (+1 device) | 3.0 ended 2020-03-03 |
| SFT-84 ".NET Framework 4" | "v4.0" on 3 Azure web apps (App Service's .NET Framework 4.x) | AST-184 Live Chat | 4.8 / 4.8.1: supported for as long as the Windows it runs on; 4.5.2–4.6.1 ended 2022-04-26; 4.6.2 ends 2027-01-12 |

So two production servers run .NET Core releases that have been out of support for 6–8 years, and nothing says so. Both servers' Support also reads better than it is, because a technology asset's support is the worst of its software (ADR 0150).

**Why:** .NET is filed by its first number only (".NET 2"). That works from .NET 5 on, where Microsoft publishes support per whole number. But .NET Core 1–3 is published per point release (2.1, 2.2, 3.0, 3.1), and .NET Framework per 4.6.2, 4.7.2, 4.8 and so on. "2", "3" and "4" match nothing. It also lumps 2.0 and 2.2 (different end dates) into one entry.

## What people see after the fix
- **.NET Core 1.x–3.x has an entry per point release**: ".NET Core 2.0", ".NET Core 2.2", ".NET Core 3.0", ".NET Core 3.1", each named as Microsoft names it and showing **Out of support** with its end date. .NET 5 and later stay as they are (".NET 8", ".NET 10").
- **.NET Framework has an entry per published release** where the version is known (4.6.2, 4.7.2, 4.8, 4.8.1), with its date. 4.8 and 4.8.1 have no fixed end: they read **"Supported for as long as Windows"** (follows the operating system it runs on), never "Not recorded".
- **Where only "4.0" is known** (the runtime version a cloud web app reports, not the Framework release), the entry says so plainly, e.g. ".NET Framework 4.x (release not reported)". Its support reads as following the platform, not a blank.
- **Existing entries move without losing anything.** SFT-79 and SFT-80 become per-release entries keeping their owner, approval and notes. Each server shows the release actually on it. Later versions are filed the same way automatically.
- MPWXWebApp01 and MPLonServWebVM then show as **Out of support** because of these runtimes.

## Done when
- [ ] .NET Core 2.0.3 shows as ".NET Core 2.0", Out of support since 2018-10-01; 2.2.4 as ".NET Core 2.2" (2019-12-23); 3.0.x as ".NET Core 3.0" (2020-03-03); 3.1 as ".NET Core 3.1" (2022-12-13)
- [ ] .NET 5 and later are unchanged (one entry per whole number)
- [ ] .NET Framework with a known release shows that release's support; 4.8 / 4.8.1 say they follow Windows
- [ ] A Framework reported only as "4.0" says the release isn't known, and doesn't read "Not recorded"
- [ ] On production, SFT-79, SFT-80 and SFT-84 carry over (owner, approval) and nothing is left as Not recorded
- [ ] MPWXWebApp01 and MPLonServWebVM read Out of support afterwards

## Notes
- `core/discovery/runtimes.py` `_LANGUAGES`: `"dotnet": (".NET", "Microsoft", 1)` and `"dotnet-framework": (..., 1)`. The 1 is how many numbers support is published at. .NET needs 2 below 5 and 1 from 5. Framework needs the release's own depth (4.6.2 has three).
- The dates are already in `core/lifecycle_snapshot.json`: `dotnet` has cycles 3.1, 3.0, 2.2, 2.1… (labelled "Core 3.1" etc.), and `dotnetfx` has 4.8.1, 4.8 (no end date), 4.7.2, 4.6.2 (2027-01-12)… `core/lifecycle.py` maps `runtime:dotnet` → `dotnet` and `runtime:dotnet-framework` → `dotnetfx`.
- `runtimes.py` maps Azure's `aspnet` stack to `dotnet-framework`. Its "v4.0" is the CLR version, not the Framework release. Keep this general: no per-service rule.
- 4.8 / 4.8.1 have `eolFrom: null` because they follow Windows. Decide how that reads ("Supported for as long as Windows") instead of falling through to Not recorded. Python's "per minor" handling is the pattern for per-release entries.
- Re-keying existing register entries is a data change (keys `runtime:dotnet:2`, `runtime:dotnet:3`, `runtime:dotnet-framework:4`). Probably **on the chain**: a migration to split and re-point them.
- Not part of this: .NET 8 and 9 correctly read Out of support (ended 2026-11-10). .NET 8 is on 11 assets and 1,141 devices.
