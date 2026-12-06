---
id: 01M95CW0X8AGZK9WQBC5PT30WX
created: 2026-12-06T10:02:25.064442Z
updated: 2026-12-06T10:38:37.555936Z
type: task
title: The Azure cards no longer blame the Key Vault role for a subscription Compass hasn't read yet
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2462
sprint: s5b5ggc
comments:
- id: 01M95EY9ESYYZBZZEF6B5FQ45B
  author: Steve Vine
  at: 2026-12-06T10:38:36.50579Z
  text: |-
    Built and merged: PR #2459 (squash 4add0290e). No migration; small API change (schema.d.ts regenerated): a "not read yet" flag on the tenant's subscriptions, and a link target on refused reads. Every check green first time.

    What people now see:
    - A subscription switched on with the tenant's app that hasn't been read yet shows no orange warning. Its row under Azure tenants (and on the wizard's Subscriptions step) says, in grey: "Key Vault secrets not read yet: read with the next pass."
    - One refused for want of the role keeps the orange line, now worded "Key Vault secrets can't be read here: the tenant's app needs the Key Vault role on this subscription. Discovery and vulnerabilities carry on." **Set up Key Vault** opens the wizard at its Key Vault step.
    - Secrets ▸ Discovered and the Azure tile's Status show the same Set up Key Vault link beside a read refused for the role (only for people who can set up Inventory). A subscription not read yet shows no Secrets line there.
    - Other refusals (vault unreachable, vault on access policies) are shown as they are and never blamed on the role.
    - The tenant card, Secrets, the tile and the wizard now sort each subscription the same way, so they always agree. docs/azure/README.md updated.

    Notes: Secrets ▸ Discovered and the tile already showed only failed reads, so the tenant card was the only screen with the bug; the other two gained the link. No Read now beside "not read yet" (there's no Key Vault read-now today). Polaris doesn't report Key Vault state, so it's unchanged.

    Pre-UAT on staging: the grey and orange lines and the link, light and dark. Real Azure (a newly switched-on subscription showing "not read yet" until its first pass) is Steve's on production after a release.
assignee: steve
label:
- bug
priority: medium
task_status: review
---
**Fix-forward on COM-2452/2458**, from Steve on production (6 Dec 08:56, comment on COM-2458).

## What happens
After finishing set-up, each of the three new tenant subscriptions showed the orange line "Key Vault secrets can't be read here until the tenant's app has the Compass Key Vault Metadata Reader role on this subscription… If the role was made before this subscription was listed, update it from Set up first." None of them had been read yet. The check behind that line counts a subscription with no Key Vault read yet the same as one refused for want of the role, so it blames the role before Compass has tried.

The wizard (COM-2458) already tells these apart ("Not read yet" is not Needs attention). The tenant card's orange line, the Secrets ▸ Discovered line and the Azure tile's Status Secrets column still use the old check.

## What people see after the fix
- **Not read yet:** no orange warning. Where a line shows at all, it reads plainly, e.g. "Key Vault secrets not read yet: read with the next pass" (with Read now where the card has it).
- **Refused for want of the role:** the orange line as today, with the command, and linking to the wizard's Key Vault step.
- The same distinction everywhere the warning appears (tenant card, Secrets ▸ Discovered, the Azure tile's Status), and in Polaris's answer if it reports it.

## Done when
- A subscription switched on with the tenant's app and not yet read shows no role warning on any of those screens; one refused for the role still does.
- Tests cover both cases.

Independent; no migration.