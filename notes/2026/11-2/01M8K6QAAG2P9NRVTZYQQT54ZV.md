---
id: 01M8K6QAAG2P9NRVTZYQQT54ZV
created: 2026-11-29T08:28:39.632766Z
updated: 2026-11-29T21:15:38.994505Z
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
- id: 01M8MJKQ3JPM2CYJ39R8TAM828
  author: Steve Vine
  at: 2026-11-29T21:15:38.994247Z
  text: |-
    **Passed**, for what staging can show (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw, after Read now (both Linux servers answered the three new disk questions):
    - srv-rig-ubuntu's Configuration card: CHB-13 "Servers' system drives are encrypted" reads **Couldn't tell**, "/ isn't on a local disk (overlay)". It no longer reads "Doesn't apply". This is the container rig (its root is an overlay), so Couldn't tell is the right answer here, not the "Fail with its device" the Done when expected from a real disk.
    - srv-rig-rocky reads the same way (the check's page says "1 couldn't be told").
    - I set CHB-13 to **Excluded** for srv-rig-ubuntu. The box asked for a reason (Exclude stays greyed out until one is typed). I gave "Pre-UAT COM-2251: a container on an overlay; the host's disks are encrypted by the platform". The row then read Excluded, with the reason and "Excluded by E2E Admin A on 29 Nov 2026".
    - CHB-13's own page lists it under **Excluded (1)**: "srv-rig-ubuntu: Pre-UAT COM-2251: …". mpwxautomate still fails ("The system drive (C:) isn't encrypted"), so the check stays Non-compliant with GAP-248. The check's description now says to exclude a server whose platform encrypts its disk.
    - Polaris (through the staging connector, as your account) reports the same exclusion with its reason when asked about CHB-13.

    Not seen on staging: a real Linux disk, encrypted (Pass) or not (Fail with its device). That needs a Linux VM, not a container. CI is the proof for those.

    I've left CHB-13 excluded on srv-rig-ubuntu.

    Screenshots: ~/compass-uat/133/COM-2251/ (ubuntu-chb13-couldnt-tell, ubuntu-chb13-excluded, chb13-check-page).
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