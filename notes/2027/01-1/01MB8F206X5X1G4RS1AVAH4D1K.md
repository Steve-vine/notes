---
id: 01MB8F206X5X1G4RS1AVAH4D1K
created: 2027-01-01T11:09:45.053625Z
updated: 2027-01-01T20:04:13.712817Z
type: task
title: 'Inventory lists: one standard column order across Technology assets, Devices, Code and images, Data assets and Software assets; Software''s "Title" is called Name'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2806
sprint: svc4rgm
comments:
- id: 01MB94SZB1EDQW0X5AGY2KXTD1
  author: Steve Vine
  at: 2027-01-01T17:29:50.689387Z
  text: 'Done (PR #2793, merged). The five Inventory lists put their columns in one order, held by a test so a new column can''t break it. Software''s Title column is now headed Name. Anyone''s saved column choices are unaffected. Tested: 209 screen tests. Not yet on staging.'
- id: 01MB9DMN8GH7JXDM2P30ZMDJDK
  author: Steve Vine
  at: 2027-01-01T20:04:13.712563Z
  text: 'Pre-UAT on staging (E2E Test Company, 1 Jan): Passed. All five lists run Ref, Name, Kind, Status, Owner… in one order, and Software''s Title is Name.'
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** "Suggest a standard order for Technology assets, Devices, Code and images, Data assets and software assets so that columns that appear on more than one screen are always in the same order." Shown the order below and the rename: "Yes, log that as one task in sprint 147".

## The order
Each tab shows the columns it has, in this order. (T Technology assets, D Devices, C Code and images, A Data assets, S Software assets.)

**What it is**
1. Ref (T D C A S)
2. Name (T D C A S)
3. Edition (S)
4. Version (S)
5. Publisher (S)
6. Kind (T D C); Type (S)
7. Status (T D C A)

**Who and what it's for**
8. Owner (T C A S)
9. Primary user (D)
10. Business service (T C A)
11. Criticality (T)
12. Classification (T A)
13. Controlled data (A)
14. Role (A)

**Security**
15. Open vulnerabilities (T D C)
16. Missing patches (T D)
17. Patch status (D)
18. Support (T S)
19. Encrypted (T D)
20. EDR (D)
21. Managed (D)
22. Compliant (D)
23. Enabled (D)

**Where it is**
24. Environment (T)
25. Location (T)
26. Deployment (S)
27. Technology assets (A); On (S)

**Hardware**
28. OS (D)
29. Form (T)
30. Make (T D)
31. Model (T D)
32. Serial number (T D)

**Approval and licences**
33. Approved (S)
34. Licence model (S)
35. Licences (S)
36. Annual cost (S)

**Recovery, sources and dates**
37. RTO (T)
38. Sources (T D C)
39. Discovered by (T)
40. Last seen (D)
41. Last verified (T A)
42. Next review (T A S)
43. Info (T)

## Fix
1. Put the five lists in that order, and the Columns picker where a tab has one.
2. Software's **Title** column is headed **Name**. "Type" and "On" keep their names, as they mean something different there.
3. Keep the order in one place, with a test that fails if any of the five lists puts shared columns in another order, so a new column has to be placed.
4. Column ids stay, so everyone's saved choices, sorts and links still work. Which columns show, who sees them, and what a narrow window leaves out don't change. Software's tick boxes stay first.

## Done when
- Any two tabs side by side show their shared columns in the same sequence.
- Someone with columns already hidden or ticked keeps those choices.

Last of the column tasks: after COM-2799, COM-2800, COM-2801, COM-2803, COM-2804 and COM-2805, which add or change columns. It replaces any position those give. Independent: screen only. Not started: waiting for Steve.