---
id: 01M8KFEJT7QDXWCA238V85VDXE
created: 2026-11-29T11:01:10.599021Z
updated: 2026-11-29T21:16:55.690384Z
type: task
title: A Windows server reporting through the agent shows its real memory, not "0.0 GB"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2270
sprint: srsrrbg
comments:
- id: 01M8KS0QJG1821K9YRQYT8498K
  author: Steve Vine
  at: 2026-11-29T13:48:22.480637Z
  text: 'Steve (29 Nov): mpwxautomate has **12 GB** of RAM installed. Compass shows 0.0 GB, so osquery''s figure on this VM is either far too small or in other units. The fix should read 12 GB on staging. Moved to sprint 133 at Steve''s request.'
- id: 01M8M2QRZHADJCFJQNK8J4JWVS
  author: Steve Vine
  at: 2026-11-29T16:38:14.767344Z
  text: |-
    Built: PR #2278, merged to main (1905877a7). It goes to staging with the sprint's deploy.
    - **What changed:** each read now also asks the server for its installed memory modules. When osquery's own memory figure is implausibly small (under 256 MB), Compass shows the modules' total instead. If neither is usable, memory is left empty rather than showing a wrong "0.0 GB".
    - **The likely cause:** 12 GB counted in kilobytes matches what your VM sent. When it happens, Compass logs the raw figures so we can confirm that on staging.
    - **For you to check after the deploy:** mpwxautomate should read 12 GB.
- id: 01M8MJP20AGQR8S5YCZEWCRFYA
  author: Steve Vine
  at: 2026-11-29T21:16:55.69017Z
  text: |-
    **Failed**: no longer wrong, but not 12 GB (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company). No new task logged: the main session is asking Steve how to proceed.

    What I saw, after Read now (mpwxautomate answered at 20:53 and again at 21:08):
    - mpwxautomate's details window on Inventory ▸ Discovered lists its processor, cores, make, model, serial number, build, IP addresses and so on, and **no Memory line at all**. It no longer shows "0.0 GB".
    - AST-71's "Reported by the server" card has no memory line either. Polaris (through the staging connector, as your account) reports no memory for it.
    - The Linux test servers still show memory (91.8 GB, the host's).

    Why (from the earlier investigation of the API log after the deploy): osquery on this Hyper-V VM reports its physical memory as -1 and lists **no memory modules**, so the new fallback has nothing to add up. Compass now leaves memory empty rather than show a wrong figure, which is half of the task. The other half, showing 12 GB, needs a different source on this VM (e.g. Windows' own total physical memory figure), which is for you to decide.

    Screenshots: ~/compass-uat/133/COM-2270/ (mpwxautomate-details-no-memory, ast71-reported-by-server).
assignee: steve
label:
- bug
priority: low
task_status: review
---
**Independent**. Fix forward for COM-2205. Found 29 Nov on the first real Windows server on staging (mpwxautomate, Windows Server 2019 Datacenter, a Hyper-V VM with 4 cores).

## What went wrong
The server's entry and its Server agent details read **Memory (GB): 0.0**. Compass divides osquery's physical memory (bytes) by 1024³ and rounds to one decimal, so the server reported less than about 50 MB, or a figure in other units. The Linux test servers read correctly (91.8 GB, the host's).

## After the fix
- The Windows server shows its real memory.
- If the agent's figure is clearly impossible for a server (under 256 MB), the field is left empty rather than showing a wrong number.

## Notes (technical)
- Compass doesn't keep the raw `system_info` answer, so first capture what osquery 5.24.1 returns for `physical_memory` on this VM (e.g. a one-off log of the raw value at debug level).
- Check whether Hyper-V dynamic memory, or osquery's Windows source for the figure, explains it. If osquery's Windows value is unreliable, read memory from `memory_info` or WMI's `Win32_ComputerSystem` (TotalPhysicalMemory) instead.
- Ask Steve what the VM has.

**Done when:** on staging, mpwxautomate's memory matches the VM's.