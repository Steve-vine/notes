---
id: 01M8T3NRDCHH0RJ0CHZWSCTPNR
created: 2026-12-02T00:50:03.820785Z
updated: 2026-12-03T02:20:18.347772Z
type: task
title: 'Staging''s API sits at about 930 MB of its 1 GB limit after the Browser smoke: find what holds the memory before a busy moment restarts it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2359
sprint: s5b5ggc
comments:
- id: 01M8WN1GJM95KGV2M1C69B7K0V
  author: Steve Vine
  at: 2026-12-03T00:32:03.668653Z
  text: |-
    Merged: PR #2393 (6560f4046), 3 Dec 00:31. No migration; the API's published description is byte-identical.

    What was wrong (measured on staging, build staging-20261202-0304): not a leak and not growth per request, but what the API builds when it starts. Straight after a restart, with no request served, it already sat at 723 MB (67% of its 1 GiB). After the Browser smoke it was 991 MB (94%), reached early and then flat. Four Polaris vulnerabilities_list calls on 2 Dec tipped it over (OOMKilled 20:37).

    Cause and fix (Compass's own code; no limit changed):
    - Every one of the ~2,200 routes was built three times (area router, /api/v1, the app); two copies were never used. Routes are now built once, on first use, by FastAPI's own step, so behaviour is unchanged. A test fails if a new route module brings the three copies back.
    - The Anthropic and OpenAI libraries (~3,000 modules) now load only the first time they're needed (listing a provider's models in Admin), not in every API process.

    Measured locally: API at rest 724 → 483 MB; after serving every simple GET route three times, 15 at once, 791 → 585 MB; app load 26 s → 17 s.

    What people now see: nothing different on screen; the API starts with about a third less memory, so a busy moment is much less likely to restart it, and it's ready ~9 s sooner after a deploy. Polaris's provider settings still check a key and list models.

    Still to check (Done when): after tonight's staging deploy and Browser smoke, the API should read about 70% of its limit (estimate, not yet measured). I'll check with kubectl top after the smoke and add the figure here. If it reads above 75%, the fallback is a 1.5 GiB limit.

    Follow-ups worth their own tasks:
    - Polaris's vulnerabilities_list reads a company's whole register (6,169 entries for Test Company) and filters it in Python; filtering/paging on the server would remove the OOM risk entirely.
    - Generating /openapi.json once holds ~134 MB; worth knowing if production serves it publicly.
- id: 01M8WV7Q1B99F7FVHVB2Y3WXVB
  author: Steve Vine
  at: 2026-12-03T02:20:18.347588Z
  text: |-
    Measured on staging, 3 Dec 02:20 GMT, build 89428eb1b (staging-20261203-0148), after the full Browser smoke (42/42 passed) and with another session also testing on staging at the same time.

    | | Before (staging-20261202-0304) | Now |
    |---|---|---|
    | kubectl top after the smoke | 962Mi (94%) | 756Mi (74%) |
    | Memory in use (anon) | 991 MB | 779 MB |
    | Peak | 1013 MB | 836 MB (78%) |
    | Restarts | OOMKilled 2 Dec 20:37 | none |

    Done when ("below about 75% after a deploy and the Browser smoke"): met, but only just. The API settles at 74% and peaked at 78% during the smoke. That's about 210 MB more room than before, and enough that four Polaris vulnerability lists at once are much less likely to tip it over, but it isn't a large margin.

    Before the smoke, with the other session's testing already sending it traffic, it read 728Mi (70%). The agent's estimate of ~480 MB at rest was measured locally with no traffic, so the two aren't directly comparable.

    For Steve: if you want more headroom than this, the next steps are the server-side filtering of Polaris's vulnerability list (the 2 Dec trigger), or a 1.5 GiB limit on staging and both presets. I'd suggest the first as its own task.
assignee: steve
label:
- bug
priority: high
task_status: review
---
**Independent**. Found 2 Dec 00:50 after deploying sprint 136 to staging (958a8994e). The deploy and Browser smoke were green and nothing had restarted, but `kubectl top` showed **compass-api at 928Mi of its 1Gi limit** just after the smoke's traffic (Beat 359Mi of 512Mi, fine). After sprint 85 the API idled at ~434Mi (COM-1284). Production's API was OOMKilled on 1 Dec previewing feeds (COM-2357, now moved to the worker), so the API has little headroom.

## What changes
- Measure the API's memory at idle and after the Browser smoke on staging. Find what grows (memory note api-memory-glibc-arenas: per-walk growth was malloc arenas; check MALLOC_ARENA_MAX and similar are still applied, and look for large per-request reads added since).
- Fix the cause, or raise the limit on staging and both presets with the measurement to justify it (memory note staging-overlay-pins-resources).

**Done when:** after a staging deploy and a Browser smoke, the API sits well under its limit (say below 75%), with the reason written in the PR.