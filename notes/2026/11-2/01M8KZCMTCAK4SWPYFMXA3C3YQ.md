---
id: 01M8KZCMTCAK4SWPYFMXA3C3YQ
created: 2026-11-29T15:39:44.332285Z
updated: 2026-11-29T21:12:19.343028Z
type: task
title: 'A technology asset''s Details tab shows what its server reports through the agent: operating system and build, processor, cores, memory, make, model, serial number, last started and last read, with "Use the server''s" where the asset''s own record is empty or differs'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2277
sprint: srsrrbg
comments:
- id: 01M8M48HQB225X00TGJHP8424C
  author: Steve Vine
  at: 2026-11-29T17:04:52.970822Z
  text: |-
    Built: PR #2281, merged to main (5a36aedf; goes to staging with the sprint's deploy).

    What people now see: a technology asset's page has a "Reported by the server" card for each server beneath it that reports through the agent. It is read-only and labelled "Server agent · mpwxautomate.moneypenny.local · read 29 Nov 2026". It shows:
    - operating system with version and revision (e.g. "Microsoft Windows Server 2019 Datacenter 10.0.17763.9487"), and build;
    - installed on and last started;
    - make, model, serial number, and form (Virtual or Physical, by the same rule as COM-2271);
    - processor × cores, memory and IP addresses.

    Each read updates the card.

    The asset's own make, model, serial number and form are never changed by a read. Where the asset's value is empty or differs, "Use the server's" sits beside the server's value; where they differ, "This asset records …" shows next to it. One click copies the server's value into the asset's record. Form is offered only while the asset's is Not recorded. Only people who manage the register get the button. Owners see the card read-only in the portal.

    Polaris includes what each server reports when it reads an asset, labelled as the server's own words.

    The "Seen by" line for a server known only through the agent now reads "last read <day>". Before, its "last seen" was the day it joined.

    Differs from the task:
    - History: using the server's value shows in the asset's history as an ordinary change by the person, not "from the server agent". Recording that it came from the server needs a change to what the asset's update accepts, which is an API change, so I left it out. It's worth a small follow-up task on the chain if you want it.
    - "Read" shows the day, not the time: the agent keeps only the day of its last read in what the page receives.
    - Memory: it is left out below 0.25 GB. COM-2270 has since landed, so a new read shows real memory, and an old 0.0 GB reading never shows.
    - Placement: the asset page has no separate Details tab. The card sits right after "Seen by".

    For Steve to look at: AST-71 on staging. Check the card's values (OS line, Xeon Gold 5416S × 4, serial number, last started 14 Nov), and that "Use the server's" sits beside its empty make, model, serial number and form. Using one should fill the asset's record.
- id: 01M8MJDM4FDDQGM6GA7FZRQHYK
  author: Steve Vine
  at: 2026-11-29T21:12:19.342814Z
  text: |-
    **Passed** (pre-UAT, 29 Nov, as E2E Admin A in E2E Test Company)

    What I did and saw on AST-71 (mpwxautomate.moneypenny.local), after pressing Read now so every server had answered this build's questions:
    - A **Reported by the server** card sits right after "Seen by", labelled "Server agent · mpwxautomate.moneypenny.local · read 29 Nov 2026", with the note that the asset's own make, model, serial number and form stay as recorded.
    - It shows: Operating system "Microsoft Windows Server 2019 Datacenter 10.0.17763.9487"; Build "17763, update build revision 9487"; Installed on 25 Jan 2022; Last started 14 Nov 2026; Make Microsoft Corporation; Model Virtual Machine; the serial number (2039-3317-…); Form Virtual; Processor "Intel(R) Xeon(R) Gold 5416S × 4"; IP addresses 10.0.0.62, 172.17.80.1.
    - Memory is left out, as the Built comment says (the server reports none it can use, see COM-2270).
    - **Use the server's** sat beside make, model, serial number and form, all four empty on the asset. I used it on Make only: the button went and the asset's record took "Microsoft Corporation" (the history line is under COM-2285). Model, serial number and form still offer it.
    - The Linux test server AST-69 shows the same card with what a container reports (OS line, last started, processor; make, model and serial "—").

    One small thing, not a defect: straight after using the button, the page's Audit trail didn't show the new line until I reloaded the page.

    Screenshots: ~/compass-uat/133/COM-2277/ (ast71-full-before, ast71-after).
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent**, unless the asset's API needs the reported facts added, in which case it joins the end of the chain. Steve raised it on 29 Nov. Follows COM-2205. Goes with COM-2271 (a sensible proposal when the asset is made) and COM-2275 ("Seen by").

## Why
mpwxautomate (AST-71) reports its operating system and build, processor, cores, memory, make, model, serial number, install date and last start through the agent. None of it shows on the asset's **Details** tab. Its own make, model and serial number are empty, and the facts are visible only on the discovered entry. Someone looking at the asset can't see what the machine actually is.

## What people see
- **A "Reported by the server" card on Details:** each server reporting through the agent beneath the asset gets one, read-only, labelled with the source and when it was last read ("Server agent · mpwxautomate.moneypenny.local · read 29 Nov 10:52"). It shows:
  - operating system, version, build and revision;
  - installed on and last started;
  - make, model and serial number;
  - processor and cores, memory;
  - IP addresses.

  Several servers beneath one asset give one card each. It stays in step: each read updates it, and nothing on it can be edited.
- **The asset's own record stays a person's.** Make, model, serial number and form remain the asset's recorded values, never overwritten by a read. Where the asset's value is **empty**, or **differs** from what the server reports, the card offers **Use the server's** next to that value. That copies it into the asset's record, in its history as "from the server agent".
- **Form:** where Form is Not recorded and the server's model says it's a virtual machine (Hyper-V "Virtual Machine", VMware, KVM/QEMU, Xen) or a physical make, the card offers "Use the server's: Virtual" (or Physical), with COM-2271's rules.
- **Memory** shows correctly once COM-2270 is fixed. Until then the card leaves it out rather than showing 0.0 GB.
- **Polaris:** reading an asset includes what its server reports, labelled as such.

**Assumption (my call):** the asset's own fields are never filled automatically on an existing asset. A person's record wins, and the card makes copying one click. COM-2271 fills them when the asset is first made from the server.

## Notes (technical)
- The facts are already kept on the discovered resource (agent_* facts). Read them through the asset's attached agent resources. No new collection is needed.
- Reuse the labels the discovered entry uses ("…, as the server reports it").

**Done when:** on staging, AST-71's Details tab shows the Reported by the server card with Windows Server 2019 Datacenter 10.0.17763.9487, Xeon Gold 5416S × 4, the serial number, "last started 14 Nov", and "Use the server's" beside its empty make, model, serial number and form; using one fills the asset's record and its history says so.