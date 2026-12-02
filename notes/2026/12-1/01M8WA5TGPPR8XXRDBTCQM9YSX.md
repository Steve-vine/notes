---
id: 01M8WA5TGPPR8XXRDBTCQM9YSX
created: 2026-12-02T21:22:10.582025Z
updated: 2026-12-02T23:58:37.675512Z
type: task
title: 'Asset page layout (5 of 7): Technology asset — Relationships, Access and History tabs take the remaining cards, so nothing from today''s page is lost'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2378
sprint: s5b5ggc
blocked_by:
- 01M8WA5JWXR74879Y5CRGAZ176
comments:
- id: 01M8WK48SMHP8RB6BCM883ZZ9D
  author: Steve Vine
  at: 2026-12-02T23:58:36.852341Z
  text: |-
    Merged: PR #2388 (3d84dfec9), 2 Dec 23:57. Screen only, no migration, no API change. Every card from the old technology asset page now has one home (checked against the COM-2374 survey).

    What people now see on a technology asset
    - Tabs in order: Overview, Software, Security, Relationships, Access, History.
    - Relationships: Data assets, Supports services, Continuity (or Recovery runbooks on their own), Dependencies in full (Depends on / Depended on by), Risks, AI impact assessment, Decisions, Incidents and In registers (those two only when there are some). Each keeps its Link / Add control for the same people; an empty card shows its empty line and Link. The count is how many things are linked (anything the reader can't see counts nothing).
    - Access: the Access card and Recertification (schedules and reviews), unchanged; the count is the people and accounts holding access (direct, nested and named).
    - History: Seen by (sources, Add a source, Take out of Inventory) above the audit trail. Someone who manages the register gets the tab for Seen by even without the audit trail; the audit trail is still only for people who can see activity.
    - Overview now holds only its own sections: Needs attention, Specification, Hosting and access, Runs on and supports, Notes, with Security health and Lifecycle beside them. The long single column is gone.
    - Needs attention's Add access / Add schedule open Access, Link runbook / Link service open Relationships, at the right card; "All relationships →" opens Relationships. Links straight to a tab work (?tab=relationships, ?tab=access, ?tab=history).

    For Steve
    - Dependencies and Data assets cards have no Link action here because they never had one (dependencies are set in Edit; a data asset is mapped from its own page). A shortcut on Dependencies would be a small follow-up.
    - "Critical but no risk assessment" is still not a Needs attention row: it needs an API change.
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Stacked on task 4.** Screen only. Design: https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m. After this task, every card on today's page has a home, and the long single column is gone.

## Relationships tab (count = linked items)
Each card keeps its Link / Add control and permissions:
- **Data assets** it holds (with their sensitivity)
- **Supports services**
- **Continuity** (when a BIA reaches it), or **Recovery runbooks** on its own
- **Dependencies** in full: Depends on / Depended on by
- **Risks**
- **AI impact assessment** (AI systems, as today)
- **Decisions**
- **Incidents** (with permission and when any)
- **In registers** (when any)

An empty card here shows its empty line and its Link action, because this is where you come to link things. The matching gap is also a TO DO row in Overview's Needs attention.

## Access tab (count = holders)
- **Access** (who holds it: direct, nested, named) and **Recertification** (schedules and reviews), as today, with the same permissions.

## History tab
- **Seen by**: its sources, Add a source and Take out of Inventory, as today.
- **Audit trail** (with `admin.view_activity`, as today).

## Done when
- In E2E Test Company, every card from today's page appears on exactly one tab, or in Overview (checked against the list in COM-2374's survey).
- Each Link / Add action works from its new place.
- Deep links to a tab work.