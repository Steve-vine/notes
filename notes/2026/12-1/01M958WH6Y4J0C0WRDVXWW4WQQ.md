---
id: 01M958WH6Y4J0C0WRDVXWW4WQQ
created: 2026-12-06T08:52:47.45432Z
updated: 2026-12-06T11:45:59.809972Z
type: task
title: Connecting Azure is a step-by-step wizard that knows what's done, for a tenant and for a single subscription, and can be run again to change it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2458
sprint: s5b5ggc
comments:
- id: 01M95946AZ5P5R85122W8DXKBK
  author: Steve Vine
  at: 2026-12-06T08:56:58.463159Z
  text: |-
    From production, 6 Dec 08:56 (Steve): after finishing every step, each of the three tenant subscriptions (CSP SoftCat, MP Marketing Data, MP resource pool) showed: "Key Vault secrets can't be read here until the tenant's app has the Compass Key Vault Metadata Reader role on this subscription… If the role was made before this subscription was listed, update it from Set up first."

    None of them had been read yet (last read empty). _wanting_key_vault_role counts a subscription with NO Key Vault read yet the same as one REFUSED for want of the role, so the warning blames the role before Compass has tried. In the wizard, "not read yet" must be Can't check yet (offer Read now), and "refused" must be Needs attention, naming the vaults. Any message that stays on the cards should make the same distinction.
- id: 01M95CTGFW83SBVBDT8EP939Y6
  author: Steve Vine
  at: 2026-12-06T10:01:35.484173Z
  text: |-
    Built and merged: PR #2456 (squash 8aca1ef2a). No migration; every check green first time.

    What people now see:
    - Connect a tenant and Add subscription open a full-page wizard like the report wizard, with the steps down the left. Tenant: Tenant, Before you start, Discovery role, App and secret, Subscriptions, Key Vault secrets (optional), Features and finish. Subscription: Subscription, Role, App and secret, Company and environment, Features and finish.
    - Each step reads Done, Needs attention, Not started or Can't check yet; a step needing attention says why at the top.
    - Set up on a tenant or subscription reopens at the first step needing attention, or at the summary when all is well. Any step can be opened from the list.
    - Key Vault secrets stays locked until at least one subscription is switched on with the tenant's app; until then no Key Vault role file is offered, so it can't carry `<subscription-id>`.
    - Things that need you later open the right step: an expired secret → App and secret (renew command with the app ID filled in); a role behind the file → the role step (listing what couldn't be read); a new subscription → Subscriptions; Key Vault unreadable → Key Vault secrets, with each subscription's command and state (Reading, Role missing, Vault not reachable, Vault on access policies, Not read yet).
    - Nothing is saved until Save and test, which saves the tenant (and lists its subscriptions) or the subscription; the wizard carries on as that record's own.
    - Finish: the Vulnerabilities and Secrets switches, what each subscription's last read found (Defender plans included), anything still needing attention linked to its step, and for a tenant "Turn elevated access off now".
    - The tenant and subscription cards keep their lists and buttons and gain Set up; the old set-up windows are gone. docs/azure/README.md follows the wizard; ADR 0103 has an Amended 2026-12-06 block.

    Decisions for Steve:
    - A subscription's company is fixed: to read it for another company, remove it and add it again (the wizard says so).
    - A subscription read with its tenant's app shows "covered by the tenant" on its Role and App steps, with "Open the tenant's set-up"; it can still be given an app of its own.
    - Compass can't see whether the Key Vault role file names every subscription, so a subscription with the role missing tells you to update the role, then assign it.
    - Before you start stays "Can't check yet" until the tenant connects (Compass can't see elevated access), then reads Done.
    - The Browser smoke now opens the Connect a tenant page (read only).

    Pre-UAT on staging: the wizard for the smoke accounts, light and dark. Real Azure (expired secret, role behind, firewalled or access-policy vaults, a new tenant through to a real listing) is Steve's on production after a release.
- id: 01M95JSP012KWJ8E2V9JDYMRH7
  author: Steve Vine
  at: 2026-12-06T11:45:59.809725Z
  text: |-
    Pre-UAT on staging (main 50ad402cc), E2E Test Company as E2E Admin B: **Passed**, with one minor defect (fixed forward in a new task). A real Azure connection is Couldn't check.
    - Old windows gone: Connect a tenant and Add subscription open full pages (/admin/integrations/azure/tenants/new, …/subscriptions/new). The cards keep their lists; rows have Read now, Set up and Remove (a tenant also List subscriptions and Switch on / Leave off); a broken row offers "Fix it in set-up".
    - Tenant: 7 steps with state pills. Back/Next work, Next waits for the name and directory ID, every step opens from the list, and ?step= survives a refresh.
    - Key Vault secrets is Locked on a new tenant: "Switch at least one subscription on with the tenant's app first, at Subscriptions…". No download and no `<subscription-id>` anywhere. On Test Company's real tenant (read only) it unlocks, and the downloaded role file lists 7 real subscription scopes, no placeholder.
    - Subscription: 5 steps; "added for E2E Test Company, the company chosen in the top bar"; the Role step offers its own file once the ID is entered.
    - Re-run: Test Company's tenant opens at Subscriptions, Needs attention ("6 new subscriptions since the last listing, not read"), steps 1–4 Done. A healthy subscription opens at Features and finish with everything Done. A test subscription saved in E2E with made-up IDs went to App and secret, Needs attention ("Azure does not know directory…"), with the renew command; Set up reopened it at step 3. Removed afterwards.
    - Light and dark, 1440 and 1100 px: nothing clipped. The header matches the report wizard. No new em dashes (the ones on screen are older messages).
    - **Defect (minor, also COM-2459):** opened directly (new tab, bookmark, an action's link), a wizard page's trail reads "Integration › New Azure tenant" instead of "Integrations › Azure › New Azure tenant". Logged as a fix-forward task.
    Couldn't check (production): a tenant connected for real through to a listing, and the role-behind, expired-secret and Key Vault states.
    Left in E2E: SEC-228 (retired automatically when the test subscription was removed).
    Screenshots: ~/compass-uat/sprint-136/COM-2458/
assignee: steve
label:
- improvement
priority: high
task_status: review
---
**From Steve, 6 Dec**, setting up the Moneypenny Production tenant on production v0.36.0. Today everything sits in one set-up window, and the steps can be done in an order that fails. Steve hit two failures this way:
- the tenant role at a management group (fixed in COM-2452);
- then the Key Vault role file offered before any subscription was listed, so it still held `<subscription-id>` and Azure rejected it ("InvalidSubscriptionId … '<subscription-id>' is malformed").

Steve's words: "this process needs some sort of setup wizard, similar to the one used when creating reports, with steps rather than everything on one screen. You should be able to run and re-run the wizard to make changes, it should be context aware, knowing what steps have been completed and what the current state of each step is."

## What people see
**A full-page wizard, like the report wizard** (`access/ReportWizardPage.tsx`: a stepper with Back and Next). It opens from Admin ▸ Integrations ▸ Azure: **Connect a tenant**, or **Set up** on a tenant that exists already (and the same for a single subscription).

**Every step shows its state:**
- **Done**;
- **Needs attention**, with what and why;
- **Not started**;
- **Can't check yet**, for a step Compass can only prove at a later step.

**Running it again** opens at the first step that needs attention, or at the summary if all is well. Any step can be revisited to change it. Things that need you later also link straight into the right step: an expired secret, a role that's behind after an upgrade, a new subscription, a subscription whose Key Vaults can't be read.

### Tenant steps
1. **Tenant:** name and directory ID. Shows whether it's saved and connected.
2. **Before you start:** turn on elevated access (Entra ID ▸ Properties ▸ Access management for Azure resources), and who may do this. Compass can't check it: a reminder only. Step 7 reminds you to turn it off.
3. **Discovery role:**
   - Download the file; run **create** the first time, or **update** if the role exists.
   - Can't check until step 4 connects.
   - After that, if reads show the role is behind (kinds it couldn't read after a Compass upgrade), the step shows **Needs attention** and offers the update command.
4. **App and secret:**
   - Run the app command; paste the application ID and the secret; **Test**.
   - Shows signed in, refused (with Azure's reason in plain words), or secret expired.
   - Renewing a secret is done here, with the renew command shown.
5. **Subscriptions:**
   - **List subscriptions.**
   - For each: switch on (company, environment, sign in with the tenant's app or its own) or leave off with a reason.
   - Shows how many are listed, on, off, and new since the last listing.
6. **Key Vault secrets (optional):**
   - **Locked until at least one subscription is switched on with the tenant's app**, so the role file always names real subscriptions and never carries `<subscription-id>`.
   - Download the Key Vault role file; **create**, or **update** when subscriptions have been added since (the file's assignable scopes must grow); then run the **assign** command per subscription.
   - Each subscription shows: reading, role missing, or vault unreachable (firewall or private endpoint). The vault-on-access-policies case is explained.
7. **Features and finish:**
   - Vulnerabilities (Defender plans in use) and Secrets on or off.
   - A summary of what's read and anything still needing attention.
   - "Turn elevated access off now."

### Single-subscription steps
The same frame, shorter:
1. the subscription ID;
2. the subscription's role (create or update);
3. app and secret, then Test;
4. company and environment;
5. features and finish.

The single-subscription role keeps its own data action, so there's no separate Key Vault step.

## Notes
- Compass can only prove what it can test. Steps before a successful sign-in are "Can't check yet" until the Test in the app-and-secret step, which proves the role and the app together.
- Per-step state comes from what Compass already knows: the tenant record, the listing, each connection's health and last read (including the role-behind and Key Vault-missing signals `_wanting_key_vault_role` uses). Expose that as one "set-up state" read per tenant or subscription, if that's cleaner than piecing it together in the browser. If you add that read, it's an API change and joins the chain.
- **The old set-up windows go** (`inventory/AzureTenantsCard.tsx`, `AzureSubscriptionsCard.tsx` set-up modals). The cards keep their lists and gain "Set up", which opens the wizard.
- Update `docs/azure/README.md` to follow the wizard's steps.
- The AWS account and organisation wizard follows in its own task, so build the stepper frame and step-state pill reusably.

## Done when
- On staging, a tenant and a single subscription can each be connected start to finish through the wizard.
- The Key Vault step is locked until subscriptions are switched on, and its file then names them.
- Re-running opens at the right step, and each step's state is right for: fresh, connected, role behind, secret expired, new subscription, and Key Vault role missing.
- The old windows are gone and the guide matches.
- Vitest covers the steps and their states; integration tests cover the set-up state read, if one is added.