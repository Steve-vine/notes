---
id: 01MA9PW67K4ZBA5TB5QVF3WA68
created: 2026-12-20T12:29:55.827226Z
updated: 2026-12-20T12:30:21.067811Z
type: task
title: Opening Polaris's suggested software rules no longer previews every proposal at once, so it can't run the API out of memory
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2650
sprint: szastez
assignee: steve
label:
- bug
priority: high
task_status: active
---
Found on production, 20 Dec 2026 12:24–12:27 UTC (0.54.0). Steve said "Compass just went very slow while I was opening the Vulnerability overview… I think the API restarted."

## What happened
- 12:24:26–12:24:40: the browser sent **8 software-rule previews in 14 seconds**, one for each of the 8 Polaris proposals waiting in Discovered ▸ Software ▸ Suggested rules. Each held a database connection for **~28 s**.
- While they ran, the Vulnerability overview's figures waited 6–15 s each (vulnerability-figures 11.5 s, inventory/figures 14.6 s, actions 13.5 s, checks 9.8 s).
- 12:25:06, 12:25:30, 12:26:50: the API containers were **killed for memory** (exit code 137, no failing liveness probe, no error logged). That was both pods, one of them twice, and it went into back-off. Compass was slow or unavailable for about 2½ minutes.
- Both pods were already at 850–990 MB of their 1 GB limit at rest. The previews took them over.

**Why (technical):** `SuggestSoftwareRules.tsx` `ProposedRule` calls `useSoftwareRulePreview(previewBodyOf(rule), null)` for every card on mount, so N proposals fire N concurrent `POST /inventory/software-rules/preview`. Each preview walks the company's discovered software (thousands of rows, devices included) and holds a session for the whole walk. Nothing limits how many run at once, on the client or the server.

## What people see after the fix
- Opening Suggested rules is quick. Each card shows what Polaris was shown (its count and examples) straight away. The fresh "what it would file now" loads one card at a time (or when the card is opened or kept), never all at once.
- A rule's preview, from this window or the Rules tab, never takes Compass down: the server runs at most a couple of previews at a time per company and queues the rest. An abandoned preview (window closed) is cancelled rather than finished.
- A preview takes seconds, not ~28 s, on production's ~2,000 discovered pieces. If a cheaper query can't get there, cap the examples it fetches and count the rest in the database.

## Done when
- [ ] On staging with ≥ 8 proposals waiting, opening Suggested rules sends at most 2 previews at once (network tab), and the API's memory stays flat (no restart).
- [ ] A preview against production-sized data (staging copy) answers in under 5 s, and its time and memory are measured before and after (in the PR).
- [ ] A test: 8 previews sent together are all answered, never more than the limit running at once.
- [ ] Polaris's own preview tool (`inventory_preview_software_rule`) goes through the same limit.

## Notes
- Production's API is still on 1 GB per pod. COM-2617's proposed production values (2 workers, memory 1.5Gi/3Gi) shipped in a release but haven't been applied: they wait on Steve's OK in devops.application.compass. That would have stopped today's kill too. This task is about the previews, not the sizing.
- **Don't start yet**: log-only session; Steve gives the word to build.