---
id: 01M8T594K1GPTJWBM983SDB0BC
created: 2026-12-02T01:18:07.457446Z
updated: 2026-12-02T01:18:15.080553Z
type: task
title: A feed preview's summary reads in plain words ("22 unmatched, 14,286 waiting for parts"), not raw count names, and the Update/Discard prompt keeps its buttons together
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2361
sprint: s5b5ggc
assignee: steve
label:
- improvement
priority: low
task_status: active
---
**Independent** (screen only). Found in sprint 136's pre-UAT on staging (958a8994e), 2 Dec.

## What's there now
1. **Feed preview summary** (Integrations ▸ a feed ▸ Preview) reads raw count names, e.g. "It would make 3390 open before, 22 unmatched, 22 parts, 14286 waiting for_parts". It comes from `FeedPreview.tsx` turning internal keys into words with `k.replace('_', ' ')`, unchanged since 11 Nov.
2. **The Update/Discard prompt** (COM-2333/2335) on a technology asset's field: when the reported value is long, **Discard** wraps onto its own line under **Update**.

## What people see
1. Each count in the preview summary has a proper label and a thousands separator, e.g. "3,390 already open, 22 unmatched, 22 parts, 14,286 waiting for their parts". The words match the rest of the feed screens, and no internal key or underscore ever shows.
2. The prompt keeps **Update** and **Discard** side by side; a long reported value wraps above them instead.

**Done when:** vitests cover the summary's labels (every count key has one, so a new key without a label fails the test) and the prompt's layout. On staging, a feed preview reads in plain words and a long reported value keeps the two buttons together.