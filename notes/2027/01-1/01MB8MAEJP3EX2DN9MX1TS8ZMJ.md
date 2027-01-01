---
id: 01MB8MAEJP3EX2DN9MX1TS8ZMJ
created: 2027-01-01T12:41:44.79016Z
updated: 2027-01-01T20:04:45.901448Z
type: task
title: 'Devices: a workstation on an old Windows build reads "Up to date" when its patching tool stops listing the Windows update'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2826
sprint: svc4rgm
comments:
- id: 01MB8T97MD9BAAEE94E68WEHVY
  author: Steve Vine
  at: 2027-01-01T14:25:56.365502Z
  text: |-
    Merged in #2778 (ADR 0207).

    What changes:
    - Each Windows workstation's own build is compared with Microsoft's fixed builds. Everything it lacks is one patch, named by the newest update, due from its release date, with the source "Windows build". It counts in Patch status, the device's Missing patches, the Devices list, the Overview and Vulnerabilities.
    - If the patch tool lists the same Windows update too, it is counted once.
    - A device whose sources give no update number (DEV-58, DEV-1125) reads "Build not known", never Up to date.
    - The month's update without a restart counts as patched.

    One thing found while building: Microsoft leaves a few fixes out of the no-restart update and ships them separately, without changing the build (December: KB5141820, four PowerShell fixes). The build can't show whether that one is installed, so Compass doesn't judge a device by it. The patch tool still lists it where it's missing.

    To know before a release:
    - Overdue will rise: in the 1 January review, 33 workstations read Up to date while below December's build. The before and after figures from production are still owed to Steve.
    - Windows 10 devices will show missing patches too. They already read Out of support.
    - It takes effect within an hour of the upgrade, when the hourly task first puts Microsoft's builds together.

    On the chain: migration 1080.

    Tests: full CI green.
- id: 01MB9DNMPDCF1GBAWS20ABQ1CN
  author: Steve Vine
  at: 2027-01-01T20:04:45.901282Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: the fake devices don''t report a full Windows build. Covered by tests. Expect missing and overdue patches on workstations to rise once production is upgraded, as builds behind Microsoft''s are now counted.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
## What's wrong
A device's patch status comes only from what its patching tool lists as missing. When the tool doesn't list the Windows update at all, the device reads **Up to date**, even though Compass already shows its Windows build and already knows from Microsoft that the build lacks a security patch.

Seen on production (v0.73.0), 1 January 2027. December's Windows 11 patch is build .10251 (KB5143579) or the no-restart .10187 (KB5143587), on 24H2, 25H2 and 26H2. It closes CVE-2026-105519, which is known exploited.

- 33 workstations read Up to date on a build below .10187. Examples: DEV-1108 (26200.6584), DEV-1178 (26300.9974), DEV-160 (26100.9445), DEV-452 (26100.10185).
- Automox last saw all 33 between 23 and 31 December, and lists no Windows update for the ones opened (DEV-1108, DEV-1178, DEV-445, DEV-827, DEV-287): only app updates with no severity.
- 9 of the 33 also have an open, overdue KB5143579 entry in Vulnerabilities, so two screens contradict each other. The other 24 have none, so nothing in Compass flags them for it.
- 2 more Up to date devices give no update number (DEV-58, DEV-1125), so they can't be judged.

The reverse also shows: 27 workstations on .10251 still have KB5143579 open, because the Automox "Missing updates (devices)" feed has been held for approval since 31 December. Approving that run is Steve's, on screen. It isn't part of this task.

Why Automox leaves the update out isn't known from Compass.

## What should happen
- A Windows device whose build lacks a security patch Microsoft has released for its release is never Up to date. It counts that patch as missing, by name and KB, due from its release date, as servers already do (ADR 0204).
- The no-restart build counts as patched.
- Where the patching tool lists the same patch, it is counted once (ADR 0205).
- The device says which source found it: its Windows build, not the patching tool.
- A build with no update number reads "build not known" for Windows patches, never Up to date on that basis alone.
- The Devices list, the device's own page, the Overview counts and Vulnerabilities agree.

## Done when
- [ ] A device on an old build, with nothing listed by its patching tool, reads as missing the patch, and overdue once past its fix-by date
- [ ] A device on the no-restart build, and one on the full build, read Up to date
- [ ] A patch both the tool and the build report is counted once
- [ ] A device with no update number doesn't read Up to date on Windows
- [ ] Overview, Devices and Vulnerabilities give the same numbers
- [ ] Figures before and after on production are shown to Steve before release (overdue will go up)

## Notes
Independent, unless storing the build-derived patch needs a migration. Related: COM-2815 (patch named by the wrong KB: fix first, or this names wrong KBs on devices too), COM-2819 (a replaced patch counted as patched). The server-side comparison of builds is the one to reuse; nothing may be specific to Automox.