---
id: 01M95CW0X8AGZK9WQBC5PT30WX
created: 2026-12-06T10:02:25.064442Z
updated: 2026-12-06T10:02:33.275238Z
type: task
title: The Azure cards no longer blame the Key Vault role for a subscription Compass hasn't read yet
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2462
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: medium
task_status: active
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