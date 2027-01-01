---
id: 01MB8JGG55JTKRDDMC3HSC61GM
created: 2027-01-01T12:10:05.861147Z
updated: 2027-01-01T20:04:42.778322Z
type: task
title: 'Linux: kernel vulnerabilities aren''t pinned on small tools built from the kernel''s source (linux-tools-common, bpftool)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2820
sprint: svc4rgm
comments:
- id: 01MB8REXXKS3DMY84R8D9H19EY
  author: Steve Vine
  at: 2027-01-01T13:54:05.874989Z
  text: |-
    Merged in #2776.

    What changed: kernel tools (linux-tools-common, bpftool and the like) no longer stand in for the kernel. A server's kernel patches are judged by the kernel it runs or has installed, so a patch for the tools is the tools' own.

    Checked on production, read-only, 1 January 2027: the "linux-tools-common" and "bpftool" patches are no longer listed, because the servers have since been updated.
    - AST-178 (bstr-production, Ubuntu 24.04): 1 low patch missing (gnupg). Its newest installed kernel is 7.0.0-1021.22~24.04.1, with 14 older kernels beside it. It has no agent, so nothing says which kernel it is running, and it was launched on 7 April 2026. Worth checking, or restarting it.
    - AST-183 (AWS connectors, Ubuntu 26.04; the five that were read): 12 medium patches missing (libtirpc, coreutils, libglib). Only kernel 7.0.0-1021.22 is installed.
    - Nothing newer than those kernels is published. On the earlier 1018 kernel, 65 fixes would have been missing and not reported.
    - Not read: the two connectors in us-east-1 and the Azure ones.

    Tests: full CI green.
- id: 01MB9DNHMTW4SE1MS8DYQ1EHHM
  author: Steve Vine
  at: 2027-01-01T20:04:42.778157Z
  text: 'Pre-UAT on staging (1 Jan): Couldn''t check: the Linux test servers are containers with no kernel of their own; their 13 missing patches name no kernel tool. Covered by tests. Look at AST-178 after production is upgraded.'
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Found in the Inventory review, 1 Jan 2027 (production, v0.73.0).** Independent.

## What's wrong
- AST-178 bstr-production: missing patch "linux-tools-common 6.8.0-163.163", critical, overdue since 30 Dec, closes 3,328 vulnerabilities.
- AST-183: the review found three machines each missing "bpftool 7.7.0+7.0.0-56.56", critical, closes 3,025.

Both are command-line tools shipped from the kernel's source. The vulnerabilities are the kernel's. They make up most of the open vulnerabilities on both assets.

## Cause
`core/security_feed/linux_exact.py` `judge` gives an advisory's fixes to every binary the source ships. `core/security_feed/linux_upkeep.py` `_DEB_KERNEL` only knows kernel packages with a release in their name, so these tools are judged as ordinary packages.

## Settle first: is the kernel itself behind?
No kernel package is reported missing a fix on these machines, and that may be wrong too. A kernel package's name carries its release (linux-image-6.8.0-155-generic), while the advisory names the fixed one (linux-image-6.8.0-163-generic), so matching by binary name may never find it where a cloud lists the packages. Check what kernel each machine runs and has installed. If it is behind, the finding is real and belongs on the kernel. **Don't just hide the tools.**

## Fix
1. A kernel advisory is judged against the kernel the machine runs, and the patch names the kernel.
2. Tools from the kernel's source don't carry the kernel's vulnerabilities.

## Done when
- AST-178 and AST-183 either show a kernel patch to install (with "Reboot to finish" where it applies) or don't show one because the kernel is current, with the evidence noted here.
- Tests cover both tools on a current kernel and on an old one, from the agent's list and from a cloud's.