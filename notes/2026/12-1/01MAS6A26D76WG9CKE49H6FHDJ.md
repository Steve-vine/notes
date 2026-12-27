---
id: 01MAS6A26D76WG9CKE49H6FHDJ
created: 2026-12-26T12:48:15.565978Z
updated: 2026-12-27T09:49:02.362692Z
type: task
title: A software map rule can leave out a Linux distribution's own packages
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2730
sprint: shmmcvn
comments:
- id: 01MASG9ZT2RPH0RHBR5687PCBP
  author: Steve Vine
  at: 2026-12-26T15:42:58.882213Z
  text: |-
    Built and merged (PR #2720, 79b3f4ea9), 26 Dec. Not yet on staging.

    What changed:
    - A software map rule can now be kept to installs on Windows, macOS or Linux, alongside the existing computers/phones choice. Its words read "title is “Python”, on Windows".
    - Compass knows each install's platform from the operating system it records for that machine: a server's own operating system, or a device's system. It never goes by which service reported it. An install whose platform nothing names isn't covered by a rule kept to a platform.
    - Where a title's Windows and Linux installs reach different rules, the title is split, and each part keeps only its own machines. After a Windows-only Python rule, the Linux servers' Python stays on the queue on its own, marked "on Linux". A title every platform answers alike stays whole.
    - The preview and the approval count only the installs a rule covers, and say "Python on Windows (2 machines)".
    - Polaris's propose and preview tools take a platform.
    - A platform Compass doesn't know is refused, and so is a platform on a phones-only rule.

    Tests:
    - Against real Postgres: Python on two Windows servers and one Ubuntu server. The Windows-only rule maps the two Windows servers and leaves the Ubuntu one on the queue as "on Linux"; withdrawing the rule puts the whole title back.
    - 17 related test files pass, as do the unit suite (6532 tests) and the software map screen tests.

    On Moneypenny after release: propose Python again as "title is Python, on Windows" (python/python). The Amazon Linux and Ubuntu servers' Python stays out.
- id: 01MASJJAJDAQJSSXBW35A1VCP4
  author: Steve Vine
  at: 2026-12-26T16:22:29.197292Z
  text: |-
    Pre-UAT 26 Dec 16:25 on staging 79b3f4ea9 (deploy run 51971159576 green), E2E Test Company — Passed, with one part Couldn't check.

    Steps: Polaris preview (saves nothing) of a rule mapping the title "osquery" to a new product, once with no platform and once each kept to Linux, Windows and macOS.
    - No platform: 2 titles, 3 machines mapped (the two Linux servers' "osquery" and the Windows server's "osquery", publisher osquery).
    - Kept to Linux: only the Linux servers' title (2 machines); the Windows install left alone.
    - Kept to Windows: only the Windows server's (1 machine).
    - Kept to macOS: nothing (E2E has no Macs).
    Each change in the preview now carries its platform, so the new code is the one answering.

    Couldn't check: a title split across platforms (the part left on the queue marked "on Linux"). No title in E2E Test Company is installed on two platforms. Steve: once released, a preview of a Windows-only "Python" rule on Moneypenny shows it (Python is on Windows laptops and Linux servers there). I'll run that preview after the release. Also, my staging Polaris tool list still shows its inputs from before the deploy; the server accepted the platform anyway.
assignee: steve
label: null
priority: medium
task_status: done
---
Found 26 Dec on Moneypenny production (batch 4). The title "Python", publisher Python Software Foundation, comes both from Windows installers on laptops and servers (3.13.9150.0) and from Linux servers' own packages: Amazon Linux 2023's python3.9 (3.9.25) on the EKS nodes, and Ubuntu's 3.12.3-0ubuntu2.1 / 3.14.3-0ubuntu2. The distributions patch and support their packages on their own terms. A rule mapping "Python" to upstream Python (SMR-347) took both, so the production EKS clusters read "Out of support: Python 3.6 (SFT-91)" and the Linux packages would be judged against upstream Python's advisories rather than the distribution's fixes. SMR-347 was withdrawn; the Windows installs of Python are unmapped until a rule can tell them apart.

**Done when:**
- A software map rule can say it covers only installs on Windows, macOS or Linux (beside the existing computers / phones choice), shown in its words ("title is Python, on Windows").
- The preview and the approval count only the installs it covers; installs it leaves out stay as they were.
- Polaris can propose such a rule.
- Tested against real Postgres: one title on a Windows laptop and a Linux server, a Windows-only rule maps the laptop's and leaves the server's.

On the chain if the rule's stored form changes (likely: API change).