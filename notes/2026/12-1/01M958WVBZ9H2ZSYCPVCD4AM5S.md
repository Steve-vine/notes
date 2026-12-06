---
id: 01M958WVBZ9H2ZSYCPVCD4AM5S
created: 2026-12-06T08:52:57.855114Z
updated: 2026-12-06T11:46:06.70991Z
type: task
title: Connecting AWS is a step-by-step wizard that knows what's done, for an account and for an organisation, and can be run again to change it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2459
sprint: s5b5ggc
blocked_by:
- 01M958WH6Y4J0C0WRDVXWW4WQQ
comments:
- id: 01M95DY2YGHVWV0CH6QGGT3F85
  author: Steve Vine
  at: 2026-12-06T10:21:01.263875Z
  text: |-
    Built and merged: PR #2457 (squash 6dc0e7386), stacked on COM-2458 and restacked onto main after it landed. No migration; every check green first time. Reuses the Azure wizard's frame and step pill unchanged.

    What people now see:
    - Add account opens a full-page wizard: Account · How Compass signs in · the user's (or role's) stack · Access key and Test (or Role and Test) · Company and environment · Features and finish. Both sign-in routes: its own user with an access key, or a role that trusts Compass.
    - Connect an organisation opens the same frame: Organisation · the management account's stack · Connect and list accounts · the member role (or a user in each account) · Switch accounts on · Features and finish.
    - Each step reads Done, Needs attention, Not started or Can't check yet; Set up reopens at the first step needing attention.
    - The stack step offers the template, a CloudFormation console link, and one command that creates or updates the stack. A policy behind after an upgrade shows Needs attention, listing what couldn't be read.
    - The key step needs attention when AWS refuses the key, or when the key is near its rotation date (with its SEC- entry in the Secrets register and its age).
    - The member step lists each switched-on account as Reading, Role missing, Refused or Not checked yet, with Test, plus the StackSet commands that reach every account, including later joiners.
    - A new account in an organisation opens the accounts step (switch on, or leave off with a reason); the "new AWS account, not read" action links there.
    - The old windows are gone (Add, Edit, Set up and test, Connect, Sign-in, Switch on, Leave off). The cards keep their list with Add account, Connect an organisation, Set up, Read now, List accounts and Remove. docs/aws/README.md follows the wizard.

    Decisions for Steve:
    - A role account or organisation is saved at the sign-in step, because its stack needs the external ID Compass makes for it. An own-user one is saved with its key, then tested straight away.
    - An account's company is fixed: to move it, remove it and connect it from the other company.
    - The Vulnerabilities and Secrets switches on the finish step apply to every AWS account, not only this one.
    - "Role missing" means AWS refused the member role. Compass can't tell "not deployed" from "doesn't trust Compass", and the screen says so.
    - ADR 0101's mention of rotating a key "under Edit" is slightly out of date (it's now the wizard's key step); the decision is unchanged.
    - Both new pages are in the Browser smoke's read-only crawl.

    Pre-UAT on staging: the pages, their states and the old windows being gone, in E2E Test Company. Connecting a real AWS account or organisation needs real AWS, so that part is for Steve.
- id: 01M95JSWQN1T7EKSQ1RJJFZ3M8
  author: Steve Vine
  at: 2026-12-06T11:46:06.709688Z
  text: |-
    Pre-UAT on staging (main 50ad402cc), E2E Test Company as E2E Admin B: **Passed**, with the same minor trail defect as COM-2458 and a small wording point (both fixed forward in a new task). A real AWS connection is Couldn't check.
    - Old windows gone: Add account and Connect an organisation open full pages. Account rows have Read now, Set up and Remove; organisation rows List accounts, Set up and Remove. No Edit, Set up and test, Connect, Sign-in, Switch on or Leave off windows.
    - Account: 6 steps. Choosing "A role that trusts Compass" renames steps 3–4 to "The role's stack" and "Role and Test"; before saving, both are Locked ("Save the role at How Compass signs in first: the stack needs the external ID Compass makes for it.").
    - Organisation: 6 steps ("A user in each account", or "The member role" through a role).
    - Pills, Back/Next and opening steps from the list all work; Next waits while the next step is Locked; ?step= survives a refresh and a direct open.
    - Test account saved in E2E (000000000123): through a role it showed its external ID and stack command, and Set up reopened it at step 4. Switched to its own user with a made-up key, Access key and Test went to Needs attention ("AWS rejected the access key…") with "In the Secrets register as SEC-227, 0 days old, due for rotation 6 Mar 2027". Removed afterwards.
    - Re-run on Test Company (read only): the Staging account opens at Features and finish with everything Done; the org-admin organisation opens at Switch accounts on, Needs attention ("17 new accounts, not read").
    - Light and dark, 1440 and 1100 px: fine. The AWS pages carry a small company line above the title that Azure's don't (cosmetic).
    - **Defect (minor):** opened directly, the trail reads "Integration › …" instead of "Integrations › AWS › …".
    - **Wording:** the key-refused message is older text with an em dash, still says "Replace it under Admin ▸ Integrations ▸ AWS" (where you already are), and shows twice on the step.
    Couldn't check (production): each sign-in route against real AWS, an organisation listed and its accounts reading, a policy behind after an upgrade, a key near its rotation date.
    Left in E2E: SEC-227 (retired automatically when the test account was removed).
    Screenshots: ~/compass-uat/sprint-136/COM-2459/
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**From Steve, 6 Dec.** This is the follow-up to the Azure set-up wizard (the task this is blocked by). Connect an AWS account, and an AWS organisation, through the same full-page, context-aware wizard, so both clouds set up the same way. The design is on the Azure task: a stepper like `access/ReportWizardPage.tsx`; each step shows Done / Needs attention / Not started / Can't check yet; running it again opens at the first step that needs you; any step can be revisited.

## Today
`docs/aws/README.md` describes three routes, and the screens follow them in one card's windows (`inventory/AwsAccountsCard.tsx`, and the organisations card under Admin ▸ Integrations ▸ AWS ▸ Configure):
- **its own user:** a CloudFormation stack from `compass-discovery-role.yaml`, then an access key, then Test;
- **through a role:** add the account, then a stack, then Test;
- **a whole organisation:** a stack in the management account; Connect an organisation; a member role per account or as a StackSet; List accounts; switch accounts on.

## What people see
**Account wizard:**
1. Account ID and name.
2. How Compass signs in: its own user (access key), or a role (Compass's own AWS identity assumes it).
3. The stack or policy to create: download, and the console link or command; update when the policy has grown.
4. The access key (own user), or the role ARN and external ID (role); **Test**, naming the account reached.
5. Company and environment.
6. Features and finish: Vulnerabilities (Inspector, Security Hub) and Secrets (Secrets Manager names and dates).

**Organisation wizard:**
1. Organisation.
2. The management-account stack.
3. Connect and **List accounts**.
4. The member role for each account or as a StackSet, with each account's state: reading, role missing, refused.
5. Switch accounts on or leave them off with a reason.
6. Features and finish.

**States as for Azure:**
- a policy behind after a Compass upgrade (kinds it couldn't read) shows Needs attention, with the update;
- an access key refused or near its rotation date links into the key step;
- a new account in the organisation links into the accounts step.

## Notes
- Reuse the stepper frame and step-state pill from the Azure task. The old AWS set-up windows go; the cards gain "Set up", which opens the wizard.
- Update `docs/aws/README.md` to follow the wizard.
- If a "set-up state" read per account or organisation is added, that's an API change and joins the chain.
- Blocked by the Azure wizard task.

## Done when
- On staging, an account (each sign-in route) and an organisation can be connected start to finish through the wizard.
- Re-running opens at the right step, with correct states for: fresh, connected, policy behind, key refused, new account.
- The old windows are gone and the guide matches.
- Tests cover the steps and states.