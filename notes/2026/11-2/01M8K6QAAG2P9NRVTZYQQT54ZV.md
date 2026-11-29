---
id: 01M8K6QAAG2P9NRVTZYQQT54ZV
created: 2026-11-29T08:28:39.632766Z
updated: 2026-11-29T08:28:44.154763Z
type: task
title: 'Linux servers'' system disks are checked for encryption: CHB-13 judges Linux too (LUKS on the root filesystem), and a server whose disk its platform encrypts can be marked so, with a reason'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2251
sprint: srsrrbg
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**On the chain** (expected: a per-server mark). Follows ADR 0187 §8. Left out of COM-2210 as a call; Steve asked for it on 29 Nov.

## What people see
- **CHB-13 judges Linux too:** "Servers' system drives are encrypted" no longer reads "Doesn't apply to this platform" on Linux:
  - **Pass** when the root filesystem (and /boot's data, if separate) sits on an encrypted device (LUKS / dm-crypt), e.g. "/ is on an encrypted volume (LUKS2)".
  - **Fail** when it doesn't: "/ is on /dev/sda2, which isn't encrypted".
  - **Couldn't tell** when the agent can't see the device layout.
- **Encrypted by its platform:** a virtual or cloud server's disk is often encrypted by its platform (AWS EBS, Azure disk encryption, an encrypted SAN), which the server itself can't see. On a server's Configuration card, anyone who manages the server agent can mark it **"Encrypted by its platform"**, with a reason ("EBS volumes encrypted with the account's KMS key"). The check then passes for that server, saying so and quoting the reason. The mark is in the server's history and can be taken off. It works for Windows servers too, where BitLocker isn't used for the same reason.
- Evidence and gaps follow the check as now.

## Notes (technical)
- **What osquery gives:** `mounts` (path = '/'), `block_devices` (parent/child, type `crypt`) and `disk_encryption` (Linux: encrypted, type) find whether the root device or its parent is dm-crypt. Confirm on the staging Ubuntu test server (expect Fail, unencrypted) and on a LUKS test image.
- **The mark:** works like Print server (COM-2207): a per-server flag plus a reason and who set it, shown in the check's result.

**Assumption (my call):** the mark is set by a person and is never inferred from the cloud. Compass could read EBS or Azure disk encryption later, but that belongs with cloud discovery.

**Done when:** in CI, a root filesystem on a crypt device passes, a plain partition fails, and a marked server passes quoting its reason. On staging, srv-rig-ubuntu reads Fail with its device, and marking it passes it.