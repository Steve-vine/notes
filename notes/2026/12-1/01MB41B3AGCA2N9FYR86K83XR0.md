---
id: 01MB41B3AGCA2N9FYR86K83XR0
created: 2026-12-30T17:53:05.360474Z
updated: 2026-12-30T18:37:19.669348Z
type: task
title: 'Access pages load in seconds: Access requests, directory groups, business roles and coverage'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2771
sprint: st5307n
assignee: steve
label:
- bug
priority: medium
task_status: active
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