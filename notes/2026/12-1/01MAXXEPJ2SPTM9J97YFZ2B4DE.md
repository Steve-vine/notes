---
id: 01MAXXEPJ2SPTM9J97YFZ2B4DE
created: 2026-12-28T08:49:42.466256Z
updated: 2026-12-28T08:50:00.775497Z
type: task
title: 'Cloud findings land where they belong: a resource under a machine, cluster or registry goes on that asset, Unmatched names each target with its parent, and asset rules accept the Azure and AWS sources'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2746
sprint: shmmcvn
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Found 28 Dec 2026, filing Moneypenny's Unmatched cloud targets with asset rules** (Steve: "complete A").

Unmatched holds ~850 targets from the Azure and AWS sources. Polaris proposed "cloud resources matching * from Azure/AWS become systems", which would make 772 assets. Most of them would be meaningless, and the proposal can't be saved anyway. Only "AWS account *" (1) and "VPC *" (14) were saved; they make sense.

## What's wrong
1. **Targets are named by the last part of their address only.** Each target's identity is the full Azure resource ID or AWS ARN, but its label (`clouds/azure.py: label_of`, `clouds/aws.py: _label/_short`) keeps only the last part for a type the reader doesn't know. So Unmatched, Polaris and asset rules see:
   - 34 targets all called `sqlservers:MSSQLSERVER:databases:master` (or Billing, …), each on a different server. An asset rule merges them, because it makes one asset per name.
   - 102 `repositories-<repo>-images-sha256:<digest>`, one per image build.
   - 63 Kubernetes objects (`namespace-default-pod-asr-container-6fdd57cfdc-nh66f`).
   - ~636 bare IDs: Azure GUIDs, AWS 16-hex IDs (likely target groups) and AWS UUIDv1 IDs (likely CloudFormation stacks).
2. **A resource under a machine, cluster or registry isn't put on that asset**, although its address says exactly where it is. SQL databases sit under their VM or Arc machine, pods under their AKS cluster, image digests under their registry.
3. **Asset and ignore rules refuse the Azure, AWS and GCP sources.** `asset_rules.checked` and `cleanup.checked` validate against the matching rules' `SOURCES = ("nessus", "pentest")` plus feed keys. So "azure isn't a source Compass reads", although `vulnerabilities_propose_asset_rules` proposes exactly those sources.

## Fix (general: no service, product or resource type named in code; ADR 0147 §9, ADR 0202)
1. **Sources.** Asset and ignore rules accept every source the company has (`company_sources()`), Azure, AWS and GCP included. What propose offers, preview and save accept.
2. **A child goes on its parent.** A cloud target whose identity starts with the identity of a resource already on a technology asset, plus "/", lands on that asset, as `member_paths` works today. This is certain by identity (ADR 0202), so nothing is guessed. It covers SQL databases on a VM or Arc machine, Kubernetes objects on their cluster, anything under a VM, and image digests on their registry's asset where the registry is an asset. The finding names the child (e.g. "database master") as where on the asset it is.
3. **Labels with their parent.** For a resource type the reader doesn't name, the label carries its parent: "MPWXSQL01 · sqlservers:MSSQLSERVER:databases:master". The AWS label keeps the ARN's name part and spells out an unknown type ("CloudFormation stack moneypenny-…", "target group web-…"). Labels refresh on the next read.
4. **Unmatched and `vulnerabilities_list_unmatched` show each target's resource type and full address** (as a second line), so a person can tell what an ID-named target is.

## Done when
- After the next Azure and AWS reads on a test company, a SQL database finding on a VM that is a technology asset is on that asset, and two databases named master on two servers land on their own servers.
- A Kubernetes pod's finding lands on its cluster's asset.
- Unmatched shows "server · database" style names and each target's type and address.
- An asset rule or ignore rule with source Azure or AWS previews and saves.
- Matching for every other source is unchanged.

Not in scope (later, on the chain): an asset rule that names its asset from part of the target name (one image per repository). If the registry isn't an asset, the digests stay on Unmatched with readable labels.

Probably independent: no migration, and the API's shapes stay the same apart from added fields in the Unmatched response. If the added fields count as an API change, it joins the chain after COM-2745.