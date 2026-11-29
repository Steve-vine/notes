---
id: 01M8K6QAAG2P9NRVTZYQQT54ZV
created: 2026-11-29T08:28:39.632766Z
updated: 2026-11-29T15:53:53.466978Z
type: task
title: 'Linux servers'' system disks are checked for encryption: CHB-13 judges Linux too (LUKS on the root filesystem); a server whose disk its platform encrypts is switched off for the check with a reason (COM-2278)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2251
sprint: srsrrbg
assignee: steve
label:
- feature
priority: medium
task_status: todo
---
**On the chain** (expected: check rules only, now that COM-2278 gives the per-server switch). Follows ADR 0187 §8. Left out of COM-2210 as a call; Steve asked for it on 29 Nov. **After COM-2278.**

## What people see
- **CHB-13 judges Linux too:** "Servers' system drives are encrypted" no longer reads "Doesn't apply to this platform" on Linux:
  - **Pass** when the root filesystem (and /boot's data, if separate) sits on an encrypted device (LUKS / dm-crypt), e.g. "/ is on an encrypted volume (LUKS2)".
  - **Fail** when it doesn't: "/ is on /dev/sda2, which isn't encrypted".
  - **Couldn't tell** when the agent can't see the device layout.
- **A disk its platform encrypts:** a virtual or cloud server's disk is often encrypted by its platform (AWS EBS, Azure disk encryption, an encrypted SAN), which the server itself can't see. Switch CHB-13 off for that server on its Configuration card (COM-2278), with the reason, e.g. "EBS volumes encrypted with the account's KMS key". The check lists it under "Not checked, with reason". The same works for Windows servers without BitLocker for the same reason.
- Evidence and gaps follow the check as now.

## Notes (technical)
- **What osquery gives:** `mounts` (path = '/'), `block_devices` (parent/child, type `crypt`) and `disk_encryption` (Linux: encrypted, type) find whether the root device or its parent is dm-crypt. Confirm on the staging Ubuntu test server (expect Fail, unencrypted) and on a LUKS test image.
- **No mark of its own:** this task no longer adds an "Encrypted by its platform" switch; COM-2278's per-check switch replaces it (Steve, 29 Nov).

**Done when:** in CI, a root filesystem on a crypt device passes and a plain partition fails. On staging, srv-rig-ubuntu reads Fail with its device, and switching CHB-13 off for it with a reason lists it as not checked, with the reason.