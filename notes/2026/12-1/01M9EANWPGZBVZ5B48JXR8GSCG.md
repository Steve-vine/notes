---
id: 01M9EANWPGZBVZ5B48JXR8GSCG
created: 2026-12-09T21:17:16.880158Z
updated: 2026-12-10T03:42:54.819118Z
type: task
title: 'Vulnerabilities Unmatched clean-up: ignore targets by pattern with a reason (an ignore rule that also catches future ones), and add selected targets as new technology assets in one go'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2490
sprint: sb9n123
comments:
- id: 01M9F0R0B322CMY9EBE9H1HB13
  author: Steve Vine
  at: 2026-12-10T03:42:54.818882Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, E2E Test Company): **Passed**

    - Ignore like these: on Unmatched I chose 10.20.0.5 and pressed Ignore like these. The window proposed "Names like 10.20.0.5", From Nessus, Kind Host. A reason was required, and the preview said "Ignores 1 target, 1 finding now, and new ones that fit as they arrive". After saving, Waiting went from 2 to 1 and Ignored from 0 to 1.
    - The rule is listed on Vulnerabilities ▸ Settings ▸ Ignore rules with its reason and "1 target, 1 finding". Removing it said "Rule removed: 1 target back on Unmatched", and the target was back.
    - The activity log names the rule (created and deleted) and updates the target.
    - Add as technology assets: the preview read "1 new technology asset, 1 finding matched to them … owned by you and marked Needs completing", listing 10.20.0.5. I cancelled, so no asset was made.

    Couldn't check: Polaris (needs the AI provider).
assignee: steve
label:
- improvement
priority: medium
task_status: active
---
Steve, 9 Dec, using production. Unmatched holds **1,076 targets / 36,262 findings**, mostly Aikido container images, repositories and cloud accounts (chinwag/*, digitalweb/*, kora/*, Sandbox accounts). Many aren't technology assets and never will be, and the rest have no asset yet. The real servers get lost among them. Ignoring is one at a time or by selection, and doesn't catch next week's new image.

## What people see
**1. Ignore rules.** Settings → Matching gets a second list, **Ignore rules**, beside matching rules:
- A rule is a pattern with `*`, capitals ignored, e.g. `chinwag-v2/*` or `* Sandbox`.
  - It can be limited to one source and to one kind (host, repository, image, cloud resource, URL).
  - It has a **reason**, which is required.
- Saving shows a preview ("ignores 41 targets, 6,120 findings") and then ignores them.
- Future targets that fit are ignored as they arrive, with the rule's reason.
- Removing a rule puts its targets back on Unmatched.
- Ignored targets show which rule ignored them. They count on neither side, as ignored targets do today.
- From Unmatched, selecting rows gives **Ignore like these…**, which proposes a pattern from the selection's common start or end, to edit before saving.

**2. Add as new assets.** Select targets on Unmatched → **Add as technology assets**:
- Each becomes a new asset named after the target, with:
  - its kind (System for a host, Application for a repository or image)
  - its IP address, if the source gave one
  - owner: the person adding it
  - marked **Needs completing**, so it appears in the owners' actions and the Technology tab's filter
- Each target is matched to its new asset, by hand.
- There's a preview first ("12 assets, 2,340 findings"). Targets whose name is already an asset's name or alias are left out and named, so nothing is duplicated.

## Done when
- [ ] Ignore rules:
  - pattern, source and kind, with a reason required
  - preview, then ignore
  - new matching targets ignored on arrival
  - removing a rule restores its targets
  - shown on the ignored target
- [ ] "Ignore like these…" proposes a sensible pattern from a selection.
- [ ] Add as technology assets:
  - preview, then create needs-completing assets and match them
  - existing names and aliases are skipped and named
  - each asset is logged
- [ ] Polaris can propose and save an ignore rule, and add targets as assets, after the preview.
- [ ] On production: Steve can clear the Aikido images and Sandbox accounts he doesn't want in two or three rules.

## Notes (implementation)
- Ignore rules sit alongside `vulnerability_matching_rules` (a kind flag or a sibling table); the matching rules' pattern code is reused. They're applied in `place_unmatched` after matches and rules, before suggestions.
- New assets go through the existing create path (`needs_completing`, as pen-test "add system" does).
- **On the chain** (migration, API). Comes after COM-2484 (same screen and matching code).
