---
id: 01M8WC3VZF15K5HHWJ8Y1DKR90
created: 2026-12-02T21:56:03.695305Z
updated: 2026-12-03T04:25:54.904386Z
type: task
title: Matching rules take a wildcard for repositories and container images (chinwag-v2/*, Api.LiveChat*), and can place cloud accounts and resources by name, so a few rules place a whole product's findings now and in future
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2382
sprint: s5b5ggc
comments:
- id: 01M8WT8M3QDG1V595S9QXD9DXX
  author: Steve Vine
  at: 2026-12-03T02:03:19.543274Z
  text: |-
    Merged to main, 3 Dec 02:01 GMT: PR #2395, bb7ff5860. No migration. The API changes: a rule can match "resource", and the preview reports what earlier rules take.
    What you now see:
    - Repository and container image rules take a wildcard, as hostname rules did: "*" stands for anything and capitals don't matter (chinwag-v2/*, mp-chinwag-*, Api.LiveChat*). An exact name still matches only that name, and an image rule covers every tag. Where a source puts the registry in front, start with "*" (*chinwag-v2/*); the window says so.
    - A new kind, "Cloud account or resource matches" (Chinwag*, * Sandbox), places cloud accounts and resources by name, cloud id or other names. Like every rule, it can be limited to one source.
    - The rule window explains the pattern for each kind ("Repository matches", "Container image matches"). Save as a rule now appears on Unmatched cloud rows too, pre-filled.
    - The preview before saving says how many targets an earlier rule already takes and names it (e.g. "2 it matches are already taken by an earlier rule: rule 1, image chinwag-v2/billing-api"). It also says how many are already on a technology asset and stay there. Settings ▸ Matching rules advises putting a specific rule above a broad one.
    - A new target that matches is placed at the next read (now tested for images and cloud accounts).
    - Polaris can preview and save each kind.
    Checked: a repository or image rule that already contained "*" would start matching once released. Production Moneypenny has no matching rules, so nothing changes unexpectedly.
- id: 01M8X2DPYR3J5ZJ5DPRA7TCPP2
  author: Steve Vine
  at: 2026-12-03T04:25:54.904074Z
  text: |-
    Pre-UAT: **Passed**, except that placing actual images, repositories and cloud accounts couldn't be checked. E2E Test Company has no targets of those kinds. Staging 86be8f538, as E2E Admin A, in E2E Test Company.

    - The rule window's "Match on" offers Hostname matches, IP address in, Repository matches, Container image matches, and the new **Cloud account or resource matches**. Each explains its pattern:
      - Repository: "As the source names it. * stands for anything, so Api.* takes every repository starting Api. Capitals do not matter."
      - Image: "Every tag of the image. * stands for anything, so acme-v2/* takes every image under acme-v2. Start with * to allow any registry. Capitals do not matter."
      - Cloud: "By its name or its id in the cloud. * stands for anything, so * Sandbox takes every account ending Sandbox. Capitals do not matter."
    - Settings ▸ Matching rules says "…Tried in order; the first that matches places it, so put a specific rule above a broad one."
    - A specific rule above a broad one, using made-up Nessus hosts:
      - Rule 1, hostname "PREUAT-RULE-01.*" → COM-2382 pre-UAT rule asset A. The preview said "1 on Unmatched matches: preuat-rule-01.e2e.example", and saving placed it.
      - Rule 2, hostname "preuat-rule-*" → rule asset B. The preview said "1 on Unmatched matches: preuat-rule-02…" and "1 it matches is already taken by an earlier rule: rule 1, hostname matches preuat-rule-01.* (1). Rules are tried in order and the first match wins, so this rule won't place it." Saving placed only rule-02.
    - Repository "Api.*", image "*chinwag-v2/*" and cloud "* Sandbox" rules each previewed "Nothing on Unmatched matches it yet. It will place what matches in later reads." and saved.
    - A new target at the next read: I uploaded a second Nessus file with a new host, preuat-rule-03. It was placed by rule 2 at import (0 waiting on Unmatched), and rule 2's Placed count went from 1 to 2.
    - Note, not a defect: the rules list shows patterns in lower case ("api.*", "* sandbox"). That's harmless, since capitals don't matter.
    - Polaris: I ran a read-only preview of "preuat-rule-*" through the Polaris tools. It returned the new "taken by an earlier rule" count, naming rules 1 and 2. Couldn't check saving through Polaris or the cloud kind there: the tool list in my session predates this change (it has no cloud option), and Polaris's AI provider isn't available.
    - Couldn't check: an image rule placing images of any tag, a repository rule placing repositories, and a cloud rule placing cloud accounts. Staging's E2E company has no cloud, scanner or Collection targets of those kinds. Steve: on production, try "chinwag-v2/*" (or "*chinwag-v2/*") and a cloud rule such as "Chinwag*" from Unmatched, and check the preview count before saving.
    - **All five rules I created were deleted afterwards**, so later imports aren't affected. Settings ▸ Matching rules reads "No rules yet" again.

    Screenshots: ~/compass-uat/sprint-136/COM-2382/
assignee: steve
label:
- feature
priority: medium
task_status: review
---
**Likely on the chain**: the API's rule shape gains a cloud-resource match. The wildcard alone is matching logic only. Asked for by Steve while testing production, 2 Dec.

## What happens now
Aikido's three feeds read about 28,700 findings on 203 targets every six hours (62 container images, 113 repositories, 28 cloud accounts or subscriptions). Every one sits on Vulnerabilities ▸ Unmatched, because nothing places them. Matching rules (Settings ▸ Matching rules, or Save as a rule from Unmatched) can't do it in bulk:
- **Repository** and **container image** rules match **one exact name**. There's no wildcard, so the ten `chinwag-v2/…` images need ten rules, and the 113 repos need 113 rules.
- **Hostname** rules do take a wildcard (`*`), but they apply only to hosts and URLs.
- **Cloud targets** (kind "resource": Aikido's AWS accounts and Azure subscriptions such as "Production" and "Chinwag Sandbox") **can't be matched by any rule**. They can only be placed one at a time.
- So a new image or repo for a product already placed still lands in Unmatched until someone places it by hand.

## What Steve wants
- **Wildcards for repository and image rules**, like the hostname rule: `*` stands for anything, and capitals don't matter.
  - Examples: image `chinwag-v2/*` and `mp-chinwag-*` → Chinwag; repository `Api.LiveChat*` → LiveChat; repository `Android.App.*` → Mobile apps.
  - An exact name still works as today. An image rule still covers every tag.
- **A cloud rule**: "Cloud account or resource matches" a name pattern (e.g. `Chinwag*`, `* Sandbox`), for the "resource" targets that cloud scanners and Collection feeds report. It's optionally limited to one source, as other rules are.
- **The window explains the pattern** for each kind and **shows what the rule would place before it's saved**, as today: how many targets and findings, and their names.
- **Order still decides.** Rules are tried in order and the first match wins, so a specific rule (`chinwag-v2/billing-api` → Billing) placed above a broad one (`chinwag-v2/*` → Chinwag) takes precedence. Saving a broad rule says how many targets an earlier rule already takes.
- **A rule never moves what is already on a system**, as today.
- **A new target that matches is placed at the next read**, so new images and repos stop landing in Unmatched.
- **Polaris:** its matching-rule tools (save, preview) accept the wildcard and the cloud rule.
- No rule may name a particular service in code (ADR 0147 §9). This is about target kinds, not Aikido.

## Done when
- In E2E Test Company, with Collection or scanner targets on Unmatched:
  - an image rule `prefix/*` previews and then places every matching image, of any tag;
  - a repository rule `Api.*` does the same for repositories;
  - a cloud rule places cloud account targets.
- A specific rule above a broad one wins.
- A new matching target arriving at the next read is placed without anyone touching it.
- Existing exact-name rules behave as before.
- Polaris can preview and save each kind.