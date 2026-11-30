---
id: 01M8PBX4QX6FN5E1XY0YC5T0SN
created: 2026-11-30T13:56:56.701235Z
updated: 2026-11-30T20:14:19.473401Z
type: task
title: In dark mode Polaris has a soft glow round its edge so it stands out from the page, as its shadow does in light mode
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2317
sprint: sx39tkg
comments:
- id: 01M8PNPYVRZXYHEFECYBFSD1GN
  author: Steve Vine
  at: 2026-11-30T16:48:19.832344Z
  text: |-
    Built: PR #2329, merged to main.

    What people now see: light mode is unchanged. In dark mode, the docked Polaris window has a soft violet halo just above its top edge. The workflow builder's floating cards (a block's settings, Ask Polaris) and its Add picker glow all round. It's a faint tint, not a line, and it switches the moment the theme toggle changes, or the computer's setting does under Auto.

    The IA brief's Screen conventions gained "A raised surface glows in dark mode". Strength is 30% for the cards and 34% for the window; it's easy to make stronger or softer.
- id: 01M8Q1G4THDMBVDK95NR5BFST1
  author: Steve Vine
  at: 2026-11-30T20:14:19.473218Z
  text: |-
    Pre-UAT: Passed (staging ed8bc253f, E2E Admin A).
    - Dark mode: the docked Polaris window glows violet above its top edge; in the workflow builder the floating settings card, the Ask Polaris card and the Add picker glow round their edges.
    - Light mode: the same places have their grey shadows, as before.
    - Switched Dark → Light → Dark → Light without reloading; each change applied at once. Left on System, as found.
    Screenshots: ~/compass-uat/sprint-135/COM-2317/
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
**Independent** (screen only). Steve, 30 Nov: in light mode Polaris has a shadow round it that lifts it off the page. In dark mode the shadow is dark on a dark page, so it can't be seen and Polaris runs into the background. Give it a glow instead.

## Where
- **The Polaris window** docked along the bottom of every screen (its shadow is above its top edge).
- **The floating Polaris card** in the workflow builder (beside the settings card on the canvas).

## What people see
- **Light mode**: no change. Each keeps the shadow it has now.
- **Dark mode**: where light mode has the shadow, a soft glow shows instead. It's a faint light tint in the Polaris/brand colour that fades out a few pixels from the edge, so Polaris clearly sits above the page. The glow is quiet: a halo, not a bright neon line, and it doesn't get in the way of reading the text inside.
- The glow follows the theme switch straight away, and follows the system setting when the theme is left on Auto.
- The same rule goes into the IA brief's *Screen conventions*: a raised surface that relies on a shadow gets a glow in dark mode. The builder's settings card and the Add picker should then get it too, so Polaris isn't the only one. Do both here, as long as it stays a styling change.

**Done when:** on staging, as E2E Admin A in dark mode, the docked Polaris window and the builder's floating Polaris card each show a visible glow round their edge against the page; light mode looks the same as before (screenshots side by side, before and after); and switching theme changes it without a reload.