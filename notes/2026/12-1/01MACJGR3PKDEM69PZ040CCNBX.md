---
id: 01MACJGR3PKDEM69PZ040CCNBX
created: 2026-12-21T15:11:29.910097Z
updated: 2026-12-21T18:45:27.523658Z
type: task
title: '[2.6] Transient machines (Karpenter nodes, spot and build instances) fold into their cluster by tag rule and go as soon as they''re gone'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2683
sprint: shmmcvn
blocked_by:
- 01MACFAAFNQ6W2B3B9PNZ7MK95
comments:
- id: 01MACJWRXPCWH94D0F5EYW77VJ
  author: Steve Vine
  at: 2026-12-21T15:18:03.95859Z
  text: Track 1 (asset register). Built by the Track 1 builder started 21 Dec.
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**Route stage 2: one asset register.** Needs ADR [0.1] (ADR 0202 §4a). On the chain.

**Why**
Short-lived machines shouldn't linger for weeks after they retire. Servers in an EKS managed node group or an Auto Scaling group already fold into their cluster or group (ADR 0129 §3e, COM-2436). A machine launched outside a group doesn't: Karpenter launches instances directly. Each node then arrives as a server of its own, and under ADR 0202 §3 it would sit through the 14-day stale and 30-day retirement periods. That's probably why the AWS account's server count moves between reads (29 to 28 on 21 Dec).

**Done when**
- **Transient rules.** A transient rule names a tag (or an Azure or Google Cloud label): a key, with or without a value. Examples: `karpenter.sh/nodepool` with any value, which Karpenter already sets, or `compass:transient = true` that teams add to launch templates. A rule can also match a source fact such as "launched by a group".
- **No asset of its own.** A matched machine is never its own asset, and isn't listed on Discovered or Technology. It stands under the asset the rule names: a fixed one, or the cluster found from another tag's value (for example `eks:eks-cluster-name`). Its findings land there, as a node group's do today.
- **Gone at once.** When a read that worked no longer sees the machine, it's gone immediately: no stale period, no "Not seen", no offer to decommission. Its sightings close where the read looked. The asset's finding stays open while any machine it stands for still has the issue.
- **A failed read changes nothing.** The last known machines stay.
- **Preview first.** Saving a rule previews which current assets or Discovered servers it folds in, and which already-gone ones it removes. A person confirms, and findings move to the named asset with their history.
- **On the asset:** the machines it stood for at the last read, and how many over time.
- **Polaris** can propose transient rules from servers that keep appearing and disappearing.
- **Configuration, never code.** No code names Karpenter or any service: the tags are settings.
- **First check on production:** list the Karpenter-launched servers in Discovered and Technology today, so the first rule's preview can be checked against them.