---
id: 01M8K98BCVQBF465J83T68FFBP
created: 2026-11-29T09:12:54.939917Z
updated: 2026-11-30T16:46:13.271405Z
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
assignee: steve
label:
- feature
priority: high
task_status: todo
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