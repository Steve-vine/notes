---
id: 01M8P8NWPCGRDQRSGJZDCHW7QV
created: 2026-11-30T13:00:33.356569Z
updated: 2026-11-30T15:57:55.984591Z
type: task
title: 'A server''s software list leaves out what''s part of its operating system: Windows'' built-in apps and Rocky''s system packages are hidden by default like Ubuntu''s, and Microsoft is one publisher'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2311
sprint: srsrrbg
comments:
- id: 01M8PHRQW58D0CH86ZFMCM0XE3
  author: Steve Vine
  at: 2026-11-30T15:39:23.909198Z
  text: |-
    Built: PR #2324, merged to main (goes to staging with the sprint's deploy).

    What people see:
    - Windows' own parts are hidden from a server's software by default, the same way Ubuntu's system packages are. The operating-system packages filter shows them, and they're never suggested for the Software register. A program counts as part of Windows when Microsoft published it and it is signed as Windows, or named only by a GUID, or is a store app, or carries Windows' own build in its version. On mpwxautomate that covers the system apps (LockApp, CloudExperienceHost, AAD.BrokerPlugin, PrintDialog, immersivecontrolpanel, CapturePicker, Shell Input Application…) and the four GUID entries. Edge, SQL Server, Management Studio, .NET and the rest stay visible.
    - Rocky, RHEL and AlmaLinux packages from the distribution are hidden by default, like Ubuntu's. The agent now also asks who built each package, and the distribution's own are marked. Packages from someone else's repository (Docker, NVIDIA) aren't, and a product Compass knows (Python, PostgreSQL…) never is.
    - Microsoft is one publisher: "Microsoft Corporation" and the long "CN=Microsoft Windows, O=Microsoft Corporation, …" forms both read Microsoft. Any publisher written that certificate way reads as its organisation.
    - Tidy-ups: "Microsoft Azure Storage Explorer version" loses the stray "version". A server's entry with no version shows "version not reported" where it runs.
    - Matching is unchanged. Hidden distribution packages are still checked against their distribution's fixes as before.

    What differed and why:
    - The IIS Express entry wasn't really missing its ending. It is "… Database for x64", and Compass was taking "x64" off as if the agent had added it. It now keeps it, and like every entry without a version it shows "version not reported".
    - Each entry keeps its existing identity under the new publisher name, so nothing already added to the register, matched or discarded loses its place.
    - Asking for the package's builder changes what Rocky reports once. Its exact matches are worked out again at its next read, with the same results.

    What Steve should look at: after the deploy and the servers' next reads, open Discovered ▸ Software for E2E Test Company. mpwxautomate's Windows system apps and GUID entries, and srv-rig-rocky's system packages, should be hidden until the operating-system packages filter is on, and "Microsoft" should be the only Microsoft publisher.
- id: 01M8PJTNWGXZ0JH6XCF2192XEA
  author: Steve Vine
  at: 2026-11-30T15:57:55.984376Z
  text: |-
    **Pre-UAT: Passed** (staging 10369550b, 30 Nov ~15:55)

    **Steps:** after the deploy and a fresh read of all three servers, counted what each server's software list hides as part of the operating system, and read what's left.

    **Seen:**

    | Server | Hidden as part of the OS | Still shown |
    |---|---|---|
    | mpwxautomate | 28 of 74 | 46 |
    | srv-rig-rocky | 145 of 149 | 4 |
    | srv-rig-ubuntu | 102 of 118 | 16 (unchanged) |

    - **What mpwxautomate still shows** is real installed software: Automox, Datadog, SentinelOne, Splashtop, NXLog, WinSCP, osquery, .NET, Edge, the Visual C++ runtimes, the Azure tools, Management Studio, the SQL drivers, Web Deploy, IIS Express and similar. No store apps or GUID-named entries are left.
    - **Publishers:** "Microsoft" is one publisher (63 entries); no "Microsoft Corporation" or "CN=Microsoft…" forms remain.
    - **No version:** the one entry without a version, "IIS Express Application Compatibility Database for x64", reads "version not reported".
    - **Matching unchanged:** hidden packages are still matched against their fixes. srv-rig-rocky's curl, expat and vim fixes still show on the Missing fixes list.

    **What to look at:** mpwxautomate's software list with "Show operating system packages" off. It should read like Add/Remove Programs without Windows' own parts.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent** (how a server's software is marked; no migration or API change expected). Follows COM-2205 and the Discovered ▸ Software "hide operating-system packages" filter. Found reviewing the agent servers' software lists on 30 Nov.

## What's wrong
- **Windows (mpwxautomate, 81 entries):** about 25 entries are parts of Windows itself, listed as installed software:
  - the system apps (Microsoft.LockApp, Microsoft.Windows.CloudExperienceHost, Microsoft.AAD.BrokerPlugin, Windows.PrintDialog, windows.immersivecontrolpanel, CapturePicker, Shell Input Application…);
  - four entries named only by a GUID ("1527c705-839a-4832-9118-54d4bd6a0c89" and others).

  Several carry a publisher written as "CN=Microsoft Windows, O=Microsoft Corporation, L=Redmond, S=Washington, C=US", so "Microsoft" appears as three different publishers ("Microsoft", "Microsoft Corporation" and the CN= forms). None is marked as part of the operating system, so they all show by default.
- **Rocky Linux (srv-rig-rocky):** **0 of 149** packages are marked as part of the operating system. On Ubuntu, 102 of 118 are, and hidden by default. So Rocky's list shows every system package.

## What people see after the fix
- **Windows:** the system apps that come with Windows (published by Microsoft Windows, with Windows' own build as their version, or named only by a GUID) are marked as part of the operating system. Like Linux system packages, they're hidden from a server's software by default, shown with the "operating-system packages" filter, and never suggested for the Software register.
- **Rocky, RHEL and Alma:** packages from the distribution are marked as part of the operating system, the same way Ubuntu's and Debian's are. Packages from elsewhere (a vendor's repository) aren't.
- **One publisher:** "Microsoft Corporation" and the "CN=Microsoft Windows, O=Microsoft Corporation, …" forms read as **Microsoft**. Generally, a certificate-style publisher name reads as its organisation.
- **Small tidy-ups:**
  - "Microsoft Azure Storage Explorer version" loses the stray "version";
  - an entry with no version and no publisher (e.g. "IIS Express Application Compatibility Database for") shows "version not reported" rather than nothing.
- **Matching:** nothing changes. Hidden system packages are still matched exactly against their distribution's fixes, as now.

## Notes (technical)
- `os_package` on discovered software is the existing flag. Ubuntu's are set from the dpkg answer; set it for rpm distributions from the rpm answer (e.g. vendor or packager naming the distribution, or the package's origin), and for Windows AppX/system apps (osquery's `programs` rows from the Windows store / system with the OS build version, CN=Microsoft Windows publisher, or a GUID name).
- Publisher normalisation where programs become discovered software: take O= from a certificate-style publisher, and map "Microsoft Corporation" to "Microsoft".
- Keep it general: no per-product special cases beyond these patterns.

**Done when:**
- In CI:
  - a Windows system app and a GUID-named entry are marked as part of the operating system;
  - a Rocky package from the distribution is marked;
  - "CN=Microsoft Windows, O=Microsoft Corporation, …" reads Microsoft.
- On staging after the next reads, mpwxautomate's and srv-rig-rocky's software lists hide their system packages by default, and Microsoft is one publisher.