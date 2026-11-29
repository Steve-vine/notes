---
id: 01M8M7N4HX82XBN9CG2KSD59J9
created: 2026-11-29T18:04:11.19743Z
updated: 2026-11-29T21:19:27.509657Z
type: task
title: 'Pinned blocks in the workflow block picker: pin the triggers, conditions and actions you use most, shown along the top of the picker numbered 1–8, saved with you so they follow you to any browser'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2290
sprint: sx39tkg
blocked_by:
- 01M8M4NNYGH94ZX2VM4YNDBVMQ
comments:
- id: 01M8MH0TVP6S6E1CP33R4DGPAW
  author: Steve Vine
  at: 2026-11-29T20:47:51.670187Z
  text: |-
    Built: PR #2301, merged to main (cca5f016d). It goes to staging with the sprint's deploy.

    What people now see:
    - Every block tile in the picker has a pin at its top right, and P pins the highlighted tile.
    - Your pinned blocks run along the top of the picker the way the menu's pinned pages do: eight to a row. Every tile on the first row is numbered and answers 1–8, which adds that block. Drag to reorder; ✕ unpins.
    - Pins follow you to any browser and company, and pinning changes nobody else's picker.
    - There are no default pins: someone who has never pinned sees no row.
    - A pinned block that doesn't go with the workflow's trigger is greyed, with the reason on hover. A pinned block that no longer exists is kept but not shown.

    Under the hood: migration 0979_pinned_workflow_blocks adds the list to each person (it follows Sprint 133's 0978, as agreed with that session). GET/PUT /api/v1/auth/me/pinned-blocks read and save it: at most 40, a repeat kept once, always the caller's own.

    Differs from the task: nothing.
- id: 01M8MJTP8N0535B3W11AQWG1PR
  author: Steve Vine
  at: 2026-11-29T21:19:27.509462Z
  text: |-
    Pre-UAT: Passed (staging cca5f016d, E2E Admin A and Admin B, E2E Test Company, 29 Nov).

    Steps and what I saw:
    1. In the block picker on Actions, I pinned "Raise a gap on the control", then "Set this evidence's status". They appeared along the top of the picker as 1 and 2.
    2. With the cursor in an empty Find a block, pressing 2 added "Set this evidence's status" to the canvas.
    3. The server holds Admin A's pins ["action:raise_gap", "action:set_status"], so they follow Admin A to any browser.
    4. Signed in as Admin B: their list is empty, and their picker has no pinned row.

    I left Admin A's two pins in place for you to see.

    Screenshot: ~/compass-uat/sprint-135/COM-2290/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**On the chain** (migration + API: a new saved list on the person). Build after **COM-2287** (the block picker). Steve, 29 Nov: the block picker comes "complete with pinned icons along the top", like the menu.

## Why
The menu's pinned pages put the pages you use most one click or key away (ADR 0152 §3). The workflow block picker (COM-2287) should do the same for the blocks you add most often.

## What people see
- **Pinning**: every block tile in the picker has a pin at its top right, as the menu's page tiles do (COM-2286). **P** pins the highlighted tile. A pinned tile shows its pin filled.
- **Pinned blocks along the top of the picker**, above Find a block, as small tiles (icon and name), the same as the menu's pinned row: **eight to a row**, wrapping onto more rows, **dragged to reorder**, and an **✕** to unpin.
- **The first row is numbered 1–8**: pressing the number (while not typing in Find a block) adds that block to the workflow, as choosing its tile does.
- **They follow you**: saved with your own preferences, not in the browser, so they're the same on any computer and for every company. They're yours: pinning changes nobody else's picker.
- **Someone who has never pinned** sees no pinned row; the picker starts with Find a block. **(My call:** no default pins.) Unpinning everything is kept as no pins.
- **A pinned block that isn't on offer** (it doesn't go with this workflow's trigger, or isn't available in this company) shows greyed with why on hover, and can't be added. If the block no longer exists at all, its pin is kept but not shown, as menu pins are.
- At most 40 pinned blocks, as menu pins.

## Notes (technical)
- Migration: `users.pinned_workflow_blocks` JSONB, nullable (`null` = never pinned). Mirror `pinned_pages` (`models/user.py` ~277, `effective_pinned_pages`).
- API: `GET`/`PUT /api/v1/auth/me/pinned-blocks` (`{ blocks: string[] }`, palette keys like `action:raise_gap`, `condition:lookup:document_list`), mirroring the pinned-pages routes in `api/v1/auth.py` ~180–210. Max 40, keys ≤ 120 chars, de-duplicated. Regenerate OpenAPI / `schema.d.ts`.
- Frontend: `usePinnedBlocks` / `useSavePinnedBlocks` next to the pinned-pages hooks. The picker reuses the menu's pinned-row (`PinTiles`) once COM-2286 has made it shareable; if it hasn't, lift it into `components/kit` here.
- Tests: an API integration test (save, reorder, cap, a non-existent key kept), picker tests (pin, unpin, drag, keys 1–8).

**Done when:** on staging, as E2E Admin A in E2E Test Company, pinning *Raise a gap* and *Set the evidence's status* in the block picker shows them along its top as 1 and 2. Pressing 2 on another workflow's canvas adds *Set the evidence's status*. Signing in as E2E Admin A in another browser shows the same pins, and E2E Admin B's picker has none. The Browser smoke is green.