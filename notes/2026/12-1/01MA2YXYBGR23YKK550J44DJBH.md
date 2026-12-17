---
id: 01MA2YXYBGR23YKK550J44DJBH
created: 2026-12-17T21:36:00.880033Z
updated: 2026-12-17T21:36:06.344549Z
type: task
title: 'A Store app''s tidied name keeps the dots in its version: "Windows App Runtime 1.8", not "1 8"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2609
sprint: szastez
assignee: steve
label:
- bug
priority: low
task_status: active
---
Found by Claude on staging while testing COM-2598 (17 Dec 2026), after Test Company's Intune read.

## What's wrong
COM-2598 tidies Store package names into words, and it works on real data: "Microsoft.YourPhone" reads "Phone Link". A version inside the name loses its dots, though:

| Listed as | Shown as |
|---|---|
| Microsoft.WindowsAppRuntime.1.8 | Windows App Runtime 1 8 |
| Microsoft.UI.Xaml.2.8 | UI Xaml 2 8 |
| Microsoft.VCLibs.140.00 | VC Libs 140 00 |
| Microsoft.NET.Native.Framework.2.2 | NET Native Framework 2 2 |

Most of these are operating-system parts, so they're hidden unless "Show operating-system parts" is on.

## Done when
- [ ] Numbers next to each other in a package name keep their dots: "Windows App Runtime 1.8", "VC Libs 140.00"
- [ ] A name with a single number is unchanged
- [ ] Decisions already made still hold: the name shown changes, not what was listed

## Notes
- `core/discovery/software_names.py` `_store_name`. Names update at each device's next read.
- Independent: no migration, no API change.