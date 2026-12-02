---
id: 01M8WCVMHC0ZJA8AAZBZ84FHBE
created: 2026-12-02T22:09:02.508749Z
updated: 2026-12-02T23:50:59.540031Z
type: task
title: 'Vulnerabilities ▸ Unmatched: "Place on a system" reads "Place on Technology asset", and the placing and rule windows say technology asset, not system'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2384
sprint: s5b5ggc
comments:
- id: 01M8WJP8R1SXRRSH2GBNDJBZ1Q
  author: Steve Vine
  at: 2026-12-02T23:50:58.049709Z
  text: |-
    Merged to main, 2 Dec 23:49 GMT: PR #2385, e0865bd54. No migration or API change.
    What you now see:
    - Vulnerabilities ▸ Unmatched: the row menu reads "Place on Technology asset". The placing window's field is "Technology asset" and its button is "Place on Technology asset". Its confirmation and error say "technology asset".
    - Save as a rule / Edit matching rule window: "Choose a technology asset", and the explanation says "the technology asset you choose… What is already on a technology asset stays where it is".
    - Settings ▸ Matching rules: the help text and the warning for a rule whose asset was deleted say "technology asset". "Belongs to" is unchanged.
    - The Unmatched empty state, the Overview line ("N findings aren't on a technology asset yet"), the Nessus upload note and the "already placed" message all say "technology asset".
    - Polaris's placing and matching-rule tools say "technology asset" in their titles, descriptions and replies. What you type into them is unchanged, so Copilot agents keep working.
    Left as "system", as agreed: the Register's System column and filters, the pen-test import's "Choose a system, or Company-wide", "Owner when a system has none", the portal pages, and the Overview's "Systems with the most critical and high" panel.
assignee: steve
label:
- improvement
priority: low
task_status: review
---
**Independent** (wording only, screen). Asked for by Steve while testing production, 2 Dec.

## Why
A target is placed on a **technology asset**, which can be a system, an application or a datastore. "Place on a system" suggests only systems can take it.

## What changes (wording only)
- **Unmatched row menu:** "Place on a system" → **"Place on Technology asset"**.
- **The placing window:**
  - Its field label "System" → "Technology asset".
  - Its button "Place on the system" → "Place on Technology asset".
  - The fallback name in its confirmation, "the system", → "the technology asset".
  - Its error "Couldn't place it on the system" → "…on the technology asset".
  - The placeholder already reads "Choose a technology asset".
- **Save as a rule / Edit matching rule window:**
  - Placeholder "Choose a system" → "Choose a technology asset".
  - Its line "Findings on anything the rule matches go to the system you choose… What is already on a system stays where it is" → "technology asset".
  - Its confirmation fallback "the system" → "the technology asset".
- **Settings ▸ Matching rules:** the "Belongs to" column is unchanged. Its "No rules yet" and help text say technology asset where they say system.
- **Messages about placing:**
  - Unmatched empty state "Everything the sources found is on a system." → "…on a technology asset."
  - Overview "N findings aren't on a system yet" → "…on a technology asset yet".
  - The Nessus upload note "…on a system wait on Unmatched" → "…on a technology asset…".
- **Polaris:** its placing and rule tools' descriptions and replies say technology asset where they say system.

**Not in this task:** the Register's **System** column and filters, and other "system" wording across Vulnerabilities, stay as they are unless Steve asks.

## Done when
- In E2E Test Company, the Unmatched row menu reads "Place on Technology asset".
- The placing window, rule window and messages above read "technology asset".
- Placing and saving a rule work as before.