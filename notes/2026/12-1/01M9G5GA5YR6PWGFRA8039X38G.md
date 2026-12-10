---
id: 01M9G5GA5YR6PWGFRA8039X38G
created: 2026-12-10T14:25:20.062035Z
updated: 2026-12-10T16:25:06.487347Z
type: task
title: 'Discovered: servers, VMs and Kubernetes clusters are proposed as their own technology asset; a cluster''s load balancer as part of that cluster'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2512
sprint: sb9n123
comments:
- id: 01M9GCBJRBFAW50800S6D0Y0KC
  author: Steve Vine
  at: 2026-12-10T16:25:05.035618Z
  text: |-
    Pre-UAT on staging 2d51ac475 (merged as #2504), E2E Test Company, E2E Admin A, 10 Dec 16:18 GMT. The server proposal PASSED; the cluster load balancer path COULDN'T CHECK (E2E Test Company has no cloud clusters or load balancers on staging).

    1. Servers, VMs and clusters proposed as their own asset. E2E Test Company's only servers are its three agent servers (mpwxautomate, srv-rig-rocky, srv-rig-ubuntu). I left them in Inventory: detaching one would disturb its 45 open vulnerabilities and other sessions' testing. Instead I read Discovered's list as the screen does. All three now say "Its own technology asset — It's a server, so Compass proposes a technology asset of its own." The two waiting CRM accounts still say "Part of one — It does not hold data, so Compass proposes it as part of a technology asset." Data stores are unchanged. Every kind (directory and agent servers; EC2, Azure and GCP VMs and their groups and scale sets; EKS, AKS and GKE clusters) is covered by tests against a real database.
    2. A cluster's load balancer. COULDN'T CHECK on staging, since there's no AKS or EKS data here. Covered by tests:
       - an AKS load balancer tagged with its cluster suggests "Attach to AST-n …, its Kubernetes cluster … made it", and Accept suggestions attaches it;
       - an EKS ELB tagged kubernetes.io/cluster/<name> does the same;
       - while the cluster isn't in Inventory, the proposal reads "…so Compass proposes it as part of that cluster's technology asset once the cluster is added".
       Steve, after a release: Moneypenny's AKS load balancers (usually named "kubernetes", in the MC_… resource group) should show their cluster's asset as the first suggestion once that cluster is in Inventory.
    3. COM-2492 first: what the load balancer itself fits by name, alias, serial number or IP comes before its cluster (test).
    4. The list's "Compass proposes" sort puts servers, VMs and clusters with the data stores. Polaris's list of discovered resources gives the same proposal and sentence. Accept suggestions follows the cluster suggestion.
    5. ADR 0099 has an amendment for §4, added to the end.
    6. Tests: test_discovered_proposals.py (4 new), with the AWS, Azure and GCP discovery tests updated. 91 discovery tests passed.

    The detail window now gives the reason in Compass's words (screenshot: ~/compass-uat/sb9n123/COM-2512/waiting-detail.png).
assignee: steve
label:
- improvement
priority: medium
task_status: review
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