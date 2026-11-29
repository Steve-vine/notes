---
id: 01M8K6QAAG2P9NRVTZYQQT54ZV
created: 2026-11-29T08:28:39.632766Z
updated: 2026-11-29T17:50:28.103638Z
type: task
title: 'Linux servers'' system disks are checked for encryption: CHB-13 judges Linux too (LUKS on the root filesystem); a server whose disk its platform encrypts is Excluded from the check with a reason (COM-2278)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2251
sprint: srsrrbg
comments:
- id: 01M8M6VXA0472BC06H174D3DGF
  author: Steve Vine
  at: 2026-11-29T17:50:24.575868Z
  text: |-
    Built: PR #2288, merged to main (goes to staging with the sprint's deploy).

    What people now see:
    - CHB-13 "Servers' system drives are encrypted" judges Linux servers instead of reading "Doesn't apply". It looks at the disk the root filesystem is on and everything beneath it:
      - Pass when there's a LUKS / dm-crypt volume underneath, directly or under LVM (the usual Ubuntu "encrypt the disk" layout): "/ is on an encrypted volume (LUKS2)".
      - Fail when there isn't: "/ is on /dev/sda2, which isn't encrypted".
      - Couldn't tell when the agent can't see the disk layout, or / isn't on a local disk at all (a container's overlay).
    - A server whose disk its platform encrypts (EBS, Azure disk encryption, a SAN) can't be seen from inside: exclude CHB-13 for it on its Configuration card with the reason, and the check lists it under Excluded. The check's description now says this.
    - Linux servers answer three more questions at their next read (which disk / is on, the disks and how they nest, and what dm-crypt reports), so the first verdict appears after that read.

    Differs from the task: only the root filesystem is judged. A separate /boot is normally left unencrypted by design (the bootloader has to read it), so judging it would fail almost every encrypted server; I left it out.

    What Steve should look at on staging, after srv-rig-ubuntu's next read: CHB-13 on it should read Fail with its device; excluding CHB-13 for it with a reason should list it under Excluded with that reason.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**On the chain** (expected: check rules only, now that COM-2278 gives the per-server exclusion). Follows ADR 0187 §8. Left out of COM-2210 as a call; Steve asked for it on 29 Nov. **After COM-2278.**

## What people see
- **CHB-13 judges Linux too:** "Servers' system drives are encrypted" no longer reads "Doesn't apply to this platform" on Linux:
  - **Pass** when the root filesystem (and /boot's data, if separate) sits on an encrypted device (LUKS / dm-crypt), e.g. "/ is on an encrypted volume (LUKS2)".
  - **Fail** when it doesn't: "/ is on /dev/sda2, which isn't encrypted".
  - **Couldn't tell** when the agent can't see the device layout.
- **A disk its platform encrypts:** a virtual or cloud server's disk is often encrypted by its platform (AWS EBS, Azure disk encryption, an encrypted SAN), which the server itself can't see. Set CHB-13 to **Excluded** for that server on its Configuration card (COM-2278), with the reason, e.g. "EBS volumes encrypted with the account's KMS key". The check lists it under Excluded. The same works for Windows servers without BitLocker for the same reason.
- Evidence and gaps follow the check as now.

## Notes (technical)
- **What osquery gives:** `mounts` (path = '/'), `block_devices` (parent/child, type `crypt`) and `disk_encryption` (Linux: encrypted, type) find whether the root device or its parent is dm-crypt. Confirm on the staging Ubuntu test server (expect Fail, unencrypted) and on a LUKS test image.
- **No mark of its own:** this task no longer adds an "Encrypted by its platform" switch; COM-2278's per-check exclusion replaces it (Steve, 29 Nov).

**Done when:** in CI, a root filesystem on a crypt device passes and a plain partition fails. On staging, srv-rig-ubuntu reads Fail with its device, and Excluding CHB-13 for it with a reason lists it under Excluded, with the reason.