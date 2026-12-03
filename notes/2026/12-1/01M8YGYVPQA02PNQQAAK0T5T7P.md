---
id: 01M8YGYVPQA02PNQQAAK0T5T7P
created: 2026-12-03T17:59:11.319909Z
updated: 2026-12-03T17:59:46.538764Z
type: task
title: 'Self-service password reset out of hours: a person starts the face check themselves from the identity address, with no service desk call (phase 2 of ADR 0194)'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2427
blocked_by:
- 01M8YGY4YXRQPF7EW7NWTGFN12
assignee: steve
label: feature
priority: low
task_status: backlog
---
**Later phase, not in a sprint.** Steve, 3 Dec 2026: "Self-service would be a later addition". Builds on sprint 138 (COM-2418 to COM-2425). ADR 0194 §11 says this needs its own amendment before it's built, because it takes the service desk person out of the loop.

## The idea
- On the identity address, **Forgot your password?** The person enters their work email or employee ID and taps **Open Authenticator**. The same face check runs against the card belonging to that account. On a match, the person chooses a new password, exactly as in COM-2422.
- The same refusals apply (privileged accounts, no card, opted out). The page never says whether an account exists, has a card or is refused: it gives one neutral answer.
- The same record (COM-2423), with the route **Self-service**. The same emails to the person and their manager.

## To settle in the amendment
- Whether a person can switch self-service off for themselves.
- Limits per account and per address.
- Whether anything else must also be true (for example, a sign-in seen from a known device recently).
- Whether repeated Not matched results lock self-service for that account until the service desk clears it.

**Done when:** decided in an ADR 0194 amendment and broken into tasks.