---
id: 01M8T3NRDCHH0RJ0CHZWSCTPNR
created: 2026-12-02T00:50:03.820785Z
updated: 2026-12-02T00:50:09.417233Z
type: task
title: 'Staging''s API sits at about 930 MB of its 1 GB limit after the Browser smoke: find what holds the memory before a busy moment restarts it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2359
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: backlog
---
**Independent**. Found 2 Dec 00:50 after deploying sprint 136 to staging (958a8994e). The deploy and Browser smoke were green and nothing had restarted, but `kubectl top` showed **compass-api at 928Mi of its 1Gi limit** just after the smoke's traffic (Beat 359Mi of 512Mi, fine). After sprint 85 the API idled at ~434Mi (COM-1284). Production's API was OOMKilled on 1 Dec previewing feeds (COM-2357, now moved to the worker), so the API has little headroom.

## What changes
- Measure the API's memory at idle and after the Browser smoke on staging. Find what grows (memory note api-memory-glibc-arenas: per-walk growth was malloc arenas; check MALLOC_ARENA_MAX and similar are still applied, and look for large per-request reads added since).
- Fix the cause, or raise the limit on staging and both presets with the measurement to justify it (memory note staging-overlay-pins-resources).

**Done when:** after a staging deploy and a Browser smoke, the API sits well under its limit (say below 75%), with the reason written in the PR.