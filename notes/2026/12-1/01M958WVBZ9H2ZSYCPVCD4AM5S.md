---
id: 01M958WVBZ9H2ZSYCPVCD4AM5S
created: 2026-12-06T08:52:57.855114Z
updated: 2026-12-06T09:03:38.099133Z
type: task
title: Connecting AWS is a step-by-step wizard that knows what's done, for an account and for an organisation, and can be run again to change it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2459
sprint: s5b5ggc
blocked_by:
- 01M958WH6Y4J0C0WRDVXWW4WQQ
assignee: steve
label:
- improvement
priority: medium
task_status: active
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