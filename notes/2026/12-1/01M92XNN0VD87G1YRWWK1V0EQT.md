---
id: 01M92XNN0VD87G1YRWWK1V0EQT
created: 2026-12-05T10:58:18.77987Z
updated: 2026-12-05T10:58:51.684936Z
type: task
title: 'Connecting an Azure tenant fails: Azure won''t assign a custom role with a data action to a management group'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2452
sprint: s5b5ggc
assignee: steve
label:
- bug
priority: high
task_status: active
---
**Found by Steve, 5 Dec, setting up Azure on production** (Admin ▸ Integrations ▸ Azure ▸ Configure ▸ Azure tenants ▸ Connect a tenant). The role was created; the second command Compass gives then fails:

```
Creating 'Compass Discovery Reader' role assignment under scope '/providers/Microsoft.Management/managementGroups/<directory-id>'
(InvalidCreateRoleAssignmentRequest) Role assignments to Management Groups can not be made to custom role definitions with DataActions
```

**So no tenant can ever be connected with the setup Compass gives.** Azure refuses to assign any **custom** role that has a data action at a management group. Compass's role has one: `Microsoft.KeyVault/vaults/secrets/readMetadata/action`, which the Secrets feature uses to list Key Vault secrets' names and dates (ADR 0141 §13, COM-1570). At a single subscription the same role is accepted, so connecting one subscription at a time is unaffected.

## Where
- `core/azure_role.py` → `role_definition(…, scope=…)` always includes `"DataActions": sorted(SECRETS_DATA_ACTIONS)`, also for a management-group scope.
- `api/v1/azure_tenants.py:167` → `get_azure_tenant_setup` uses `role_json(scope=management_group_scope(tenant_id))` and `create_tenant_app_command(scope)`.
- `docs/azure/README.md` → "Connecting a whole tenant instead" promises the same steps.
- `tests/test_azure_role.py` keeps the shipped file in step with the code, but nothing checks Azure's rule.

## What people see after the fix
- **The tenant's role has no data action**, so it can be assigned at the management group. With it, Compass lists the subscriptions, and discovery and Defender vulnerabilities work for each subscription switched on with the tenant's app.
- **Key Vault secrets' names and dates for a tenant connection come from a second, small custom role**: just `Microsoft.KeyVault/vaults/read` plus the `secrets/readMetadata/action` data action, no value. The setup window offers it with a command to **assign it on each subscription** (custom roles with data actions are allowed at subscription scope).
  - Its assignable scopes are the subscriptions, so the file is filled in from the subscriptions Compass has listed.
  - When a subscription is switched on with the tenant's app and Secrets is on, Compass says it needs that role on the subscription and gives the command.
  - Don't use Azure's built-in Key Vault Reader: it carries management actions (deployments, alert rules, support), and the app would no longer be strictly read-only.
- **Until a subscription has the Key Vault role,** Secrets ▸ Discovered and the Azure tile say plainly that Key Vault secrets can't be read there and how to fix it, instead of failing silently. Discovery and vulnerabilities carry on.
- **The setup window, the role file and the guide (`docs/azure/README.md`) all agree.** The tenant section explains the two roles and why there are two.
- **A tenant half set up before the fix can be finished.** Moneypenny Production already has `Compass Discovery Reader` (with the data action) at its root management group, and an app `compass-discovery` with no role assignment. The window offers `az role definition update` for the new file alongside `create`, so re-running the app command completes it.
- A subscription connected on its own keeps its single role, data action included, unchanged.

## Notes
- Consider a test that a role file meant for a management-group scope has no `DataActions`, so this can't come back.
- If the tenant setup response changes shape (two roles, two commands), that's an API change and it joins the chain.

## Done when
- The tenant setup gives a role with no data action, assignable at a management group, plus the separate Key Vault role and its per-subscription command.
- The guide and window match.
- Tests cover both role files and the management-group rule.
- Steve can then connect Moneypenny Production and Test on production (he's waiting for this fix).