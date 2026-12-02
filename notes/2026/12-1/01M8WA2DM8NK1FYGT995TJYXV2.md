---
id: 01M8WA2DM8NK1FYGT995TJYXV2
created: 2026-12-02T21:20:19.080456Z
updated: 2026-12-02T21:20:20.907141Z
type: task
title: 'Asset page layout (1 of 7): one shared asset page — header with actions, a facts row, URL-backed tabs, a Needs attention card and a side column — written up as a screen convention'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2374
sprint: s5b5ggc
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**Parent of the asset page redesign** (Steve's design: https://claude.ai/artifact/YJuP5eQ7Guu7EtjqGoHr3m, reviewed 2 Dec; COM-2375–2380 build on this). Independent of the chain unless the Needs attention list needs a new API (decide when planned). Screen only otherwise.

## What Steve wants
One layout that the Technology, Data and Software asset pages all use, built once as shared components:

- **Header:** a reference pill (AST-n / DAT-n / SFT-n), the kind (e.g. "System · Windows server"), a status pill, the name, and its one-line description. Actions on the right: **Confirm accurate**, **Edit**, then a **⋯ menu** for the rarer ones (mark offline, deprecate, decommission, delete, and so on, per page). Page-specific primary actions (e.g. Read now, COM-2372) sit beside Edit.
- **Facts row:** a strip of 4–7 key facts under the header, each a small label over its value. Values that are pills (criticality, classification, vulnerabilities, support) use the existing pill colours and never truncate. A fact shown here isn't repeated in a card below.
- **Tabs:** under the facts row, each with an optional count (e.g. "Software 45", "Security 3 · 2 failing", a count shown in the danger colour when something fails). **The tab is in the URL** (`?tab=security`), so a link, refresh or back button lands on the same tab. A tab with nothing that applies to this asset is hidden, not shown empty.
- **Overview tab pattern:** a main column and a side column (the side column drops under the main one at narrow widths).
  - A **Needs attention** card at the top of the main column: one row per thing to fix, each with a tag pill (HIGH / FAIL / COULDN'T TELL / TO DO), one line saying what's wrong, and one action button that does it or goes to it. It **replaces the empty "None linked / nobody recorded" sections** further down today's pages: an empty section no longer shows as its own card. When nothing needs attention, the card isn't shown.
  - Cards in both columns use the standard card and title conventions.
- **Light and dark:** built with Compass's theme (Mantine tokens, adaptive colours), not the design's fixed dark hexes (memory: no fixed dark shades for text).
- **Narrow screens:** the facts row wraps, tabs scroll sideways, the side column stacks under the main one; nothing is cut off on a 13–14" laptop.
- Accessible: tabs are real tabs (keyboard arrows, the selected one announced), action buttons are buttons.

## Also
- Write it up in `brief/information-architecture.md` → Screen conventions ("An asset page"), including the Needs attention rule (empty sections become to-dos there, not empty cards) and "a fact is shown once".
- The screen-conventions test covers what it can (e.g. the tab is URL-backed).

## Done when
- The shared header, facts row, tabs and Needs attention card exist and are used by at least the Technology asset page (COM-2375), with the layout as above in light and dark.
- A tab survives a refresh and a shared link.
- The convention is written up.