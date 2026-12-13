---
id: 01M9RB3YZ8DPTQHRXYMW8201MF
created: 2026-12-13T18:37:22.280405Z
updated: 2026-12-13T20:36:04.297403Z
type: task
title: 'Inventory ▸ Devices: simpler pills — good, bad or last seen too long ago, with one age setting; Compliant from Entra ID only; Patch status says Patches due or Patches overdue'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2546
sprint: sajrxtp
comments:
- id: 01M9RDV2B8TKYH5K948EZ98RDB
  author: Steve Vine
  at: 2026-12-13T19:24:56.552068Z
  text: |-
    Built and merged to main (PR #2535). Not on staging yet: it goes with COM-2544 and COM-2545.

    What changed
    - The five pills say green, purple, red, amber or Unknown as in the tables above, in the list and the device window, and show "120d ago" from 7 days. A screen reader hears "Managed, last seen 120 days ago".
    - Compliant follows Entra ID only, aged by the MDM that lists the laptop. Encrypted follows the MDMs. Disagree is gone: the most recent answer wins.
    - Unmanaged and No EDR show no number when nothing lists the laptop. The hover says which source last had it and when.
    - Settings ▸ Old information is one number, starting at 7, and a change to it is in the activity log.
    - Filters, counts, sorting, saved links, the checks and Polaris use the same answers and words. A saved link asking for Disagree shows everything; one using an answer's old name finds it under the new one.

    Decided along the way
    - A company with no MDM feed still has Managed and Encrypted judged by whatever answers them, so its laptops don't all turn red.
    - An MDM that lists a laptop but doesn't say it manages it counts as Unmanaged, as before.

    For the release notes
    - The ten old age limits go, with whatever was chosen in them. The new setting starts at 7 days.
    - Counts on CHB-37, 38, 39 and 40 will move at the first run after the upgrade.

    Tested: each row of each table, both sides of 7 days, MDMs that differ, a tool that dropped the laptop, and Entra ID's lagging date.
- id: 01M9RHXA29SBVDWMPQAQG80NKD
  author: Steve Vine
  at: 2026-12-13T20:36:04.297196Z
  text: |-
    Claude's check on staging, 13 Dec, build staging-20261213-2011, E2E Test Company: Passed, apart from the items under Couldn't check.

    Seen
    - Managed, Encrypted, EDR and Patch status show green, red and Unknown, and amber Patches due, on the fake laptops. E2E-LT-07, not seen for 60 days, is purple "60d ago" for Managed, Encrypted and Patch status, and red "Agent faulty 60d ago" for EDR.
    - Compliant is green or purple with an age on real Entra ID devices, and red with an age on others. The fake laptops read Unknown, as none of them is in staging's Entra ID.
    - Unmanaged and No EDR show no number. The hover names the source and when it last saw the laptop.
    - Each filter offers its own answers, then "Not seen for 7 days" and Unknown. Disagree is gone, and a saved link asking for it shows everything.
    - Sorting by Managed puts the longest unseen first.
    - Old information is one number, at 7 days.
    - I reran CHB-37 to CHB-41 for this company. All finished, and CHB-39 and CHB-41 fail exactly the laptops whose pills are red.
    - Readable in light and dark.

    Couldn't check
    - Purple EDR, amber and red Patch status with an age, and "last had it" on a dropped laptop: they need the new fake laptops (E2E-LT-13 to 18) or a laptop a tool has dropped. Covered by automated tests.
    - Saving a new number of days: the setting applies to every company, so I left it alone. Covered by automated tests.
    - Polaris's answers. Covered by automated tests only.

    Screenshots: ~/compass-uat/sajrxtp/COM-2546/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
Steve's design, 13 Dec 2026, after going through all five columns on production (v0.45.0) and finding them confusing. Agreed with the four changes marked † below.

Replaces the pills and the age limits of COM-2542, and parts of COM-2538, COM-2540 and COM-2541.

## The one idea
- **Green:** good, and seen in the last 7 days.
- **Purple:** the last answer was good, but the laptop hasn't been seen for 7 days or more.
- **Red:** bad, however old. It also shows its age from 7 days †.
- **Grey text, Unknown:** no answer either way.
- **Age** always reads **"120d ago"** † (not "120d", which could mean "managed for 120 days"), and always means how long since the laptop was last seen.
- **Nothing is discarded.** An old answer stays, with its age.

## The pills

**Managed**
| Pill | When |
|---|---|
| Green **Managed** | Intune or Jamf Pro manages it, seen in the last 7 days |
| Purple **Managed 120d ago** | The same, not seen for 7 days or more |
| Red **Unmanaged** | Neither lists it, or one lists it but says it isn't managing it |

**Compliant**: only Entra ID answers
| Pill | When |
|---|---|
| Green **Compliant** | Entra ID says yes, seen in the last 7 days |
| Purple **Compliant 120d ago** | Entra ID says yes, not seen for 7 days or more |
| Red **Not compliant** | Entra ID says no |
| **Unknown** | Entra ID doesn't say, or doesn't list it |

† The days are counted from when **Intune or Jamf Pro** last saw it, and from Entra ID's own date only when neither lists it. Microsoft updates Entra ID's date about every 14 days, give or take 5. Of 332 laptops an MDM saw in the last 7 days, 111 had an Entra ID date 7 or more days old, so a third of live laptops would have gone purple.

**Encrypted**: Intune or Jamf Pro answers
| Pill | When |
|---|---|
| Green **Encrypted** | Says yes, seen in the last 7 days |
| Purple **Encrypted 120d ago** | Says yes, not seen for 7 days or more |
| Red **Not encrypted** | Says no |
| **Unknown** | No answer either way |

**EDR**: the first that applies
| Pill | When |
|---|---|
| Red **Active threats** | Unresolved threats reported |
| Red **Agent faulty** | The EDR has it, but says its agent is disabled, broken or removed |
| Green **Protected** | The agent works, seen in the last 7 days |
| Purple **Protected 9d ago** | The same, not seen for 7 days or more |
| Red **No EDR** | The EDR doesn't list it |
| **Unknown** | No answer either way |

**Patch status**
| Pill | When |
|---|---|
| Green **Up to date** | No patch that counts is missing, seen in the last 7 days |
| Purple **Up to date 120d ago** | The same, not seen for 7 days or more |
| Amber **Patches due** † | A patch that counts is missing, within the days allowed in Device patching |
| Red **Patches overdue** | One has been missing for longer than that |
| **Unknown** | Automox doesn't list it |

- Amber keeps its colour and shows its age like red.
- How long the oldest patch has been missing moves from the pill to the hover.

## Also
- **No number on a pill when nothing lists the laptop** (Unmanaged, No EDR): there's no date to count from. If a tool had it and dropped it, the hover says so: "SentinelOne last had it 21 Nov 2026". SentinelOne seems to drop quiet laptops at about 21 days, so a quiet one goes from Protected 20d ago to No EDR.
- **Disagree goes.** Where Intune and Jamf Pro both answer and differ, the most recent answer wins.
- **Hover** keeps saying which source answered and when it last saw the laptop.
- **Settings ▸ Old information** becomes one number for all five columns: "Show an answer's age when the laptop hasn't been seen for [7] days". Every "Discarded at" goes.
- **Filters:** each box offers its own answers, then "Not seen for 7 days" (whatever the setting is) and Unknown. Disagree goes. Saved links still open: one asking for Disagree or a retired answer shows everything rather than nothing.
- **Sorting** a column keeps each answer together, longest unseen first within it.
- **Missing patches** column shows its number however old the answer is.

## The checks
- "Workstations are managed" (CHB-37) and "Workstations run EDR" (CHB-40) no longer fail a laptop only for being quiet. "Workstations report in" (CHB-43) still fails one a tool hasn't seen for 30 days. Agreed with Steve.
- "Workstations meet device policy" (CHB-38) follows Entra ID only.
- "Workstation disks are encrypted" (CHB-39) and "Workstations are patched" (CHB-41) follow the pills: red fails; green, purple and amber pass.
- Their descriptions and failure wording change to match. Counts will move at the first run after the upgrade: say so in the release notes.

## Done when
- [ ] Every pill above shows in its case, with its colour and age, in the list and in the device window.
- [ ] Compliant's age comes from the MDM where one lists the laptop, and from Entra ID only otherwise.
- [ ] One age setting for every company, starting at 7. The release notes say the old limits have gone, and a change to the setting is in the activity log.
- [ ] Filters, counts, sorting, saved links and the dashboards that link here all work with the new answers.
- [ ] The checks, Polaris and the export use the same answers and words as the screen.
- [ ] A patch that counts but has no date reads Patches due, and the hover says the source doesn't say since when.
- [ ] Readable in light and dark, on a phone, and by a screen reader ("Managed, last seen 120 days ago"). Colour is never the only sign.
- [ ] Amendment to ADR 0195.
- [ ] Tests for each row of each table, both sides of 7 days, MDMs that differ, a tool that dropped the laptop, and Entra ID's lagging date.
- [ ] Staging: an E2E laptop for each pill.

## Expect on production
- The nine Macs reading Disagree turn red: Jamf Pro says compliant, Entra ID says not. No Mac named MAC-… is compliant in Entra ID. The likely cause is Jamf Pro's result not reaching Entra ID; not confirmed.
- About 180 laptops go from Unknown to purple Managed.
- A lot of purple after Christmas.

## Notes
- On the chain: a migration (the age settings) and an API change.
- ADR 0147 §9: no code may name a service. "Intune or Jamf Pro" is every feed that answers Managed, "SentinelOne" every feed that answers Protected, "Automox" every feed that answers patches. Entra ID is the directory.
- Feeds still send Compliant, and the device window's sources still show what each one says. It just doesn't decide the pill, so no feed needs changing or approving.
- Goes with COM-2543 (lower-case d), COM-2544 (the hover's "with no severity") and COM-2545 (Missing patches section). Best built before COM-2544 and COM-2545, as both word the same hover and days.
- Code: `core/inventory_device_answers.py`, `core/inventory_device_rules.py`, `core/checks/devices.py`, `models/inventory_settings.py`, `assistant/tools/inventory_settings.py` and `inventory_technology.py`, and on screen `devices/AnswerPill.tsx`, `devices/answers.ts` and `OldInformationCard.tsx`.
