---
id: 01M9G5GA5YR6PWGFRA8039X38G
created: 2026-12-10T14:25:20.062035Z
updated: 2026-12-10T15:04:46.796412Z
type: task
title: 'Discovered: servers, VMs and Kubernetes clusters are proposed as their own technology asset; a cluster''s load balancer as part of that cluster'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2512
sprint: sb9n123
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Raised by Steve on production, 10 Dec.** The AKS cluster k8-mp-dev-uks-aiv2 (and earlier the agent's MPATLDC01) is proposed as "Part of one". Today the proposal is: holds data → its own technology asset; everything else → part of one (ADR 0099 §4, `core/discovery/review.py::proposal`). That's too blunt. A server, VM or cluster is a system in its own right, and Make asset already suggests kind System for them (`SYSTEM_KINDS`, COM-1125).

Steve decided: log it.

**Done when**
1. Discovered proposes **its own technology asset** for servers and VMs (AWS/Azure/GCP VMs and their groups/scale sets, directory servers, server-agent servers) and Kubernetes clusters (EKS, AKS, GKE). Data stores stay as they are.
2. A load balancer that a cluster created is proposed as **part of that cluster's technology asset**, naming it ("part of AST-n k8-…"), when the cluster is in Inventory. When it isn't, it is proposed as part of the cluster once that's added. Azure says this in the load balancer's own aks-managed-cluster-name tag; use what each cloud's discovery reader already records. This is discovery code, not Collection, so per-provider knowledge here is allowed. Other load balancers, networks and the rest stay "Part of one".
3. The new suggestions from COM-2492 still apply first: a resource that fits an existing asset (name/alias/serial/IP) offers "Attach to AST-n" ahead of the proposal. The proposal applies only when nothing fits.
4. The Discovered list's proposal filter and Polaris (inventory_list_discovered `proposal`) say the new proposal. Accept suggestions and any bulk "do what Compass proposes" follow it.
5. ADR 0099 §4 is amended (append-only amendment section): the rule, why (a server or cluster is something a person recognises and owns), and the cluster/load-balancer exception.
6. Tests: each kind group gets the right proposal; a cluster's load balancer names the cluster's asset; a resource with a suggestion still offers the suggestion first.

Independent (proposal is computed, not stored, so no migration), unless the proposal wording in the API response changes, which would put it on the chain.