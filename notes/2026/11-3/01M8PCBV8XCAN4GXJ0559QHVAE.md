---
id: 01M8PCBV8XCAN4GXJ0559QHVAE
created: 2026-11-30T14:04:58.525382Z
updated: 2026-11-30T16:15:28.45279Z
type: task
title: 'Each Polaris chat belongs to the screen it was started on: coming back to a screen brings its chat back, and the chat is named after the screen'
project: 01KXGC5PTGYHV30VM3E78G76S1
number: 2319
sprint: sx39tkg
assignee: steve
label:
- feature
priority: medium
task_status: active
---
**On the chain** (a chat records the screen it started on: a migration and an API change). Steve, 30 Nov.

## What's there now
Polaris has one current chat at a time in each browser. Start a chat in Evidence Collection, move to Vulnerabilities and open Polaris, and the same chat is still there. A chat is named after its first message. It remembers the broad part of Compass it started in, which settles the tools Polaris has in it, but not the screen.

## What people see
- **A chat belongs to the screen it was started on.** The screen is the page as it's named in the Compass menu and on the trail: Evidence Collection, Workflows, Vulnerabilities, Access Control, and so on.
  - **Tabs** on a screen are the same screen. A chat started on Evidence Collection's first tab is the same chat on its other tabs.
  - **A record** opened from a screen (a vulnerability, a workflow, a request) counts as that screen.
- **Each screen brings back its own chat.** Opening Polaris on a screen shows the chat you last used that was started there. On a screen with no chat yet, Polaris opens empty, ready for a new one.
  - *Example:* start a chat in Evidence Collection, then go to Vulnerabilities and open Polaris: it's empty. Go back to Evidence Collection: the Evidence Collection chat is there again.
- **New chat** on a screen starts a new chat for that screen, and that becomes the one the screen brings back.
- **Chats are named after their screen**: the screen's name, a colon, then the words of the first message, e.g. **Evidence Collection: Create a new evidence collection**.
- **The history still lists every chat**, newest first, each with its name (and so its screen) and date. Any chat can be opened from any screen.
  - It keeps the screen it was started on: its name, and the tools Polaris has in it, don't change.
  - It shows on the screen you're on until you leave or start a new one. When you come back to that screen later, Polaris brings back that screen's own chat.
- **A chat that's running** (Polaris still working) carries on while you move to another screen. Come back and it's there, finished or still going.
- **Chats from before this change** keep their names and have no screen. They're in the history, and no screen brings them back on its own.
- This follows the person, not the browser: the same chat comes back on the same screen in any browser they sign in on.

**Done when:** on staging, as E2E Admin A in E2E Test Company:
- A chat started in Evidence Collection is named "Evidence Collection: …".
- Polaris opened on Vulnerabilities is empty; a chat started there is named "Vulnerabilities: …".
- Going back to Evidence Collection shows the Evidence Collection chat, on any of its tabs.
- Opening the Vulnerabilities chat from the history while on Evidence Collection works. Leaving and coming back to Evidence Collection then shows the Evidence Collection chat.
- The same chat comes back on the same screen after signing in from a different browser.
- An older chat with no screen still opens from the history.