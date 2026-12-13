---
id: 01M9QCCMVP8VET6B95Q4BVZZ9G
created: 2026-12-13T09:40:20.98206Z
updated: 2026-12-13T18:40:32.840151Z
type: task
title: 'Pills: a number of days always has a lower-case d — "[120d]", never "[120D]"'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2543
sprint: sajrxtp
assignee: steve
label:
- improvement
priority: low
task_status: active
---
Asked for by Steve, 13 Dec 2026, testing v0.45.0 on production: "anywhere a number of days is shown e.g. 120D, the D is in lower case e.g. 120d."

## Today
Pills show their text in capitals, so the d after a number of days becomes a D: MAC-00034 reads "NOT COMPLIANT [443D]" and "NOT ENCRYPTED [226D]".

## What people see after this
The d is lower case wherever a number is followed by d for days: "NOT COMPLIANT [443d]". The rest of the pill stays as it is, in capitals.

## Where it happens (every place found in v0.45.0)
- **Inventory ▸ Devices**, the age on Managed, Compliant, Encrypted, EDR and Patch status, in the list and in the device window: `AgedPill` in `app/frontend/src/inventory/devices/AnswerPill.tsx`.
- **Access Control, expedited changes waiting for validation**, the due pill: "Overdue by 3d" and "2d left", in `app/frontend/src/access/ValidationPage.tsx`.

## Not changed
Pills that write the word out stay in capitals like any other pill, such as Patch status's "26 DAYS" and a DDQ's due pill. The change is only for the single letter after a number.

## Done when
- [ ] Both places show a lower-case d, in light and dark.
- [ ] One shared way to write a short day count in a pill, used by both, so the next one is right too.
- [ ] A test covers it. The text in the code is already a lower-case d, so the test has to check the styling, not the text.
- [ ] Screen readers still hear "443 days old".

## Notes
- Cause: Mantine's Badge has `text-transform: uppercase` by default, and the app's theme doesn't change it. Wrap only the day count in `text-transform: none`.
- Independent: no migration and no API change.
