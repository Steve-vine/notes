---
id: 01M8T594K1GPTJWBM983SDB0BC
created: 2026-12-02T01:18:07.457446Z
updated: 2026-12-02T02:05:39.86678Z
type: task
title: A feed preview's summary reads in plain words ("22 unmatched, 14,286 waiting for parts"), not raw count names, and the Update/Discard prompt keeps its buttons together
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2361
sprint: s5b5ggc
comments:
- id: 01M8T800H8FQ4E2MK3YK5PR3RS
  author: Steve Vine
  at: 2026-12-02T02:05:34.12034Z
  text: |-
    Built and merged: PR #2372 (c504cbb69 on main). Screen only.

    What people now see:
    - A feed's **Preview summary** reads in words with thousands separators, e.g. "Through Acme: 17,698 items read, 17,698 mapped. It would make 3,390 already open, 22 on Unmatched, 22 parts read, 14,286 waiting for their part to be given a company." No internal name or underscore ever shows; a count with no words is left out rather than shown raw.
    - A held run's "It would make …" and each run's line in the feed's history use the same words.
    - On a technology asset's field, **Update** and **Discard** stay side by side, and a long reported value wraps above them.

    Wording choices, for Steve:
    - "22 unmatched" reads **"22 on Unmatched"**, to match the run history.
    - "waiting for their parts" reads **"waiting for their part to be given a company"**, following the Parts tab's own sentence. Steve's shorter wording is a one-line change if preferred.
    - New words for other counts: "already open", "parts read", "with a new value" (secrets), "rotations recorded".

    Tests: a backend test fails if any feed area returns a count with no words on screen, or the screen has words nothing returns; Vitest checks the list, the summary, and that the two buttons sit in one row that never wraps. Staging check after the redeploy.
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent** (screen only). Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec.

## What's there now
1. **Feed preview summary** (Integrations ▸ a feed ▸ Preview) reads raw count names, e.g. "It would make 3390 open before, 22 unmatched, 22 parts, 14286 waiting for_parts". It comes from `FeedPreview.tsx` turning internal keys into words with `k.replace('_', ' ')`, unchanged since 11 Nov.
2. **The Update/Discard prompt** (COM-2333/2335) on a technology asset's field: when the reported value is long, **Discard** wraps onto its own line under **Update**.

## What people see
1. Each count in the preview summary has a proper label and a thousands separator, e.g. "3,390 already open, 22 unmatched, 22 parts, 14,286 waiting for their parts". The words match the rest of the feed screens, and no internal key or underscore ever shows.
2. The prompt keeps **Update** and **Discard** side by side; a long reported value wraps above them instead.

**Done when:** vitests cover the summary's labels (every count key has one, so a new key without a label fails the test) and the prompt's layout. On staging, a feed preview reads in plain words and a long reported value keeps the two buttons together.