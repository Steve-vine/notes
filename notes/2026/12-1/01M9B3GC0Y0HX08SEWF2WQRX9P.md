---
id: 01M9B3GC0Y0HX08SEWF2WQRX9P
created: 2026-12-08T15:14:12.638419Z
updated: 2026-12-08T19:25:50.640231Z
type: task
title: 'Exception rules on built-in checks: "except any account in group X" (or named like svc_*, in an OU, a server in Test…) with a reason and review date, applied afresh at every run so new matches are excepted automatically'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2472
sprint: sb9n123
comments:
- id: 01M9B5ZXH24M1G2GNJMCDPKW2S
  author: Steve Vine
  at: 2026-12-08T15:57:39.234219Z
  text: 'Steve confirmed, 8 Dec: the suggestions in this task are agreed as written. That covers the conditions for each kind of item, leaving rules off CHB-2, 3, 5, 6, 11 and 12, and the reason prompting for the compensating control. Build to the spec as it stands.'
- id: 01M9BBFV2Z4QPWSXVQCVN0FX3N
  author: Steve Vine
  at: 2026-12-08T17:33:43.903708Z
  text: |-
    Merged to main in PR #2467 (8 Dec). It will reach staging with the rest of sprint 139.

    What changed: someone with the right to switch checks on or off can add an exception rule on a check's page, or on the new Exception rules tab of Evidence Collection.

    - A rule has a name, the checks it covers (all of one kind of item), conditions, a reason and a review date.
    - The conditions offered depend on the kind of item, as in this task: accounts, servers, or cloud and technology assets. All conditions must hold, and any value of one will do.
    - Preview shows, for each check, what the rule would except right now. It warns when that's more than a fifth of a check's items, or every failing item. A rule can only be saved after a preview.
    - Rules apply afresh at every run, to failing items only. An item a rule excepts shows "Excepted by rule: <name>", which opens the rule.
    - A check's summary reads "N excepted (M by rule)".
    - Filed evidence lists each rule and what it caught.
    - Review due comes 30 days before the date, with an action. On the date an unreviewed rule stops applying until it's marked reviewed.
    - Every change is in the activity log, with the conditions before and after.
    - Rules aren't offered on CHB-2, 3, 5, 6, 11 or 12, and the check's page says why.
    - Polaris lists a check's rules and says which rule excepted an item.

    There is no Built-in Checks tab any more (it went with COM-1899), so every rule is listed on the new Exception rules tab instead.

    Also fixed in this PR: CI found a race in how Compass sets up a page's route the first time it's used, which had been there since COM-2359 on 3 Dec. Two requests arriving at the same moment could get an error, for example just after a restart. They now both get the page.
- id: 01M9BE3939F24GM0Z4KWE1CXQP
  author: Steve Vine
  at: 2026-12-08T18:19:17.993614Z
  text: |-
    Pre-UAT, 8 Dec, staging 499401fdd, E2E Test Company, as E2E Admin A: **Failed**. There's one defect, now logged as **COM-2474** and being fixed forward in PR #2468. Everything else passed.

    Steps and what I saw:
    - A check's page shows an Exception rules section. Software in support (CHB-10) reads "No exception rules yet." with Add rule.
    - I chose Add rule on No dormant accounts (CHB-4):
      - Applies to was already set to CHB-4. It offers only CHB-1 and CHB-4, the account checks.
      - The account conditions on offer are: Is a member of, Name, Address, Is in the OU, Kind, Comes from, Department, Job title and Has no licence.
    - I named the rule "Pre-UAT Billing accounts", with the condition Name starts with "billing", typed in lower case.
      - Preview: "would except 3 of 181 failing (1,282 judged)". The accounts were Billing Storage, BillingVN and Billing Storage Test, so case was ignored.
      - Add rule stayed disabled until there was a reason. The reason box prompts for the compensating control.
    - After saving, the check read "(3 excepted (3 by rule), 178 still failing)".
      - Each of the three showed "Excepted by rule: Pre-UAT Billing accounts".
      - Billing Storage Test, which I had also excepted by hand (COM-2471), showed both pills.
    - The rule pill opens the rule's window, showing:
      - "Name starts with "billing""
      - the reason
      - Review by 8 Dec 2027, EXCEPTED
      - Made by E2E Admin A
      - Open the rule, which goes to Evidence Collection ▸ Exception rules
    - The **Exception rules** tab lists the rule: its conditions in words, Applies to CHB-4, its review date and Excepting 3. Its window offers Mark reviewed, Change and Delete rule.
    - A servers rule on CHB-17 and CHB-24:
      - The tab's Add rule offers Accounts / Servers / Cloud and technology assets. Servers lists CHB-13 to CHB-27… and its conditions are Name, Is in the OU, Operating system, Inventory environment and Inventory criticality.
      - The pattern "srv-rig-(" was refused in plain words: "isn't a pattern Compass can read: missing ), unterminated subpattern".
      - The pattern ^srv-rig-(rocky|ubuntu)$ previewed 1 of 2 on CHB-17 and 2 of 2 on CHB-24. It showed both warnings, "more than a fifth" and "every failing item". I cancelled it without saving.
    - Admins have MFA (CHB-3) says "Exception rules aren't offered here: excepting a privileged account is a deliberate decision, one account at a time." It has no Add rule.
    - Filed evidence: saving filed a new result. It lists the rule with its conditions in words, reason, review date and who made it, and the items it excepted at that run: Billing Storage, Billing Storage Test and BillingVN.
    - Delete rule asks first ("Its checks run again at once and judge what it excepted. The activity log keeps it."). After deleting, the three were judged again. Cleanup is done: CHB-4 is back to 181 failing with no rules, exceptions or notes.

    **Defect (COM-2474):** Export CSV still read **Excepted: no** for Billing Storage and BillingVN, which were excepted only by the rule. The check and the evidence count them as excepted. The fix fills Excepted from the rule too and adds an Excepted by rule column.
    **Nit (same task):** the preview warning read "…a fifth of Administrators hold only allowed members's items". It now reads "…a fifth of the items on <check>".

    Not checked in the browser:
    - membership following a group at the next run
    - Review due and lapsing
    - the viewer's read-only view
    - Polaris

    The integration tests (frozen clock, nested groups, a user without the right) and the MCP tool tests cover these.

    Screenshots: ~/compass-uat/sb9n123/COM-2472/
- id: 01M9BHX45G2ZXN58A02RQRZFYQ
  author: Steve Vine
  at: 2026-12-08T19:25:50.639945Z
  text: 'Pre-UAT update, 8 Dec 19:25: COM-2474 is fixed forward and on staging a13998b02, with the Browser smoke green. I rechecked the export: an item excepted by a rule now reads Excepted = yes and names the rule. With that, COM-2472 **passes** pre-UAT.'
assignee: steve
label:
- feature
priority: medium
task_status: review
---
Steve, 8 Dec, using production. Builds on COM-2471 (manual exceptions on a check's items).

## Why
Some failing items are failing by design: service accounts don't have MFA, a test server doesn't run Defender, and so on. Excepting them one by one (COM-2471) means the check turns Non-compliant again every time a new one is created. Steve wants a **rule** instead: "except any account that is a member of group X", or one whose name matches a pattern, applied afresh at every run.

## What people see

**Exception rules**, per company:
- On a built-in check's page, an **Exception rules** section lists the rules that apply to it, with **Add rule**.
- The **Built-in Checks** tab lists every rule across checks.

**Adding or editing a rule:**
- **Name**, e.g. "Service accounts".
- **Applies to:** one or more built-in checks that list the same kind of item. For example, one "Service accounts" rule can cover both Everyone has MFA (CHB-1) and No dormant accounts (CHB-4).
- **Conditions:** an item matches when **all** conditions match. Where one condition lists several values, **any** of them will do. The conditions on offer depend on the kind of item:
  - **Accounts** (CHB-1, CHB-4):
    - is a member of a group, Entra or on-premises AD, **including nested membership**
    - name, or address, matches: starts with / ends with / contains / matches pattern (regular expression), ignoring case
    - is in an on-premises AD OU, including the OUs under it
    - kind: member / guest / shared mailbox
    - synced from on-premises AD, or cloud only
    - department or job title is
    - has no licence
  - **Servers** (CHB-13 to CHB-35, the server configuration checks and agent coverage):
    - name matches (same options as above)
    - is in an AD OU
    - operating system
    - its Inventory record's environment (e.g. Test, Development) or criticality
  - **Cloud and technology assets** (CHB-7 to CHB-10):
    - name matches
    - kind
    - environment
    - criticality
    - hosting / cloud account
- **Reason:** required. The form prompts for the compensating control, e.g. "Service accounts can only sign in from the data centre range (CA policy X)".
- **Review by:** required. Same rules and lapsing as a manual exception in COM-2471: the "Review due" pill and action 30 days before, and on the date an unreviewed rule stops applying until it's marked reviewed.
- **Preview** before saving. For each chosen check it shows how many items the rule would except right now, and lists them. It warns when a rule would except more than a fifth of a check's items, or every failing item.

**On the check:**
- An item a rule matches shows an **Excepted by rule** pill naming the rule. Clicking it shows:
  - the rule's conditions
  - its reason and review date
  - who made it
  - a link to the rule
- An item matched by a rule **and** excepted by hand shows both. Either alone is enough to except it.
- Rules apply afresh at every run:
  - A new account added to the group is excepted at the next run, with nothing for anyone to do.
  - An account that leaves the group is judged again.
- Counting is the same as COM-2471: excepted items are neither passing nor failing, and the check's summary says "N excepted (M by rule)".

**Evidence:** each filed capture lists:
- every rule that applied: its conditions as words, its reason, review date, who made it and who last reviewed it
- the items each rule excepted at that run

An auditor sees the rule and exactly what it caught.

**Not offered on** the checks below. A manual exception (COM-2471) is still possible on each, one item at a time:
- CHB-3 Admins have MFA, CHB-5 Leavers are disabled and CHB-6 Top admin roles are few. Excepting privileged or departed accounts should be a deliberate, individual decision, never automatic.
- CHB-11 Vulnerabilities are fixed on time: the Vulnerabilities register already has Accept (with review) and False positive.
- CHB-12 Secrets are rotated on time: handled in the Secrets register.
- CHB-2 Conditional Access requires MFA: it already has expected exclusions with a reason.

**Who:** the same right as manual exceptions (COM-2471). Creating, editing, reviewing and deleting a rule are all in the activity log, with the before and after conditions.

## Done when
- [ ] A rule "member of group X" on CHB-1 excepts every account in X (nested included). An account added to X later is excepted at the next run, and one removed is judged again.
- [ ] Name-pattern rules work for starts with, ends with, contains and regular expression, ignoring case. An invalid regular expression is refused on save with a plain message.
- [ ] OU, kind, synced/cloud, department/job title and no-licence conditions work for accounts. Name, OU, OS, environment and criticality work for servers. Name, kind, environment, criticality and hosting work for assets. Each has a test.
- [ ] Several conditions all have to match. Several values in one condition: any will do.
- [ ] One rule can apply to several checks of the same item kind. A check of a different kind can't be chosen.
- [ ] Preview shows the count and items per check before saving, with the over-a-fifth and all-failing warnings.
- [ ] Matched items show "Excepted by rule: <name>". The pill opens the rule's details. Items both manually and rule-excepted show both.
- [ ] Review date: Review due 30 days before, with an action. On the date an unreviewed rule stops applying (its items are judged again) until Mark reviewed. (Tests use a frozen clock.)
- [ ] Filed evidence lists each applied rule (conditions in words, reason, review date, who) and the items it excepted.
- [ ] Rules can't be added to CHB-2, 3, 5, 6, 11 or 12. The check page says why in one line.
- [ ] Every create, edit, review and delete is in the activity log with before and after. Someone without the right can see rules but can't change them (an API test proves this).
- [ ] Polaris can list a check's rules and say which rule excepted an item.

## Notes (implementation)
- **On the chain:** new table and API. **After COM-2471**, sharing its exception plumbing (excepted = moved to `CheckOutcome.excluded`, the pill, the modal, lapsing, the action source).
- Suggested: `CheckExceptionRule` (company, name, item kind, check keys[], conditions JSON, reason, review_by, created/reviewed by/at). Conditions are data, not code. Evaluate after each check's evaluate, against the failing items only.
- Reuse what exists where you can:
  - the discovery-rule matchers that already file servers by OU and by name
  - nested group membership from the directory mirror
  - an AD OU from the account's `ad_details` distinguished name
  - kind "shared mailbox" from COM-2468
- Regex: compile on save and refuse an invalid one. Run with a time limit, or use a safe engine (re2-style) if one is available. A rule's pattern is user input.
