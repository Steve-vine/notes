---
id: 01MA6RGDRXKVB5D9SZYRYH7FGD
created: 2026-12-19T09:01:29.482767Z
updated: 2026-12-19T12:16:07.24457Z
type: task
title: 'Polaris''s suggested rules on Discovered ▸ Software are readable: each rule shows in full, and the set scrolls in its box'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2637
sprint: szastez
comments:
- id: 01MA6Z091S0NKG4WH53W1N0Z2V
  author: Steve Vine
  at: 2026-12-19T10:54:15.097166Z
  text: |-
    Built and merged (#2629, 51d9dbe2d, 19 Dec). Independent: no migration, no API change.

    What changed: on Discovered ▸ Software, "Rules Polaris suggests" now shows each proposed rule at its full height: its name, what it matches, what it then does, Polaris's reason, what it would file now, and Keep and Drop buttons you can click. When the set is taller than about 40% of the screen, the box scrolls instead of squashing the rules, so you can scroll down to the last rule and the "Worth a look" flags. A set of one or two is only as tall as its content. The software list below stays where it was (COM-2456).

    Cause: the 40% height limit sat on the column that lays the rules out, and that column shrank every rule to fit rather than scrolling. The limit now sits on a plain box around the column, and the rules and flags can't shrink.

    Test: SuggestSoftwareRules.test.tsx checks that the limit is on the plain box, the list inside has none, and the rule cards and flags box don't shrink. Typecheck and lint are clean.

    Not done: the optional "Hide suggestions" collapse. It's not needed to close this task.

    To check on staging: draft rules with Polaris on Discovered ▸ Software (Awaiting a decision) and scroll the panel.
- id: 01MA73P62C6H1BY0T80TXJ7F05
  author: Steve Vine
  at: 2026-12-19T12:16:07.244417Z
  text: |-
    Pre-UAT: **Passed** (staging 40ce27706, E2E Test Company, as E2E Admin A).

    Steps: Inventory ▸ Discovered ▸ Software ▸ Suggest rules. Polaris answered with 15 suggested rules, and the "Worth a look" flags from earlier were still there.
    Seen:
    - Every rule card shows in full: name, condition, outcome, the reason, "It would file N pieces of software" and Keep/Drop. No card is squashed. Each card's visible height equals its content (155–238px), and none shrinks.
    - The suggestions sit in their own box, 360px high in a 900px window (40%). It scrolls through 3,416px of suggestions, and the software list stays in view beneath it.
    - The "Worth a look" flags (out-of-support notes) also show in full.
    Screenshot: ~/compass-uat/sprint-141/COM-2637/01-suggested-rules-full-cards-scrolling.png
assignee: steve
label:
- bug
priority: medium
task_status: review
---
![CleanShot 2026-12-19 at 08.59.51.png](attachments/2026/12/01MA6RGDRXKVB5D9SZYRYH7FGD/CleanShot-2026-12-19-at-08.59.51.png)

## What's wrong
On Inventory ▸ Discovered ▸ Software (Awaiting a decision), "Rules Polaris suggests" shows 15 proposals, but each one is squashed to a sliver about 30px high. Only the top half of the rule's name shows, the Keep and Drop buttons are cut to their top edges, and none of the rule's details are visible: what it matches, what it does, its reason, or what it would file. The "Worth a look" flags below the rules can't be reached either. The set is unreadable and can't be acted on. (Production, v0.52.0 or later, 19 Dec. The proposals were drafted by Polaris for the laptop software clean-up.)

## What people see after the fix
- Each proposed rule shows at its full height: its name, what it matches, what it then does, Polaris's reason, what it would file now, and Keep and Drop buttons that can be clicked.
- When the set is taller than its space (about 40% of the screen), the box scrolls and the rules keep their size. Scrolling to the bottom reaches the last rule and the "Worth a look" flags.
- The software list below still stays where it is, as COM-2456 intended.

## Done when
- With 15 proposals and 5 flags, every rule and flag can be read in full and kept, dropped or dismissed by scrolling the box. Checked on production-sized data, or on staging with a draft of 15 rules.
- With 1 or 2 proposals, the box is only as tall as its content.
- A test covers it: a rule card in a full box keeps its natural height and isn't shrunk.

## Notes
- Cause (technical): in `app/frontend/src/inventory/SuggestSoftwareRules.tsx`, the panel is a `Stack` (a flex column) with `maxHeight: 40vh; overflowY: auto`. The children shrink by default, so when the content is taller than 40vh the flex layout squeezes every card instead of letting the box scroll, and each card clips its own content. The fix is to stop the children shrinking (`flex-shrink: 0` / `style={{ flexShrink: 0 }}` on each card and on the flags Alert), or to put the list inside `ScrollArea.Autosize mah="40vh"` and keep the Stack unconstrained. The same pattern was behind COM-2626 (device window lists clipped).
- While in here, consider letting the person collapse the panel ("Hide suggestions") so it doesn't take 40% of the screen while they work the list. Optional, and not needed to close this task.
- Independent: no migration, no API change.