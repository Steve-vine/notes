---
id: 01M8S1QDEGWRAKY3SPY24EDER7
created: 2026-12-01T14:56:46.544119Z
updated: 2026-12-01T15:02:42.057552Z
type: task
title: A group picked in a Change access request keeps its name in the Joining and Leaving boxes, instead of turning into a long ID
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2345
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
---
**Independent** (screen only: no migration, no API change). Steve, 1 Dec, testing production.

## What happens
In Access Control, raise a **Change access** request for a person. In **Groups ▸ Joining**, search for and pick a group, e.g. **compass-script-manager** (a cloud security group Compass has read, name and all). The pill in the Joining box shows the group's long ID, not its name. Only some groups do it.

## Why only some
The box can name a picked group only if that group is in the latest search results or is one the person is already in. When you pick a group, the search changes and the results no longer include it. A group the person already belongs to, or one that happens to come back in the next results, keeps its name. Any other group shows its ID. People had the same problem in this form and it was fixed in COM-522: each person keeps the name they were found under. Groups never got the same fix.

## What people should see
- Every group picked in **Joining** or **Leaving** shows its name, with the same suffix it had in the list ("— grants directory roles", "— distribution list", "— Microsoft 365 group"), however the search changes afterwards, and for every person on the request.
- The same applies to a request opened from a group (that group already in the box) and to a request being amended: each group shows its name.
- A group that has since gone from the directory shows its last known name with "(gone)", never a bare ID.
- The warning "… grants Entra directory roles" names every directory-role group picked, not only the ones in the current search results. Today it can miss one that has dropped out of the results.

## Technical (for the PR)
`RaiseRequestModal.tsx` `MembershipChangeFields`: `groupOptions` is built only from `useDirectoryGroupSearch(groupQuery)` results. `withSeeded` falls back to `currentGroups` (the first person's groups), then to the ID. Remember each group's label when it is seen in a search, as `useSearchedPeople` / `withResolvedSelections` do for people, and resolve any remaining ID from the directory mirror. `privilegedPicked` should use the remembered groups too.

**Done when:** on staging, as E2E Admin A in E2E Test Company, in a Change access request for a person: picking a group they aren't in and that sorts late in the list (search for it by name), then searching for something else, leaves the pill showing the group's name; the same holds in Leaving, with two people on the request, and when amending a request; a directory-role group picked and then searched away still appears in the Access Admin warning; and a vitest covers a picked group that is no longer in the search results.