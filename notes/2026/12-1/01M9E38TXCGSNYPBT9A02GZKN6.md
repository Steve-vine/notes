---
id: 01M9E38TXCGSNYPBT9A02GZKN6
created: 2026-12-09T19:07:49.036088Z
updated: 2026-12-09T21:02:13.450054Z
type: task
title: 'CHB-2 and CHB-36: a Conditional Access policy that requires MFA only outside trusted locations (or under other narrowing conditions) doesn''t count as requiring MFA for everyone, unless the company records that it accepts it'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2483
sprint: sb9n123
comments:
- id: 01M9E9T9VFE8QK059ZHKVNANB8
  author: Steve Vine
  at: 2026-12-09T21:02:12.847677Z
  text: |-
    Pre-UAT on staging (1784bb370, E2E Test Company): **Passed**.

    Steps and what was seen:
    - CHB-2 with a Conditional Access policy limited in each way (location, platforms, client apps, risk levels, device filter): each fails Non-compliant, with a line naming the limit in words.
    - Edit the check ▸ Accept a location limit, with a reason and a review date: the window shows "Accepted · Review 9 Dec 2027 · accepted by E2E Admin A on 9 Dec 2026". The check's line reads "Required only outside trusted locations: accepted by E2E Admin A on 9 Dec 2026, review 9 Dec 2027 — Pre-UAT COM-2483: … (policy “…”); 3 exclusions". The check went Compliant, and was filed as evidence with the same line. The activity log has who and the reason.
    - Polaris (get the check) gives the same line.
    - Stop accepting: back to Non-compliant.
    - CHB-36 (guests use MFA) fails the same way, "of guests only outside trusted locations", and is offered the same setting.
    - A lapsed review date, and "an accepted location limit never covers any other limit", are covered by integration tests (not waited for on staging).

    Screenshots: ~/compass-uat/sb9n123/COM-2483/

    Note for Steve: staging's policy excludes Entra's "All trusted locations". There is no "Corporate network" named location there, and the line doesn't name which trusted locations are meant. Naming them could be a small follow-up if you want it.

    Browser smoke: 41 of 42 green. The one failure is unrelated to this task: on a phone, Vulnerabilities ▸ Register scrolls sideways. Raised as COM-2487 in this sprint, to fix forward.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. A follow-up from COM-2476's pre-UAT.

On production, CHB-2 (Conditional Access requires MFA) passes on "Existing - Require MFA when outside of corporate network". CHB-36 (Guests must use MFA) passes on the same policy on staging. But that policy only asks for MFA **off the corporate network**, so someone signing in from inside it may never be asked. Neither check looks at a policy's conditions, so both say Compliant, and an auditor could fairly challenge that as proof of "MFA for everyone".

## What people see
**A policy only counts as requiring MFA when it applies under all conditions.** That means:
- **Locations:** all locations, none excluded. A policy that excludes trusted / named locations (e.g. "Corporate network"), or covers only some, is **limited**.
- **Other narrowing conditions** (same treatment, so the gap can't reappear another way): only some device platforms, only some client app types, only at some sign-in or user risk levels, or a device filter. Each makes the policy limited.

**When only limited policies require MFA**, the check is **Non-compliant**. Its one line says how, in the words on the policy:
- "MFA is required only outside 'Corporate network' (policy 'Existing - Require MFA when outside of corporate network')"
- for other conditions, e.g. "…only on iOS and Android", or "…only at medium or high sign-in risk"

**A company can accept a location limit on purpose**, since many organisations treat their office network as a trusted factor:
- A new setting on the check (Evidence Collection → the check → Settings, for those who can change checks): **"Accept MFA required only outside trusted locations"**. It is off by default.
- Switching it on asks for a reason and a review date, like an exception (COM-2471). Compass records who accepted it and when.
- With it on, a policy limited only by locations counts, and the check passes. Its line still says so, e.g. "Required only outside 'Corporate network': accepted by Steve Vine on 9 Dec 2026, review 9 Jun 2027 — <reason>". That line goes into the filed evidence, so the auditor sees the decision rather than a bare pass.
- When the review date passes, the acceptance lapses (shown as Lapsed) and the check fails again until it's renewed.
- Other narrowing conditions (platforms, client apps, risk, device filters) can't be accepted this way. They always make the policy limited.

**Applies to both checks:** CHB-2 for everyone and CHB-36 for guests, with one setting each.

**Exclusions listed today are unchanged** (people, groups, roles and guests left out of the policy).

## Done when
- [ ] A policy with all locations and no other narrowing conditions passes, as today. Each of these makes it limited, and the check fails with its own one-line reason:
  - trusted locations excluded
  - only some locations included
  - only some platforms
  - only some client app types
  - a risk-level condition
  - a device filter

  Each case is tested on CHB-2 and CHB-36.
- [ ] One unlimited policy among several limited ones passes.
- [ ] "Accept MFA required only outside trusted locations":
  - needs a reason and a review date, and records who and when
  - makes a location-only limit pass, with the line naming the location and the acceptance
  - lapses on its review date
  - never covers the other conditions
- [ ] The filed evidence and Polaris's answers carry the same line.
- [ ] On production after release, CHB-2 reads Non-compliant naming "Corporate network" until Steve accepts it or Moneypenny changes the policy. Steve decides which. CHB-36 reads the same.

## Notes (implementation)
- Compass already keeps each policy's full `conditions` (JSONB on `DirectoryConditionalAccessPolicy`, `models/directory_mirror.py` ~line 1323). Read `locations.includeLocations` / `excludeLocations` (All / AllTrusted / named location IDs), `platforms`, `clientAppTypes`, `signInRiskLevels`, `userRiskLevels` and `devices.deviceFilter` from it.
  - Named locations' display names need `GET /identity/conditionalAccess/namedLocations` (Policy.Read.All, already granted). Mirror them if they aren't already, read-only.
- The policy-matching helpers are shared by CHB-2 and CHB-36 (`_ca_requires_mfa` in `core/checks/directory.py`), so change them once.
- The acceptance is a per-company check setting with a reason, review date, who and when. It probably reuses the exception plumbing from COM-2471, which needs a migration for the setting. **On the chain.**
- This will turn CHB-2 Non-compliant on production after release. That's expected and intended; say so in the release notes.
