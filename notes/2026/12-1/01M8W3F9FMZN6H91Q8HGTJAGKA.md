---
id: 01M8W3F9FMZN6H91Q8HGTJAGKA
created: 2026-12-02T19:25:00.78876Z
updated: 2026-12-02T19:26:16.368089Z
type: task
title: 'Discovered servers read "Not recorded" for support: software discovery finds on a server doesn''t count as installed on it, and a discovered VM or cloud server''s own support isn''t set to N/A'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2367
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: backlog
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