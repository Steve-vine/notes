---
id: 01M8WA5TGPPR8XXRDBTCQM9YSX
created: 2026-12-02T21:22:10.582025Z
updated: 2026-12-02T21:23:04.317275Z
type: task
title: 'Asset page layout (5 of 7): Technology asset — Relationships, Access and History tabs take the remaining cards, so nothing from today''s page is lost'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2378
sprint: s5b5ggc
blocked_by:
- 01M8WA5JWXR74879Y5CRGAZ176
assignee: steve
label:
- feature
priority: medium
task_status: backlog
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