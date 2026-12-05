---
id: 01M92XNN0VD87G1YRWWK1V0EQT
created: 2026-12-05T10:58:18.77987Z
updated: 2026-12-05T13:11:45.889932Z
type: task
title: 'Connecting an Azure tenant fails: Azure won''t assign a custom role with a data action to a management group'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2452
sprint: s5b5ggc
comments:
- id: 01M930KCDKM6T4Q0YCZ1754GP4
  author: Steve Vine
  at: 2026-12-05T11:49:30.162815Z
  text: |-
    Built and merged: PR #2450 (squash 654e8b67a). No migration; all checks green first time.

    What people now see:
    - Connecting an Azure tenant works. The tenant's role ("Compass Discovery Reader", given once at the management group) has no data action and no Key Vault access, so Azure assigns it. Listing subscriptions, discovery and Defender vulnerabilities work for every subscription switched on with the tenant's app.
    - Key Vault secrets' names and dates come from a second, small role, "Compass Key Vault Metadata Reader". It lists vaults and reads each secret's metadata, never a value, and is given to the tenant's app on each subscription. Azure's built-in Key Vault Reader isn't used.
    - The tenant's Set up window shows both roles, each with "Create the role" and "Or, if the role is already there from an earlier file, update it", so a half-done tenant can be finished.
    - Once subscriptions are listed, the Key Vault role file names them. Each subscription read with the tenant's app gets its own "Give it to the tenant's app on <name>" command with the app ID filled in.
    - Until a subscription has that role (with Secrets on), its row under Azure tenants says in orange that Key Vault secrets can't be read there, with a copyable command. Secrets ▸ Discovered shows the same plain line. The Azure tile's Status gains a Secrets column, shown only when a read fell short. Discovery and vulnerabilities carry on.
    - A subscription connected on its own keeps its single role, unchanged.
    - docs/azure/README.md explains the two roles and why, ships compass-key-vault-role.json, and covers finishing a tenant set up from the older file. ADR 0103 §9 has a dated Amended block (two roles for a tenant): Steve may want to read it.

    Decisions:
    - The tenant role also drops vaults/read, so Key Vault lives entirely in the second role (one clear refusal instead of one per vault).
    - The Key Vault role file names every listed subscription, so switching one on later needs only the assignment command.
    - A test holds every role Compass offers to Azure's rule (no data action on a management-group role); the old role fails it.

    Steps for Steve, Moneypenny Production (after a release; it has the old role at root and an unassigned app compass-discovery):
    1. Sign in to az / Cloud Shell with elevated access at the root (Entra ID ▸ Properties ▸ Access management for Azure resources = Yes).
    2. Compass: Admin ▸ Integrations ▸ Azure ▸ Configure ▸ Azure tenants ▸ Connect a tenant; name + directory ID.
    3. Download the role file, then run UPDATE (not create): az role definition update --role-definition @compass-discovery-role.json. Check: az role definition list --name "Compass Discovery Reader" --query "[0].permissions[0].dataActions" prints [].
    4. Rerun the app command from the window (az ad sp create-for-rbac --name compass-discovery --role "Compass Discovery Reader" --scopes /providers/Microsoft.Management/managementGroups/<directory-id> --years 1). It reuses the app, makes a new secret and adds the assignment, printing tenant / appId / password once.
    5. Enter appId + password, Connect tenant, then List subscriptions (that's the test). If it lists nothing, wait 5 to 10 min and list again.
    6. Switch each subscription on for its company with "The tenant's app", or leave it off with a reason.
    7. Only if Azure ▸ Features ▸ Secrets is on: Set up on the tenant ▸ Download the Key Vault role file ▸ az role definition create --role-definition @compass-key-vault-role.json, then run each "Give it to the tenant's app on <subscription>" command. Warnings clear after the next clean read. For a new subscription later: re-download, az role definition update, then its assign command.
    Moneypenny Test: the same, but step 3 uses create (nothing exists yet).

    Pre-UAT on staging: the Set up window's two roles and commands; orange text in light/dark. Nothing has run against real Azure; the end-to-end connect is Steve's step on production after a release.
- id: 01M935A0F1T2MJ7J3DVJBQBC5T
  author: Steve Vine
  at: 2026-12-05T13:11:45.889688Z
  text: |-
    Pre-UAT on staging 850b3a4af (5 Dec, E2E Admin A): PASSED. The orange Key Vault warnings are COULDN'T CHECK.

    - Connect a tenant (E2E, made-up directory ID, cancelled, nothing saved): the steps appear as soon as the ID is typed. Discovery role: Download the role file, "1. Create the role", "Or, if the role is already there from an earlier file, update it", "2. Create the app registration" (create-for-rbac at the management group). Then "Key Vault secrets, for Secrets": Download the Key Vault role file, "3. Create the Key Vault role", "Or, if it is already there, update it", "4. Give it to the tenant's app on each subscription".
    - Downloaded files: compass-discovery-role.json has 28 actions, no Key Vault action, "DataActions": [], scope = the management group. compass-key-vault-role.json has only vaults/read, plus the one data action secrets/readMetadata/action.
    - Wording matches docs/azure/README.md.
    - Test Company's real "Legacy" tenant (read only): Set up fills step 4 in for PayAsGo2 with the app's ID. The Key Vault file lists the 7 listed subscriptions and leaves out the 2 no longer listed. Azure ▸ Status reads "Nothing needs attention".

    Couldn't check: the orange "Key Vault secrets can't be read" states. Steve should see them on production with Secrets on and a subscription read with the tenant's app before the second role is given.
    Nits: the Key Vault update line words it differently from the discovery one; Azure's Overview "What Compass reads" doesn't mention Key Vault secrets' names and dates.
    Screenshots: ~/compass-uat/sprint-136/COM-2452/ (01–08).
assignee: steve
label:
- bug
priority: high
task_status: review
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