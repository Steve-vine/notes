---
id: 01MAY0B03HN51N4696PXDN4YAN
created: 2026-12-28T09:40:06.89733Z
updated: 2026-12-28T09:40:14.803547Z
type: task
title: Give SentinelOne Agent (SFT-32) its support dates, so servers stop reading Not recorded because of it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2757
sprint: s027cqc
assignee: steve
label:
- chore
priority: medium
task_status: todo
---
**Why:** on production (28 Dec), most Windows servers reporting through the agent read support **Not recorded**, and the first reason given is the same on each: "SentinelOne Agent 26 (SFT-32) has no support dates recorded". Examples: MPATLDC01, MPWXDC01, MPWXHVHOST01, MPWXHVHOST02, MPWXLANSWEEPER, ELM and datadogmonitor. A server's support is the worst of everything installed on it, so one undated product holds all of them at Not recorded.

**What to do:** on Inventory ▸ Software ▸ SFT-32 (SentinelOne Agent), enter the end-of-support date for each release installed (26 now), from SentinelOne's agent support lifecycle in their customer portal. Each agent release is supported for a fixed period from its general availability. When a newer release replaces it, record that release's dates too.

**Note:** most of these servers' reasons also say "and N more". Other undated software may still hold some of them at Not recorded once SentinelOne is dated. The Out of support view on each server's Software tab shows what's left. Claude can list the remaining undated products across all servers on request.

**Done when:** SFT-32 shows support dates, and the servers whose only undated software was SentinelOne read In support or Extended support. Claude compares the support counts before and after (baseline 28 Dec: In support 28, Extended 30, Not recorded 41, Out of support 87).