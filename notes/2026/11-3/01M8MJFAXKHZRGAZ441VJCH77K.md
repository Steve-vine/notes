---
id: 01M8MJFAXKHZRGAZ441VJCH77K
created: 2026-11-29T21:13:15.443621Z
updated: 2026-11-29T21:45:13.787759Z
type: task
title: 'A custom server check can''t read container environment variables: docker_containers'' env_variables is refused like process_envs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2295
sprint: srsrrbg
comments:
- id: 01M8MM9S82W1K4FY4C8RPNKTJV
  author: Steve Vine
  at: 2026-11-29T21:45:10.658564Z
  text: |-
    Built: PR #2304, merged to main (goes to staging with the next deploy).

    What people now see:
    - Writing a custom server check, `SELECT name, env_variables FROM docker_containers` is refused as you type: "docker_containers.env_variables can bring back secrets: containers keep passwords and keys in their environment". It's refused however the column is reached: named, through *, in a WHERE, a join or a nested read.
    - The container's other columns (name, image, state, privileged, readonly_rootfs…) stay readable, so "no container runs privileged" can still be written.
    - While there, I looked through every table a check may read and refused the other columns of the same kind, each saying why:
      - environments: the Windows default environment's values, and an LXD instance's settings (which hold its environment);
      - command lines, where passwords are often passed: running programs', container programs', a container's command, crontab entries, startup items' arguments, scheduled tasks' actions, crash reports' command lines and WMI command-line consumers;
      - WMI script consumers' script text.
      Each table stays readable apart from that column, so a check can still look for a program by name.
    - Refused columns are no longer listed beside the question, or offered to Polaris. Polaris's drafts, trials and the checks sent to servers all go through the same check, so none of them can read these columns.

    Tests: the refusal of a container's environment every way it can be read, the other container columns accepted, every refused column refused with its reason and not offered while its table still is, and a program still checkable by name. The custom check, trial, run, Polaris and misconfiguration tests and the whole unit suite pass.

    For Steve on staging: type `SELECT name, env_variables FROM docker_containers` in Write it yourself and see the refusal; `SELECT name, privileged FROM docker_containers` is accepted.
assignee: steve
label:
- bug
priority: high
task_status: review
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