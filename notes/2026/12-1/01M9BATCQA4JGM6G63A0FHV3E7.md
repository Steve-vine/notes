---
id: 01M9BATCQA4JGM6G63A0FHV3E7
created: 2026-12-08T17:22:01.0661Z
updated: 2026-12-08T23:35:45.255602Z
type: task
title: 'Secrets register: a long-lived secret''s Age reads "25 d  Long-lived" on one line, not the number stacked over the "d"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2473
sprint: sb9n123
comments:
- id: 01M9BTFXRWYNBN4NJ0G54KEA94
  author: Steve Vine
  at: 2026-12-08T21:55:55.292635Z
  text: 'Merged as PR #2471. In the Secrets register''s Age cell, the age no longer wraps between number and unit, and the Long-lived pill no longer shrinks, so "25 d  Long-lived" stays on one line. Covered by SecretsPage.test.tsx. Desktop and phone widths get checked in pre-UAT on staging.'
- id: 01M9C06QB7M21SN3B55K7AYPNJ
  author: Steve Vine
  at: 2026-12-08T23:35:45.255361Z
  text: |-
    Pre-UAT: Passed. Staging ba2a75e94, E2E Test Company, E2E Admin A, 8 Dec 23:34.
    Steps: opened Secrets ▸ Register and measured the one long-lived secret's Age cell at 1440 px, 1024 px and 390 px (phone).
    Seen: at every width the age reads "9 d" on one line (one line high, 19 px), with the Long-lived pill beside it on the same line at 1440 and 1024, and the pill never clipped.
    Screenshots: ~/compass-uat/sb9n123/COM-2473/.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Steve, 8 Dec, using production. Backlog (no sprint), not passed to the sprint 139 coding session.

## What's wrong
In the Secrets register, a secret marked long-lived shows a **Long-lived** pill in its Age column. When it does, the age itself wraps: "25" sits over "d", with the pill centred vertically beside them, instead of "25 d  Long-lived" on one line. Secrets without the pill look fine.

## What should happen
- The age always reads on one line: "25 d", never split between the number and the unit.
- The pill sits beside it on the same line. If the column really is too narrow for both, the **pill** moves under the age as a whole, never splitting the age.
- The pill is never truncated (screen conventions: a pill never truncates).

## Done when
- [ ] On the Secrets register, at the usual desktop widths, a long-lived secret's Age shows "25 d" and the Long-lived pill on one line.
- [ ] At no width is the age split between number and unit.
- [ ] Phone layout checked too.
- [ ] A vitest or layout check covers the Age cell with the pill.

## Notes (implementation)
- Independent, frontend only. `app/frontend/src/pages/SecretsPage.tsx`, the Age `<Table.Td>` (~line 320). It's a `Group gap={6} wrap="nowrap"` holding `<Text size="sm">{ageLabel(s.age_days)}</Text>` and the Badge. The Text has no `white-space: nowrap`, so the narrow column breaks "25 d" at its space.
- Likely fix: `style={{ whiteSpace: 'nowrap' }}` on the age Text and `flex-shrink: 0` on the badge, and/or a min width on the Age column. Allowing the Group to wrap would let the pill drop below as a whole. Check the column's width in the table layout.
- The Discovered tab's Long-lived badge (`secrets/DiscoveredTab.tsx` ~443) sits under the title, not in an age cell, so it isn't affected. Glance at it anyway.
