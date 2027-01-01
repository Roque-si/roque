<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/roque/logo-inverse.svg">
    <img src="docs/brand/roque/logo.svg" width="257" alt="Roque">
  </picture>
</p>

<h3 align="center">Every coding agent. One workspace. Shared memory.</h3>

<p align="center">
Roque is a local-first desktop app and CLI that runs Claude Code, Codex, OpenCode and twenty more side by side: in one conversation, with one memory of your project, as teams of agents that own their subagents. It uses the CLIs and logins you already have.
</p>

<p align="center">
  <a href="https://roque.run"><b>roque.run</b></a> ·
  <a href="https://github.com/Roque-si/roque/releases/latest">Download for Mac and Windows</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#features">Features</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#privacy-and-security">Privacy</a> ·
  <a href="https://roque.run/docs">Docs</a>
</p>

<p align="center">
  <a href="https://www.producthunt.com/products/roque?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-roque">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1356710&amp;theme=dark">
      <img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1356710&amp;theme=light" width="250" height="54" alt="Roque - One workspace and shared memory for all your AI agents | Product Hunt">
    </picture>
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-363DDA" alt="License: MIT or Apache-2.0">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-363DDA" alt="Platform: macOS and Windows">
  <img src="https://img.shields.io/badge/built%20with-Rust%20%2B%20GPUI-363DDA" alt="Built with Rust and GPUI">
</p>

<p align="center">
  <img src="docs/media/one-chat.webp" width="900" alt="Code by Roque: one request in a chat, Claude Code builds the theme and Codex CLI draws its icons, then the review keeps one change and undoes the other">
</p>

## Why Roque

You already pay for more than one coding agent. Each one lives in its own terminal, forgets what the others learned, and has no idea the others are editing the same files.

| Without Roque | With Roque |
| :--- | :--- |
| One terminal per agent, and you copy context between them. | One conversation. Switch agents mid-thread; each one resumes its own session and gets only what is new. |
| Every agent rediscovers the same pitfalls. | A shared project memory, anchored to the code. Notes reach an agent the moment it touches that file. |
| What one teammate's agents learn stays on their laptop. | Notes, bots and branch handoffs travel through your own git remote, with who wrote them and which team owns the code. |
| Two agents edit the same file and you find out at merge time. | Chats in one folder take turns on a file and work at the same time on the others; code that depends on a file being changed gets a warning. |
| Parallel work means juggling tabs and hoping. | A task engine that runs agents in parallel within each provider's limits, with reviews and a full event log. |
| Long histories burn tokens. | Compressed history, code sent as AST slices, and a panel that shows exactly what each agent received. |
| Each role's prompt is written once per CLI, and every agent works alone. | Team templates: a planner, builders and a reviewer on different providers, each with its own subagents and models. |
| An agent asks for permission and waits until you are back at your desk. | Your phone shows it, and you allow it, deny it or answer it from there. |
| Dev servers and watchers agents start keep running unseen. | One Running view: every agent, subagent, process and port, each with Stop. |
| Skills, MCP servers and commands differ per CLI. | One table of what every agent can use, with one-click sharing and undo. |
| Recurring checks are a cron job you wrote, or a vendor's cloud. | Automations: any agent, pipeline or CLI runs a prompt on a timetable, or when a chat or a build ends, a commit lands or a pull request's checks fail, on your Mac, within your limits, and leaves a chat. A script or a plain notification needs no agent at all. |

## Quickstart

Download Roque from **[Releases](https://github.com/Roque-si/roque/releases/latest)** or [roque.run](https://roque.run), and have at least one agent CLI installed and logged in (`claude`, `codex`, `opencode`…). Roque can run a CLI's official install command for you, in a terminal you see, when you click Install; it never installs anything or logs in by itself.

| System | Download |
| :--- | :--- |
| **macOS** (Apple Silicon and Intel) | `Roque-<version>-macOS.dmg`: signed with a Developer ID and notarized by Apple. Open it and drag Roque to Applications. |
| **Windows** 10/11 (x64) | `Roque-<version>-windows-x64.zip`: unzip and open `Roque.exe`. SmartScreen may ask once (More info › Run anyway): the Windows build isn't signed yet. |
| **Linux** (x86_64 and aarch64, Wayland or X11) | `Roque-<version>-linux-x64.tar.gz` or `-linux-arm64.tar.gz`: extract it and run `./roque app`; its `install.sh` adds Roque to your applications menu. |

The first launch opens a setup: install or sign in to an agent, share the skills and MCP servers your CLIs already have, connect apps, choose the look and open a project. Skip any step, or open it later from **Help › Set Up Roque…**.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-setup-dark.webp">
    <img src="docs/img/roque-setup-light.webp" width="900" alt="The setup's agents step: Claude Code, Codex, Antigravity CLI and OpenCode ready, Kimi Code to sign in, Goose with an update, each with its version, and Continue">
  </picture>
</p>

Type a task in the composer and press Enter. The pill on the right picks the agent, model and reasoning. The two controls on the left say how its actions are approved (*Read only*, *Ask first*, *Auto*, *Full access*) and what its commands reach on the internet; Roque sets both with each CLI's own flags and sandbox.

To give agents you run in a plain terminal the same memory and warnings, run `roque init` once. It registers Roque's MCP server and hooks with every CLI it finds and starts the `roqued` daemon; `roque uninstall` undoes it.

> [!NOTE]
> macOS protects Downloads, Documents and Desktop. The first time Roque.app opens a project there, allow it under **System Settings › Privacy & Security › Files and Folders**. Roque shows a banner with a shortcut whenever it can't read a project.

### Windows

Roque finds CLIs installed through npm (`claude.cmd`, `codex.cmd`…) and runs them without `cmd.exe`, keeps each agent's processes in a job object so Stop ends all of them, and uses PowerShell for terminals.

### Linux

Updates are manual for now. API keys go to the Secret Service (GNOME Keyring, KWallet) and Start at login writes an XDG autostart entry. There is no in-app browser yet, so links open in your browser and agents don't get the web tools, and the iOS Simulator is macOS-only.

## Features

### Talk to any agent in one conversation

<p align="center">
  <img src="docs/media/every-agent.webp" width="900" alt="The logos of the 27 agents roll by with their count and land in a grid: 27 agents, one workspace">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-plan-dark.webp">
    <img src="docs/img/roque-plan-light.webp" width="900" alt="Roque: Claude Code working on a task, with its plan above the composer">
  </picture>
</p>

- **Switch agents mid-thread.** The next agent gets the shared context: earlier turns compressed, the branch handoff, project memory and attached code. An agent that already spoke resumes its native session (`--resume`, `exec resume`, `--session`).
- **See every window, and the conversation above them.** A ring under the composer shows how full the chosen agent's own session is (Claude Code, Codex and Devin report it; others are estimated). Its card adds what Roque keeps for the whole conversation across every agent, often more than any one window holds, of which each agent receives only what it needs, with the chat's spend. Each chat compacts itself between turns at a threshold you set (85% by default), by the agent's own CLI, the same model, one you choose or Roque's local summary. The agent then goes on by itself with what its plan had left, and what you write meanwhile goes right after.

<p align="center">
  <img src="docs/media/context-ring.webp" width="900" alt="The context ring opens its card: how full Claude Code's window is and with what, where it compacts itself, and what Roque keeps for the whole conversation across agents">
</p>

- **Plans above the composer.** While an agent works, its plan shows as "2 of 5 done". Plans come from each CLI's own todo tool, or from a `Plan:` list for the rest.
- **A reply that ends says what you can do.** What it decided, what it asks and what it would do next, each under its heading: a question with a few choices is answered with a click right there, and *Send next step* (or Tab in the empty composer) goes on. One line, or the agent's own words, if you prefer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-ending-asks-dark.webp">
    <img src="docs/img/roque-ending-asks-light.webp" width="900" alt="The end of a reply: Decision, with what was decided; Question for you, with its choices as buttons and Other…; Next step. Over the composer, a line says 1 question">
  </picture>
</p>

- **Questions answered together.** When an agent asks several, or one that takes more than a click, they come on one card above the composer: a step per question, options with their descriptions, several picks where the question allows, a preview beside the options, *Other…* and a note on each, then a review and one Submit. Nothing reaches the agent before Submit. An agent can also ask without stopping: the card opens at once and it goes on with what doesn't depend on your answer. Claude Code's `AskUserQuestion` and the ACP questions of Kimi, Antigravity CLI and Devin are answered in place; any other CLI's `Question: … Options: A | B` lines become the same card, answered as one message. *Answer in chat instead* (Esc) leaves it to the composer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-questions-dark.webp">
    <img src="docs/img/roque-questions-light.webp" width="900" alt="The question card: three questions as steps, the second open with its options and a code preview beside them, Back and Next">
  </picture>
</p>

- **Chats take turns on a file.** When agents work in the same folder, the one that needs a file another chat is changing waits until that reply ends, at no cost, and says whom it waits for. On different files they work at the same time, and in worktrees of their own they never meet.
- **Chats write to each other.** An agent can ask another chat of the project, whichever CLI runs it. The message wakes that chat, even after a reply that was stopped or failed, and the answer comes back to the one that asked. Neither counts as your approval, and after sixteen in a row they stop and tell you where things stand.
- **Long work goes on without the agent.** A build, a release or a long run of tests can be a job. It belongs to Roque's background service, so it goes on with the chat closed, the model changed or the app quit, and the computer stays awake for it. When it ends, Roque writes in the chat how it went and the agent goes on from there. Waiting for it spends no tokens.
- **What you send while an agent works is sorted.** A question is answered at once, only reading, and the agent goes on. A task of its own offers **Run in parallel**: another agent does it in its own Git worktree, and you merge it when you like. A correction points at **Steer**. The rest waits its turn, as does anything that isn't clear.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-queue-sorted-dark.webp">
    <img src="docs/img/roque-queue-sorted-light.webp" width="900" alt="Over the composer while Claude Code works: its plan with Split…, a task running in parallel in a worktree of its own, and four queued messages: a question being answered now, one that can run in parallel, one that changes what the agent is doing with Steer, and one that waits">
  </picture>
</p>

- **Ask on the side.** `/btw why a queue per customer?` while an agent works: a short read-only run of the same CLI answers from a copy of the chat, on a card above the composer. The reply goes on, the chat keeps no trace, and *Add to the chat* quotes the answer in your message if you want it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-aside-dark.webp">
    <img src="docs/img/roque-aside-light.webp" width="900" alt="The side question's card above the composer while a reply runs its tests: On the side, Haiku, read only; the question, its answer, Add to the chat, and a field to ask something else">
  </picture>
</p>

- **Pick the model from its chip.** The agent chip in the composer opens the picker right beside it, like the + menu: the models the CLI lists for your account with their context size, favorites and recents first, and beside them the chosen one's reasoning, speed and context window. On top, the account in use as one row whose submenu switches accounts, adds one or signs in.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-picker-account-dark.webp">
    <img src="docs/img/roque-picker-account-light.webp" width="900" alt="The model picker open from the composer chip: the agents, the account row and the models with their context size, and beside them the chosen model's reasoning, speed and context window">
  </picture>
</p>

- **Name another model in the message.** "Use Astra for the icons and you do the rest", in Spanish or English: a chip says what will happen before you send, and its menu (⌥M) picks this message, the whole chat, only that part, or ignoring it. The chat's agent stays in charge and hands the part over as a subagent, with rights no wider than its own.

- **Or let a small model choose.** With *Auto* on (Settings › Models, off at first), a small model reads each message and says how big and how risky it is; a fixed rule sends it to the fastest, the everyday or the strongest model. The reply says which one answered and why, and a click asks another. The same page picks which small model does it, and the ones for titles and commits and for subagents.

- **Any provider, by its address.** *Custom provider* takes an OpenAI- or Anthropic-compatible address, Ollama and LM Studio included, tests it, and puts its models in the picker of the agents that can use them. Its key stays in the keychain.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-named-model-dark.webp">
    <img src="docs/img/roque-named-model-light.webp" width="900" alt="A message that says to use Astra for the animation of the icons, and the chip under it with its menu: Just this message, Switch this chat, Hand over that part, which is picked, and Ignore">
  </picture>
</p>

- **One calm timeline for every CLI.** Whatever the agent, its work reads as the same one-line rows, in order: *Thoughts*, *Ran …*, *Read 4 files*, *Edited 2 files +12 −3*, *Used Linear · create issue* with the service's logo, the plan where it changed (*2/3 Fetch the remotes*) and the subagents it started. Each opens in place: a command to its folder, highlighted command and output, an edit to its diff, the plan to its checklist. How much shows is yours to choose, for every chat or for the one you're in, from the control beside its model: **only the agent's answers**, each run of steps in **one line** that changes as the agent works (*Running npm test · searched 5 times · read 4 files*, the default), a line per kind, or every step. Once it ends, the work folds into "Worked for 43s · 12 steps" above the answer. Motion is short and quiet, and *Reduce motion* turns it off.
- **Review what a reply changed.** Under each reply, its files with their counts; a click opens the Review tab at that file: the diff with the editor's highlighting, Keep and Undo on every hunk, per file and for everything, ⌥↓ ⌥↑ through the changes and ⌥⇧↓ ⌥⇧↑ through the files. Undo writes the file back only if nobody edited it since, and what you kept stays with the chat.

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-review-dark.webp">
    <img src="docs/img/roque-review-light.webp" width="900" alt="The Review tab beside a chat: the reply's twelve files with what was kept and undone, and a file's diff with Keep and Undo under each change">
  </picture>

<p align="center">
  <img src="docs/media/review-changes.webp" width="900" alt="Review changes opens the Review tab: Undo on the first change, Keep on the next, then Keep all, and it reads 12 of 12 kept">
</p>

- **Rewind, edit, retry and fork.** Edit a sent message in place and send it again, rewind to any message (Esc Esc opens the picker, ⌥↑ edits the last one), retry a reply with the same agent or another agent or model, fork a chat from any point, copy as text or Markdown, and restore the code to how a reply left it. When later replies changed files, you choose to keep or revert those changes; a file edited outside the agent is never overwritten, and Undo brings it all back. Each CLI's own session follows: Claude Code goes on in a copy cut at that point, the others continue from Roque's memory, and removed turns never reach an agent again.

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-rewind-dark.webp">
    <img src="docs/img/roque-rewind-light.webp" width="900" alt="Rewind the chat? The files the later reply changed, the README left as it is because it was edited since, and Cancel, Keep the changes, Revert the changes">
  </picture>

- **Bots.** Give an agent a name, a face and a job: a name and a sentence are enough, or start from one of six. A click in the sidebar starts a chat with it, `@reviewer` hands it one turn, and it can run on a schedule or hand work to your other bots. Each is a file, `.roque/agents/<name>.md` (agent, model, instructions, what it may do, tools), and *Sync* writes it as a native subagent for each CLI. *Import* brings in the subagents your CLIs already have.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-bots-dark.webp">
    <img src="docs/img/roque-bots-light.webp" width="900" alt="A chat where @reviewer finds a problem in a change and @tests writes the test for it, each reply with its bot's face, and the sidebar with seven bots">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-bot-new-dark.webp">
    <img src="docs/img/roque-bot-new-light.webp" width="900" alt="The New bot page started from Docs: six bots to start from, its face with Shuffle, its name, what it does and how it works, and Create bot">
  </picture>
</p>

- **Files and images.** Attach them from the composer's +, paste a screenshot, or drop files on the chat. Each CLI gets them its own way: image and PDF blocks for Claude Code, `--image` for Codex, `@path` for Gemini, `--file` for OpenCode, ACP image blocks for Devin, and a path for the rest. Roque keeps its own copy in `~/.roque/attachments` and uploads nothing.
- **Durable replies.** Switching projects never interrupts a reply. If Roque or the computer closes mid-reply, what arrived is kept and **Continue** goes on from the step it was on, in the agent's own session; a setting makes it go on by itself.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-thread-dark.webp">
    <img src="docs/img/roque-thread-light.webp" width="900" alt="A reply at work: between the agent's sentences, each run of steps in one line (Searched 2 times, read 3 files, ran 1 command), and at the bottom the live line, Running npm test, with what it did so far and for how long">
  </picture>
</p>

### Keep several chats open, side by side

Open another chat in a tab with the **+** over the conversation, or ⌘-click it in the sidebar. ⌥-click puts it beside the one you're in, and any tab can be dragged to an edge: two chats next to each other, or three, each with its own agent. Click one to write in it; the others go on in view. Each comes back where you were reading, with what you were writing, and all of them are there after a restart. A new chat keeps what you wrote before you send it too: it waits in the sidebar, and *New chat* goes back to it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-chats-side-dark.webp">
    <img src="docs/img/roque-chats-side-light.webp" width="900" alt="Two chats side by side: Claude Code finished the checkout in one, and in the other Codex CLI runs the tests of a fix">
  </picture>
</p>

### Float the chat over your work

When the files, the page or the terminal are what you want to look at, press ⌘⇧J and the chat floats over them. The conversation leaves the window and the composer stays at its foot, with what the agent does now, its plan, Pause and Stop. Its questions and approvals come there, and so does its answer when it ends, with the files it changed a click away. ⌘⌥J folds it all to a mark in the corner that says whether the agent works, waits for you or is done.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-float-working-dark.webp">
    <img src="docs/img/roque-float-working-light.webp" width="900" alt="A file across the window and the chat floating over its foot: the composer, and on its top edge what the agent does now, for how long, how far its plan is, Pause and Stop">
  </picture>
</p>

### Follow your chats from your phone

Add an iPhone, an iPad or an Android phone in **Settings › Phones** and it shows this computer's chats as they go. Read a reply, answer a question, allow or deny a command, start a chat, stop an agent, open a file that a reply names, read the changes, commit and push. The agents go on running on your computer, whatever CLI they are; the phone is their remote. It also tells you when an agent needs you, with the app closed, and you can answer from the notification. The app for iPhone and iPad is on the [App Store](https://apps.apple.com/app/id6853694872); the one for Android isn't on Google Play yet, and you can [ask to test it](https://roque.run/product/remote-control/#testers).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-phone-dark.webp">
    <img src="docs/img/roque-phone-light.webp" width="900" alt="The phone app on three iPhones: the chats that need you, one of them with its command and Deny and Allow once; that chat, where Claude Code asks to push a branch; and its changes, a file open, with Undo and Commit">
  </picture>
</p>

- **Your bots and automations are there too.** In a message, `@` names a bot or a file of the project, and `/` a command or a skill. *Bots* shows who can work in each project. *Schedules*, as the phone still calls them, shows what runs by itself and how its last run went: run it now, turn it off or make a new one.
- **You add each phone at the computer.** Scan a QR code that works once, for two minutes, then press *Add* there. There is no account.
- **You decide what each one may do.** *Watch*, *Reply* or *Control*, and less in the projects you choose: a project you don't share isn't there for that phone. No phone can add another, turn on Full access or see a secret, and Settings › Phones lists what each one did.
- **Only the two of them can read it.** Phone and computer talk through Roque's relay, or straight over your Wi-Fi if you turn that on, encrypted end to end.

### Decide what an agent may do, and what it reaches

Two controls in the composer, for each chat. **Approvals:** *Read only* looks and never changes anything, *Ask first* asks before every edit and every command that isn't only looking, *Auto* works on its own and asks before what looks risky (a push, a deploy, deleting outside the project), and *Full access* never asks. **Internet:** the commands an agent runs reach nothing, only git hosts and package registries, or everything.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-approval-dark.webp">
    <img src="docs/img/roque-approval-light.webp" width="900" alt="Above the composer, a card: Claude Code wants to run a command, Pushes to a remote, git push origin saved-cards, with Deny with a note, Deny, Allow for this chat and Allow once">
  </picture>
</p>

When an agent has to ask, a card shows the whole command or the diff, and why it asks. Allow it once, for the chat, or deny it with a note.

**Your sign-ins stay yours.** Commands in Claude Code and Codex, and on macOS and Linux in OpenCode, Kimi Code, Kilo, Crush, Cline, Continue and Qwen Code, can't read the ones kept on your computer: SSH keys, clouds, package registries, browsers, other agents' logins, the macOS keychain. GitHub is a permission of its own: turn on *GitHub sign-in* in a chat's internet menu and its commands can use `gh` and push as you, and nothing else opens.

Limits are held by the CLI's own sandbox, and not every CLI has one. On macOS and Linux (with `bubblewrap`), Roque puts its own around those seven: they write in the project, temporary folders, build caches and their own folders, and nowhere else. Claude Code, Codex and, on those systems, the seven can limit the internet; Claude Code and OpenCode can ask first. For the rest the menu says what they can't do, and Settings › Permissions lists what each one enforces.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-access-internet-dark.webp">
    <img src="docs/img/roque-access-internet-light.webp" width="900" alt="The internet menu in the composer: Blocked, Git and packages only with a check, and Allowed; GitHub sign-in, off; and notes on what is separate and that commands can't read the sign-ins kept on this computer">
  </picture>
</p>

### Pause an agent, then resume, hand off or split its plan

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-plan-split-dark.webp">
    <img src="docs/img/roque-plan-split-light.webp" width="900" alt="A plan split across Codex and Claude Code: one step done, one running, one waiting">
  </picture>
</p>

- **Pause, not Stop.** ⏸ next to the red ■, in the composer's corner while an agent works, interrupts the agent at the safest point its CLI allows:
  - Devin gets ACP's `session/cancel`;
  - Claude Code gets its own interrupt, which spares background tasks;
  - Codex and the others get Ctrl-C.

  Everything that arrived is kept. Servers keep running unless you say otherwise (asked once, then remembered). The pause is saved with the chat and survives quitting the app.
- **Paused · 2 of 5 done.** The drawer offers three ways to go on:
  - **Resume:** the same agent goes on in its own session from a short "continue from step 3" message;
  - **Hand off to…:** another agent, CLI or model gets a bounded resume packet (plan, files with diffs, last steps, open questions);
  - **Discard plan.**
- **Split across agents.** Give each step an assignee: a bot, a CLI, or a CLI and model. **Split…** is on the plan while its agent works too: it goes on until you press Start.
  - Mark steps that can run alongside the one before.
  - Suggestions come from your team's roles and from who did that kind of task well here before. A suggestion takes one click to apply.
  - Delegated steps become task-engine tasks with dependencies, review, quotas and budgets.
- **The plan comes back to the chat.**
  - Each step shows its agent, status and a one-line result. A step's question shows as buttons.
  - The plan ticks off as steps finish.
  - One Pause or Stop covers every step. The chat's agent can keep some steps for itself.
- **Small packets, not transcripts.** Each delegated or resumed run gets a bounded packet:
  - the chat's brief, the plan, its step, and what earlier steps produced;
  - brain notes on the files it will touch, pitfalls first;
  - a token budget with a list of what was cut and where to read it;
  - nothing a session already has.

  Each step shows "packet 3.1k tokens · saved 41k vs full history". What a step decides or trips over goes to the brain, credited to its agent and CLI.

### Build a team of agents

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-templates-dark.webp">
    <img src="docs/img/roque-templates-light.webp" width="900" alt="Team templates: each team's roles with their CLI, model and subagents">
  </picture>
</p>

Pick a ready-made team, adjust it and start working, or build your own.

- **Ten team templates:** Product squad, Ship-fast startup, Platform team, Security review board, Design-led studio, Data & ML, Bug-bash crew, Docs & DX, Legacy modernization and Mobile app team. Each role brings its instructions, rules and handoff, plus a CLI and model picked for the job. The reviewer always runs on a different provider from the builders. Change any role's CLI or model before creating the team; a CLI you don't have falls back to one you do. Save your own team as a template too.
- **One definition, every CLI.** A bot is one file, `.roque/agents/<name>.md`: change it once and every chat has the change. Whatever CLI a chat is on, `@reviewer` reaches it, and so does "have the reviewer look at this". A switch writes it for Claude Code, Codex and OpenCode opened outside Roque too, and keeps those files in step.
- **Bots own subagents, with the models you choose.** A `backend` bot can own a `db-migrator` on a small model and a `test-writer` on another CLI. On the parent's CLI they become its native subagents. On another CLI, Roque runs them as child tasks through `roque_delegate`, under your quotas, account limits and budgets. A subagent never gets more access than its parent, nesting stops at two levels, and one Stop ends the whole tree.
- **Pipelines with review.** Chain a planner, builders and a reviewer; an objection sends the work back for another round.

<p align="center">
  <img src="docs/media/make-a-bot.webp" width="900" alt="Making a bot: a name, a sentence on what it does and a face from the grid, then Create bot adds it to the sidebar and Chat starts a chat with it">
</p>

<p align="center">
  <img src="docs/media/agent-team.webp" width="900" alt="A team from a template: Product squad's five roles, each with its agent and model, Use template creates its bots and pipeline, and Running shows @backend on Codex with one subagent on Codex and another on Claude Code">
</p>

### See and manage everything that's running

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-running-dark.webp">
    <img src="docs/img/roque-running-light.webp" width="900" alt="Running now: agents with their subagents, task runs, and the processes agents left running with their ports">
  </picture>
</p>

- **The project's own tasks.** ⌘⇧P › *Tasks: Run Task…* (or `task ` in ⌘K) lists what the repository already defines: Roque's own `.roque/tasks.toml` (shared with the team; readiness, ports, tasks across repositories, `agent = false`), `.vscode/tasks.json` (with `dependsOn`, inputs and OS overrides), `package.json` scripts with the right package manager, Makefile, justfile, Cargo, Compose, Procfile, `deno.json`, pyproject, Gradle and Maven. Each runs in a terminal tab named after it as Roque's own process, shows in Running with its ports, Stop and Restart, and agents start it with `task_run` instead of improvising; `runOn: folderOpen` tasks run only once you allow it.
- **Code review and security on every change.** After an agent's turn, the proven open-source tools run on the lines it changed (gitleaks, OSV-Scanner, Semgrep, Trivy, hadolint and the project's own ESLint, Biome, tsc, Ruff, mypy, Clippy, go vet, RuboCop, ShellCheck), never installed by themselves, and the changes card says what is new. *Review* adds a second agent from the registry, on another provider than the author's, that reads the change with its intent, the repository's conventions, the brain's notes and the code around it; its findings sit on their lines with Apply fix, Ask the author to fix, Dismiss (which can teach a rule in `.roque/review/rules.md`) and a thread. The Security tab lists what is open, an optional gate stops commits and pushes with new high findings (overrides recorded with a reason), and a PR can be reviewed in a temporary worktree and commented on with your OK.
- **A vault per project, without a server.** Settings › Vault (or `roque vault`) keeps the project's secrets in `.roque/vault`, each environment encrypted to the teammates allowed to read it (age, post-quantum hybrid keys; your private key in your keychain), one file per secret so branches merge cleanly. Join and Grant through commits, Remove access marks everything that person could read for rotation, and a `.env` imports in one click. Tasks get secrets as variables with `env_from_vault`; agents get only the names, and values are hidden in every output Roque shows or saves.
- **The Running view** lists every agent at work in any chat, its subagents, the task engine's runs and every process an agent left running, with how long each has run. Open one or stop it from there; the status bar's "2 agents working · 3 processes · 2 ports" opens it too.
- **The computer stays awake for them.** While agents work Roque keeps the computer from going to sleep by itself, and lets it sleep when the last one finishes. The cup beside Settings says why it is awake and changes it: off, always, or for a time. Closing a laptop's lid still puts it to sleep.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-awake-dark.webp">
    <img src="docs/img/roque-awake-light.webp" width="620" alt="The cup beside Settings with 42 min next to it, and its menu: Awake for 42 min; Off, While agents work, Always, For a time with 30 minutes, 1, 2 or 4 hours and Until agents finish; Keep the display on too, Only when plugged in">
  </picture>
</p>

- **Commands as they run.** A running command shows its last lines; opened, it is a terminal card with the exit code (red when it failed), duration and folder.
- **Processes and ports.** Dev servers and watchers an agent starts sit above the composer with their port as a `localhost` link. They outlive the reply, the agent's CLI and Roque itself, until you press Stop, delete the chat, or choose to stop them when Roque quits; one that dies on its own shows as exited with its last output. Stop goes through the CLI where it can (Claude Code); otherwise Roque stops only processes in that agent's own process group, never anything else.

<p align="center">
  <img src="docs/media/dev-server-stop.webp" width="900" alt="A dev server an agent left running: the list under the composer has its port as a link, Running now shows its output, and Stop ends it">
</p>

### See, open and steer subagents

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-subagents-cards-dark.webp">
    <img src="docs/img/roque-subagents-cards-light.webp" width="900" alt="Three subagents Claude Code started, in one frame in the reply: one finished, two at work with what each does now, Open and Stop; the sidebar lists them under the chat">
  </picture>
</p>

- **A row where each one was spawned.** What it was given, who does it, what it does right now (*Running npm test · 45s*), with *Open* and *Stop*; one that needs you says what it asks, with *Answer*. Three or more started together have a line that counts them, *6 agents · 4 working · 1 needs you*, and fold once they end. The sidebar lists the ones at work under their chat.
- **Open one as its own conversation.** What it was given, its words and steps as they come, what the command at work prints, its plan and the files it changes, and its report, with the other agents of the reply a click away.
- **Write to it.** Work your agent hands to another one, whatever its CLI, takes your messages: it reads them at its next step, or at once with *Send now*, and goes on in the same session with nothing lost. It asks and you answer on its page; once it ended, ask it for more. Claude Code's own subagents take messages too. Where a CLI has no way in, the message goes to the main agent and the page says so.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-subagent-open-dark.webp">
    <img src="docs/img/roque-subagent-open-light.webp" width="900" alt="An Explore agent opened as its own transcript: the prompt the main agent gave it, its steps, a message sent to it alone, and the composer addressed to it">
  </picture>
</p>

<p align="center">
  <img src="docs/media/subagents.webp" width="900" alt="Claude Code is picked from the agent menu, the prompt is typed, and its subagents work in parallel, one opened to its steps">
</p>

### Scan a whole repository with Shield by Roque

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-shield-overview-dark.webp">
    <img src="docs/img/roque-shield-overview-light.webp" width="900" alt="Shield by Roque: the sidebar headed Shield by Roque, and the overview with the security posture as a score and grade, the open findings by severity, a deep scan at work with each agent's step and its budget, the findings that need attention, the projects and the latest scans">
  </picture>
</p>

The sidebar's header names the product showing: **Code by Roque ⌄**, **Shield by Roque ⌄** or [**Automations by Roque ⌄**](#automate-what-repeats), all in one window (⌥⌘1, ⌥⌘2, ⌥⌘3, and ⌥⌘S for the next one). Code's review checks a change while the agent that made it is still there; Shield checks a whole repository on purpose.

- **A deep scan.** It maps the attack surface and writes a threat model, runs the scanners over everything with history included (Opengrep with Roque's rules and Betterleaks; Semgrep when it is installed and CodeQL when you allow it), sends one agent per class of bug to hunt in parallel (authorization and IDOR, injection, secrets and cryptography), has a second model judge every finding against the code, and writes a report with the evidence, in Markdown and SARIF.
- **Whether it is ready to ship.** A project opens on the answer, *Not ready*, *Can't say yet* or *Ready*, with its reasons, what to fix first, and what was checked and what wasn't. A project nobody scanned, or whose code changed since, never reads as ready.
- **From the finding to the deploy, without leaving it.** *Fix* has an agent write the fix in a copy of the repository, runs your tests in a sandbox and asks a second model to read it. Its page says what was wrong, what changed and what behaves differently, with the diff; from there you commit, open the pull request, merge and deploy, each with your click. Several fixes work at once.
- **Cost first, then a budget.** The plan shows each stage and its estimate before anything runs, and the scan stops at the budget you set.
- **Runs that outlast the view.** A scan goes on while you switch pages, products or restart Roque, with Stop, Resume and its history to compare.
- **Views for the work after.** An overview across projects, a findings table with each finding's detail, *Open in Code* at its line and Dismiss with a reason, the scans with their timeline, policies and scanners (installed from Shield when you ask), and reports.

### Preview what agents build

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-artifacts-dark.webp">
    <img src="docs/img/roque-artifacts-light.webp" width="900" alt="A reply with cards for the dev server the agent proposed and the files it made, pictures with thumbnails">
  </picture>
</p>

- **A browser next to the chat (macOS and Windows).** Links in replies and the dev servers agents start open in a Web pane with an address bar, back and forward, reload, zoom and "Open in browser". ⌘-click still opens your browser. A port an agent's server listens on is one click from a preview; nothing opens by itself. You write in it as in any browser: the page you click has the keyboard, and copy, paste and undo are its own.
- **It searches, and takes a browser's keys.** An address opens, and any other words go to Google; a path of your computer is never sent. ⌘R reloads the page and ⇧⌘R does it without the cache, ⌘L goes to the address, ⌘F finds words in the page, ⌘[ and ⌘] go back and forward, and ⌘+ and ⌘− zoom. On Windows the keys are the ones Chrome and Edge use.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-web-agent-dark.webp">
    <img src="docs/img/roque-web-agent-light.webp" width="900" alt="An agent signing in on a dev server in the Web pane: the chat shows a live card with a picture of the page, the pane a strip with what the agent does and Stop">
  </picture>
</p>

- **Your sign-ins, from the browser you use.** *Import sign-ins…* in the pane's ⋯ menu copies the cookies of the sites you pick, so they open here already signed in: from Chrome, Arc, Brave, Edge, Dia, Vivaldi, Opera, Firefox, Zen, Safari and more. Nothing changes in the other browser, and macOS asks you before Roque gets its key. Only you can do it: no agent has a tool for it, and none sees a cookie. On Windows it works with Firefox and its kin, since the others lock their cookies there.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-web-signins-dark.webp">
    <img src="docs/img/roque-web-signins-light.webp" width="900" alt="Import sign-ins over the Web pane: from Chrome, the sites with a sign-in and when each was last used, the page's own site already picked, and Import 1 site">
  </picture>
</p>

- **Diagrams, drawn.** A Mermaid block in a reply is drawn in your theme's colors: flowcharts, sequence, class, state and entity diagrams, with the source, a copy and a larger view one hover away. `.mmd` files open the same way. No browser and no network; what Roque can't draw stays as text and says why.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-diagram-dark.webp">
    <img src="docs/img/roque-diagram-light.webp" width="900" alt="A reply with its Mermaid flowchart drawn between two paragraphs: a webhook, a check of its signature, a queue per customer and where the fifth error goes, with the source, copy and larger buttons on it">
  </picture>
</p>

- **Every file a reply names opens.** A path in an agent's words is a link when the file is there: a click opens it in Roque at its line, or in its own app when Roque can't show it, and a right click attaches it to the chat, copies its path or reveals it. No click runs a program or a script.
- **Cards for what a reply made.** A report, a chart, a ZIP archive, a spreadsheet saved in Downloads: each gets a card with its kind and size, with a thumbnail for pictures. HTML and PDF open in the browser, images and SVG with zoom and pan, Markdown rendered, CSV as a table, Mermaid drawn. Each viewer can reveal the file in Finder, open it in its default app or copy its path. Files opened from the tree, quick open, the Git tab or a link go the same way: images, PDF, audio and video open in their viewers, never as text.
- **`roque_preview`.** Agents can propose a page or a project file through Roque's MCP server; the proposal is a card with Open, never a window that steals focus.
- **Agents that use the page.** A chat's agent drives its Web pane with `web_*` tools: tabs to open, pick and close, an outline of the page with refs, click, type, hover, scroll, select, keys, files, screenshots, the console, the network log, page settings and waits, all in Roque's own webview (no Chrome, no Playwright). It works on localhost and the sites you opened or named in the chat; any other site asks you first, on a card in the chat that finds you wherever you are, for that chat or for good. What you were reading stays in its tab. It attaches your project's files to a post or a form by itself, with no file dialog; any other file asks you first, and one that looks like it holds secrets never goes. It never types into a password field, every action rings the element on the page, and the pane's Stop ends it for that reply. The chat's step shows the page as a live card, then folds to "Used the browser". A read-only chat can look but not click.
- **Annotate.** Click an element or drag a box in the Web pane (⌘⇧D) and the composer gets its outline, selector, a cropped picture and, in React, Vue or Svelte dev builds, its source file and line.
- **Developer tools.** The pane's panel button (⌥⌘I) opens Network, Console, Elements and Page settings under the page. Network lists every request with status, type, size, time and a waterfall, filters by type and search (`status:4xx`, `method:POST`), and shows headers, payload, a preview, the response and timing, with Preserve log, Disable cache, throttling (Fast 3G, Slow 3G, Offline) and Copy as cURL. The Console keeps logs, warnings, errors and failed requests with links to the project's files, and runs JavaScript in the page. Elements shows the markup; hovering a node highlights it on the page, picking one on the page selects it, with its box model and computed styles. Page settings lays the page out as an iPhone, Pixel, iPad or laptop (scaled to fit), sets the user agent, touch, color scheme, reduced motion, location, language and time zone, and clears cookies, storage or the cache after asking. WebKit's Web Inspector (Edge DevTools on Windows) is one click away. Agents get the same data: `web_network`, `web_console` and `web_emulate`, with credentials and passwords hidden.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-web-devtools-dark.webp">
  <img src="docs/img/roque-web-devtools-light.webp" width="900" alt="The Web pane's developer tools: the Network tab under the page, nine requests with status, type, size and time, a failed 404 and 501 in red, and the selected fetch's JSON preview">
</picture>
</p>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-web-page-settings-dark.webp">
  <img src="docs/img/roque-web-page-settings-light.webp" width="900" alt="Page settings: the page laid out as an iPhone 16 and scaled to fit, Slow 3G, and the device, appearance and network settings under it">
</picture>
</p>

- **Untrusted by default.** Pages get no bridge into Roque. An HTML artifact is served read-only from its own folder through `roque-artifact://`. It loads nothing from the network unless you allow that; a page from outside the project never does, and the text of the files beside it isn't its to read. A popup opens a tab, and only when you click; downloads ask first, and cookies live in Roque's own store under `~/.roque/web`, with Clear browsing data a click away.

### Run the iOS app beside the chat

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-simulator-dark.webp">
    <img src="docs/img/roque-simulator-light.webp" width="900" alt="The iOS Simulator pane next to the chat: the live picture in a device frame, its controls beside it, Build & Run for the project's app, and the ring where an agent just tapped">
  </picture>
</p>

- **The iOS Simulator in a pane (macOS).** Pick a simulator (grouped by runtime, with its device type beside your own name for it) or make one with New simulator…, boot it, and see its screen live in a device frame. A click is a tap, a drag or a scroll a swipe, and typing goes to the device; Home, Lock, the volume, Rotate, Shake, light or dark, Open URL, Location and Screenshot sit beside it. Taps go through AXe; without it the pane shows the picture and the one line to install it.
- **Build & Run the project's app.** The pane finds it in the chat's folders (an Xcode scheme, Expo, React Native, Flutter, Capacitor or Kotlin Multiplatform), builds it for the simulator you chose for the project, installs and launches it, with the log folded under the picture. A project with no iOS app says so, and a web app gets a button to the web pane.
- **Agents use it too.** `app_run` builds and launches the project's app on that same simulator; `device_list`, `device_boot`, `app_install`, `app_launch`, `device_screenshot`, `device_ui_tree`, `device_tap`, `device_swipe`, `device_type`, `device_button` and `device_logs` on Roque's run server, scoped by the chat's grant: a read-only chat can look but not tap. Each agent tap shows in the pane as a brief ring. A simulator an agent boots shuts down when its chat is deleted, when Roque quits or after 10 idle minutes; one you booted never does. Settings › Devices turns agents' access off.
- **What is this computer missing?** Settings › Devices (and the empty pane) checks Xcode, its license and first launch, iOS runtimes, AXe, the Android SDK, adb, the emulator, virtual devices, acceleration, memory and disk, on macOS, Windows and Linux. Roque only checks: every missing row has the command to copy or the page to open.

### Android emulators, hot reload, and agents that use the device

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-emulator-dark.webp">
    <img src="docs/img/roque-emulator-light.webp" width="900" alt="The Android pane: an emulator's screen in a drawn frame, Back, Home and Recents beside it, an agent's tap as a ring, and the bar naming the agent at work with Stop">
  </picture>
</p>

- **Android emulators in a pane (macOS, Windows, Linux).** Your virtual devices and running emulators in one picker, Boot without an emulator window, the screen inside Roque, and clicks, drags and typing sent to it; Back, Home, Recents and Rotate beside it. An agent that wants a connected phone asks you first, on a card in the chat: for that chat, or for good (Settings › Devices › Phones).
- **Build & Run, hot reload and reload.** Gradle, Flutter, React Native and Expo apps build, install and launch on the emulator you chose, with progress in the status bar. Flutter hot reloads and restarts, React Native and Expo reload through Metro, Swift apps use InjectionIII if you turned it on, and native apps rebuild. After an agent's turn changes files, Flutter hot reloads and the web pane reloads by themselves (Settings › Devices).
- **Agents work the device in a loop.** The same `device_*` tools drive iOS simulators and Android emulators: look (`device_screenshot`, `device_ui_tree`), act (`device_tap` by label or id, `device_swipe`, `device_type`, `device_button`, `device_open_url`), check again, and `device_reload` after changing code. `device_files` puts your project's photos and documents in the device, for the app's own picker to find. Each action shows as a ring, and on both the iOS and Android panes a bar names the agent at work, with Stop.


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-devices-phones-dark.webp">
    <img src="docs/img/roque-devices-phones-light.webp" width="900" alt="Settings › Devices: the switches for agents and reloads, and Phones, each connected Android phone with its Allow switch and what allowing it means">
  </picture>
</p>

### Share one memory across agents

- **A brain in Markdown.** Decisions, pitfalls, conventions, how-tos and preferences live in `.roque/brain` (it opens in Obsidian). Every agent, Devin and other ACP agents included, saves notes with the `brain_remember` tool (or `Remember:` lines); near-duplicates merge.
- **You decide what stays.** *Rebuild from conversations* reads the project's past Roque chats and CLI sessions, incrementally and with an estimate first, and proposes notes into an inbox grouped by topic, each linked to the turn it came from: keep, edit, merge or discard, in bulk, with undo. Notes are content-addressed and anchored to blobs, symbols and fingerprints, so they follow code that moves or is renamed, go *stale* when it changes, and stay on their branch until it merges.
- **It finds the note that answers you.** Each note keeps the questions it answers, so *why doesn't the invoice add up?* finds *VAT is worked out by line*. Agents get what answers your message, from every repository of the project, and nothing when no note does. *Write questions* gives them to the notes you already have, once you've seen what it takes. With an embedding model on your computer, notes are found by meaning too, and across languages. `roque brain eval` says how well yours are found.
- **Memory when it matters.** When Claude Code or Codex is about to read or edit a file, Roque hands it the notes anchored to that file, pitfalls first, once per session. OpenCode gets them after the tool runs (from a terminal, with `roque init`) or on its next turn.
- **Reviews teach the team.** When a reviewer asks for changes, the reasons are saved as pitfalls on the code they concern, so the next agent that touches it, whatever its CLI, already knows. An approval raises their confidence.
- **Search everything.** ⌘K searches Roque's chats and your Claude Code, Codex, Gemini CLI, OpenCode and Devin sessions; with the local embedding model it also matches by meaning and across languages.

<p align="center">
  <img src="docs/media/shared-brain.webp" width="900" alt="Claude Code fixes a bug and saves a note, the note joins the graph of the whole project, and Codex CLI is given it when it reads the same file">
</p>

### Work as a team, through git

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-team-dark.webp">
    <img src="docs/img/roque-team-light.webp" width="900" alt="A teammate's branch handoff above the composer, and the Brain panel with each note's author, the team that owns its code, and the Mine / Team / All filter">
  </picture>
</p>

Front end in one head, back end in another: turn on *Share with the team* (Settings › Team) and the brain, bots, skills, instructions and branch handoffs go in the repo. Teammates get them with `git pull`, reviewed in the same pull request as the code. There is no Roque server.

- **Commit what matters, nothing else.** Roque keeps `.roque/.gitignore` as an allow-list, so sessions, caches, indexes and worktrees stay on your machine. Shared files merge cleanly: one file per note, agent and branch, and delivering a note never changes a committed file.
- **Who wrote what.** Notes and review pitfalls record the repo's git identity and the CLI ("by Ana via Codex"); the Brain panel filters *Mine / Team / All*. Names stay in the files you commit and never reach an agent.
- **Teams own code.** `.roque/teams.toml` lists teams, members and the paths they own, CODEOWNERS-style, or whole repos of a multi-repo workspace. An agent about to change another team's code is told whose it is and gets that team's pitfalls and decisions first.
- **Hand a branch over.** A branch's handoff is committed with it; whoever checks it out gets the goal, next step and dead ends in their agent's context and above the composer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-live-team-dark.webp">
    <img src="docs/img/roque-live-team-light.webp" width="900" alt="The Team panel on a workspace with api and web: who is working now and on which branch, the cards route Leo is changing marked Affects you because web's checkout calls it, the files teammates are editing, and the API client Ana and Mia both changed, in amber; above the composer, a notice about the route">
  </picture>
</p>

**Live with teammates, on the same network or through your own relay.** Git carries what should be reviewed; *Live with teammates on this network* (Settings › Team) carries what changes by the minute. Teammates' Roque daemons on the LAN find each other, pair once (one asks, both screens show the same code, both approve; or type a six-digit code), and keep each other up to date on who is on which branch, each agent's goal and plan step, the files being edited, the interfaces their diffs change (a route, an exported signature, a migration, an OpenAPI, GraphQL or proto file) and decisions not yet in git. When Ana's agent opens checkout code that calls `POST /api/cards` while Leo's agent is changing it, it hears so before it reads; editing the file Leo's agent is editing warns like a local collision; task claims keep two machines off the same task; and each teammate gets a small journal of what they have been doing. The Team panel shows it at a glance: who is working now, what is in flight in each repository with what *affects you* (and a draft for your agent in one click), a file you and a teammate both changed as a conflict to be before anyone pushes, and what teammates landed lately; the Git tab, the Files tree and the sidebar carry the same marks. Teammates not on one network go through a relay the team runs itself (`roque relay serve`), which forwards ciphertext it can't read; a team secret kept in each keychain lets teammates in without pairing. Encrypted end to end (Noise), nothing goes to a Roque server, no file contents or chat text are ever sent, and it is off until both the project and the person turn it on.

<p align="center">
  <img src="docs/media/live-team.webp" width="900" alt="Three teammates' agents appear in the Team panel, Leo's renames an API field, and Claude Code gets the Roque live line when it reads the code that uses it">
</p>

**Organizations and forges, not only GitHub.** Roque reads which forge, organization and repository each repo is on from its remotes, offline: GitHub and GitHub Enterprise, GitLab (with subgroups and self-managed), Bitbucket Cloud and Server, Azure DevOps, Gitea, Forgejo and Codeberg. The Git tab and the Files tree show each repo's mark and `org/repo`, group a workspace that spans organizations, and open the repo, branch, file at a line or pull request on its forge. With the CLI you already use signed in (`gh`, `glab`, `az`, `tea`), the Git tab shows the branch's pull or merge request with its review and checks, Settings › Team › Organization lists the organization's teams and suggests a `teams.toml` from them and `CODEOWNERS` (shown first, written on confirm, with Undo), and the Team panel tags teammates in the same organization or repository from per-connection tags, never names. Roque stores no forge token and never signs in for you.

**Start from an issue.** *Issues* lists the open issues of the project's repositories on GitHub, GitLab, Azure DevOps (work items), Gitea, Forgejo and Codeberg, through the same CLIs, with a search and *Assigned to me*. *Start a chat* opens a chat with the issue in its composer, and nothing is sent until you send it; in a worktree, the branch is named after the issue. The chat keeps the issue in its header, and a pull request from its branch offers `Closes #128` in the description, on the forges that read it. What other people wrote reaches the agent marked as data, not as instructions.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-issues-dark.webp">
    <img src="docs/img/roque-issues-light.webp" width="900" alt="The Issues page beside a new chat: acme/web on GitHub, Open and Assigned to me, a search, and one line per issue with its number, title, labels and when it last changed">
  </picture>
</p>

**The team's kit: integrations, skills and plugins everyone sets up the same way.** *Share with the team…* on an integration's, skill's or plugin's page adds it to `.roque/toolkit.toml`, committed with the project: its catalog id (or how it connects, with `${PLACEHOLDERS}`), who it is for (everyone, or teams from `teams.toml`), whether it is required, and why. No token is ever written; Roque refuses anything that looks like one. Each teammate sees in *Plugins › Team* where each entry stands in their own apps (*Installed in 2/3 apps*, *Missing*, *Needs sign-in*, *Not for your team*) and **Set up what the team uses** adds the missing ones through the same previewed plans as Plugins, asking for each token once (kept in their keychain) and running each CLI's own sign-in, with one Undo. A pull that adds entries says so above the composer; live sync shows who has the whole kit (*Kit 4/4*, *Missing Linear*), carrying entry keys only; and an agent whose task links to a service the team uses but this machine lacks gets one line saying so.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-team-kit-dark.webp">
    <img src="docs/img/roque-team-kit-light.webp" width="900" alt="Plugins › Team: Sentry, Linear for Backend only, GitHub and the release-notes skill, each with its state on this computer, who of the live teammates has it, Install, and Set up what the team uses">
  </picture>
</p>

<p align="center">
  <img src="docs/media/git-commit.webp" width="900" alt="The Git tab: two repositories, each branch's pull request with its checks, and the commit box, where the sparkles button writes the message before Commit">
</p>

**A Git panel you can work in.** Changes as a tree (or a list) in Staged, Changes and Conflicts sections, with multi-select, keyboard navigation and a menu on every row; diffs that stage, unstage and discard hunk by hunk; conflicts resolved ours, theirs or both. The Advanced view has the commit graph with lanes and search, branches with ahead/behind, stashes, tags, remotes, the reflog and worktrees. Every reset, rebase, squash, amend, discard or delete shows exactly what it will do first and comes with Undo where Git allows; a Git commands palette explains each command in a line, and *Ask the agent* hands a conflict or a detached HEAD to the chat. It stays quick on 100,000 files.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-git-changes-dark.webp">
    <img src="docs/img/roque-git-changes-light.webp" width="900" alt="The Git tab's changes as a folder tree with a file's menu open, and the file's unstaged diff with Stage and Discard under its hunk">
  </picture>
</p>

### Bring your past conversations together

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-history-dark.webp">
    <img src="docs/img/roque-history-light.webp" width="900" alt="All conversations: past conversations of several CLIs in one list, and one in the preview with its memory built by Claude Code">
  </picture>
</p>

Worked on the same thing in Claude Code, then Gemini, then Codex? *All conversations* (sidebar or ⌘K) lists what every CLI on your Mac remembers and merges the parts into one memory, in order.

- **Every source, read-only.** Claude Code, Codex, Gemini CLI, OpenCode and Devin sessions from their own files and databases, Roque's chats, and Claude app or ChatGPT chats through their data export (*Import…*). Filter by CLI, project, date and words.
- **A real memory of each one.** *Build memory* compacts a whole conversation, even 300 messages long, the way Claude Code compacts its own: request and intent, files and code (snippets verbatim), errors and fixes, every message you wrote, pending tasks, current work and the next step quoting your latest request. Long ones go part by part, then merged. It runs on your CLI's smallest model on your own sign-in (Claude Code's Haiku, Codex at low effort, Gemini Flash-Lite), shows calls and tokens before and after, and is kept until the conversation changes. Automatic building is a setting, off by default, with a daily cap.
- **Continue it two ways.** *Continue in Claude Code* (or Codex, Devin…) continues the CLI's own session inside Roque with its agent fixed, nothing lost; while the other app still writes it, Roque follows it live and read-only. *Continue with any agent from memory* starts a new chat from the memory, and its agents read the source's exact messages when they need them through Roque's `past_context` tool.
- **Merge several.** Tick a few: their memories (or, without, the decisions, questions, next steps and files Roque reads from their own lines, free) go in the order they happened, with conflicts pointed out and each item credited to its conversation; decisions, fixes and preferences can go to the brain.

`roque history ls|show|merge|memory|context|import` does the same from a terminal.

<p align="center">
  <img src="docs/media/continue-conversation.webp" width="900" alt="A Devin chat still running in its own app opens live and read-only; when Devin stops, Continue in Devin makes it a Roque chat with the agent locked">
</p>

<p align="center">
  <img src="docs/media/merge-conversations.webp" width="900" alt="Four past chats from different CLIs are ticked and merged into one memory, and a new chat continues from it">
</p>

### Orchestrate work across agents

```sh
roque task new "Add rate limiting to the API" --assign implementer --reviewer reviewer \
  --accept "429 after 100 requests per minute" --accept "tests cover the limit"
roque task ls                 # the task tree
roque task show 12 --events   # the run, its thread and every event
```

The task engine runs inside `roqued`, so work goes on when the window closes:

- **Tasks and subtasks** with an owner, a reviewer and acceptance criteria. A claim is tied to its run, so a crashed process frees its task, which retries once.
- **Event-driven scheduling** with caps per machine, per provider (to respect your plan's limits) and per agent. When a CLI reports a usage limit, that provider pauses with backoff and its runs wait.
- **A bounded context packet** for every run: role, task, a deterministic task summary, new messages, brain notes and code slices. Anything cut is listed, with the command to fetch it.
- **Reviews with a cap:** after 3 rounds of requested changes, the task asks you. Isolated git worktrees per task are optional.
- **An append-only event log** that tells the whole story of every goal.

### Automate what repeats

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-schedules-dark.webp">
    <img src="docs/img/roque-schedules-light.webp" width="900" alt="Automations by Roque: a project's flows on a canvas. Every day at 02:00 the nightly tests run; then the release notes, and if they fail an agent fixes what broke and tells you. The sidebar has the pages, what needs you and every automation by project, and a chat with an agent floats at the foot">
  </picture>
</p>

**Automations by Roque** is the third product in the window, beside Code and Shield: work that starts by itself, at a time you set or when something happens. A job fails, an issue is opened, a note of the project's memory no longer matches its code.

- **See the flows, and change them there.** Each automation is a box on a canvas, with what starts it before it and what follows it after: *then*, or *if it fails*. Drag a line from one to another to connect them, or the **+** at its right to add what comes next. Click one for its prompt, its memory and its runs. While it runs its line has its color, with how long it has been at it. The same automations are a list one click away.
- **Or ask an agent.** The chat floats over the canvas. What an agent proposes comes to it as a dashed box, in its place in the flow, and does nothing until you approve it.
- **What needs you comes first,** whatever project it is of: a proposal, a script that changed since you approved it, a run that asks you something. *Runs* has every run by day, with what set it off, what it cost and its chat.

<p align="center">
  <img src="docs/media/automations-canvas.webp" width="900" alt="A box on the canvas opens its details, the plus of another opens a form for what runs after it, and an agent asked for a weekly check proposes one: a dashed box that waits for Approve">
</p>

```sh
roque automation add "Nightly review" --when "daily 02:30" --agent reviewer \
  --permission read-only --only-if-changed --prompt "Review today's changes by severity"
roque automation add "Failing checks" --on checks-failed --agent reviewer \
  --permission read-only --prompt "Find out why the checks failed"
roque automation add "Changelog" --on job-finished --only-job "Release *" \
  --script scripts/changelog.sh --commands any
roque automation add "Notes to review" --on brain-inbox --notify
roque automation ls             # next and last runs
roque automation history nightly-review
roque automation memory nightly-review   # what its agent noted down for its next run
```

- **Begin from a template or from nothing.** Seven are ready to change: triage new issues, look into failing checks on release branches, diagnose failed jobs, test every commit, garden the brain, distill the day and watch the deploy branch.
- **What starts one.** A preset or cron in your time zone, or an event: a chat, a job or another automation that finished or failed, a chat or a job that needs you, a note of the project's brain that needs a check or waits in its inbox, a commit, a branch updated from its remote, an issue opened or assigned to you, a pull request opened, its checks failed, or a review that asks for changes.
- **What it does.** One thing: a bot, a pipeline or a CLI with your prompt, a script of yours with no agent, or only a notification, which costs nothing. `roqued` fires an agent's as a task, so it gets the same caps, usage-limit pauses, account switching and key budgets as any other run. Each agent's run leaves a chat, and every run a notification and a line in the history.
- **What it remembers.** An agent's automation has a memory of its own: short notes its agent leaves for the next run, in a file of yours that never enters git. Its details show it, and you can correct it or empty it.
- **It never piles up.** It never fires twice, a run missed while the Mac slept catches up once or is skipped, and runs never stack. A run never sets itself off again, and automations that wait for one another stop after three.
- **You approve what runs.** Each one is a file, `.roque/schedules/<id>.toml` for the project or `~/.roque/schedules/` for you. One that arrives with a `git pull` waits for your approval, and so does every script. What others wrote in a pull request or an issue reaches the agent marked as data.

It opens on the project you have open; a menu shows another's, or every project's. Start at login is an opt-in switch, and nothing goes to a vendor's cloud. Until 0.1.26 they were called schedules: `roque schedule` still works, and your files stay where they are.

### Let agents use Roque

| Tool | What an agent can do |
| :--- | :--- |
| `roque_automation` | List, create, change, delete and run automations, at a time or when something happens: with a prompt, a script or only a notification. What it creates or changes is a proposal you approve. |
| `roque_job` | Hand Roque a command that takes long, such as a build or a release, which goes on with the chat closed. What the chat couldn't run without asking you waits for your OK. |
| `roque_process` | See the servers and shells agents left running in the project, with ports and uptime, and stop one. |
| `roque_chat` | List the project's other chats, read one, or write to its agent, whose answer comes back to the chat that asked. |
| `roque_user` | Send you a notification, or ask a question, which opens on its card above the composer while the agent goes on. |
| `roque_info` | Read its own usage limits and API key budget, which team owns a path, the workspace's repos and the project's bots. |
| `roque_memory` | Read and write the notes an automation keeps from one run to the next. |

Every agent Roque runs gets these tools, in Claude Code, Codex and OpenCode, `roque_job` and `roque_chat` only in a chat and `roque_memory` only in an automation's runs. Each call carries the run's signed grant, which names its project, its chat or task, the agent and what it may do, so an agent can't act as another one or reach another project. An automation an agent proposes waits in Automations by Roque (*Proposed by @reviewer via Codex in chat “Fix login”*, Approve or Reject) and never asks for more than the agent's own run had. Letting agents make them without asking is a per-project switch, off by default, and one with a script or that an event starts waits for you all the same. Stopping reaches only processes agent runs in the project started, notifications are rate-limited, and every change is logged with who made it. They cost about 700 tokens of context, `roque_job` about 220 more, and an automation's `roque_memory` about 105.

### See your codebase as a graph

The project map (⌘K → *Project map*) draws every file, or every folder in large repos, as a cell; calls, imports and type uses are the links. Hover to light up neighbours, click to open. It indexes in memory with tree-sitter, so no daemon is needed. Symbols get their own call graph.

### Bring your integrations to every agent

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-plugins-dark.webp">
    <img src="docs/img/roque-plugins-light.webp" width="900" alt="Plugins: each integration with the apps that have it, what it still needs, and the catalog of official servers">
  </picture>
</p>

<p align="center">
  <img src="docs/media/plugins.webp" width="900" alt="The integrations Roque connects, with their official logos, then the Plugins page as every agent gets each one">
</p>

*Plugins* (sidebar or ⌘K) opens as a full view beside the sidebar, as in Codex, and reads the MCP servers, Desktop Extensions and connectors your apps already have, from their own files: Claude Code, Claude Desktop, Codex and its app plugins, OpenCode, Cursor, Devin, VS Code, Windsurf, Zed, Kiro and LM Studio. Each service shows once, with where it is and where it isn't: *GitHub (MCP): in Claude Code, Claude Desktop and Cursor; not in Codex, OpenCode*. **Add to more apps** copies it to the ones you pick, **Finish setup** fills in what is missing, **Test** starts a local server for a moment and lists its tools, and **Sign in** opens the CLI's own sign-in. Below, a bundled catalog of official servers from their makers (GitHub, Linear, Notion, Sentry, Figma, Stripe, Supabase, Cloudflare, Vercel, Atlassian, Playwright, Context7 and more), each checked on its maker's page, adds one with **+**.

**Several accounts of one connector, signed in once.** A Cloudflare login per client: *Add account* signs in to each one time, in Roque, and Claude Code, Codex and twelve more agents use it without a sign-in of their own. Roque asks the service whose account it is and shows it, so a browser still in the first one doesn't pass for the second. Type `@cloudflare` in a message and pick which: the chat stays on it, the project remembers it, and the others aren't in that run, so the agent can't deploy to the wrong client by mistake. The sign-in is in your keychain; agents use the account and never see it. `wrangler` and `stripe` follow with a profile of their own.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-accounts-of-one-dark.webp">
    <img src="docs/img/roque-accounts-of-one-light.webp" width="900" alt="Typing @cloudflare in the message box lists its accounts: Northwind, this project's, Bluefin, and Juno-Lab, which needs a sign-in">
  </picture>
</p>

Each CLI gets it its own way: `claude`, `codex` and `devin mcp add` where the command can say everything, else a small edit of its config file, backed up first. Keys are never copied without you: leave them out, copy them, or keep them in Roque's keychain, where each config names the variable and Roque gives the value only to the agents you chose, only when it runs them. Connectors that live in your ChatGPT account aren't on your computer, and the page says so. Each service has its own page with its official mark and state, and each app that has it in a compact row whose **⋯** can **Test**, **Sign in** with the CLI's own command, **Turn off** where the app's config can say so, **Update** a pinned package, or **Remove** it; **Remove from every app** shows each file it edits first. Every change is backed up and can be undone, from the toast or the page. The **Skills** tab and **Manage ↗** (the cross-CLI table of skills, servers, commands, subagents and plugins) share skills, convert commands and undo the same way.

**Each agent's state, and your accounts' connectors.** A config file says a server is set up; only the agent can say whether it works. Claude Code reports its servers every time it starts, the connectors of your Claude account among them (Gmail, Google Calendar, Notion, Linear, Slack…, which live in the account, shared with Claude Desktop and claude.ai); Codex and OpenCode list theirs on **Refresh** and at most once a day while the page is open. Roque keeps names and states only, per account. Each service still shows once: *Connected in Codex and your Claude account · Needs sign-in in OpenCode*, with **Sign in** copying the CLI's own command for you to run. The account connectors no row has show under *From your accounts* with their official marks. In the chat, a call to one of them reads *Gmail · search threads* with Gmail's mark instead of a raw server name.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-account-connectors-dark.webp">
    <img src="docs/img/roque-account-connectors-light.webp" width="900" alt="Plugins: Linear connected in Codex and the Claude account and needing sign-in in OpenCode, with Sign in; GitHub needing it in Codex and Sentry in Claude Code; and the first of the connectors from your accounts">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-account-list-dark.webp">
    <img src="docs/img/roque-account-list-light.webp" width="900" alt="From your accounts: Gmail, Google Calendar, Notion and Google Drive connected, Slack needing sign-in, monday.com failed, and Vercel from a Claude Code plugin">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-connector-tools-dark.webp">
    <img src="docs/img/roque-connector-tools-light.webp" width="900" alt="A reply whose tool calls show each service's logo: Gmail · search threads, Notion · fetch, Google Calendar · list events, Linear · create issue, Vercel · list deployments">
  </picture>
</p>

**Tools Roque replaces.** In Settings › Agents & models, choose which tools to keep on in Roque’s runs. By default, the Map takes over from CodeGraph where it covers the project’s languages, the Brain takes over from claude-mem after import or when there’s no history to import, and Concise replies follows supported caveman levels. Your CLI configuration stays intact. See [how we measured](https://roque.run/measured).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-replaced-tools-dark.webp">
    <img src="docs/img/roque-replaced-tools-light.webp" width="900" alt="Settings › Agents & models › Tools Roque replaces: each memory, code graph and terse-replies tool found, what it overlaps, and whether Roque's runs leave it out or keep it on">
  </picture>
</p>

### Use several accounts per agent

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-accounts-dark.webp">
    <img src="docs/img/roque-accounts-light.webp" width="900" alt="Settings › Accounts: accounts per CLI with their usage and reset times">
  </picture>
</p>

Claude Code and Codex can each have several accounts, such as personal and work (Settings → Accounts, or `roque accounts`).

- **One profile per account.** Each added account is a folder the CLI's own variable points at (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`). Skills, settings, MCP servers, plugins and native sessions are shared with your main setup, so a session resumes on any account.
- **You sign in, in the CLI.** *Log in* opens a terminal in that profile. Roque never reads, copies or moves tokens.
- **Choose per agent or per project:** an `account:` line in a bot's file, the project's choice, or the CLI's.
- **Usage and alerts from the CLIs' own output**, with no extra requests: Claude Code's rate-limit events and Codex's saved rate limits. Every number says what is left, as the vendors' own screens do: the status bar shows the account in use and its most urgent window ("Claude · work 5h 18% left · resets 14:20"), with alerts at 80% and 95% used and at the limit ("Claude · work has 18% of its 5-hour limit left").
- **The usage ring.** Beside the context ring under the composer: the account in use, its weekly window outside and its 5-hour window inside, amber at 75% and red at 90%, with what is left of the more urgent one ("5h 38% left"). Its card says where the numbers come from, what each window has left and when it resets, and near a limit suggests the agent or account with the most room, with Switch; *All agents* opens the Usage panel.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-usage-ring-dark.webp">
    <img src="docs/img/roque-usage-ring-light.webp" width="900" alt="The usage ring's card near Claude Code's 5-hour limit: what each window has left and when it resets, and the suggestion to switch to Codex">
  </picture>
</p>
- **Automatic switching is off by default.** Turned on, new turns and task runs move to the next account with room, and a turn refused for a limit continues on the next account in the same session. Provider plans are for individual use; check your provider's terms before switching accounts to get past limits.

OpenCode keeps one account, since its logins only move together with every other tool's data.

<p align="center">
  <img src="docs/media/accounts-limits.webp" width="900" alt="An account nears its limit, automatic switching is turned on, and the next turn continues on another account">
</p>

### API keys and spending

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-api-keys-dark.webp">
    <img src="docs/img/roque-api-keys-light.webp" width="900" alt="Settings › API keys: named keys with what each spent today and this month against its budget, and the last rate limit one hit">
  </picture>
</p>

Every agent can sign in with an API key instead of its CLI login (Settings → API keys). Everything above works the same on a key; on top of that, Roque keeps track of the money.

- **Named keys in the keychain.** Save several keys per provider (`work`, `personal`), each only in the system keychain, and pick one per agent. Roque puts it in that agent's environment and hides it everywhere else.
- **42 providers, ten with a free tier.** Anthropic, OpenAI, Google, OpenRouter, NVIDIA, Groq, Z.ai, DeepSeek, Hugging Face and more, with the ones that give models for free marked and listed first. OpenCode, Kilo and Hermes can use every saved key, and each run gets only its own provider's. OpenCode's picker lists those providers' models and marks the free ones.
- **Billed or included.** Each reply says how it was paid for: "$0.04 · billed to API key work" or "$0.31 · included in your plan". Roque knows from the key it gave and from what the CLI reports (Claude Code's `apiKeySource`).
- **A spend ledger.** Every run on a key is recorded by key, agent, project, chat or task and day, in `roqued`'s database (or a file while the daemon is off). A cost the CLI reports is kept; tokens without a cost are priced from a small dated table and marked estimated. `roque spend --month --by project` prints it.
- **Budgets and alerts.** Daily and monthly budgets per key and for all keys, with alerts at 50, 80 and 100%. The status bar shows "API · $3.62 today of $10". At 100% new runs on that key don't start (tasks pause on it) until the day ends or you raise the budget; a running turn finishes unless you turn on the hard cap.
- **Fallback, off by default.** "When my plan hits its limit, continue with API key X", per CLI and with its own cap. A refused turn goes on with the key in the same session and says that money is now being spent.
- **Provider limits.** 429s, rate limits, quotas and Anthropic's "overloaded" wait as long as the provider asks, then retry; the task engine pauses only that key. The key's row shows its last limit.

**What it all used, on one page.** *Usage*, at the sidebar's foot or with ⇧⌘U, has tokens, cache, calls and cost for today or up to 90 days, by model, project, bot, chat and kind of call. What your keys paid and what your plans included stay apart, since only the first is billed. Click a bar, a model or a project to narrow the page to it. It is counted on your computer and stays there.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-usage-dark.webp">
    <img src="docs/img/roque-usage-light.webp" width="900" alt="The Usage page: ranges from Today to 90d, filters, the total with what keys paid and what plans included, a bar per day, tokens, cache hit and calls, then a table of models and the chats">
  </picture>
</p>

<p align="center">
  <img src="docs/media/usage.webp" width="900" alt="The Usage page opens from the sidebar, its bars grow, the total shows what was paid apart from what plans covered, and a click on a day shows its models">
</p>

### Work across several repositories

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-workspace-dark.webp">
    <img src="docs/img/roque-workspace-light.webp" width="900" alt="A workspace of three repositories: each with its own branch, changes and commit box in the Git tab, and counted on the workspace's row in the sidebar">
  </picture>
</p>

Open a folder of repositories or a VS Code / Cursor `.code-workspace` file (`roque app ~/work/shop.code-workspace`) and the front end, the API and the infrastructure become one project.

- **Source Control for each repository.** One section per repository with its own branch menu, ahead/behind, staged files and changes, and a commit box; *Commit all* takes one message for every repository with changes. The sparkles in the commit box write the message from the change with your own Claude Code or Codex (a small model, no tools, nothing saved as a session), in the style of the repository's recent subjects. Roque never pushes unless you ask it to from a branch's menu.
- **Paths that know their repository.** Files, diffs, quick open and `@` mentions use `api/src/export.rs` and `web/src/export.rs`, so nothing collides, brain notes included.
- **Agents see every repository.** Chats run in the workspace's folder and are told which repositories it has; repositories outside it reach Claude Code (`--add-dir`), Codex (`--add-dir`), Kimi Code and Devin through their own flags.
- **Add and remove folders, and work on files like in VS Code.** A repository's row in Files adds a folder to the workspace or removes one (its files stay); a `.code-workspace` file changes by one entry with its comments kept. The tree makes, renames (inline), cuts, copies, pastes, duplicates, drags and moves files to the Trash, with one Undo.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-files-dark.webp">
    <img src="docs/img/roque-files-light.webp" width="900" alt="The Files tree of a workspace with two repositories: a repository's menu with New File, New Folder, Add Folder to Workspace, Remove Folder from Workspace, Find in Folder, Attach to chat, Copy Path, Reveal in Finder, Open terminal here, New chat in this repo, Git, Collapse All and Refresh">
  </picture>
</p>


**Chats without a project.** A quick question doesn't need a project: start it from the **+** on the sidebar's Chats section and it runs in Roque's own chats folder. Right-click any chat to **Move to project ▸** or make a **New project from this chat…**; it keeps every turn, its attachments and its pin, and the next reply continues from the conversation's memory in the new folder. Chats can be archived, and a project's menu renames it (only the name shown) or removes it from the list without touching its files.

**Each chat on its own branch, if you want.** *New chat in a worktree…* gives a chat a folder and a branch of its own, with your `.env` copied, so two agents work side by side without touching each other's files; Settings can ask each time or always do it. From its row you see its changes, merge it back or push it and open a pull request, then remove the worktree. Before removing, Roque lists the uncommitted files and unmerged commits in it and waits for your yes; the branch keeps the commits.

**A rail of projects.** Turn it on in Settings › Appearance › Layout and each project is a tile at the window's edge, with the sidebar showing only the one you're in. A dot says when a project's agent is at work, waits for you, failed or left something to read. Click a tile to go back to the chat you were in there, drag tiles to order them, or press ⌃1 to ⌃9.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-projects-rail-dark.webp">
    <img src="docs/img/roque-projects-rail-light.webp" width="900" alt="The project rail: a tile per project with its icon and state, one saying that a chat waits for you, and beside it the chats of the project in use">
  </picture>
</p>

<p align="center">
  <img src="docs/media/projects.webp" width="900" alt="A click on a tile of the rail opens another project; an amber dot marks the one whose agent waits, and its approval is given there">
</p>

**An icon for each project.** Roque finds the project's own favicon or logo. Click it to choose another: an image you pick, drop or paste, an emoji, or one of Roque's icons in a color.

**The sidebar your way.** Settings › Appearance › Layout lists each project by its chats or by its branches: every checkout and branch with its uncommitted files, commits ahead and behind, pull request and chats. The sidebar and the tools panel each go left or right, rows can be compact, and sections hide or change order.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-sidebar-branches-dark.webp">
    <img src="docs/img/roque-sidebar-branches-light.webp" width="900" alt="The sidebar by branches: a project's main checkout, two worktrees with their uncommitted files and commits ahead and behind, one with an agent at work, and the branches its other chats are on">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-layout-dark.webp">
    <img src="docs/img/roque-layout-light.webp" width="900" alt="Settings, Appearance, Layout: small drawings of the window to choose what the sidebar lists, its side and the tools panel's side; the rows' height; and the sidebar's sections with their order and switches">
  </picture>
</p>

### A code editor that knows where you are

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-editor-tsx-dark.webp">
    <img src="docs/img/roque-editor-tsx-light.webp" width="900" alt="A TSX file in the code editor: keywords, strings, calls, JSX tags and attributes each in their color, the bracket at the caret framed with its match, and the other uses of setFilter marked; TSX in the status bar">
  </picture>
</p>

- **Keys follow the focus.** In the editor ⌘/ comments the line, ⌘D selects the next match, ⌥↑ and ⌥↓ move lines, ⇧⌥↓ duplicates, ⌘[ and ⌘] outdent and indent, ⌃G goes to a line; outside it the same keys keep their workspace meaning (⌘/ is Keyboard shortcuts). Settings › Keyboard shortcuts says where each key applies.
- **Tabs the way you expect.** They look like a browser's: the one you're in is part of its page, they narrow together as more open, the row scrolls with the wheel, and ⌘K ⌘T finds one by its name. A file you click opens in a tab in *italics* that the next file takes, so going through twenty leaves one; a double click, or an edit, keeps it. Right-click a tab to pin it, close the others, those to its left or right, or all of them (pinned tabs stay), copy its path or reveal it. Split the workbench into groups side by side or stacked, drag tabs between them or onto a group's edge, and each chat keeps its arrangement across switches and restarts.

- **VS Code's chords without the wait.** ⌘K ⌘S, ⌘K ⌘0 and ⌘K ⌘J work, and ⌘K still opens the palette at once.
- **The right language, every time.** From the project's `files.associations`, a modeline, names like `Dockerfile`, `Justfile` or `tsconfig.json`, multi-part extensions (`.d.ts`, `.blade.php`) and the shebang; the status bar shows it and picks another.
- **Highlighting that reads.** Thirty-odd grammars, Kotlin, Ruby, PHP, Lua, Scala, Svelte and Dockerfile among them, mapped to every theme's colors in light and dark; JavaScript and CSS inside HTML, each Markdown code fence in its own language, the current line, the matching bracket and the word's other uses.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-editor-html-dark.webp">
    <img src="docs/img/roque-editor-html-light.webp" width="900" alt="An HTML page in the code editor with the CSS in its style tag and the JavaScript in its script tag highlighted in their own languages">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-editor-rust-dark.webp">
    <img src="docs/img/roque-editor-rust-light.webp" width="900" alt="A Rust file in the code editor: doc comments, attributes, lifetimes, macros and types in their colors, and the other uses of out marked">
  </picture>
</p>

### Language servers, linters and formatters

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-language-tools-dark.webp">
    <img src="docs/img/roque-language-tools-light.webp" width="900" alt="Settings › Language tools: the project recommends clangd, ESLint, Prettier, rust-analyzer and ShellCheck, each with where it is installed, whether it runs and its official source">
  </picture>
</p>

The editor runs what VS Code extensions wrap (rust-analyzer, gopls, clangd, Pyright, Ruff, ESLint, Prettier, Taplo and more), each from its maintainers' own releases. Roque never downloads from the VS Code Marketplace and doesn't run `.vsix` extensions.

- **What the project asks for.** `.vscode/extensions.json` recommendations map to tools ("This project recommends ESLint, Prettier and rust-analyzer", one click to enable or install), and the `.vscode/settings.json` editor keys and `.editorconfig` set indentation, line endings, trimming and format on save.
- **The project's own tools first.** Its `node_modules/.bin/eslint` before a global one, as in VS Code. Nothing runs in a project until you turn it on there.
- **Problems, hover, go to definition, format and completion** through Roque's LSP client, one server per language per repository, restarted with backoff if it crashes. A Problems list (⇧⌘M) and the counts in the status bar.
- **Installs you confirm**, into `~/.roque/tools`, checked against the published checksums; `rustup component add` runs only when you say so.
- **Agents see the same problems** through the `diagnostics` MCP tool, so they can check their own edits.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-lsp-hover-dark.webp">
    <img src="docs/img/roque-lsp-hover-light.webp" width="900" alt="A C file with clangd's errors underlined and marked in the gutter, and clangd's hover over a function">
  </picture>
</p>

### Pick a look

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/img/roque-theme-claude-dark.webp">
    <img src="docs/img/roque-theme-claude-light.webp" width="900" alt="Roque in the Claude theme: warm cream, terracotta accent">
  </picture>
</p>

*Codex* (the default, neutral), *Claude* (warm cream and charcoal with a terracotta accent) and *High contrast*, each in light and dark, switched live from Settings › Appearance, ⌘K or `/theme claude`. Every color is a checked token; see [Configuration](#configuration).

### Work alongside your agents

- **Editor** with syntax highlighting, rendered Markdown, local autocompletion from the project's symbols, and the project's language servers, linters and formatters ([above](#language-servers-linters-and-formatters)).
- **Code navigation**: ⌘-click (Ctrl-click) or F12 goes to a definition, ⇧F12 lists references, ⇧⌘O and `@` in ⌘K go to a symbol in the file, `#` to one in the project, and ⌃- ⌃⇧- (⌘[ ⌘] outside the editor) step back and forward. It works with a language server and without one: Roque resolves names from its own index, the file's imports and scope, and shows a picker when a name has several definitions.
- **Diffs** of changes and commits, unified or side by side, and a Git panel with staging by file and hunk, a commit graph, branches, stashes, the reflog and safe history operations with Undo.
- **A Warp-style console and real terminals.** Commands run in your own shell as blocks with their status, folder and branch; vim and htop take the whole console; ⌘I asks the agent, whose proposed commands run with one click, and a failed block has *Fix with agent*. Output is compressed for agents and kept in full for you, and `roque` is on the `PATH` of every shell Roque opens.
- **Dictation** with whisper.cpp, on your machine; Settings › Voice downloads the speech model.
- **One `settings.json`**, VS Code style: sizes and fonts per part of the window, zoom with ⌘= ⌘− ⌘0, live reload.
- **The shortcuts you already know** from macOS, VS Code and the Codex and Claude apps (⌘N, ⌘B, ⌘J, ⌘K, ⌘P, ⌘W, ⌘⇧T, ⌘1…9, ⌘[ ⌘]), shown in the palette, menus and tooltips. In the code editor its own keys win (⌘/ comments a line there). Change any of them in Settings › Keyboard shortcuts (⌘K ⌘S), which flags conflicts, or in `~/.roque/keybindings.json`, VS Code style; your VS Code keybindings can be imported.

## Supported agents

| Agent | Sign-in | Status |
| :--- | :--- | :--- |
| Roque, the agent that comes with the app | None of its own: a saved API key, a model on your computer (Ollama, LM Studio), or an agent you're already signed in to, such as Claude Code or Codex | Tested live on an Anthropic key, on a local model and through Claude Code and Codex. OpenAI's and other providers' keys not yet |
| Claude Code | Claude subscription or API key | Tested live |
| Codex | ChatGPT subscription or API key | Tested live |
| OpenCode | Provider of your choice | Tested live |
| Devin | Devin account (`devin auth login`) or `WINDSURF_API_KEY` | Tested live, over the Agent Client Protocol |
| Antigravity CLI (`agy`) | Google account (`agy login`); models by plan: Free and Google AI Plus get Gemini 4 Hydrogen, Pro and Ultra add Neon, Carbon, the Orchestrator and Claude, Enterprise adds Argon and the 3.x models | Tested live in print mode and over ACP with 1.5.32. Settings › Agents offers Install, Sign in and *Import from Gemini CLI* (`agy plugin import gemini`). |
| Grok Build (`grok`) | Grok account (`grok login`) or `XAI_API_KEY` | Built from its official docs: runs over the Agent Client Protocol (`grok agent stdio`, signing in with the login or key it already has, Roque's tools in `session/new`), else `grok -p --output-format stream-json`. Install in Settings › Agents and the picker on macOS, Linux and Windows; where Cursor CLI is installed, Install is Cursor CLI's own switch (`cursor-agent update --channel grok`), which keeps its setup. It reads Cursor CLI's MCP servers, rules, skills and hooks itself; marked *Not tested live* |
| Cursor CLI (`cursor-agent`) | Cursor sign-in or `CURSOR_API_KEY`. Cursor CLI became Grok Build on November 30, 2026 ([What's new](https://docs.grok.com/build/whats-new)), so it shows only where it's installed and hasn't failed to sign in (and in chats that already use it), under *Other agents* in Settings › Agents, with a line pointing to Grok Build | Built from official docs; marked *Not tested live* |
| Hermes Agent (`hermes`) | OpenRouter key (`OPENROUTER_API_KEY`, recommended), another provider's key, or `hermes model` | Runs over the Agent Client Protocol (`hermes acp`: its models, modes, reasoning effort and Roque's tools in `session/new`), else `hermes -z`; checked live with 1.0.8 up to the prompt, without a provider set up |
| GitHub Copilot CLI, Amp, Qwen Code, Kimi Code, Goose, Aider, Crush, Droid, Auggie, Cline, Kiro, Mistral Vibe, OpenHands, Qoder, CodeBuddy, Kilo, Continue, Junie | Each CLI's own | Built from official docs, and every command line Roque runs is checked against the real CLI, up to its sign-in; no model has answered in Roque, so they are marked *Not tested live* (Kimi Code and Goose, tried further, *Tested in part*) |

The model picker lists what each CLI offers your account, asked of the CLI itself: `codex debug models`, `opencode models` and `kilo models` (under each provider), `kimi provider list`, and on *Refresh models* `devin models list`, `agy models` and Cursor CLI's `agent models`. The quick ones list again when the picker opens and the list is over 30 minutes old, the last list showing meanwhile; before a first list it offers the ids the CLI names itself (Claude Code's aliases, 1M ones and full ids, and the model in its settings).

**A CLI that changes doesn't stop your work.** Agent CLIs ship every week. When a version no longer takes something Roque passes, the reply goes on without it and says so; what limits the agent (its permissions, its sandbox) is always passed, or nothing runs. What Roque can't work out by itself comes as a small signed sheet between releases, and the same reply goes on with it. A program that only shares a CLI's name (Homebrew's `goose` is a database tool) is told apart. See [how it works](https://docs.roque.run/agents/install-and-sign-in/#when-a-new-version-changes-something).

Settings → Agents shows each CLI's version, sign-in, install command and docs. A CLI that isn't installed has **Install** there and in the agent picker: Roque shows the vendor's own command first (`curl -fsSL https://antigravity.google/cli/install.sh | bash`, or its PowerShell line on Windows), runs it in a terminal tab when you click Install, then finds the CLI, reads its version and sign-in and lists its models.

Devin runs as an ACP server (`devin acp`), found on `PATH` or inside Devin.app. Roque answers its permission requests from the permission switch and the bot's rules, lists its models by family (*Refresh models*), and opens a terminal for `devin auth login` from Settings → Agents; you sign in there. When the ACP server doesn't start, Roque falls back to `devin -p`, which shows only the answer.

## What Roque is not

- **Not another coding agent.** It runs the agents you already use, with their own models, tools and permissions.
- **Not a cloud service.** There is no Roque server and no account. It runs on your machine.
- **Not a way around your plans.** It calls each CLI the way you would and respects its limits.

## How it works

```text
  Claude Code · Codex · Antigravity · OpenCode · …        Roque.app
        │ MCP + hooks                                       │
        ▼                                                   ▼
  roqued (local daemon) ◄──────────── bridge ──────── chat engine
   task engine · code graph · memory · compression · collisions
        │
        ▼
  ~/.roque/state.db (SQLite, WAL + FTS5)  ·  <repo>/.roque/brain/*.md
```

The app and the `roque` CLI start each agent CLI headless (`claude -p --output-format stream-json`, `codex exec --json`, …), or as an [Agent Client Protocol](https://agentclientprotocol.com) server for agents that speak it (`devin acp`), and turn its stream into common events. `roqued` keeps the code graph, memory and task engine in one SQLite database, and every CLI reaches it through MCP and hooks.

## Privacy and security

- **Your work stays on your machine.** Each CLI talks to its own provider. Roque sends anonymous usage data (no code, prompts, paths, names or keys), on by default and off in one click in Settings › Privacy or with `ROQUE_TELEMETRY=0` / `DO_NOT_TRACK=1`; everything sent is listed at [roque.run/telemetry](https://roque.run/telemetry).
- **Signed updates.** Roque asks `downloads.roque.run` for a new version on launch and every 6 hours, sending only `Roque/<version> (<os>; <arch>)`, installs only what the feed's Ed25519 signature, the file's SHA-256 and (on macOS) Apple's notarization vouch for, never while an agent runs, and keeps the previous version until the new one starts. What new versions of the agents' CLIs need comes the same way, signed, between releases: data only, never code. Settings › General › Updates turns each step off.
- **Reports only when you send one.** Report a problem… sends what you wrote, your email and, for a bug, the system, the version and (if you tick it) recent logs with keys removed, to roque.run, only when you press Send, after showing you the text.
- **API keys** live only in the system keychain. A key goes into the environment of the agent you chose, never its arguments, and is masked in chats, saved threads, the brain, the search index and other agents' context. Claude Code and Codex are also told not to pass it to their own commands.
- **Real permissions.** Each agent's rules become its CLI's own flags: Claude Code's permission mode and allowed tools, Codex's sandbox, Gemini's approval mode.
- **Local models.** Dictation and embeddings run on your machine; chat titles come from the chat's own CLI and provider.
- **Web content is untrusted.** The in-app browser exposes nothing of Roque to pages, keeps its own cookies apart from your browsers' (only you can copy some in, a site at a time), opens popups as tabs and only when you click, and asks before any download; HTML artifacts read only their own folder and load nothing from the network unless you allow it.
- **Live sync stays between your machines.** Off by default; on your network or through a relay your team runs, which forwards ciphertext only; between paired devices (or holders of the team secret) only, end to end encrypted, and only structured lines (branch, goal, step, file paths, interface one-liners), never file contents, prompts or replies.
- **The team's kit holds no secret.** `.roque/toolkit.toml` names services and placeholders only; Roque refuses to write or set up one with something that looks like a key, tokens stay in each person's keychain, and live sync carries entry keys only.
- **Vault values never reach a prompt.** Secrets are decrypted only in memory, handed to the processes that use them, redacted (with their base64 and URL forms) from chips, tool output, transcripts and notes, and every reveal or injection is in a chained audit log; prod is kept from agents' tasks by default.
- **Team sharing is git, nothing more.** With *Share with the team* on, Roque writes files you choose to commit; your git name and email go only into those files, never to an agent or a server.

## Configuration

Everything lives in `~/.roque/settings.json` (comments and trailing commas allowed). Settings (⌘,) edits it page by page, and *Open settings.json* opens the file. Changes apply on save.

```jsonc
{
  "window.zoom": 1.0,
  "ui.fontSize": 16,                 // bars, panels, menus, buttons and inputs
  "chat.fontSize": 16,
  "composer.fontSize": 16,
  "editor.fontSize": 14,
  "terminal.fontSize": 14,
  "chat.fontFamily": "",             // replies' font; a serif such as "Charter" reads like Claude Desktop
  "workbench.colorTheme": "codex",   // "codex", "claude" or "high-contrast"; "claude-dark" fixes the mode
  "workbench.accent": "theme",       // the theme's own, or "roque", "terracotta", "graphite", "blue"…
  "workbench.sideBar.organizeBy": "chats",   // or "branches"
  "workbench.sideBar.location": "left",      // or "right"
  "workbench.tools.location": "right",       // or "left"
  "chat.steps": "compact",           // an agent's steps in one line; "grouped" by kind, "every" one, or "answers": none
  "chat.continueInterrupted": false, // a reply Roque closed on goes on by itself when it opens again
  "chat.newWorktree": "never",       // a new chat in a worktree of its own: "never", "ask" or "always"
  "chat.worktreeCopy": [".env", ".env.*"],   // untracked files a new worktree gets
  "orchestrator": {
    "tasks": { "max_running": 8, "provider_caps": { "anthropic": 3, "openai": 3 }, "agent_default": 2 },
    "agent_keys": { "codex": "openai:client" }   // agents that sign in with a saved API key
  },
  "spend": {
    "overall": { "daily": 10, "monthly": 200 },  // USD, for all keys together
    "keys": { "openai:client": { "daily": 2 } },
    "alerts": { "thresholds": [50, 80, 100] }
  }
}
```

**Themes.** *Codex* (the default) is neutral, like the Codex desktop app. *Claude* is warm: ivory and cream in light mode, charcoal in dark, with a terracotta accent. *High contrast* keeps body text at 7:1 or more and borders visible. Each comes in light and dark, follows the system unless you add `-light` or `-dark`, and switches live from Settings › Appearance, the ⌘K palette, `/theme claude` or `settings.json`. Every color is a token, checked against WCAG 2.2.

## CLI

| Command | What it does |
| :--- | :--- |
| `roque app [PATH]` | Open the desktop app on a repository, a folder of repositories or a `.code-workspace` file. |
| `roque ask "…" [--agent] [--output json]` | One agent, one job, without the app: for scripts and CI. |
| `roque agent run "…" --model PROVIDER/MODEL` · `roque agent models` | One task with Roque's own agent, on an API key or a local model; the models it can use now. |
| `roque task new\|ls\|show\|assign\|answer\|message\|cancel\|run-now` | Goals and task trees that `roqued` spreads across your agents. |
| `roque automation ls\|add\|rm\|run\|stop\|enable\|disable\|history\|memory` | What `roqued` does by itself, on a timetable or when something happens: a prompt with an agent, a pipeline or a CLI, a script, or a notification. |
| `roque job start\|list\|status\|log\|stop\|retry\|wait\|allow` | Long commands that `roqued` runs, and that go on with the terminal and the chat closed. |
| `roque accounts ls\|add\|remove\|use` | Accounts per agent CLI, their usage and the one in use. |
| `roque spend [--today\|--month] [--by key\|agent\|project]` | What runs on API keys cost, from the spend ledger. |
| `roque init` / `roque uninstall` | Connect agent CLIs to Roque (MCP, hooks, daemon), or disconnect them. |
| `roque brain …` · `roque memory …` | Project brain and memories: search, remember, import from the CLIs, curate, write the questions notes answer, and check how well they are found. |
| `roque search TEXT` | Search this project's past conversations from Roque and every agent CLI. |
| `roque history ls\|show\|merge\|import` | Every CLI's past conversations: list, read one, merge several into a new chat, import a Claude or ChatGPT export. |
| `roque index` · `roque graph …` | Index the repo; query symbols, callers, impact radius or the repo map. |
| `roque tool [NAME key=value…]` | One of Roque's tools (the Web pane, the devices, automations…) from the shell of a run whose CLI takes no MCP servers. |
| `roque daemon start\|stop\|restart\|status` · `roque doctor` | Manage `roqued` and check the setup. |
| `roque run CMD` · `roque wrap CLI` | Run a command with compressed output, or open an agent CLI with session hooks. |
| `roque models list\|pull` · `roque stats` · `roque export\|import` | Local embedding models, token savings and memory export. |
| `roque update [--check]` | Check for (and download) a new version. |

## FAQ

**Does Roque send my code anywhere?**
No. Roque has no server. Each agent CLI talks to its own provider exactly as it would in your terminal.

**Do I need API keys?**
No. Roque uses each CLI's own login, such as your Claude or ChatGPT subscription. API keys are optional, set per agent, and stay in your keychain. When you use them, Roque records what they spend and stops new runs at the budgets you set.

**Can several agents work at once?**
Yes. Chats in the same folder take turns on a file and work at the same time on the others; the task engine runs tasks in parallel within per-provider caps, optionally in separate worktrees.

**How do I report a problem?**
Click Settings at the bottom of the sidebar and choose Report a problem… (or ⌘K, "Report a problem"). Pick Bug, Idea or Question, check the email the answer should go to, and write what happened. For a bug you can include the end of Roque's logs with keys and your home folder removed; you see the exact text before pressing Send. It goes to the team by email through roque.run; offline, it waits and goes later. You can also write to contact@roque.run.

**Which platforms are supported?**
macOS, where the app is tested by hand, and Windows 10/11, where every crate builds and the test suite runs in CI but the app hasn't been checked by hand yet. Linux (x86_64 and aarch64) has a download, and its CLI and daemon run, but the app hasn't been checked by hand on a Linux desktop yet.

**I used `ateam` before.**
Roque used to be called `ateam`. On first run it renames `~/.ateam` to `~/.roque` and each project's `.ateam/` to `.roque/`, moves keychain entries, and replaces old entries in your CLI configs. Nothing is copied or overwritten.

## Product Hunt

Roque is on [Product Hunt](https://www.producthunt.com/posts/roque). If it saves you a few windows a day, an upvote or a comment there helps other developers find it, and tells us what to build next.

## License

MIT or Apache-2.0, at your option. See [LICENSE-MIT](LICENSE-MIT) and [LICENSE-APACHE](LICENSE-APACHE).

Agent logos come from [lobe-icons](https://github.com/lobehub/lobe-icons) (MIT). Agent names and logos belong to their owners. Roque is not affiliated with Anthropic, OpenAI, Google or any agent vendor.
