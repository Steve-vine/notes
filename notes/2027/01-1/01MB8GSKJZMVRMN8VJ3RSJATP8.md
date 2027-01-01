---
id: 01MB8GSKJZMVRMN8VJ3RSJATP8
created: 2027-01-01T11:40:07.135853Z
updated: 2027-01-01T11:40:15.153546Z
type: task
title: 'Products ▸ Versions to read: "Accept as not known" with a reason, kept in an Accepted view and undone there'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2810
sprint: svc4rgm
assignee: steve
label:
- improvement
priority: medium
task_status: backlog
---
**Steve, 1 Jan 2027 (testing production on v0.73.0):** on the Windows Server entry (versions like "10.0 (17763)", "The source gives the build but not its update"): "So my fix is to install the agent on these but what if that wasn't possible, how would I deal with this entry?" Shown the suggestion below: "Yes, log that task and update COM-2807. Once they've been accepted as not known, where would these entries sit?"

## What's wrong
The only action on a row is Propose a rule. Where the source never sends the version, no rule can help, so the row stays for good.

## Fix
1. Each row gets **Accept as not known**. Its window lists the row's machines, all ticked, and asks for a reason (required). For an advisory whose range can't be read, it lists the advisories instead.
2. What's accepted leaves Versions to read and its count. A row with some machines left stays, with only those.
3. **Where they go:** a new view in Products, **Accepted**, after Versions to read, with its own count: product, source, machines or advisories, versions, why it can't be read, the reason, who accepted it and when. **Undo** puts it back in Versions to read.
4. It covers only what was chosen. Another machine, or another advisory, with the same problem is listed as new.
5. It ends by itself when that machine reports a version that can be read, when a rule can read it, when the advisory's range is corrected, or when the machine is gone or decommissioned. The activity log keeps it.
6. **It never makes a machine look patched or safe.** The machine's own page says its version isn't known, with the reason: for an operating system, "Patch level not known". Vulnerabilities, missing patches and figures are judged exactly as before.
7. The same people who can approve a rule can accept and undo. Both are in the activity log. Polaris can do both, and lists what's accepted.

## Done when
- Accepting all a row's machines takes the row off Versions to read and into Accepted; Undo puts it back.
- A new server with the same problem still appears in Versions to read.
- No vulnerability or patch figure changes when something is accepted.

After COM-2808 and COM-2809, which take off what never needed reading; with COM-2807, which counts this list. On the chain: a migration and an API change. Check when building whether it needs an ADR (it extends ADR 0203 §6, §11). Not started: waiting for Steve.