---
id: 01MA0GBDM8NDDHT7X90W3R1PNM
created: 2026-12-16T22:42:45.000519Z
updated: 2026-12-17T03:02:15.231112Z
type: task
title: A Kubernetes cluster's managed node-group machines are listed as its instances, like its Karpenter nodes, so their vulnerabilities, software and patches show per machine instead of under "Whole system"
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2589
sprint: szastez
comments:
- id: 01MA0GCA8WGPC2BAGDXSSRSZTW
  author: Steve Vine
  at: 2026-12-16T22:43:14.332451Z
  text: |-
    The same applies to every production cluster (checked 16 Dec 22:45, running instances tagged eks:nodegroup-name):
    - env-production-uk-pri (eu-west-2): i-03087044e27015cdd and i-0baf8e667ead79a11, both launched 9 Apr
    - mgnt-production-uk-pri (eu-west-2): i-053bb4a2a8ce3ff68 (8 Apr) and i-031c50a22e939d6e1 (16 Jun)
    - env-production-us-pri (us-east-1): i-01c8d5cdce753f838 (9 Apr) and i-0705ad797822a80f8 (17 Apr)

    That's 6 node-group machines in production that Compass doesn't list. Their findings are all under each cluster asset's "Whole system". Test the fix against all three.
- id: 01MA0GRFXA76MCECNXPM5A6W30
  author: Steve Vine
  at: 2026-12-16T22:49:53.322033Z
  text: |-
    Scope widened (Steve asked whether machines are hidden anywhere else, 16 Dec 23:00). The same "replaced without anyone deciding, so not listed" rule hides machines in every kind of group. Fix them all the same way: list the machines as instances of the asset the group (or cluster) is attached to.
    - AWS: any instance in an Auto Scaling group (ec2.py line ~278, `_GROUP_TAG`), not only EKS node groups. None in production today besides the 6 node-group machines.
    - Azure: machines in a scale set (compute.py line ~233) and AKS-managed machines (`aks_managed`). Production has scale set L8M29an (AST-251, Uniform, 5 × Standard_D2_v2, shown only as "5 servers") and AKS cluster k8-mp-dev-uks-aiv2 (AST-245, 1 node).
    - Google Cloud: managed instance group VMs and GKE nodes (gcp/compute.py, gke.py). No Google project connected yet.
    Keep the group's own facts (servers running, desired size) as they are. Machines come and go with the group, filed automatically onto the group's asset, never waiting in Discovered.
- id: 01MA0QQR838YP5CTQKA5CC42QJ
  author: Steve Vine
  at: 2026-12-17T00:51:49.123461Z
  text: |-
    Done — PR #2575, merged to main as 0796cd16c (16–17 Dec). Changes the API (a new "how it came here" value, With its group); no migration.

    What changed
    - Every machine in a group or cluster is now discovered as itself: AWS Auto Scaling groups and EKS node groups, Azure scale sets (Flexible and Uniform) and AKS node pools, Google managed instance groups and GKE node pools.
    - Each machine is filed automatically beneath every technology asset its group or cluster is beneath. Discovered's How column says "With its group" (by Compass), and the asset's activity reads "attached server i-0… to AST-n with its node group workers of cluster platform".
    - A machine never waits in Discovered once its group is decided. While the group waits, its machines wait with it; when a group is discarded, its machines are discarded with it.
    - Machines keep following their group. If the group is put beneath another asset, taken off one, or sent back to waiting, its machines go too. This happens at the moment a person decides on the group, and again at every read, so a replacement machine is filed with no one acting.
    - What a person or a rule filed is never touched. Move and Discard are the lasting choices for a single machine: a machine that is only detached rejoins its group at the next read.
    - Vulnerabilities on a machine land through the machine itself, beneath its group's asset, so nothing is counted on both the machine and the group.
    - Discovered's details window shows a "Group" line ("node group workers of cluster platform"). Polaris and the How filter know "With its group".
    - Azure's discovery role gains one read-only permission, to list a scale set's machines (Microsoft.Compute/virtualMachineScaleSets/virtualMachines/read). The shipped role file is updated. Until a subscription's role is updated, a Uniform scale set's machines simply aren't listed; nothing else is affected.

    What Steve should check (after the next release and read)
    - AST-180's EKS clusters (env-production-us-pri, env-production-uk-pri, mgnt-production-uk-pri): the 6 node-group machines are beneath the asset, How = With its group.
    - Azure AST-251, scale set L8M29an: its 5 machines are beneath it. This needs the updated Azure role on that subscription first.
    - AST-245, AKS cluster k8-mp-dev-uks-aiv2: its node is beneath it.
    - Discovered: no group machines left waiting whose group is already on an asset.
    - The production Azure role needs the new permission adding for Uniform scale sets (AKS node pools are Uniform). Until then those machines are absent rather than wrong.
- id: 01MA0Z6JXZX253AQ7G799A8YDC
  author: Steve Vine
  at: 2026-12-17T03:02:15.230766Z
  text: |-
    Pre-UAT (staging fffb4e7a8, 17 Dec, E2E Test Company): **Couldn't check**.

    - **Why:** E2E Test Company has no cloud discovery connection, so there are no group or cluster machines to list. The staging Collection that mirrors production belongs to Test Company, not E2E.
    - **For you on production after release and the next discovery read:**
      1. AST-180's EKS clusters should list their 6 node-group machines, and its "Whole system" vulnerability count should drop.
      2. AST-251 (scale set L8M29an) should list its 5 machines, and AST-245 (AKS k8-mp-dev-uks-aiv2) its node. Both need one more read-only permission on production's Azure discovery role: `Microsoft.Compute/virtualMachineScaleSets/virtualMachines/read`.
assignee: steve
label:
- bug
priority: high
task_status: review
---
Found by Steve, 16 Dec 2026, on production, testing Technology Assets: env-production-us-pri (AST-180) ▸ Vulnerabilities.

## What's wrong
The asset shows **3,124 open vulnerabilities**. In the Instance filter, the machines listed add up to only about a hundred, because **3,020 are under "Whole system"**.

They are on two real, running machines:
- **i-01c8d5cdce753f838** (172.22.111.16, launched 9 Apr 2026)
- **i-0705ad797822a80f8** (172.22.118.164, launched 17 Apr 2026)

Both are the cluster's **managed node group** `cluster-envproductionuspri-nodegroup-nodegroup-primary`, m7i.xlarge, on the March EKS image (amazon-eks-node-al2023-…-v20260318). AWS Inspector reports the findings on these two instances: kernel, SSM agent and so on, first seen 9 April, still reported today.

Compass leaves managed node-group machines off the asset on purpose: they're "counted on the cluster" as **Nodes: 2**, with no machine of their own. Their findings land on the asset through the cluster (COM-2436), but with no machine to name, the Instance filter shows them as Whole system. The cluster's other nodes, launched by Karpenter, *are* listed one by one, with their IPs, software, encryption and per-machine vulnerabilities. So the same asset treats its two kinds of node differently, and the two oldest, most exposed machines are the ones you can't see.

Effects:
- The Instance filter can't account for the total.
- The two machines aren't in the Specification, the IP list, Encrypted ("5 of 5" counts only the Karpenter nodes), the Software tab or the Patching tab.
- Nothing shows that two machines have been running unpatched since April.

## What people see after the fix
- A cluster's managed node-group machines appear as **instances of the asset**, exactly like its Karpenter nodes. Each has its name, instance ID, IP, image, size, launched date, and which node group it's in.
- The Instance filter lists them with their counts. "Whole system" keeps only findings that truly belong to no one machine (e.g. a cluster setting).
- They appear everywhere the asset's machines appear: the Specification (one panel each, COM-2580), Encrypted, Software (their installed software, where AWS reports it), Patching (missing fixes) and Vulnerabilities.
- When a node group replaces a machine, the old one goes Gone and the new one appears, as Karpenter nodes do today (and Gone ones drop out of the filter's choices per the earlier fix).
- The cluster's own "Nodes" fact stays as it is (how many the node groups ask for).

## Done when
- [ ] On AST-180, the Instance filter lists i-01c8d5cdce753f838 and i-0705ad797822a80f8 (by their Name tag, with node group and ID to tell them apart) with their vulnerability counts. Whole system drops from ~3,020 to the few that are on no machine.
- [ ] The two machines show in the Specification, IP addresses, Encrypted (7 of 7, or whatever is true), Software and Patching, like the Karpenter nodes.
- [ ] A replaced node-group machine goes Gone. Its findings close or move as Karpenter nodes' do today.
- [ ] Clusters with no managed node groups are unchanged. A role that can't read node groups or Auto Scaling groups says so, as today.
- [ ] Works the same for any AWS cluster with managed node groups. No per-cluster or per-account code (ADR 0147 §9 spirit).

## Notes
- `core/discovery/aws/ec2.py` ~line 379 skips instances tagged `eks:nodegroup-name` ("a Kubernetes node group: counted on its cluster"). `core/discovery/aws/eks.py` keeps their ids as `members.SERVERS_FACT` (COM-2436), so `core/vulnerabilities/matching.py` lands their findings on whatever the cluster is attached to. That's why the findings are on the asset but under Whole system.
- Simplest fix: stop skipping them in `ec2.py`. Read them as servers (with `members_of`'s node-group label), and let the existing "attach to the cluster's asset" path file them. Karpenter nodes already reach the asset that way (by rule / IP-and-name). Then the member list on the cluster is only a fallback. Check that a finding naming the instance now matches the server resource, not the cluster, so it isn't counted twice.
- Cluster nodes are "replaced without anyone deciding" (eks.py docstring). New node-group machines must therefore file themselves onto the cluster's asset automatically (as Karpenter's do via the Discovered rule), never wait in Discovered.
- Probably **independent** (discovery + matching, no migration or API change). It joins the end of the chain if the server list or Instance filter response changes shape.
- **Not Compass's to fix, but worth Steve knowing:** these two production machines have been on the March image since April with ~3,000 open findings (most of AST-180's 560 Highs). The node group needs updating to the current EKS image.
- Checked 16 Dec 22:00: `aws ec2 describe-instances` (production, us-east-1) shows 9 running instances: the 5 Karpenter nodes Compass lists, these 2, and 2 others. VUL-17390 (kernel6.12, CVE-2026-23231) locations: exactly these two instances.
