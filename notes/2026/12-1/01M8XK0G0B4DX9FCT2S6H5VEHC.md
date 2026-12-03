---
id: 01M8XK0G0B4DX9FCT2S6H5VEHC
created: 2026-12-03T09:15:47.595342Z
updated: 2026-12-03T16:20:30.737814Z
type: task
title: 'The pin at the top right of a menu tile can be seen: in the Compass menu, the Access control (New request) picker and the workflow block picker it works but is invisible'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2395
sprint: s5b5ggc
comments:
- id: 01M8XSCM0A7CPH2H2FWNV62QR1
  author: Steve Vine
  at: 2026-12-03T11:07:16.362427Z
  text: |-
    Built: PR #2403, merged to main 3 Dec 11:06 (63c571745). Screen only, no migration.

    What you'll see:
    - Every pinnable tile shows its pin before you point at it: in the Compass menu, Access control's New request picker and the workflow block picker.
    - Not pinned: an outline pin in the muted colour. It's now drawn as heavily as the other small icons; before, it was a hairline.
    - Pinned: a filled pin in the accent colour, on its tinted square.
    - On the tile for the page you're on, which is already tinted, the pinned square is a shade stronger, so it no longer disappears.
    - Pointing at the pin darkens it, including when it's pinned (that didn't change on hover before).
    - It looks the same in light and dark mode. All three menus share the one pin, so later pickers get it too.

    Cause: on staging, in both Safari's engine and Chrome, light and dark, the pin was in fact painted. Nothing covered it and nothing overrode it. It was simply a 15px one-pixel outline in muted grey in the corner, and on the current-page tile the pinned square was the same tint as the tile. The pin's colour also only beat the toolkit's button reset because of the order the stylesheets load in, so the pin's rules are now written to win outright.

    Please check: if, after release, the pin is still completely absent in your own Safari (rather than faint), something particular to that browser is involved, such as an extension. We couldn't see that from here.

    Tested: new kit tests (pin position, label and pressed state; drawn at 16px, bold, filled when pinned; style rules beat the button reset). The menu, workflow builder and requests suites pass. Checked in WebKit and Chromium, light and dark. Screenshots: ~/compass-uat/sprint-136/COM-2395/ (before-* from staging, after-* local). I'll check it on staging after the deploy.
- id: 01M8YBA5WHSG0BXV6Y45Z6GDKA
  author: Steve Vine
  at: 2026-12-03T16:20:30.737574Z
  text: |-
    Pre-UAT on staging (7aa8d8413, E2E Test Company): **Passed**

    Steps, as E2E Admin A, in light then dark:
    1. Opened the Compass menu.
    2. Opened Access control ▸ Requests ▸ New request. Pinned Joiner, then unpinned it.
    3. Opened a workflow's block picker (WFL-7 ▸ Add ▸ Actions, not saved).
    4. Hovered unpinned tiles in each.

    Seen:
    - Before any hover, every tile shows its pin: a muted outline when unpinned, a filled accent pin on a tinted square when pinned. Hover darkens it.
    - New request: outline pins on Joiner, Mover and Leaver. Pinning Joiner filled its pin and added it to the pinned strip.
    - Block picker: filled pins on the pinned blocks and outline pins on the rest, including the greyed "Run script".
    - The same in both light and dark.

    Screenshots: ~/compass-uat/sprint-136/COM-2395/ (compass-menu-light/dark, new-request-dark, new-request-pinned-light/dark, workflow-block-picker-light/dark).
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent**: screen only. Raised by Steve while testing, 3 Dec.

## What happens now
Three tile menus put a **pin** in the top-right corner of each tile, to pin or unpin it:
- the main **Compass menu** (the Compass button, or M);
- **Access control**'s New request picker (R);
- the **workflow builder**'s block picker.

Pressing that corner works (the tile is pinned or unpinned), but **the pin itself can't be seen**, so nobody knows it's there.

## What Steve wants
- The pin is **always visible** on every tile that can be pinned:
  - an outline pin in a muted colour when the tile isn't pinned;
  - a filled pin in the accent colour, on its tinted square, when it is.
- Hovering the pin darkens it, as other small icon buttons do.
- The same in light and dark mode, and on the highlighted tile (the page you're on), where the tile's own background changes.
- The fix is in the one shared tile design, so all three menus (and any later one) get it.

## For the builder
- All three menus draw tiles with the shared picker tile: `components/kit/PickerTile.tsx` puts its action in `[data-picker-action]`, and `CompassMenu.tsx` and `kit/TilePicker.tsx` pass the pin as `[data-picker-pin]`.
- Its styles are in `index.css` (`[data-picker-action]` ~613, `[data-picker-pin]` ~743). They look right on paper, so find in the browser what hides the icon: colour, size, stacking or an override.
- Check it in a real browser in both themes.

## Done when
- In each of the three menus, every pinnable tile shows its pin before you hover.
- Pinned tiles show a filled accent pin.
- Both themes, and the current-page tile, are checked.