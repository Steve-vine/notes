---
id: 01M8S2CANWYMK6EP66TNE4KH9E
created: 2026-12-01T15:08:11.836744Z
updated: 2026-12-02T02:19:11.547076Z
type: task
title: In a Change access request, directory roles being made eligible or taken away keep their names while you search for another role, and the roles a person holds stay on offer to take away
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2346
sprint: s5b5ggc
comments:
- id: 01M8SZ9CY2928WPP3QE1PGKJ9H
  author: Steve Vine
  at: 2026-12-01T23:33:24.546663Z
  text: |-
    Built and merged: PR #2363 (bdbf6b6b2 on main). Screen only; built straight after COM-2345 in the same pass.

    What people now see in a Change access request's Directory roles:
    - Every role added under **Make eligible for** stays named ("<role> — eligible until …") whatever is typed in the search box, including straight after choosing a role and before pressing **Add**.
    - A role chosen under **Take away** stays named ("Take away <role> (active)") while you search for another.
    - **Take away** always offers every role assigned straight to the person, whatever is typed in Make eligible for. Roles held through a group are still not offered there, because they go with the group.

    Notes:
    - If the full role list hasn't loaded yet, a role can show its ID for a moment.
    - The recertification schedule's **Directory role** box may have the same kind of gap. It wasn't in this task and was left alone; worth a look in a later sweep.
    - A new vitest covers both cases and fails on the old code. The staging steps come with the pre-UAT pass.
- id: 01M8T8RYSVRCBRBMJFQAW8KSDX
  author: Steve Vine
  at: 2026-12-02T02:19:11.546786Z
  text: |-
    Pre-UAT: **Passed.** Staging 958a8994e, as E2E Admin A in E2E Test Company. Change access for A Marchant, who holds four roles directly (Compliance Administrator, Compliance Data Administrator, Fabric Administrator, Reports Reader). The form was **cancelled, not submitted**.

    What I did and saw:
    1. Under Make eligible for I chose **Security Reader** and pressed Add. The line reads "Security Reader — eligible until 2 Jun 2027". I then typed "Global", and later "Exchange", and it stayed named.
    2. Under Take away I chose **Reports Reader**. The line reads "Take away Reports Reader (active)".
    3. I chose **Exchange Administrator** in Make eligible for without pressing Add, so the box held its name as the search. Both lines above stayed named, and Take away still offered the other three roles the person holds (Compliance Administrator, Compliance Data Administrator, Fabric Administrator). With nothing chosen, Take away offered all four.

    Screenshots: ~/compass-uat/sprint-136/COM-2346/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only). Steve, 1 Dec, testing production. Found by the pick-box sweep that followed COM-2345, from reading the code. Not yet seen on screen.

## What happens
Raise a **Change access** request for a person and go to **Directory roles**.
- Add a role under **Make eligible for**, then start typing another role. The line for the role already added ("<role> — eligible until …") shows a long ID instead of the role's name. This also happens straight after choosing a role and before pressing **Add**, because the box then holds that role's name as its search.
- Roles chosen under **Take away** read "Take away <ID> (active)" in the same way.
- While anything is typed in Make eligible for, the **Take away** list loses every role the person holds that doesn't match what's typed.

## What people should see
- Every role added or taken away is named, whatever is typed in the search box.
- **Take away** always offers every role assigned straight to the person (those held through a group still go with the group).

## Technical (for the PR)
`access/RoleChangeFields.tsx`: `nameOf()` and `heldRoleIds()` look only at `useDirectoryRoles(query)`, the current search results, and fall back to the ID. Name roles and build the Take away options from the unfiltered role list (`useDirectoryRoles('')`, as `useDirectoryRoleIdsByName` already does), and keep the search results only for the Make eligible for options.

**Done when:** on staging, as E2E Admin A in E2E Test Company, in a Change access request for a person holding a directory role: adding a role and then typing another leaves the first named; choosing a role to take away and then typing in Make eligible for leaves it named, and the person's other roles still offered; and a vitest covers both.