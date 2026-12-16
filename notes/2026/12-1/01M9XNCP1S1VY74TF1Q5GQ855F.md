---
id: 01M9XNCP1S1VY74TF1Q5GQ855F
created: 2026-12-15T20:13:05.977161Z
updated: 2026-12-16T02:31:23.80187Z
type: task
title: 'Technology assets: an Encrypted column and filter, from the server agent for servers and from AWS, Azure or Google Cloud for their VMs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2565
sprint: szastez
comments:
- id: 01M9Y54EJ0RF9N97Y67NJMV5BE
  author: Steve Vine
  at: 2026-12-16T00:48:13.375975Z
  text: |-
    Done — merged in PR #2557. Not on staging yet; it goes with the rest of the sprint.

    What people see:
    - **Inventory ▸ Technology** has an **Encrypted** column, in Columns and on by default: green Encrypted, red Not encrypted, grey Not known. Hovering says where the answer came from, e.g. "C: is encrypted with BitLocker" or "Encrypted by Azure (Microsoft-managed key) · BitLocker protection is off for C:".
    - An asset of several servers shows the worst ("2 of 3 encrypted"), with each server's answer on hover. Not known never counts as Not encrypted.
    - An **Encrypted** filter is behind More filters; sorting puts Not encrypted first.
    - The asset page has an Encrypted fact tile (Systems only) and an Encrypted row in Specification. Polaris's technology asset tools give the answer and filter by it.
    - Where the answer comes from: the server agent's CHB-13 check (unless excluded by hand); Azure (names the key, Microsoft-managed or the customer's own, and whether encryption at host is on); Google Cloud (Google's key or the customer's); AWS (each EBS volume).

    **One thing for you:** AWS needs `ec2:DescribeVolumes` on the discovery role. Until it's granted on production's AWS role (and any other account's), AWS servers read "Not known: Compass can't read EBS volumes (ec2:DescribeVolumes)". docs/aws lists the new permission.

    Assumptions made:
    - an Azure ephemeral OS disk without encryption at host reads Not known;
    - an agent server and a cloud VM count as one machine when each is the only one of its kind under the asset, or they share a name or IP address;
    - scale sets and auto-scaling groups aren't counted.

    Checks: backend unit suite (5,851) and new integration tests pass; full CI integration run green after one fix-forward (an AD-only server's Specification rows now include Encrypted); front-end typecheck, lint and tests on the touched files pass.
- id: 01M9YB1BWSPC581S1RSY2MR8BF
  author: Steve Vine
  at: 2026-12-16T02:31:23.801716Z
  text: |-
    Pre-UAT on staging afa60011d (E2E Test Company, E2E Admin A): **Passed on screen; the cloud answers Couldn't check.**
    - Inventory ▸ Technology has the Encrypted column on by default. Sorting by it works (address keeps sort=encrypted).
    - srv-rig-ubuntu (AST-69) reads Encrypted **Not known**, both as the fact tile and as the Specification row. The row gives the reason: "Excluded from the check by hand: Pre-UAT COM-2251…". That is the expected answer for a server excluded from CHB-13.
    - Hand-entered assets read Not known.
    - **Couldn't check:** Encrypted / Not encrypted from the agent, and the Azure, Google Cloud and AWS answers. E2E's two agent servers are both excluded from CHB-13 or couldn't be told, and E2E has no cloud connection. Worth looking at on production after release: MPWXFIN01 should read Encrypted, the Azure VMs Encrypted by Azure, and AWS servers Not known until `ec2:DescribeVolumes` is granted.
    Screenshot: ~/compass-uat/sprint-141/COM-2565/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Asked for by Steve testing Technology Assets, 15 Dec 2026.

## What's wrong
Whether a server's disks are encrypted can only be seen one server at a time: on its asset's Configuration card (CHB-13, "Servers' system drives are encrypted"), on the check, or by asking Polaris. Technology assets has no Encrypted column or filter, though the Devices tab has both for laptops. Cloud VMs show nothing at all: CHB-13 only reads the server's own encryption (BitLocker / LUKS), and cloud discovery reads encryption for databases, buckets and file systems but not for VM disks.

On production (15 Dec), CHB-13 fails 39 of 40 agent servers. Only MPWXFIN01 passes, and mpazdocshare has BitLocker with protection off.

## What people see
- An **Encrypted** column on Technology assets (in Columns, on by default for systems), with a pill like the Devices tab's: **Encrypted** (green), **Not encrypted** (red), **Not known** (grey).
- Hovering says where the answer came from, and how: "C: encrypted with BitLocker (server agent)", "OS disk encrypted by Azure, Microsoft-managed key", "2 of 3 EBS volumes encrypted (AWS)".
- An **Encrypted** filter (Encrypted · Not encrypted · Not known), behind More filters.
- The asset page's facts carry the same answer, with each source's own words in Specification.
- Polaris's technology asset tools give it, and filter by it.

### Where the answer comes from
- **A server reporting through the agent:** CHB-13's verdict on it (BitLocker on Windows, LUKS / dm-crypt beneath / on Linux), unless a person excluded the check for that server.
- **An Azure VM:** from what discovery already reads. Managed disks are always encrypted at rest by Azure: "Encrypted by Azure", with the key (Microsoft-managed, or the customer's own through a disk encryption set) and whether encryption at host is on. No new permission.
- **A Google Cloud VM:** persistent disks are always encrypted by Google, with Google's key or the customer's own (CMEK). No new permission.
- **An AWS EC2 instance:** each attached EBS volume's Encrypted flag. This needs one more read-only permission, **ec2:DescribeVolumes**, added to Compass's discovery policy (docs/aws). Until an account grants it, its instances read "Not known: Compass can't read EBS volumes (ec2:DescribeVolumes)", the way other missing permissions are explained.
- **Both a platform and the server's own answer** (an Azure VM with the agent): Encrypted if either says encrypted. The hover gives both: "Encrypted by Azure (platform key) · BitLocker off for C:".
- **An asset made up of several servers** (a cluster such as env-production-uk-pri, or Twingate Connectors): the worst of its servers that Compass can see, "2 of 3 encrypted". Not known where none is known.
- **Anything else** (hand-entered, no agent, no cloud source; applications; datastores with their own encryption answer stay on their own facts): **Not known**. Not known is never counted as Not encrypted.

## Done when
- [ ] The column, filter, hover, asset fact and Polaris all give the same answer for the same asset.
- [ ] On production: MPWXFIN01 reads Encrypted; the other 38 agent servers read Not encrypted; mpazdocshare and the other Azure VMs (MPAZSQLVM4, MPAZSQLTEST4, MPAZUSMC, mpazukstailscale…) read Encrypted by Azure with the key named; hand-entered servers read Not known.
- [ ] An AWS account without ec2:DescribeVolumes shows Not known with the reason; with it, each instance shows its volumes' answer. docs/aws lists the new permission.
- [ ] A server excluded from CHB-13 takes its platform's answer, or Not known.
- [ ] Sorting by Encrypted puts Not encrypted first.
- [ ] Tests for each source, both sources together, a cluster of several servers, a missing AWS permission, and Not known.

## Notes
- **On the chain**: API changes (the encryption answer on technology assets, the filter, Polaris) and new discovery facts. Probably no migration, as discovery facts are kept as they're read, but if one's needed it joins the chain.
- AWS: `core/discovery/aws/ec2.py` reads `ec2:DescribeInstances` and `ec2:DescribeImages`; add `DescribeVolumes` for the instance's `BlockDeviceMappings`, and the account's "EBS encryption by default" (`ec2:GetEbsEncryptionByDefault`) is worth showing in the hover if read. Update `docs/aws/compass-discovery-policy.json` and `compass-discovery-role.yaml`. Moneypenny's role lives in the infrastructure repo, which Steve updates himself.
- Azure: `core/discovery/azure/compute.py` already reads `storageProfile`. The OS and data disks' `managedDisk.diskEncryptionSet` and the VM's `securityProfile.encryptionAtHost` answer it without a new permission.
- Google Cloud: `core/discovery/gcp/compute.py`, each disk's `diskEncryptionKey`.
- Agent: `core/server_agent/configuration.py` `disk_encrypted`; the check is `server_disk_encrypted` (CHB-13).
- Open question for Steve, not in this task: should CHB-13 count a disk its cloud platform encrypts as passing, instead of asking for the server to be excluded by hand? See the reply on 15 Dec.
- Lands after COM-2560 to COM-2564 (their PRs touch the same list page).
