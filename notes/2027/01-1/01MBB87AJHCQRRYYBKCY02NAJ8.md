---
id: 01MBB87AJHCQRRYYBKCY02NAJ8
created: 2027-01-02T13:08:02.769999Z
updated: 2027-01-02T15:49:24.604884Z
type: task
title: A cloud account's page says which account it is, whether Compass is connected to it, and what was found in it
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2854
sprint: svc4rgm
comments:
- id: 01MBBG1AC01Z9S3REF2PKPAF8A
  author: Steve Vine
  at: 2027-01-02T15:24:34.560199Z
  text: |-
    Built and merged (#2826). Full checks green. Not yet seen in a browser: that follows once it's on staging.

    A cloud account's page now says which account it is (provider and account number), whether it's connected to Compass, and what's in it. Asset rules can place an account by its number.

    Still to do, in configuration only: the "Issues in clouds" feed doesn't yet send the provider and account number. From the service's public documentation (no live answer seen), it could read each cloud's details and take them from there; that the external ID is the account number is my inference. The changed feed would need approving, and production needs Steve's go.
- id: 01MBBHESFW7K2Z82AE5YNQ569F
  author: Steve Vine
  at: 2027-01-02T15:49:24.604672Z
  text: |-
    Pre-UAT on staging (affb9f40c): Couldn't check on screen. E2E Test Company has no cloud account and must not be connected to one.

    Read through Polaris, changing nothing: Test Company's AST-253 "Staging" answers Provider: Not known, Account number: Not known, and "Not connected: Compass can't see what's in it". That is right until a number is known, as nothing is tied by name.

    Steve, please try on staging, in Test Company:
    1. Open AST-253, choose Edit, and enter AWS and the account number of the connected AWS account called Staging.
    2. It should then show that connection, when it was last read, and what's in it by type. Each count should open Discovered showing just those.
    3. The provider and number should show as entered.

    Until the "Issues in clouds" feed is changed to send the provider and number (see the earlier comment), most cloud accounts will read Not known.
assignee: steve
label:
- improvement
priority: medium
task_status: review
---
## What's wrong

An asset an asset rule made for a cloud account says almost nothing about what it is. Its page shows the kind (Cloud account), a name, and when a scanner first and last reported it. It doesn't say which cloud, which account number, whether Compass is connected to that account, or what is in it.

Found on production with AST-503: the only way to tell it was an AWS account was to open its vulnerabilities and read their references.

## What it should do

On a cloud account's Overview, in Specification:

- **Provider**: AWS, Azure or Google Cloud.
- **Account number**: the AWS account number, Azure subscription ID or Google project ID.
- **Connected**: whether Compass reads the account through an integration. If it does: the connection's name and when it was last read. If not, "Not connected: Compass can't see what's in it", with a link to where it is connected for someone who can do that.
- **What's in it**: for a connected account, how many things discovery found there, by type (3 Kubernetes clusters, 31 servers…), one per line, each count opening Discovered filtered to that account.

Each value says where it came from, as on other Specifications. What nobody reports reads Not known. A person can enter the provider and account number by hand where no source gives them, and their entry wins.

An asset is tied to a connection only when the account number is the same, never by a similar name.

This is separate from COM-2853 (a panel per component on Systems, Applications and Datastores): what is in an account is filed under assets of its own, so the account counts it and links to it rather than listing it as components.

## Where (technical)

- `core/inventory_specification.py` `build()`: the scanned kinds (image, repository, cloud account; COM-2697) return only Last seen and First seen, with no tiles or rows.
- The account number: the connection holds it for connected accounts. Accounts a scanner reports often arrive by name only, and nothing keeps a number for them today. Some assets hold the ID as an alias (set by hand, 2 Jan).
- The Aikido "Issues in clouds" feed maps its target from `cloud_resource_name`, falling back to `cloud_name`, and reads `cloud_id` only to choose items. Check whether the service gives the provider and the real account number (perhaps from its list of clouds, as a follow-on read). If so, add general slots for them in the configuration language. No code that knows a service (ADR 0147 §9).
- Check too why package findings (Ubuntu packages, the Linux kernel) landed on the account and not on a machine: with no resource name, the target falls back to the account's name. If the service does name the machine elsewhere, that is a change to the feed's configuration. If it doesn't, leave it.
- Likely changes the API and adds fields, so on the chain.

## Done when

- A cloud account Compass is connected to shows its provider, account number, connection, last read and what was found in it by type, and each count opens exactly those.
- A cloud account Compass isn't connected to shows its provider and account number where known, and says it isn't connected.
- Connecting an account already in Inventory ties the two together by account number, without making a second asset.
- A provider or account number entered by hand shows as entered and isn't overwritten.
- Images and repositories look as they did.
