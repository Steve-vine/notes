---
id: 01M9XPCEH3DQ2AVJV3V3359H5E
created: 2026-12-15T20:30:26.851896Z
updated: 2026-12-16T02:31:27.345572Z
type: task
title: 'CHB-13: a server whose cloud platform encrypts its disks passes "Servers'' system drives are encrypted", without being excluded by hand'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2566
sprint: szastez
blocked_by:
- 01M9XNCP1S1VY74TF1Q5GQ855F
comments:
- id: 01M9Y54S2SAEAPHWC8B44EQ28N
  author: Steve Vine
  at: 2026-12-16T00:48:24.15301Z
  text: |-
    Done — merged in PR #2560. Not on staging yet; it goes with the rest of the sprint.

    What people see:
    - CHB-13 passes a server that is also an Azure or Google Cloud VM. On AWS it passes only when every system-disk volume was read and is encrypted. The item says both answers, e.g. "Encrypted by Azure (Microsoft-managed key); BitLocker protection is off for C:".
    - A new setting on the check, "Platform encryption counts (1 yes, 0 no)", is on by default. Switched off, the server must encrypt its own disk again.
    - Changing that setting, or any threshold on a built-in check, now adds a line to the check's Changes, e.g. "switched Platform encryption counts off for CHB-13 · by …".
    - The check's description now says "…or its cloud platform encrypts the disk (Azure, Google Cloud, or an encrypted EBS volume on AWS)".
    - Exclusions made by hand stay. On-premises servers are judged as before. The Encrypted column (COM-2565) still shows the server's own answer.
    - The "System drive isn't encrypted" vulnerability on such cloud VMs closes at the next run.

    AWS servers only benefit once `ec2:DescribeVolumes` is granted on the discovery role (see COM-2565); until then they read Not known and are judged by their own encryption.

    Checks: unit suite (5,859) passes, plus 8 new rule tests and a new end-to-end test; related check suites pass; full CI green. No migration.
- id: 01M9YB1FBHS9MGZ8JJWP79AVH0
  author: Steve Vine
  at: 2026-12-16T02:31:27.345393Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company): **Passed on screen; the cloud behaviour Couldn't check.**
    - CHB-13's page shows the new description ("…or its cloud platform encrypts the disk (Azure, Google Cloud, or an encrypted EBS volume on AWS)") and the setting "Platform encryption counts (1 yes, 0 no): 1".
    - The servers already excluded by hand stay excluded ("1 excluded").
    - **Couldn't check:** a cloud VM passing, the setting switched off and on, and the Changes line. E2E has no cloud VM. I didn't flip the setting on staging, because it would change the check for every company there. Look on production after release: mpazdocshare should pass with the Azure wording.
    Screenshot: ~/compass-uat/sprint-141/COM-2566/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026. Follows COM-2565.

## What's wrong
CHB-13 ("Servers' system drives are encrypted") only looks inside the server: BitLocker on Windows, LUKS / dm-crypt on Linux. An Azure, Google Cloud or AWS VM whose disks the platform encrypts still **fails**. Today the only way round it is to exclude the server from the check by hand on its Configuration card, with a reason. On production, mpazdocshare (an Azure VM) fails with "BitLocker protection is off for C:" although Azure encrypts its disks.

## What people see
- An agent server that is also a cloud VM (its technology asset has the cloud discovery record attached) **passes** CHB-13 when its platform encrypts the system disk. The item reads, for example: "Encrypted by Azure (Microsoft-managed key); BitLocker is off for C:", or "EBS volume encrypted (AWS, KMS key)".
- On AWS this counts only once the instance's volumes are read (ec2:DescribeVolumes, from COM-2565). Before that the verdict comes from inside the server, as today.
- A server without a cloud record (on-premises, Hyper-V) is judged as today.
- **A setting on the check**, "Platform encryption counts", **on by default**. Turned off, CHB-13 requires encryption inside the server again, for a company whose controls demand it. Changing it is recorded in the check's changes.
- The check's description says so: "…or its cloud platform encrypts the disk (Azure, Google Cloud, or an encrypted EBS volume on AWS)".
- Servers already excluded by hand stay excluded, with their reasons. Nothing is removed for anyone.
- COM-2565's Encrypted column and CHB-13 agree for the same server.

## Done when
- [ ] On production, mpazdocshare passes, with the Azure wording above. The next run shows 2 of 40 servers passing (MPWXFIN01 and mpazdocshare), unless more agents or BitLocker are added first.
- [ ] Turning the setting off makes mpazdocshare fail again with today's wording, and turning it back on makes it pass.
- [ ] An AWS VM passes only with every system-disk volume encrypted. If one isn't, or the volumes can't be read, the server's own answer stands.
- [ ] Earlier evidence for CHB-13 is unchanged. Only runs after the change use the new rule.
- [ ] Tests: Azure, Google Cloud, AWS encrypted / not / unread, an on-premises server, the setting off, an existing exclusion.

## Notes
- Stacks on COM-2565, which reads the platform's encryption facts. On the chain if the setting needs storing in a new place (a check threshold may be enough, so possibly no migration).
- Code: `core/checks/servers.py` (`server_disk_encrypted`), `core/server_agent/configuration.py` `disk_encrypted`; the link from agent server to technology asset to its attached discovered cloud record.
- No per-service logic beyond the three platforms' standard encryption facts, which discovery already names (ADR 0147 §9 applies to Collection, not discovery, but keep it general).
