---
id: 01MAA3YCE8HYDCM2P99HP6FVEX
created: 2026-12-20T16:18:19.208105Z
updated: 2026-12-21T12:19:26.44084Z
type: task
title: The software rule window shows it's still working out what the rule would file, and Save rule waits for it, so a rule can't be saved before "Apply it to these now" appears
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2654
sprint: szastez
comments:
- id: 01MAC8NF61AZ9E4D2S7A2B2XXW
  author: Steve Vine
  at: 2026-12-21T12:19:18.849422Z
  text: |-
    Built and merged: PR #2645 (squash 2372400fa), 21 Dec ~12:15 UTC.

    What changed in the software rule window (a new rule, Keep on a Polaris suggestion, or Edit):
    - While Compass works out what the rule would file, the window says "Checking what this rule would file…" with a spinner in the "Awaiting a decision right now" box. The list, "Apply it to these now" and the discard warnings appear only once that check is in, never from an older check.
    - Save rule is disabled until the check is done. With COM-2653 the box then appears ticked, so a rule saved straight away files what it lists.
    - Changing what the rule matches checks again once typing pauses (about a third of a second), not on every keystroke. The same message shows and Save waits again.
    - If the check fails, the window shows the error, adds "Compass couldn't check what this rule would file: saved now, it decides only what is newly found", and leaves Save rule available.

    Not changed: the check's own speed. COM-2650 made a single preview fast on test data (well under a second). If production still takes 4–5 s, the message now says so while you wait.

    Tests: the checking message, Save disabled until the check is released, then the list, box and Save arriving together; re-checking after editing the name text; and a failed check that still saves without applying. The Inventory tests (57 files) and screen conventions pass.

    What to check (staging pre-UAT, then production): Keep a Polaris suggestion. The checking message shows briefly with Save disabled, then the list and the ticked box appear together.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Independent** (frontend only: no migration, no API change). Found by Steve while keeping Polaris's suggested rules on production, 20 Dec 2026. Pairs with COM-2653 (the box ticked by default).

## What's wrong
In the software rule window (a new rule, or keeping one of Polaris's suggestions), the **"Awaiting a decision right now"** list takes 4–5 seconds to appear on production. Until it does:
- nothing in the window says Compass is still working it out;
- **Save rule is already enabled**;
- the **"Apply it to these now, as well as to what is newly found"** box isn't shown yet, because it only appears once the list is in. The same goes for the product Compass suggests ("Compass suggests … Use it") and the discard warnings that depend on the list.

So a rule saved in those seconds is saved without applying it, and the software that prompted it stays waiting. Once COM-2653 ticks the box by default, someone saving early still gets "not applied", because the box hasn't appeared.

## What people see after the fix
- While Compass works out what the rule would file, the window says so in the place the list will appear ("Checking what this rule would file…"), with a spinner.
- **Save rule waits until that's done**, then enables with the list, the "Apply it to these now" box and any warnings in place.
- Changing what the rule matches checks again, with the same message and the same wait.
- If the check fails, the window says so and Save rule stays available. The rule is then saved for newly found software only, and the window says that.

## Done when
- [ ] Open "Keep Polaris's rule" on a suggestion that matches waiting software: the checking message shows, Save rule is disabled, and both enable together with the list and the box.
- [ ] Editing a match field re-checks with the message, and Save rule is disabled meanwhile.
- [ ] A rule saved straight after the list appears, with the box ticked, files what it listed.
- [ ] A failed check shows its message and still lets the rule be saved for newly found software, saying so.

## Notes (technical)
- `app/frontend/src/inventory/SoftwareRules.tsx`: the "Awaiting a decision right now" Alert renders only on `body && preview.data`. The Checkbox needs `items.length > 0`, and `items` comes from `preview.data`. The Save button is disabled on `!body || productWaiting` only. Add `preview.isFetching` (or no `preview.data` yet for the current body) to the disabled condition, and render a loading state in the Alert's place.
- `useSoftwareRulePreview` (softwareRuleHooks.ts) is a `useQuery` on the body. Watch for `isFetching` re-triggering on each keystroke (debounce the match fields if needed).
- The slowness itself: the preview took ~28 s per request when eight ran at once (COM-2650), and still 4–5 s for one. Worth a look at `POST /inventory/software-rules/preview` while here, but that isn't required for this task.
