---
id: 01MBATE7BBKF8CTBCQQB8SQE16
created: 2027-01-02T09:07:08.779922Z
updated: 2027-01-02T11:41:33.080062Z
type: task
title: 'Software register: a Windows release with no edition named reads Out of support while some editions are still supported'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2842
sprint: svc4rgm
comments:
- id: 01MBAXARR2HG2HZSRFP9M3Q6D9
  author: Steve Vine
  at: 2027-01-02T09:57:41.249877Z
  text: |-
    Done in PR #2814, merged to main 2 Jan 2027 (not yet on staging).

    A Windows release recorded with no edition (such as "Windows 11 24H2") reads Out of support only once every edition except LTSC is out of support. Between Home and Pro's last day and Enterprise and Education's, it reads Support unknown, with the reason and both dates: "It depends on the edition: support ended 13 Oct 2026 for Home and Pro, and runs to 12 Oct 2027 for Enterprise and Education".

    The same answer is used everywhere support is read: the Software register and its chips, the Overview, an asset's support, checks, workflows, out-of-support findings and Polaris. Entries that name an edition, or whose dates a person typed, are unchanged. ADR 0150 is amended.
- id: 01MBB38YGR8Z61RVWM4E1SW3TJ
  author: Steve Vine
  at: 2027-01-02T11:41:33.079916Z
  text: |-
    Pre-UAT on staging (28e87d0a5), E2E Test Company: **Couldn't check**

    The rule applies to a Windows 10 or 11 release that discovery found without an edition. Staging has none: its four matched Windows releases all name theirs (Windows 11 Pro 24H2 still reads Out of support, ended 13 Oct 2026, which is right).

    I tried clearing that entry's edition by hand. It keeps Pro's date, because discovery itself named it Pro. I put the edition back, and deleted two entries I had added to try it.

    **For Steve:** on production after the release, a "Windows 11 24H2" software asset with no edition should read Support unknown and say it depends on the edition, with both dates. The automated tests cover it.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
Found checking production's Inventory ▸ Overview, 2 Jan 2027 (v0.74.0).

## What's wrong
"Windows 11 24H2" (SFT-130, no edition, 70 devices) reads Out of support, dated 13 Oct 2026: Home and Pro's date. Enterprise and Education are supported for longer. Inventory ▸ Devices doesn't guess: where no source names the edition, a device is out of support only once support has ended for every edition but LTSC. So the two screens disagree, and the Overview's Out of support software (75) is one too many.

## To do
Use the Devices rule on the Software register: a Windows client release with no edition is out of support only once every edition but LTSC is. Until then, say that it depends on the edition, with both dates. The Overview, the register's filter, an asset's support and Polaris all follow.

## Know before
- The Devices rule is in `core/inventory_device_support.py`. The entry's date is followed from endoflife.date.
- Windows 11 23H2 with no edition stays Out of support: every edition has ended.
- Entries that name an edition don't change.
- Separate fault, not part of this: AST-177 (the Exchange server, Windows Server 2025) has SFT-130 on it because Compass keeps an operating system from its linked Entra ID device (DEV-1880), which is read as Windows 11.

## Done when
- SFT-130 no longer reads Out of support, and says why.
- The register and Devices agree for every Windows client release.
- The Overview's count equals the list it opens.