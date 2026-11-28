---
id: 01M8GKE48KB4GHJ8JA5P71EX0Y
created: 2026-11-28T08:13:06.707145Z
updated: 2026-11-28T19:29:30.049541Z
type: task
title: The script editor shows no cursor while you type
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2223
sprint: s09wwd3
comments:
- id: 01M8GXYW12EJHSB09JVFW0JD41
  author: Steve Vine
  at: 2026-11-28T11:17:01.090109Z
  text: 'Done in PR #2232 (merged, with COM-2224). The script editor now draws its own cursor and selection in the page''s text colour, so both show in light and dark mode. Check on staging: Automation ▸ Scripts ▸ New script — type in the SQL box and select some text, in both colour schemes.'
- id: 01M8HT4ME1XP0QMPY1B55CA6PF
  author: Steve Vine
  at: 2026-11-28T19:29:30.049349Z
  text: 'Pre-UAT on staging (E2E Test Company, as E2E Admin B): **Passed.** In both colour schemes the editor shows the caret where you type (end of line 8 in the Python screenshot, line 2 in dark mode), and a selection is drawn. Screenshots: ~/compass-uat/132/COM-2223/ and COM-2232/.'
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (frontend only). Found by Steve testing the Scripting sprint on staging 89c46a222, 28 Nov 2026.

## What people see
- Editing a script (Automation ▸ Scripts ▸ New script, or Edit draft), there's **no visible cursor** in the SQL box, so you can't see where typing goes.
- It should show a cursor in the page's text colour, in light and dark colour schemes alike, as every other text box does. A selection should show too.

## Notes (technical)
- `app/frontend/src/scripts/SqlEditor.tsx` builds the CodeMirror editor without `drawSelection()` and sets no caret colour. CodeMirror's base theme gives the native caret a fixed dark colour (`caret-color: black`), which disappears on Compass's dark scheme.
- Fix: add `drawSelection()`, and set `.cm-content { caretColor }` plus `.cm-cursor, .cm-dropCursor { borderLeftColor }` to `var(--mantine-color-text)`; also a visible `.cm-selectionBackground` in both schemes. No fixed colour, per the adaptive-colours rule.

**Done when:** on staging, in both colour schemes, the script editor shows a blinking cursor where you type and a visible selection.