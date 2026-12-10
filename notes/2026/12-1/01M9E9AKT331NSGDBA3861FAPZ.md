---
id: 01M9E9AKT331NSGDBA3861FAPZ
created: 2026-12-09T20:53:38.755857Z
updated: 2026-12-10T03:43:24.884089Z
type: task
title: Collection feeds into Vulnerabilities can send a server's IP address (and other names) as well as its name, so a feed's targets can match on IP address and name
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2486
sprint: sb9n123
comments:
- id: 01M9F0R9KEVBRF49EWS3WPB0NP
  author: Steve Vine
  at: 2026-12-10T03:43:04.302425Z
  text: |-
    Pre-UAT (Claude, staging ccc29f4b2, as E2E Admin A): **Passed** on screen; the rest is in "Couldn't check".

    - On a feed into Vulnerabilities (the Nessus integration's "Findings" feed), the mapping now has Address beside Target. Its hint reads "The server's IP address. From a list, the first valid one; anything else is left out".
    - Other names is there too, hint "Such as a NetBIOS or short name". Both are optional ("Left empty" when not mapped).
    - Address can be set as a field, a fixed value or a rule.

    Couldn't check:
    - Previewing and saving an Address, and a non-IP value listed as a preview problem. The preview reads the saved feed, not the unsaved form, so testing it means saving a mapping change. The only Vulnerabilities feed with servers belongs to "Test Company", not E2E Test Company, so I left it unchanged; my unsaved edits were discarded. The tests cover the validation, the first valid address from a list, and an automatic match on IP and name.
    - Polaris's feed tools: needs the AI provider.
    - The Automox feed sending addresses: production, after release, needs your approval.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve, 9 Dec. Under COM-2484, a server matches automatically when its **IP address and its name** both fit one asset. A Collection feed can only send a target's name today, so every feed target (Automox, and any later one) could only ever be a suggestion. Nessus can send an address; feeds can't.

## What people see
A feed's mapping into Vulnerabilities gains two optional fields, beside **Target**:
- **Address**: the server's IP address. If the source gives a list, the first one that's a valid address is used.
- **Other names**: further names, such as a NetBIOS or short name.

They show on the target in Unmatched and Matches, and count for matching exactly as Nessus's do.

Once built, the Automox feed's mapping gets Address from the server's own record. Its servers with an asset whose IP and name both fit then match without a click. That mapping change needs Steve's approval on the Feeds tab, as any mapping change does.

## Done when
- [ ] Address and Other names can be mapped, previewed and saved. Each is optional; without them, a feed behaves as today.
- [ ] A feed target with an address, whose name and IP both fit one asset, matches automatically (with COM-2484). With only the name, it's a suggestion.
- [ ] Address is validated: anything that isn't an IP address is dropped and listed as a preview problem.
- [ ] Polaris's feed tools describe the two fields.
- [ ] After release, the Automox feed is updated to send its servers' addresses (Steve approves).

## Notes (implementation)
- `core/feeds/vulnerabilities.py` `reports_of`: set `TargetReport.address` / `names` from the record's `address` / `names` slots. Add both to the slot definitions and preview.
- General capability, no per-service logic (ADR 0147 §9).
- For Automox, the server record has an IP-address list on the `/servers?groupId=` read (the `device` parent in the feed). Confirm the field name when updating that feed's mapping. This is configuration, not code.
- **Independent:** no migration, and the API is only touched if the slot list is in the OpenAPI. Check `chain-check.sh --drift`.
