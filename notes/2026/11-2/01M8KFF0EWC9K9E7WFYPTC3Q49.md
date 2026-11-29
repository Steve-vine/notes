---
id: 01M8KFF0EWC9K9E7WFYPTC3Q49
created: 2026-11-29T11:01:24.572972Z
updated: 2026-11-29T16:12:29.547269Z
type: task
title: Making a technology asset from a server reporting through the agent starts it as a server, on-premises, Virtual or Physical from what it reports, with its make, model and serial number
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2271
sprint: srsrrbg
assignee: steve
label:
- bug
priority: medium
task_status: active
---
**Independent**. Fix forward for COM-2205. Found 29 Nov on the first real Windows server on staging (mpwxautomate).

## What went wrong
mpwxautomate isn't in a directory, so it sits in Discovered awaiting a decision. Its proposed technology asset reads:
- **Kind: Application**, where it should be a server;
- **Hosting: Cloud**, where it should be on-premises;
- **Form:** empty;
- **Make, model and serial number:** empty, though the server reports "Microsoft Corporation", "Virtual Machine" and its serial number.

Someone making the asset would have to correct all of it by hand.

## After the fix
A server reporting through the agent proposes:
- **Kind:** the server kind.
- **Hosting:** on-premises (the agent is for servers outside the clouds, ADR 0187).
- **Form:** Virtual when its model says it's a virtual machine (Hyper-V "Virtual Machine", VMware "VMware Virtual Platform", KVM/QEMU, Xen…), otherwise Physical, with make, model and serial number filled in for a physical one (COM-1855's rules for form).
- **Environment:** as the discovery rules or the default set it today.

A server that a directory found keeps what it proposes now.

**Done when:** in CI, an agent server with a Hyper-V model proposes server, on-premises and Virtual, and one with a Dell model proposes Physical with make, model and serial. On staging, mpwxautomate proposes server, on-premises and Virtual.