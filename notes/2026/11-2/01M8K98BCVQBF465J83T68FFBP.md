---
id: 01M8K98BCVQBF465J83T68FFBP
created: 2026-11-29T09:12:54.939917Z
updated: 2026-12-01T20:27:16.661421Z
type: task
title: 'PowerShell and Python scripts in production: production''s cluster enforces network rules, the script-runner image is public, and the runner is switched on'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2256
sprint: stm49ky
comments:
- id: 01M8PNE7D83C934QM5GKE99R93
  author: Steve Vine
  at: 2026-11-30T16:43:33.672329Z
  text: 'v0.30.0 released 30 Nov from 10369550b (run 46459431604). It carries the script runner, so step 2 can be done now: the compass/generator package was created private (anonymous pull refused, 403). Steve makes it public at https://github.com/orgs/RootCause-IT/packages/container/compass%2Fgenerator/settings (Change visibility ▸ Public). Steps 1 and 3 (production''s cluster enforcing network rules, then switching the runner on) are still to do; the runner is off by default, so production on 0.30.0 runs without it.'
- id: 01M8PNK38Q8WZNYHW58D976YMS
  author: Steve Vine
  at: 2026-11-30T16:46:13.270902Z
  text: 'Step 2 done (30 Nov): Steve made compass/generator public; anonymous pull of generator 0.30.0 now 200, alongside backend, frontend, converter and chart. Still to do: step 1 (production''s cluster enforces network rules) and step 3 (switch the runner on in production''s settings), then the Done-when check.'
- id: 01M8PRCWYNE5CGK1DG45JPSWYG
  author: Steve Vine
  at: 2026-11-30T17:35:15.925267Z
  text: |-
    Step 1 investigated, nothing changed (30 Nov, read-only against env-production-uk-pri over Twingate):
    - Production's VPC CNI add-on v1.21.1-eksbuild.7, config only prefix delegation: network rules are NOT enforced today. The node agent (aws-eks-nodeagent) is already in aws-node, idle; NETWORK_POLICY_ENFORCING_MODE=standard; ENABLE_POD_ENI=false.
    - Network rules in the cluster: exactly one, compass-prod/compass-converter (Compass's own). No ApplicationNetworkPolicy, ClusterNetworkPolicy or PolicyEndpoint objects. Converter pod ready, 0 restarts, image 0.29.0.
    - Neither devops.infrastructure.aws nor devops.library.crossplane declares any NetworkPolicy.

    Proposed change (shown to Steve, not applied):
    1. devops.library.crossplane apis/eks/ekscluster-comp-v2.yaml: an opt-in `enableNetworkPolicy` per cluster that adds "enableNetworkPolicy":"true" to the vpc-cni addon's configurationValues (prefix-delegation env unchanged); changelog entry. Repo flow: feature branch from staging → staging → main; sandbox → staging → production.
    2. devops.infrastructure.aws env/production/build-pri/env-production-xr.yaml: `enableNetworkPolicy: true` under cluster-envproductionukpri only (not the US cluster). Staged for Steve to commit (that clone already has his staged COM-2157 + 0.26.0 edits; keep separate).
    Effect: only the converter's rule starts being enforced (worker → converter only, converter reaches nothing), as on staging. Kubelet probes: in standard mode a pod accepts traffic from its own node, so the converter's /healthz probes should pass; watch its restart count after enabling. Then the deny-all test pod (Done when).
- id: 01M8PS4XTB449ZM0DEH5ZNWFAX
  author: Steve Vine
  at: 2026-11-30T17:48:23.243636Z
  text: |-
    Step 1 progress (30 Nov):
    - devops.library.crossplane PR #73 merged to staging (9ba1a5cb0): ekscluster-comp-v2 gains opt-in `enableNetworkPolicy`; off renders the same vpc-cni config as before (all three templates parsed; block rendered both ways). Changelog under Unreleased.
    - devops.infrastructure.aws 066bc8c (Steve): `enableNetworkPolicy: true` on cluster-envstaginguk only. Argo env-staging synced → XR/XEksCluster flag true on composition revision 5 → Addon configurationValues gained "enableNetworkPolicy":"true" → AWS ACTIVE 17:45. aws-node 7/7 rolled (node agent --enable-network-policy=true), no restarts, no unhealthy pods anywhere in the cluster. US staging cluster unchanged.
    - Test on staging UK (namespace np-test-com2256, deleted after): no rule → client reached server, internet, DNS. Deny-all rule → all three blocked. The server's HTTP readiness/liveness probes kept passing under the rule (ready, 0 restarts, no Unhealthy events) — the converter's case. Rule removed → all reachable again.

    Production: edit ready, uncommitted, in ~/code/devops.infrastructure.aws-np on branch com-2256-network-policy-production (`enableNetworkPolicy: true` under cluster-envproductionukpri only). Needs the template's staging → main release in devops.library.crossplane first (a CAB step; main..staging holds only #73), then Steve commits the edit; then watch the converter (restarts) and run the deny-all test there.
- id: 01M8PXS6C8146MXW1VFP9X7GYR
  author: Steve Vine
  at: 2026-11-30T19:09:21.67259Z
  text: |-
    Staging UK EKS check at 19:08, about 1h20 after enforcement went on: healthy. Add-on ACTIVE with enforcement; aws-node 8/8 ready, 0 restarts (a node was replaced at 18:47 by normal churn, and the new node's agent came up cleanly). Every pod Running/Completed; no container restarts since the change.
    One blip: at 18:50 an openanswer cron pod (processexecute) got "failed to setup network policy" from aws-cni while its network was being set up. Kubelet retried 12 s later, the pod started and the job completed. That was the only FailedCreatePodSandBox in the past hour of events, against dozens of cron pods every 2–5 min. The node had been up 15 min, so it wasn't a node still starting. The agent logs to a file on the node, so the cause wasn't read. Watch for repeats on staging before production; the impact is a pod starting about 12 s late, retried automatically.
- id: 01M8SGF3PFYZ510HAYT1PMWBAQ
  author: Steve Vine
  at: 2026-12-01T19:14:23.055778Z
  text: |-
    Step 1 DONE in production (approved change, 1 Dec):
    - Staging UK one day on: healthy. Add-on active with enforcement, aws-node 8/8 with 0 restarts, every pod running. The 01:18 openanswer cronemailqueue failure was openanswer's own service not answering (7 attempts over 6 min, during its overnight redeploys), not the network setup. Six controllers restarted together at 09:01, which points at the control plane, not networking.
    - devops.library.crossplane PR #74 staging → main merged (1437fb898); production's management cluster took composition revision 6, and the add-ons were unchanged until the switch.
    - devops.infrastructure.aws 3da35e4 (Steve): `enableNetworkPolicy: true` on cluster-envproductionukpri only. Applied 19:05; the US cluster is unchanged.
    - aws-node 9/9 restarted 19:04:54–19:05:29, all ready, 0 restarts; node agent --enable-network-policy=true. No pod restarts, nothing unhealthy (one expected readiness warning from an aws-node pod being replaced).
    - Test in production (namespace np-test-com2256, deleted after): no rule → pod, internet and DNS reachable. Deny-all → all three blocked, and the target's probes kept passing (ready, 0 restarts, no warnings). Rule removed → all reachable again.
    - Converter's own rule now enforced (PolicyEndpoint compass-prod/compass-converter): worker → converter /healthz 200; api → converter blocked; converter ready, 0 restarts.
    Next: step 3, switch the script runner on in production's settings (scriptRunner.enabled in devops.application.compass envs/prod-uk-compass-app.yaml; Steve commits), then the Done-when check.
- id: 01M8SHM9BSSZKM010XQKAJ6EXM
  author: Steve Vine
  at: 2026-12-01T19:34:41.272967Z
  text: |-
    Steps 3 and 4 DONE (1 Dec):
    - Step 3: devops.application.compass 11e73ca (Steve), `scriptRunner.enabled: true` in envs/prod-uk-compass-app.yaml. Argo synced healthy 19:27. Added: NetworkPolicy compass-script-runner-sealed (no ingress, no egress, runner pods only), Role and RoleBinding compass-script-runner bound to compass-worker (pods create/get/delete, pods/log get, secrets create/delete only, get on that one policy). Worker restarted with SCRIPT_RUNNER=kubernetes and image ghcr.io/rootcause-it/compass/generator:0.32.0; API restarted; nothing else touched. can-i: worker create pods yes, list secrets no.
    - Done-when, tried by Steve in production with two Polaris-drafted Python scripts:
      - Seal test (DNS lookup + HTTPS to example.com, nothing caught): REFUSED, failed at line 6 with "gaierror: [Errno -3] Temporary failure in name resolution. Nothing was sent". Direct-by-address egress is covered by today's production deny-all test (pod/internet/DNS all blocked).
      - Runner test (input Name → Greeting + Letters): succeeded with its values.
      - System status "Script runner (PowerShell and Python)": not read back yet; Steve to glance at Admin ▸ System status.
    - Both test scripts to be deleted by Steve.
    PowerShell and Python scripts now run in production. Linux server and Web/API scripts can be set up there, each with an action integration and its address approved under Internal addresses where internal.
- id: 01M8SJDPAD103X7R5H1Z4DAC3E
  author: Steve Vine
  at: 2026-12-01T19:48:33.741064Z
  text: 'Both COM-2256 test scripts retired by Steve (1 Dec). Scripts can''t be deleted by design: a retired script is kept with its versions and runs, and nothing can run it. Only the System status read-back is left to confirm.'
- id: 01M8SJFEDYTJQS54AZMNZ5WAKF
  author: Steve Vine
  at: 2026-12-01T19:49:31.197927Z
  text: 'System status in production shows "Script runner (PowerShell and Python)" as working (Steve, 1 Dec). Every part of Done-when is met: the internet-reaching Try it was refused, the normal one handed back its values, and System status shows the runner working.'
- id: 01M8SKN09JZZ9Y37SGM4KQJEHX
  author: Steve Vine
  at: 2026-12-01T20:10:01.906145Z
  text: 'US follow-on (change amended for US, 1 Dec): US staging done. devops.infrastructure.aws 5f9b89a (Steve) set `enableNetworkPolicy: true` on cluster-envstagingus. The add-on was ACTIVE with enforcement at 20:01:45 (us-east-1). aws-node 5/5 restarted 20:01:14–20:01:31, all ready, 0 restarts; every pod running; no restarts or warnings. The cluster has no network policies of its own, so nothing else started being enforced. Deny-all test (namespace deleted after): reachable before, then blocked (pod, internet, DNS), with the target''s probes passing (ready, 0 restarts, no warnings), then reachable again. US production (cluster-envproductionuspri, us-east-1, 10 nodes, no network policies) follows in a day, same two lines, Steve pushes from his laptop.'
- id: 01M8SMMJSNZY28VKV8SEXTQ3Z7
  author: Steve Vine
  at: 2026-12-01T20:27:16.661101Z
  text: |-
    US production done (change amended for US, 1 Dec). All four EKS clusters now enforce NetworkPolicies.
    - US staging re-checked at 20:11 (10 min after its switch, Steve chose to go on): add-on ACTIVE with enforcement, aws-node 5/5, 0 restarts, every pod running, no warnings.
    - US production pre-check: healthy outside openanswer. openanswer itself has been broken for 10 days, unrelated to this change: openanswer-app-68dff74c45 can't pull its image (ImagePullBackOff, one pod at 2,838 restarts, 502 start-up probes); its HPA openanswer-api-hpa points at a rollout openanswer-api-app that doesn't exist; and node ip-172-22-109-52 can't be drained because openanswer's PDB blocks evicting its broken pod. Together about 560k warnings. Steve went ahead.
    - devops.infrastructure.aws a60917e (Steve): `enableNetworkPolicy: true` on cluster-envproductionuspri. The add-on was ACTIVE with enforcement at 20:17:49 (us-east-1). aws-node 10/10 restarted about 20:17:04–20:17:39, all ready, 0 restarts. Since then, outside openanswer, only the existing drain failure and one readiness warning from a replaced aws-node pod.
    - Deny-all test (namespace deleted after): reachable before, then blocked (pod, internet, DNS), with the target's probes passing (ready, 0 restarts, no warnings), then reachable again.
    openanswer's owners should be told about its 10-day outage and the blocked node drain.
assignee: steve
label:
- feature
priority: high
task_status: done
---
**Independent** (no migration, no API change). From sprint 132 (COM-2230, ADR 0189). Production follows a release; nothing here is released or deployed until Steve says so.

## Why
PowerShell and Python scripts run sealed off in a pod of their own, with no network. The seal depends on the cluster enforcing network rules, and the runner is switched off in production until it does. SQL scripts don't need it, and work in production already.

## What changes
1. **Production's cluster enforces network rules.** On EKS that's the VPC CNI's network policy agent, switched on through the cluster's Crossplane configuration. Check it by applying a deny-all rule to a test pod and confirming it can reach nothing.
2. **The script-runner image is public.** The first release carrying it creates `compass/generator` on GitHub's package registry as private. Steve makes it public (Packages ▸ compass/generator ▸ Package settings ▸ Change visibility ▸ Public), as he did for the converter.
3. **The runner is switched on in production's settings** (the chart's `scriptRunner.enabled`, through Argo CD), with the deploy role able to create the runner's Role and RoleBinding.
4. **System status** in production shows "Script runner (PowerShell and Python)" as working after a first Try it.

**Done when:** in production, a Try it of a Python script that tries to reach the internet is refused, a normal one hands back its values, and System status shows the runner as working.