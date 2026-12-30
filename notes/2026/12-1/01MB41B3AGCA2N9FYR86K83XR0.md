---
id: 01MB41B3AGCA2N9FYR86K83XR0
created: 2026-12-30T17:53:05.360474Z
updated: 2026-12-30T20:20:09.928632Z
type: task
title: 'Access pages load in seconds: Access requests, directory groups, business roles and coverage'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2771
sprint: st5307n
comments:
- id: 01MB46JPM5KJNZM82F645J8TE3
  author: Steve Vine
  at: 2026-12-30T19:24:37.381092Z
  text: |-
    Built and merged (PR #2751). Not released.

    **How often it refreshes:** the Requests page refreshes every 15 seconds, and each refresh worked everything out again, asking the database about 13 questions for every request listed. The 15-second refresh stays; each one is now cheap.

    **Fixed:** Access requests and the coverage suggestions now look up everything a list names once, for the whole list.

    **Measured on a copy of staging's data, one load each**

    | Page | Before | After |
    | --- | --- | --- |
    | Access requests, 323 requests | 2.1 to 2.5 s (4,193 queries) | 0.13 s (40 queries) |
    | Access requests, 969 requests (production has 914) | not measured | 0.7 s; 0.3 s with the COM-2767 change |
    | Coverage suggestions | 1.3 s (182 queries) | 0.7 s (18 queries); 0.4 s with the COM-2767 change |

    **No change made:** Directory groups, business roles, a role's holders and shared mailboxes each took 0.03 s here and already look things up in one go. Staging's test companies have few roles and holders, so this says little about production's size. Their slow loads on production fit the database disk (see COM-2767), but that is not proven.

    **Not measured:** membership rules for a role. I read the code but did not time it.

    **Nothing shown changes:** responses before and after are identical. A new test checks that each request in the list reads exactly as it does on its own page, and that a longer list asks no more questions.

    Check the times on production after release, which waits for the COM-2768 watch to end (about 15:30 on 1 January).
- id: 01MB49RD28T27QJD5W7PH4JE35
  author: Steve Vine
  at: 2026-12-30T20:20:09.928376Z
  text: |-
    Claude's pre-UAT on staging (ae9938eac, 30 Dec): **Passed**. Signed in as E2E Admin A, E2E Test Company.

    Access Control ▸ Requests lists its 324 requests. It refreshed by itself after 15 seconds, and each load took 0.12 s. Coverage suggestions answered in 0.6 s. Directory groups, business roles, a role's holders and shared mailboxes each answered in under 0.05 s.

    Membership rules for a role, not timed before: 0.02 s, but the test role has no rules, so this says little.

    Check the times on production after release. Screenshot: ~/compass-uat/sprint-146/COM-2771/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
## Why

Besides the Inventory, Actions and Containers pages (COM-2767), several Access pages are slow on production. Access requests is the clearest: while someone has it open, each refresh holds a database connection for about 9 seconds (23 times in 20 minutes on 30 Dec, up to 18 s). Every slow request also ties up one of production's two API processes, so it slows everyone else too.

Slowest requests per page (production API's "held a database connection for a long time" warnings, 30 Dec 15:00–17:30):

| Page (request) | Seen |
|---|---|
| Access requests (`/api/v1/access-requests`) | ~9 s on every refresh, up to 18 s |
| Directory groups (`/api/v1/directory/groups`) | 6–20 s |
| Business roles (`/api/v1/business-roles`, and a role's holders) | 7–9 s |
| Coverage (`/api/v1/coverage-proposals`) | 60 s, one gateway timeout at 15:54 |
| Membership rules for a role, shared mailboxes | 6–7 s |

## What changes for people

The Access requests, Groups, Business roles and Coverage pages open in a couple of seconds. The Access requests page refreshing in the background no longer slows anything else.

## Done when

- For each request above, the cause is found and named: the query or queries, the count per request, measured at production's size (~1,000+ people, the directory's groups and roles).
- Each is fixed, measured before and after:
  - each answers in under 2 s at production size, the coverage proposals in under 5 s;
  - Access requests' refresh in under 1 s, or refreshes less often if that's the right fix (say which).
- Nothing a page shows changes; tests compare.
- After release: no "held a database connection for a long time" warning over 5 s on these paths for 48 h, and no gateway timeouts.

## Scope (implementation)

- **Independent** unless an index migration is needed (then it joins the chain; say so).
- Start from Datadog: kube_namespace:compass-prod, kube_container_name:api, attributes @path / @held_seconds.
- Check how often the Access requests page refreshes itself, and whether each refresh recomputes everything.
- Related: COM-2767 (the same kind of problem on the Inventory, Actions and Containers pages). The two can be built together if they share a cause.