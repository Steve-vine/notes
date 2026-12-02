---
id: 01M8RWJ3T8XG60W5GSEAA8R76C
created: 2026-12-01T13:26:29.960547Z
updated: 2026-12-02T01:49:04.61602Z
type: task
title: 'Polaris proposes software rules from what''s awaiting a decision: which to add, which to count as part of something else, and which to discard, with its reasons; a person keeps or drops each'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2341
sprint: s5b5ggc
blocked_by:
- 01M8RWHM5KM5VCA13SSZY7FCET
comments:
- id: 01M8SYW0H4DTKYP24H7YKMQMKV
  author: Steve Vine
  at: 2026-12-01T23:26:05.860115Z
  text: |-
    Built and merged: PR #2357 (149a70f5d on main). No migration: proposals run as a background Polaris job (the ADR 0142 §9 job system), like custom server-check drafts.

    What people now see:
    - On Discovered ▸ Software ▸ Awaiting a decision, a **Suggest rules** button. It shows only while Polaris is on, and only to people who can manage the Inventory. If a spend limit has paused Polaris, the button shows and says why it can't start.
    - Polaris reads everything waiting (names, publishers, types, where found, which assets, support dates), plus the Software register and existing rules. It proposes a small set of rules (at most 15), each with **its reason in a sentence** and **exactly which software it would file now**, from the Rules tab's own preview. Proposals that would file nothing are left out.
    - **Keep** opens the rule form filled in, to save as proposed or change first. Saving files nothing until the rule is applied with its usual preview and confirm. **Drop** removes a proposal and leaves everything waiting.
    - A product Polaris suggests appears as "suggested product … for you to confirm". The person ticks the confirmation when saving; Polaris never confirms it.
    - **Worth a look**, shown apart from the rules, lists software out of support and developer tools on servers. Nothing acts on these flags; each can be dismissed.
    - Polaris in chat can do the same through a new Inventory tool. Its proposals are checked and previewed the same way, show on the same screen, and save nothing.

    Decisions:
    - Keep and edit are one action: Keep opens the filled-in form for editing.
    - If Polaris breaks the form's rules (e.g. names an SFT entry that doesn't exist), the proposal goes back to it with the reason to correct.
    - If Polaris names a product the Security Feed doesn't know, Compass's own suggestion is used instead.
    - Polaris is shown at most the first 400 pieces of software waiting (OS packages left out) and the first 300 register entries.
    - A failed or stopped Suggest rules run shows for 30 minutes, with Close.
    - ADR 0192 has an Amendments block.

    For pre-UAT: proposing needs staging's Polaris provider. If staging can't reach it, mark the propose, keep, drop and flag steps "Couldn't check", and Steve should look at whether Suggest rules returns a handful of sensible rules. "No button while Polaris is off" doesn't need the provider.
- id: 01M8T71T781221EG3HPN6SGDV5
  author: Steve Vine
  at: 2026-12-02T01:49:04.615785Z
  text: |-
    Pre-UAT: **Passed, except** "no button while Polaris is off": **Couldn't check** (staging 958a8994e, E2E Admin A, E2E Test Company; staging's Polaris provider works)

    1. Suggest rules: the button showed on Awaiting a decision, with 44 waiting. The run took about 1–2 minutes ("Polaris is starting…", "Looking up products", Stop). It returned 15 proposals, each with its conditions, what it does, a one-sentence reason and "It would file …" with the exact software. Examples:
       - Add: Sentinel Agent, osquery ("suggested product Osquery · Osquery, for you to confirm"), Automox, NXLog, Azure Connected Machine Agent, LocalDB…
       - Match to: Visual C++ v14 Redistributable → SFT-40; SSMS Post Install Tasks → SFT-51.
       - Discard: IIS Express, .NET SDK Uninstall Tool, Help Viewer.
       - osquery 5's second copy was shown as "Left waiting: another piece of software is being added as the same entry".
       **Passed.**
    2. Flags apart from the rules: a "Worth a look" section ("Nothing is done about them"), each with Dismiss. It covered out of support (SQL Native Client 11, VC++ 2013, Azure Data Studio, MMA), "Developer tools on a server" (IIS Express, NVM, LocalDB… on AST-71), the Ubuntu/Rocky OS packages, and the ones left out by the 15-rule limit. **Passed.**
    3. Drop: dropping the Help Viewer proposal removed it; Help Viewer stayed waiting (44). **Passed.**
    4. Edit: Keep on IIS Express opened the filled-in rule form with the preview of 2. I changed the name and the reason and saved without ticking Apply. The rule listed with my edits and Filed 0; IIS Express stayed waiting. **Passed.**
    5. Keep, then apply: Keep on WinSCP, saved; WinSCP stayed waiting. Apply to waiting showed a preview, and Apply to 1 filed it as "Rule: COM-2341 pre-UAT WinSCP (kept)". **Passed.** The result exposed the defect reported on COM-2340: it filed WinSCP as "Part of SFT-36", leaving SFT-36 Not deployed, because SFT-36's own WinSCP had been undone earlier.
    6. Proposals persisted across page loads. "Suggest software rules · Review" appears in Actions.
    7. With Polaris off, no button: **Couldn't check.** Polaris is switched on or off install-wide in Admin ▸ Polaris, so switching it off would affect every company on staging. Steve: confirm the button is gone while Polaris is off.

    Small note: the Keep/Drop buttons are all named just "Keep" and "Drop", with no rule name, for screen readers.

    Left behind: the "Worth a look" flags are still showing; I didn't dismiss them. Every proposal was dropped or kept, and the kept rules were then deleted and their filings undone.
    Screenshots: ~/compass-uat/sprint-136/COM-2341/.
assignee: steve
label:
- feature
priority: medium
task_status: review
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