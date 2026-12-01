---
id: 01M8SW1MKT603THR6CJ0A8QZRF
created: 2026-12-01T22:36:44.538273Z
updated: 2026-12-01T22:36:46.828854Z
type: task
title: Previewing a large Collection feed can run Compass out of memory and restart it; a preview must never take the API down
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2357
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: backlog
---
**Independent** (no migration, no API change, unless moving the preview to the worker changes its response). Found 1 Dec ~22:35 in production while setting up the Aikido feeds.

## What happened
Three Aikido feeds into Vulnerabilities were previewed at the same moment (Polaris over MCP; the screen's Preview button does the same). Their reads are large: 33,181, 7,929 and 31,018 issues, with up to 100 MB per read. Two previews failed with a bad gateway error, and one production API pod was **OOMKilled** at its 1 GiB limit (exit 137, 22:35:21). The other pod kept Compass up. Each preview succeeded when run on its own, one at a time.

## Why it matters
A preview is a read that saves nothing, yet two at once can restart the API. Anyone using the screen at that moment gets an error, and it can happen any time two people (or one person and Polaris) preview a big feed. The scheduled feed runs happen in the worker, so they aren't affected.

## What should happen
- Previewing a feed never takes the API down, however large the feed and however many are previewed at once.
- A preview that's too big to hold says so ("This feed reads about 33,000 items; the preview shows the first …") rather than failing.
- The counts in a preview (items, mapped, new, updated, closed, unmatched) stay correct for the whole read.

## Technical (for the PR)
The preview reads the whole source and maps it inside the API process. Options: run the preview as a worker task and poll for its result, as the scheduled run does; stream and count rather than holding every item; cap previews per process. Check the screen's Preview button and `posture_preview_collection_feed` use the same path. Related: [[api-memory-glibc-arenas]] (the API's per-walk memory growth).

**Done when:** on staging, three previews of a feed reading 30,000+ items run at the same time without any API pod restarting (watch `kubectl get pods`); each preview returns its counts or says it was too large; and a test covers a preview larger than the in-process cap.