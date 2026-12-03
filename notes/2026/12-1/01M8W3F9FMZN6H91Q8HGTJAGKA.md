---
id: 01M8W3F9FMZN6H91Q8HGTJAGKA
created: 2026-12-02T19:25:00.78876Z
updated: 2026-12-03T02:51:10.926458Z
type: task
title: 'Discovered servers read "Not recorded" for support: software discovery finds on a server doesn''t count as installed on it, and a discovered VM or cloud server''s own support isn''t set to N/A'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2367
sprint: s5b5ggc
comments:
- id: 01M8WDFN5ZCAB8EDVT1K7BPZJ4
  author: Steve Vine
  at: 2026-12-02T22:19:58.527061Z
  text: |-
    Merged: PR #2377 (fbcde2da8), 2 Dec 22:19. No migration, no API change. ADR 0150 gains a dated Amended block (discovered software now counts).

    What people now see
    - A server's Installed software card lists every Software register entry discovery found on it (added, matched or filed by a rule), and each counts in the server's support: the worst of its own and everything installed.
    - Rows discovery found carry a small "Discovered" badge. An entry both typed and found is one row, counted once.
    - An agent-added Windows VM whose OS is in the register reads that OS's support (e.g. Extended support) without anyone touching it; one on an out-of-support OS reads Out of support and fails "Software is in support".
    - Own support is set to N/A where it's still blank for a server the agent reports as a virtual machine, and for an AWS EC2 instance, Azure VM or GCP instance made into an asset from Discovered ▸ Resources (singly, Add each as its own asset, attached by a person or a discovery rule). The activity log says why ("Own support set to N/A: mpwxaadc is a virtual machine, so the software installed on it decides").
    - Compass never overwrites a date, Unknown or N/A a person set, and leaves Physical assets alone.
    - The Technology tab's support filter, out-of-support tile, the check, workflow lookups and Polaris all agree with the page; Polaris's asset read lists discovered entries under installed software.

    Existing assets: automatic, no one-off step. Discovered software counts as soon as it's deployed; N/A reaches an existing discovered VM at its next read (within 6 hours for AST-168/169/171 in production).

    For Steve to know
    - If someone clears the N/A back to blank, the next read sets N/A again (a date or Unknown sticks).
    - Software counted only as "part of" another entry still doesn't count, matching that entry's Deployed on list.
    - Most of the "Not recorded" was the support sentence and Polaris's read ignoring discovered entries; the page already listed them.
    - AST-170 reports Windows Server 2019 Standard but is filed under SFT-1 Datacenter: that's COM-2366, now being built.
- id: 01M8WX086ESYZTHVCGR6HQX1GE
  author: Steve Vine
  at: 2026-12-03T02:51:10.926195Z
  text: |-
    Pre-UAT: **Passed, except** the cloud-instance step, which I couldn't check. Staging 89428eb1b, E2E Test Company, as E2E Admin A. 3 Dec 02:45–02:50.

    About AST-71 reading "Own support: Not recorded" (raised by the previous pre-UAT group): **not a defect.** Per the build comment, N/A reaches an existing discovered VM at the next read. AST-71 (mpwxautomate, Steve's real VM) last checked in on 30 Nov, and COM-2367 only reached staging with this build at about 01:55 on 3 Dec. The other agent servers in the company had last been read at 00:19, before the deploy, so nothing had read since. I pressed Read now on srv-rig-rocky (AST-70). Its read at 02:50 ran the company-wide pass, and AST-71 now reads **"Own support: N/A"**. Its History has, by Compass at 02:50: "Own support set to N/A: mpwxautomate.moneypenny.local is a virtual machine, so the software installed on it decides", "Support not applicable: No → Yes". So the rule applies to existing VMs too, at the first read in their company after the deploy. AST-71 didn't need a read of its own.

    Done when
    - Agent-added Windows VM with its OS in the register: **Passed.** AST-71's Software tab lists Windows Server Datacenter 2019 (SFT-33), .NET 8 (SFT-32) and .NET 10 (SFT-31), each with the Discovered badge and "Found by discovery · version · server". Specification shows the OS with "Extended support". The overall Support is Out of support because .NET 8 is the worst; the line under it names ".NET 8 (SFT-32), ended 10 Nov 2026".
    - Discovered server reads Out of support: **Passed**, through discovered .NET 8, not the OS. Staging has no discovered server on an out-of-support OS to try that exact case.
    - Cloud instance added from Discovered ▸ Resources gets own support N/A: **Couldn't check.** E2E Test Company has no cloud connections. Steve: in production, make an EC2 / Azure VM / GCP instance into an asset and check its Lifecycle reads "Own support: N/A".
    - Technology tab's support filter and Polaris agree: **Passed.** Polaris's list with support Out of support returns AST-71 (with AST-36 and AST-37), reason ".NET 8 (SFT-32), ended 2026-11-10". Its asset read lists all three discovered entries under installed software, marked found by discovery.

    Screenshots: ~/compass-uat/sprint-136/COM-2367/
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent** (reproduce first; may touch how an asset's support is worked out, ADR 0150). Found by Steve while testing production, 2 Dec.

## What happens now
Steve added mpwxaadc by hand earlier (AST-59) and again through the server agent (AST-170). The hand-added one reads **Extended support**: its own support is N/A (a VM), and Windows Server Standard 2019 (SFT-5) is installed on it. The agent-added one reads **Not recorded**, as do **all four** agent-added servers (AST-168, 169, 170, 171).

Two causes:
1. **Software found by discovery doesn't count on the server.** The register's Windows Server Datacenter 2019 entry (SFT-1) lists AST-170 under "deployed on", found by discovery. Entra Connect Sync (SFT-46) does the same. But AST-170's own page lists **no installed software**. After setting its own support to N/A, it reads *"Not recorded: it has no support of its own (N/A) and no software installed"*. So the server's support ignores everything discovery found on it, operating system included. A discovered server running an out-of-support OS would read "Not recorded" rather than "Out of support", which is the case that matters most.
2. **A discovered virtual machine or cloud server keeps its own support blank.** The agent reports Model "Virtual Machine" and Compass sets the form to Virtual. Its own support stays unset, though, so even with (1) fixed the blank would outrank the OS's support. ADR 0150 says a VM's own support can be N/A, so its installed software decides.

## What Steve wants
- Software that discovery finds on a server, once in the register (added, matched, or filed automatically), counts as **installed on that server**. It shows on the server's page and takes part in its support (the worst of its own and everything installed). Make clear on the page which came from discovery and which a person typed, and don't count the same entry twice when it's both.
- These servers get their own support set to **N/A** when they're added, unless a person has already set something. A person can still change it:
  - a server the **agent** reports as a virtual machine;
  - **every cloud server**: an AWS EC2 instance, an Azure VM or a GCP instance, made into an asset from Discovered ▸ Resources (singly, "Add each as its own asset", or by a discovery rule). There's no hardware of its own to support; the operating system decides.
  - The same applies when a cloud or agent sighting is **attached** to an existing asset whose own support is still blank.
- Existing discovered VMs and cloud servers pick this up: in production that's AST-168, 169 and 171 (170 already set by hand). There are no cloud-discovered servers in production yet. Say whether that happens automatically or needs a one-off step.

## Done when
- In E2E Test Company, an agent-added Windows VM whose OS entry is in the register shows that OS under its installed software, and reads that OS's support (e.g. Extended support) without anyone touching it.
- A cloud instance (AWS, Azure or GCP) added from Discovered ▸ Resources has its own support N/A, and reads its OS's support once that OS is in the register.
- A discovered server running an out-of-support OS reads **Out of support**.
- The Technology tab's support filter and the Polaris asset tools agree with the page.