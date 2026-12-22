---
id: 01MACJGR3PKDEM69PZ040CCNBX
created: 2026-12-21T15:11:29.910097Z
updated: 2026-12-22T20:42:00.47145Z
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
- id: 01MAD4KQ053TF0W9N9C2EZQNP6
  author: Steve Vine
  at: 2026-12-21T20:27:41.444078Z
  text: |-
    Merged (#2660). Inventory ▸ Discovered ▸ Rules now has Transient rules. A rule names a tag the machines carry (karpenter.sh/nodepool, any value) and where they stand: a technology asset, or their cluster, named by another of their tags (eks:eks-cluster-name).

    - Machines a rule holds are never assets of their own and never listed on Discovered. Their findings land on the cluster's asset.
    - When a read that worked no longer sees one, it is gone at once: no "Not seen" period.
    - Saving a rule shows first what it will take, which of the machines' own assets it folds in (with their vulnerabilities), and which gone machines it removes.
    - The cluster's asset gets a "Machines that come and go" card with today's machines and a daily count for the past month.
    - Propose rules (and Polaris) suggests tags from servers that come and go.

    Production, read only: Moneypenny has 66 Karpenter nodes filed under AST-179/180/181, 14 live and 52 long gone. The first rule should show 14 kept and 52 removed. Steve adds it after the release. Not on staging yet; that waits for the testing session's deploy.
- id: 01MAEPA7AXXQ8KRJWSJJQTA94G
  author: Steve Vine
  at: 2026-12-22T10:56:19.293276Z
  text: |-
    Pre-UAT pass, 22 Dec (staging d8ad002dc), E2E Test Company as E2E Admin A: Passed for the screens. Couldn't check a rule folding real machines in.

    Steps and what I saw:
    - Inventory ▸ Discovered ▸ Rules ▸ Transient rules has its explanation ("Machines that come and go … never become assets of their own … Tried before the rules above"), "Propose rules" and "Add a transient rule".
    - Propose rules says "No tag is shared by servers launched in the last week or already gone". That's right: E2E has no autoscaled machines.
    - The Add a transient rule window has:
      - Tag (placeholder karpenter.sh/nodepool) and Value
      - Or a fact a source reports / Fact's value
      - They stand under: Their cluster or A technology asset
      - Tag naming their cluster (eks:eks-cluster-name)
    - With karpenter.sh/nodepool and eks:eks-cluster-name, it previewed "No machine fits it now; those that fit will stand under their asset as they arrive". I cancelled without saving.
    - I didn't see the "Machines that come and go" card on an asset: no rule has placed any.

    For Steve: the first rule on production, previewing the karpenter nodes before saving (the 14 kept / 52 removed you expected), then a cluster asset's "Machines that come and go" card.

    Screenshots: ~/compass-uat/sprint-144/COM-2683/
- id: 01MAFQTMWQ3208HHX3N3HXTHYF
  author: Steve Vine
  at: 2026-12-22T20:42:00.470947Z
  text: |-
    Applied on staging Test Company 22 Dec: transient rule saved on Inventory ▸ Discovered ▸ Rules: karpenter.sh/nodepool (any value), standing under the cluster named by eks:eks-cluster-name.

    - Preview (Polaris and the window agreed): 11 kept (7 under AST-88 env-staging-uk, 3 under AST-89 env-staging-us, 1 under AST-90 mgnt-staging-uk), 3 already-gone machines removed, 0 assets folded in, none with nowhere to stand. Production expected 14 kept and 52 removed.
    - After saving, Polaris lists the rule with 11 machines now.
    - AST-88 doesn't show the "Machines that come and go" card yet. It may need the next AWS read.
assignee: steve
label:
- feature
priority: medium
task_status: review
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