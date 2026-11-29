---
id: 01M8MJFAXKHZRGAZ441VJCH77K
created: 2026-11-29T21:13:15.443621Z
updated: 2026-11-29T21:18:22.093857Z
type: task
title: 'A custom server check can''t read container environment variables: docker_containers'' env_variables is refused like process_envs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2295
sprint: srsrrbg
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Independent** (the question's checking only). Fix forward for COM-2253. Found in the pre-UAT pass on 29 Nov.

## What went wrong
On Automation ▸ Evidence Collection ▸ Server agent ▸ New custom check ▸ Write it yourself, the question is checked as you type:
- `SELECT pid, key, value FROM process_envs` is refused: "process_envs can bring back secrets: programs keep passwords and keys in their environment". Right.
- `SELECT name, env_variables FROM docker_containers` is **accepted** ("Its answers have the columns name, env_variables."). That column holds each container's environment, where passwords, API keys and connection strings usually live. A check saved with it would bring them back from every Docker host and keep them as "what was seen".

ADR 0191's call says a check that would bring back secret material is refused when it's drafted or saved; COM-2253's Built comment lists environment variables among what's refused.

## After the fix
- A question reading `docker_containers.env_variables` (directly, through `*`, or in a WHERE or join) is refused with a reason like the process_envs one: "env_variables can bring back secrets: containers keep passwords and keys in their environment".
- The other docker_containers columns stay readable (name, image, state, privileged, readonly_rootfs…), so "no container runs privileged" can still be written.
- While there: look over the allowed list for other columns of the same kind (an environment, a command line or a config blob that can carry a secret), and refuse them the same way, saying which.
- Polaris's drafts go through the same check, so it can't draft one either.

**Done when:** in CI, a question reading `docker_containers.env_variables` (named or through `*`) is refused with its reason, and one reading only other docker_containers columns is accepted. On staging, typing `SELECT name, env_variables FROM docker_containers` shows the refusal.

Screenshot: ~/compass-uat/133/COM-2253/env-variables-accepted.png