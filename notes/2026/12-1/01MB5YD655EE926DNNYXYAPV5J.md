---
id: 01MB5YD655EE926DNNYXYAPV5J
created: 2026-12-31T11:40:16.933988Z
updated: 2026-12-31T14:32:46.872019Z
type: task
title: 'Internet-facing is Yes, No or Unknown: Compass sets it when it can tell, and a public address typed in by a person counts'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2784
sprint: svc4rgm
comments:
- id: 01MB61K7ATKMZBT1Q9TSNRP4S6
  author: Steve Vine
  at: 2026-12-31T12:36:00.474724Z
  text: |-
    Built: PR #2756. Tests cover each "Done when" line.

    Production assets whose answer changes to Yes at the release (each has a typed-in address labelled Public, and nobody has set Internet-facing), read from production on 31 Dec:
    - AST-22 C8Development (38.101.210.151)
    - AST-23 C8Development-Clone (97.80.153.172)
    - AST-45 VNAPPHOST (97.80.153.168)
    - AST-49 CVX-DASH-NEXTPBX (38.101.210.154)
    - AST-51 CVX-ICINGA (97.80.153.167)
    - AST-57 MPUSASQLDS (13.82.58.57)
    - AST-151 TestWebServicesVM (194.73.43.199)

    A critical known exploit on any of these is then due in 2 days, not 7. AST-177 is already set to Yes by a person and stays so. If any of the seven isn't reachable from the internet, set it to No before or after the release: Compass keeps a person's answer.
- id: 01MB6891GRFA289DSNKX643HYS
  author: Steve Vine
  at: 2026-12-31T14:32:46.871863Z
  text: |-
    Pre-UAT on staging 33cd8ebda, 31 Dec, E2E Test Company, as the test admin: Passed.
    - New asset with only an internal address: Unknown. Added a Public address by hand: Yes, "Set by Compass: public address 203.0.113.9".
    - Edited its notes and saved: still Compass's Yes. Set No: "Set by a person. Compass found: Yes (…)". Chose Unknown: back to Compass's Yes. Removed the address: Unknown.
    - The setting offers Yes, No and Unknown only.
    - Gave mpwxautomate (missing an exploited Critical) a public address: its patch moved to the 2-day row on the Overview and that row's list held it alone. Address removed again, and it moved back.
    Test asset deleted. Not checked: "stays No after the next read" from a live source (covered by automated tests).
    Screenshots: ~/compass-uat/sprint-147/COM-2784/
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Steve, 31 Dec 2026 (testing production):** "Is the fact that 'Critical, known exploited, internet-facing (2 days)' shows nothing due to the current way it's calculated? Seeing as we know there are known exploits." Then: "AST-177's internet facing setting says 'As discovery finds' - what does that mean?" Then: "Yes, log that task in sprint 147. I'll change the setting manually."

Then: "Actually amend that last task - 'As discovery finds' is just misleading, it suggests something is going to happen. It should be either 'Yes', 'No' or 'Unknown'. Compass can change it itself if it knows it is one or the other but leaves it as unknown if it can't tell."

## What's wrong
On production, 11 servers are missing the patch for a critical, known-exploited vulnerability (CVE-2026-105519, IIS), but the 2-day row on Patching against targets is empty, as none of them counts as internet-facing.

AST-177 (`mpwxexchange`) has a public address, 194.73.43.200, labelled Public and entered by a person. Compass's answer for it is "Not known", which counts as not internet-facing, so it gets the 7-day deadline.

1. The setting (`ContainerModal.tsx`) offers "As discovery finds", Yes and No. The first isn't an answer, and suggests something is about to happen.
2. `core/internet_facing.py` `found` only counts a public address that discovery added (`ContainerIpAddress.discovered.is_(True)`). One typed in is ignored. Discovery can't see an on-premises server's public address, so typing it in is the only way Compass can learn it.

## Fix
1. **The setting is Yes, No or Unknown**, and always shows the asset's actual answer. "As discovery finds" goes.
2. **Compass sets Yes or No itself when it can tell**, from what it reads and from the asset's addresses, and changes it when that changes. When it can't tell, it's Unknown.
3. **A person's Yes or No stays:** Compass never overwrites it. Choosing Unknown hands it back to Compass, which sets it if it can tell. (Assumption, told to Steve.)
4. Under the setting, say where the answer came from: "Set by Compass: public address 194.73.43.200", or "Set by a person", with what Compass found if that differs, as now.
5. Saving the asset without touching the setting must not turn Compass's answer into a person's.
6. **An address labelled Public counts as Yes, whoever added it.**
7. "Unknown" replaces "Not known" for this answer wherever it shows, Polaris included. Unknown still counts as not internet-facing for deadlines.
8. The same answer is used everywhere it is read: the asset, its deadlines, Patching against targets, Vulnerabilities and Polaris.

Assets on "As discovery finds" today become Yes, No or Unknown by these rules. Those a person set keep it.

**Before release, list for Steve the production assets whose answer would change**, as their deadline for a critical known exploit drops from 7 days to 2.

## Done when
- The setting offers only Yes, No and Unknown, and shows the real answer on opening.
- An on-premises asset with a typed-in Public address, and nothing chosen, shows Yes and gets the 2-day deadline. Removing the address puts it back to Unknown.
- A person's No on that asset stays No after the next read. Choosing Unknown lets Compass set it back to Yes.
- Editing something else on the asset and saving leaves the setting Compass's.
- An internal address, typed or discovered, never makes it Yes.

Steve is setting AST-177 to Yes himself. On the chain if the API's values or wording change; no migration expected.