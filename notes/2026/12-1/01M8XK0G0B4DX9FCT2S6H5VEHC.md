---
id: 01M8XK0G0B4DX9FCT2S6H5VEHC
created: 2026-12-03T09:15:47.595342Z
updated: 2026-12-03T09:15:49.569122Z
type: task
title: 'The pin at the top right of a menu tile can be seen: in the Compass menu, the Access control (New request) picker and the workflow block picker it works but is invisible'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2395
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: backlog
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