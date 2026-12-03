---
id: 01M8Y1DGC3CWS54WHH74YTP3WQ
created: 2026-12-03T13:27:34.019464Z
updated: 2026-12-03T15:14:06.03845Z
type: task
title: The owner or recorder of a vulnerability who holds the Accept right can accept it themselves, at any severity; the acceptance says it was their own
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2407
sprint: s5b5ggc
comments:
- id: 01M8Y7GHK7MX05PY69BW4CQ50T
  author: Steve Vine
  at: 2026-12-03T15:14:05.030976Z
  text: |-
    Built: PR #2415, merged to main 3 Dec. Migration 1008 keeps, on each acceptance, whether it was the owner's or the recorder's own.

    What you'll see:
    - A vulnerability's owner, or the person who recorded it by hand, who holds Accept vulnerabilities now sees **Accept** on their own, at any severity including Critical. It's the same form as anyone else's, plus the line "You own VUL-12, so the acceptance will read "Accepted by you, its owner"".
    - Without the right nobody can accept, owner or not. Portal-only owners keep **Ask for acceptance**.
    - The Fix card reads **"Accepted by <name>, its owner"** (or **"who recorded it"**) under State. A second person's acceptance reads "Accepted by <name>". The same words appear in the timeline comment, the History and the activity log.
    - It stays as it was on the day: handing the vulnerability to someone else later doesn't change it. Reopening, or any other change of state, clears it.
    - The register has a **Self-accepted only** switch with its count. Turning it on while State is on the default Open moves State to Accepted.
    - An owner who asked for acceptance and now holds the right can accept it themselves, and the request closes. "Decide an acceptance" now reaches them too.
    - Bulk Accept takes their own rows too, each marked as their own.
    - Polaris follows the same rule, says "Accepted by …, its owner", and can list the self-accepted.
    - Unchanged: a reason, a review date at most a year away, an optional decision record, and it reopens at the review date. Other areas' second-person rules are unchanged.
    - ADR 0129 §4 has a dated Amended block, after COM-2408's. The Accept vulnerabilities permission description, the permission catalogue and Polaris's instructions are updated; no other ADR repeated the rule.

    **For you:**
    - The PR notes that the Vulnerability Management Policy's "Critical accepted by the CISO" rule is now followed outside Compass, so the policy can be reviewed to match.
    - Someone who is both owner and recorder reads "its owner".
    - Accept is still offered from Open only, not from Awaiting retest (COM-2408's states). To accept one awaiting retest, reopen it first. Say if you'd like Accept offered there too.

    Tested: an owner with the right at High and at Critical; the recorder with the right; an owner without the right refused; a second person not marked as self; the self-accepted filter and count; an owner who asked and then accepted; bulk acceptance; Polaris accepting a recorder's own. Screen tests cover the vulnerabilities pages, activity and the Portal. CI was green.

    To check on staging (my pre-UAT): an owner with the right accepts their own at High and Critical and sees "Accepted by <name>, its owner"; an owner without the right only sees Ask for acceptance; a recorder with the right accepts one.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
**Independent; amends ADR 0129 §4.** Decided by Steve on 3 Dec while testing sprint 136.

## What happens now
- ADR 0129 §4: "**Nobody accepts a vulnerability they recorded or own**: the second-person rule Compass applies to approvals everywhere, with no exception."
- The vulnerability page offers its owner Fix and False positive, but not Accept ("You own VUL-208, so someone else must accept it"). A Portal-only owner can **Ask for acceptance**.

## What Steve decided
- **Who:** the vulnerability's **owner** (the person it's assigned to), **or the person who recorded it by hand**, may accept it, **if they hold the Accept vulnerabilities right**. Someone without the right still can't accept, owner or not. Portal-only owners keep "Ask for acceptance".
- **Severity:** **any severity, including Critical.** The Vulnerability Management Policy's rule that a Critical must be accepted by the CISO is then followed outside Compass. Note that on the task's PR, so the policy can be reviewed to match.
- **Unchanged:** a reason, a review date at most a year away, optionally a decision record; it reopens when the review date passes.

## What people see
- An owner or recorder with the Accept right sees **Accept** on their own vulnerability, the same form as anyone else's.
- The acceptance reads **"Accepted by <name>, its owner"** (or "who recorded it"), on the vulnerability, in its history and in the activity log, so a self-acceptance is never mistaken for a second person's sign-off.
- The register's filters can show **self-accepted** ones, for review.
- An owner who asked for acceptance and now holds the right can accept it themselves; the request closes.
- Polaris follows the same rule: it accepts for the person only where they could on screen.

## Also
- Append a dated **Amended** block to ADR 0129 §4 (never rewrite the accepted text): the second-person rule no longer applies to accepting vulnerabilities; owners and recorders with the Accept right may accept their own, marked as such. Check whether any other ADR or the brief repeats the rule for vulnerabilities, and amend it there too.
- Other areas' second-person rules (access requests, exceptions, risk acceptance, etc.) are **unchanged**.

## Done when
- On staging, an owner with the Accept right accepts their own vulnerability at High and at Critical, and it shows "Accepted by <name>, its owner".
- An owner without the right still only sees Ask for acceptance.
- Someone who recorded one by hand, with the right, can accept it.
- A test covers: owner with the right; recorder with the right; owner without the right refused; the self-accepted marking; the filter.