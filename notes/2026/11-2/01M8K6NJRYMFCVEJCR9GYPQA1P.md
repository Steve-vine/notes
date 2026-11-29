---
id: 01M8K6NJRYMFCVEJCR9GYPQA1P
created: 2026-11-29T08:27:42.750512Z
updated: 2026-11-29T08:41:49.823941Z
type: task
title: ADRs 0187 (the server agent) and 0188 (known vulnerabilities from discovered software) accepted, with their calls
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2248
sprint: srsrrbg
comments:
- id: 01M8K7FCJAZHF8XHX9A9B525M0
  author: Steve Vine
  at: 2026-11-29T08:41:48.361989Z
  text: 'Done: PR #2258, merged to main. Both ADR files now read "Status: Accepted (2026-11-29)", and their calls are marked accepted with the decision. ADR 0187''s call 5 notes that ADR 0188 §8 has since amended it. Both are in the key ADR list in CLAUDE.md. The decision on custom checks, which ADR 0187 call 6 requires, is COM-2252.'
assignee: steve
label:
- brief
priority: medium
task_status: review
---
**Independent** (decision records only). Steve accepted both on 29 Nov 2026.

- ADR 0187 and ADR 0188 move from Proposed to Accepted, and their calls are recorded as accepted with them. ADR 0187's call 5 (patch level by last-update age) notes that ADR 0188 §8 has since amended it.
- Both join the key ADR list in CLAUDE.md.
- ADR 0187's call 6 says checks written on screen need a decision of their own; that's the custom agent checks task in this sprint.

**Done when:** both ADR files read "Accepted (2026-11-29)" on main, and CLAUDE.md lists them.