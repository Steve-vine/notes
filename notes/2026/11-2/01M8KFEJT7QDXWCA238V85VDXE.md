---
id: 01M8KFEJT7QDXWCA238V85VDXE
created: 2026-11-29T11:01:10.599021Z
updated: 2026-11-29T16:14:00.973022Z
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
assignee: steve
label:
- bug
priority: low
task_status: active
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