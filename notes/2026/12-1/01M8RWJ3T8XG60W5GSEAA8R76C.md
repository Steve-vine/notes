---
id: 01M8RWJ3T8XG60W5GSEAA8R76C
created: 2026-12-01T13:26:29.960547Z
updated: 2026-12-01T13:26:54.086331Z
type: task
title: 'Polaris proposes software rules from what''s awaiting a decision: which to add, which to count as part of something else, and which to discard, with its reasons; a person keeps or drops each'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2341
sprint: s5b5ggc
blocked_by:
- 01M8RWHM5KM5VCA13SSZY7FCET
assignee: steve
label:
- feature
priority: medium
task_status: backlog
---
**On the chain, after COM-2340** (software rules). Steve, 1 Dec, testing production. With the agent on about 100 servers, the hard part isn't applying decisions, it's making them: which of hundreds of programs are real products that get vulnerabilities, and which are components, installers and fonts. The 53 on Moneypenny's first two servers needed exactly this sorting (Claude's suggestion: about 31 to add and 22 to discard).

## What people see
- On Discovered ▸ Software ▸ Awaiting a decision, **Suggest rules** (shown only while Polaris is on) asks Polaris to read everything waiting and propose a small set of rules, not one decision per item. For example:
  - **Discard**: Visual Studio components (publisher Microsoft, name contains "Visual Studio", Installer, Setup, Help Viewer, Isolated Shell), "Microsoft.UI.Xaml", the Windows Feature Experience Pack.
  - **Match to**: the Visual C++ Minimum and Additional Runtimes as part of the Visual C++ Redistributable; Splashtop Software Updater as part of Splashtop Streamer.
  - **Add**: remote-access and file-transfer tools, security and monitoring agents, browsers, runtimes, SQL tooling, each with a product link.
  - **Add as a new version of**: Edge and WebView2, once a version of each is on the register.
- Each proposed rule shows its conditions, what it does, **its reason in a sentence** ("components of Visual Studio, which no vulnerability source lists as a product of their own"), and the **exact software it would file**, from the same preview the rules use.
- Proposals are drafts: the person **keeps**, **edits** or **drops** each. Nothing is filed until a kept rule is saved and applied through the normal preview and confirm (COM-2340). A proposed product link is confirmed by the person saving the rule, never by Polaris.
- Polaris also flags anything worth a person's attention, separately from the rules, without acting on it: software that's out of support, or developer tools on servers ("IIS Express and Visual Studio parts on SRV-x: usually removed from servers rather than registered").
- Polaris never decides on its own. It's a proposal like the flowchart drafts (ADR 0127 pattern), and everything kept is the person's decision in the activity log.
- The same is available through Polaris's Inventory tools ("propose rules for the software awaiting a decision"), returning the same drafts.

**Done when:** on staging, as E2E Admin A in E2E Test Company, with discovered software waiting (seeded if the test company has no agent): Suggest rules returns a handful of rules, each with a reason and a preview of exactly what it would file; keeping one and saving it files nothing until it's applied and confirmed; dropping one leaves everything waiting; an edited proposal saves with the edits; the flags appear apart from the rules; and with Polaris off there's no Suggest rules button. Proposing needs Polaris's AI provider: if staging can't reach it, mark those steps Couldn't check and say what Steve should look at.