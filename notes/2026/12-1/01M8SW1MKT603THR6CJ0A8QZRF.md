---
id: 01M8SW1MKT603THR6CJ0A8QZRF
created: 2026-12-01T22:36:44.538273Z
updated: 2026-12-02T01:16:53.401522Z
type: task
title: Previewing a large Collection feed can run Compass out of memory and restart it; a preview must never take the API down
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2357
sprint: s5b5ggc
comments:
- id: 01M8T060SGKAPKBSV6ASH208T9
  author: Steve Vine
  at: 2026-12-01T23:49:02.384304Z
  text: |-
    Built and merged: PR #2364 (39b6d3dee on main). No migration. **Previewing a feed no longer runs inside the API: every preview runs on the worker**, so preview load can't restart an API pod.

    What people now see:
    - **Preview works as before**, but the panel says "Waiting for the worker to start the preview." and then "Reading the feed. A large one can take a few minutes." before the result appears.
    - **Up to 50,000 items**, a preview gives every count for the whole read: items, mapped, unmapped, new, updated and closed.
    - **Past 50,000**, it still maps and counts every item and gives reasons for any it couldn't map. It shows the first 10 records and leaves out new, updated and closed rather than give them for part of the read, saying so: "This feed reads N items, more than a preview works through (50,000)…".
    - A preview that fails says why. One still going after 15 minutes is stopped and says so.
    - **Polaris's preview tool** waits up to 40 seconds. If the preview isn't ready, it gets a preview id and asks again with it rather than starting another.
    - A preview still saves nothing.

    Decisions:
    - **Previews run on the worker's general lane** (1.5 GB, processes replaced after a big job), where feed runs already go. A preview can wait behind a long sync, and the screen shows it's waiting for up to 20 minutes. At most two previews or runs read at once; a third queues.
    - **Starting a preview returns an id at once**, and the page asks for the answer with it. A failure still answers 422 with the reason. An answer is never shown against a different feed than the one it was started for.
    - **The 50,000 cap** is set above the 33,000-item Aikido feed, so that feed gets full counts. The cap stops the expensive "what would the area do" step, not the read itself.
    - ADR 0147 has an Amended block; the approval rules are unchanged.
    - **For Steve to decide:** for a feed over 50,000 items, the approver won't have seen what the first run would add or close, yet that run isn't held. Holding it would be a small follow-on.

    How to check on staging after the deploy (staging's Test Company already has the Aikido feeds: "Issues in clouds" about 33,178, "Issues in containers", "Issues in code repositories" about 7,920):
    1. `KUBECONFIG=~/.kube/g5.yaml kubectl get pods -n compass -w`, and note RESTARTS on compass-api and compass-worker.
    2. Press Preview on all three feeds within a few seconds (three tabs, or ask Polaris).
    3. Each shows Waiting… then Reading…. "Issues in clouds" returns full counts, and the third queues behind the first two.
    4. No API pod restarts. The worker should not restart either. If it does, the fix is one preview per general-lane slot, not moving previews back into the API.
- id: 01M8T56W8SX65J62F6VZK6Z4KK
  author: Steve Vine
  at: 2026-12-02T01:16:53.401333Z
  text: |-
    Pre-UAT: **Passed** (staging 958a8994e, E2E Admin A; previews only, nothing saved).

    - I watched the compass-api and compass-worker pods (kubectl get pods -w) from before the test until after the results came back.
    - At 01:12:28–29 I pressed Preview on all three Aikido feeds in three browser tabs: Issues in clouds, Issues in code repositories, and Issues in containers.
    - Two showed "Reading the feed. A large one can take a few minutes." and the third "Waiting for the worker to start the preview." (queued behind the first two).
    - All three answered by 01:14, each with full counts:
      - clouds: 33,087 items read, 33,087 mapped
      - code repositories: 7,929 read, 7,929 mapped
      - containers: 31,024 read, 31,024 mapped, plus the would-be changes and the first records
    - **Restarts: none.** compass-api-6879c8544-zplcj and compass-worker-f64c685db-wvl44 stayed at 0 restarts, with no events in the watch.

    Two things for Steve's eye, neither caused by this task:
    - The API pod was using 928 MiB of its 1 GiB limit afterwards (the worker 2.1 GiB). The previews ran on the worker, so this looks like the API's usual memory creep (glibc arenas) after the session and smoke, but it's close to the limit.
    - The preview's summary line shows raw count names: "It would make 3390 open before, 22 unmatched, 22 parts, 14286 waiting for_parts." This wording has been the same since 11 Nov (it isn't from this change), but "open before" and "waiting for_parts" read badly.

    Screenshots: ~/compass-uat/sprint-136/COM-2357/
assignee: steve
label:
- bug
priority: high
task_status: review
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