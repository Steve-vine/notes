---
id: 01M8S1QDEGWRAKY3SPY24EDER7
created: 2026-12-01T14:56:46.544119Z
updated: 2026-12-01T23:33:20.778978Z
type: task
title: A group picked in Access keeps its name (Change access Joining and Leaving, a recertification schedule's Group), instead of turning into a long ID or a blank box
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2345
sprint: s5b5ggc
comments:
- id: 01M8SZ98Q0ZQPDHHNC5RY7F35J
  author: Steve Vine
  at: 2026-12-01T23:33:20.224112Z
  text: |-
    Built and merged: PR #2361 (4d77625d4 on main). Screen only.

    What people now see:
    - In a Change access request, a group picked in **Joining** or **Leaving** shows its name, with the suffix it had in the list ("— grants directory roles", "— distribution list", "— Microsoft 365 group"). This holds however the search changes afterwards and however many people are on the request.
    - **Leaving** has its own search, so any group can be taken away, not just the first 200 or whatever was last typed in Joining.
    - A request opened from a group, or one being amended, names every group it arrives with, even ones far down the list.
    - A group that has since gone from the directory shows its last known name with "(gone)", never a long ID or a blank box.
    - The Access Admin warning names every directory-role group picked, even after it's been searched away.
    - Editing an existing recertification schedule shows its group by name, even past the first 200, instead of a blank required box.

    Decisions:
    - A gone group reads just "<name> (gone)", without its kind suffix.
    - Leaving searches all groups, not only those the person is in.
    - Groups no search has turned up are looked up one at a time, so a big request makes a few small extra lookups.

    New vitests cover each case, and all of them fail on the old code. The staging steps come with the pre-UAT pass.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (screen only: no migration, no API change). Steve, 1 Dec, testing production. Widened the same day after a sweep of every pick box that fills from a search (see the end of this task).

## What happens
In Access Control, raise a **Change access** request for a person. In **Groups ▸ Joining**, search for and pick a group, e.g. **compass-script-manager** (a cloud security group Compass has read, name and all). The pill in the Joining box shows the group's long ID, not its name. Only some groups do it.

## Why only some
The box can name a picked group only if that group is in the latest search results or is one the first person is already in. When you pick a group, the search clears and the list goes back to the first 200 groups by name. Any picked group outside that list, and any group already picked when you type again, shows its ID. People had the same problem in this form and it was fixed in COM-522: each person keeps the name they were found under. Groups never got the same fix.

## The same gap elsewhere (one fix)
- **Leaving**, in the same request, has no search of its own. It offers whatever Joining's results are, so it can only offer the first 200 groups or whatever was last typed in Joining. A picked group shows its ID when Joining holds search text, or when the group is past the first 200, unless the first person is in it. It's always an ID for groups picked for a second or later person, and on a request opened from a group's member group to remove it.
- **Opened from a group** (Group ▸ Add member): that group, pre-filled in Joining, shows its ID if it's past the first 200, and again as soon as you type.
- **The warning "… grants Entra directory roles"** is worked out from the current search results, so it disappears once a picked directory-role group is searched away. The request still needs an Access Admin. The warning just stops saying so.
- **Access ▸ Recertification ▸ schedule ▸ Group:** editing an existing schedule whose group is past the first 200 groups by name shows a **blank** required box. The saved group is kept, but it looks unset.

## What people should see
- Every group picked in **Joining** or **Leaving** shows its name, with the same suffix it had in the list ("— grants directory roles", "— distribution list", "— Microsoft 365 group"), however the search changes afterwards, and for every person on the request.
- **Leaving** gets its own search, so any group can be picked, not just the first 200.
- A request opened from a group, a request being amended, and an existing recertification schedule all show each group by name.
- A group that has since gone from the directory shows its last known name with "(gone)", never a bare ID or a blank box.
- The Access Admin warning names every directory-role group picked, whatever is in the search box.

## Technical (for the PR)
`RaiseRequestModal.tsx` `MembershipChangeFields`: `groupOptions` is built only from `useDirectoryGroupSearch(groupQuery)` results, and `withSeeded` falls back to `currentGroups` (the first person's groups), then to the ID. That `{value: id, label: id}` fallback also defeats Mantine's own remembered label. Add a `useSearchedGroups()` beside `useSearchedPeople` in `access/pickerLabels.ts`, reading the `['directory-groups']` query cache. Use it with `withResolvedSelections`, resolve seeded/unknown IDs with `useDirectoryGroup`, and drop the ID fallback. Base `privilegedPicked` on the picked groups, not the results. Give Leaving its own search state. `RecertPage.tsx` around :658, the schedule Group Select: use the same resolver plus a fetch by ID for the saved group.

**Done when:** on staging, as E2E Admin A in E2E Test Company, in a Change access request for a person: picking a group they aren't in and that sorts late in the list (search for it by name), then searching for something else, leaves the pill showing the group's name; the same holds in Leaving (which finds any group by its own search), with two people on the request, when amending a request, and when opened from a group; a directory-role group picked and then searched away still appears in the Access Admin warning; an existing recertification schedule for a late-sorting group opens with the group named; and vitests cover a picked group no longer in the search results, and the Recert edit case.