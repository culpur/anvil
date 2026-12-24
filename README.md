<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/mark-dark.svg">
  <img src="docs/readme/mark-light.svg" width="76" alt="The Anvil mark: two crossed hammers">
</picture>

# Anvil

### The AI workbench you own.

It works in your terminal, your browser, your phone and your Chrome tabs.<br>
It runs on your machine, with the models you choose.

[![Release](https://img.shields.io/github/v/release/culpur/anvil?style=flat-square&label=release&color=0ea5e9)](https://github.com/culpur/anvil/releases/latest)
[![Platforms](https://img.shields.io/badge/macOS_·_Linux_·_Windows_·_BSD-7_builds-334155?style=flat-square)](#install)
[![Providers](https://img.shields.io/badge/AI_providers-36-334155?style=flat-square)](#any-model-or-several)
[![Changelog](https://img.shields.io/badge/changelog-every_version-334155?style=flat-square)](CHANGELOG.md)

<img src="docs/readme/hero.png" width="860" alt="A consult in Anvil. The question: a house from the 1970s, the gas heating still works; insulate first, or put in a heat pump now? Three models answer side by side: claude-sonnet-5 from Anthropic, llama3.2 running locally with Ollama, and gpt-5.4-mini from OpenAI. All three advise insulating first. It took 12.2 seconds and cost 0.018 dollars.">

<sub>A real <code>/consult</code>: one question to Claude, GPT and a Llama running locally. All three say insulate first. 12.2 seconds, $0.018.</sub>

</div>

```bash
curl -fsSL https://anvilhub.culpur.net/install.sh | bash
```

[Homebrew, Windows and BSD](#install) · [First five minutes](#your-first-five-minutes) · [What it may do on your machine](#safety-in-plain-words) · [Documentation](https://anvilhub.culpur.net/docs)

---

## One Anvil, wherever you work

You ask for something in ordinary words. Anvil reads your files, runs the tools the job needs, and hands you the result: changed code, a spreadsheet, a drawing, a printable part. Start in the terminal, look in from your phone, and let a teammate review the outcome in the browser. It is the same Anvil, with the same sessions, wherever you open it.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/platform-dark.svg">
    <img src="docs/readme/platform-light.svg" width="760" alt="How the parts work together: terminal, browser and phone, Chrome tabs and task bar connect to anvild on your machine, next to your files, tools, memory and vault. anvild connects to the models you choose and to AnvilHub, which links your team, your other Anvils and assistants such as ChatGPT, Claude and Grok.">
  </picture>
</p>

| Part | What it does for you |
|---|---|
| **[Anvil](#anvil-the-terminal)** | The place where you ask, watch and decide |
| **[anvild](#anvild-the-part-that-never-closes)** | Keeps sessions alive after the window closes, and connects all the rest |
| **[Viewers](#viewers-pick-it-up-on-your-phone)** | Your running sessions in any browser, on any phone |
| **[AnvilHub](#anvilhub-your-anvils-your-team)** | Sign in from anywhere; canvases, teams, roles and the marketplace |
| **[Bots and fleet](#bots-teams-and-fleet)** | A crew that takes orders and knows its limits |
| **[Anvil for Chrome](#anvil-for-chrome)** | Works in the tabs you hand over, while you watch |
| **[Task bar manager](#task-bar-manager)** | Is it running? Is it healthy? One click away |
| **[Anvil MCP](#anvil-mcp-lend-your-tools-to-chatgpt-claude-and-grok)** | ChatGPT, Claude and Grok use your Anvil's tools |
| **[Vault](#the-vault)** | Your keys and passwords, usable without being shown |
| **[Hosted Anvils](#hosted-anvils)** | The same Anvil, run by us. By invitation |

<!-- next:start -->
## Coming in 2.3.2

*In work, and not part of the version you can download today.*

<table>
<tr>
<td align="center" width="64%"><img src="docs/readme/preview-live-answer.png" alt="Preview: Anvil answers a question about the moon with a page that has a three-dimensional model of sun, earth and moon, and a slider for the day"></td>
<td align="center" width="36%"><img src="docs/readme/preview-taskbar.png" alt="Preview: the new task bar manager with the state of this machine, the traffic of the last days and a list of four Anvils"></td>
</tr>
<tr>
<td align="center"><sub>Preview: a real answer from a 2.3.2 test build to "Show my daughter why the moon changes shape."</sub></td>
<td align="center"><sub>Preview of 2.3.2, sample data: the new task bar manager.</sub></td>
</tr>
</table>

**Answers you can use.** Ask why the moon changes shape and get a small world you can turn. Charts, calculators that react to your numbers, and maps with real streets, designed for one question and drawn while you wait.

**Characters.** Describe a figure and Anvil sculpts it for your printer.

**Circuit boards with their case.** The board and the housing that fits it, from one request.

**A new task bar manager.** This machine and every Anvil on your account in one panel: health, connection and traffic at a glance.

**Assistants that show their work.** The same finished visuals inside Claude, ChatGPT and Grok, made by your Anvil.

**Upgrades that look after themselves.** Hosted Anvils move to a new version without you doing anything.

**Private by default.** Memories, evidence, conversations and other private records stay closed to connected assistants until you switch them on.

**More control.** Finer limits for each person, bot and assistant.

<!-- next:end -->

---

## Install

**macOS and Linux**, or with Homebrew: `brew install culpur/anvil/anvil`

```bash
curl -fsSL https://anvilhub.culpur.net/install.sh | bash
```

**Windows**, in PowerShell

```powershell
irm https://anvilhub.culpur.net/install.ps1 | iex
```

**FreeBSD and NetBSD:** install `bash` first (`pkg install bash` or `pkgin install bash`), then use the first command.

One file, nothing else to install first. The installer compares the download with its published SHA-256 checksum and refuses it if they differ. Later, `anvil upgrade` fetches the next version the same way, and `anvil uninstall` removes it.

<details>
<summary><b>Which computers, and how big is it?</b></summary>
<br>

| Platform | Download | Task bar manager |
|---|---:|:---:|
| macOS, Apple silicon | 198 MB | yes |
| macOS, Intel | 227 MB | yes |
| Linux, x86_64 | 241 MB | yes |
| Linux, ARM64 | 198 MB | yes |
| Windows, x86_64 | 289 MB | yes |
| FreeBSD, x86_64 | 241 MB | yes |
| NetBSD, x86_64 | 241 MB | no |

Every file and every checksum is on the [releases page](https://github.com/culpur/anvil/releases/latest).

</details>

## Your first five minutes

**1. Give it a model.** Sign in to a provider you already pay for, or stay entirely on your own machine with Ollama.

```bash
anvil login anthropic      # or openai, google, xai …
```

**2. Start it in a project, with a limit.** Anvil may now change files in this folder, and asks you before it runs a command that could change something.

```bash
cd my-project
anvil --permission-mode workspace-write
```

**3. Ask for something real.**

> Find out why the login test fails, fix it, and tell me what you changed.

**4. See what it cost.** Type `/cost` for what this session has used so far, in dollars and tokens.

**5. Take it with you.** Type `/remote-control`, and Anvil shows a link and a six-digit PIN. Open the link on your phone, type the PIN, and carry on from the sofa.

---

## Anvil, the terminal

Talk to it as you would to a capable colleague. It reads and edits files, runs commands, searches the web, keeps several conversations in tabs, and remembers what you told it last week.

What makes it more than a chat is what stands behind it: **558 built-in tools** and **763 skills**, picked by Anvil when a job calls for them. Security and finance, data and documents, mail, media, electronics, 3D printing. The real thing, computed on your machine, not described by a model.

<div align="center">
<img src="docs/readme/gears.png" width="640" alt="A planetary gear set: an orange sun gear in the middle, five blue planet gears around it and a dark ring gear outside, all with herringbone teeth">

<sub>A planetary gear set with herringbone teeth, designed, assembled, coloured and drawn with Anvil 2.3.1's own tools. The same steps wrote the files for the 3D printer.</sub>
</div>

A few places to begin:

| Say or type | And you get |
|---|---|
| `/plan` | A read-only look and a proposal. Nothing changes until you agree |
| `/voice` | Your words typed as you speak them |
| `/mindmap` | A map of your day, in the terminal and in the browser |
| `/memory` | What Anvil remembers about you and your work, to read, correct or forget |
| `/osint` | What public sources say about a person or company, gathered into a printable dossier |
| `/import` | Your history from Claude Code or the Claude app |

There are 202 commands in all. Press <kbd>/</kbd> and start typing, in any of 60 languages.

## Any model, or several

Use 36 providers with your own accounts, or models that never leave your computer. Change in mid-conversation with `/model`.

<details>
<summary><b>All 36 providers</b></summary>
<br>

**On your own machine:** Ollama, LM Studio, Apple Intelligence (Apple silicon, macOS 26.4 or later)

**The big names:** Anthropic, OpenAI, Google Gemini, xAI, Mistral AI, DeepSeek, Perplexity, Moonshot AI, MiniMax, Zai

**Through your cloud or subscription:** AWS Bedrock, Azure OpenAI, GitHub Copilot, Antigravity (Google Code Assist), Cursor, Alibaba DashScope

**Model hosts and routers:** OpenRouter, Groq, Cerebras, Fireworks AI, Together AI, DeepInfra, NVIDIA NIM, HuggingFace, Nebius, Baseten, Chutes, Scaleway, StackIT, Cortecs, 302.AI, OpenCode, OpenCode-Go

</details>

**Ask more than one.** `/consult` puts the same question to several models and tells you where they agree and where they don't. `/relay` hands one problem down a chain, each model building on the last. If only one model is set up, Anvil says so. A consult of one is not a consult.

**Know what it costs.** `/cost` shows what the session has used. If a turn has no known price, Anvil says that the sum is too low instead of pretending the turn was free.

## anvild, the part that never closes

Quit the terminal or lose the connection to your phone: as long as the computer is awake, the work goes on. `anvild` is the quiet background service that holds your sessions, so any window is only a window onto them.

It also does what has to happen while you are away. It runs routines on a schedule, or when a file changes. It connects your Anvil to the viewers and to AnvilHub without opening a port. And once you have made a recovery key, it writes an encrypted backup every day.

It is part of the same file you installed. There is nothing extra to set up, and `anvil doctor` tells you how it is doing.

## Viewers, pick it up on your phone

A session you started at your desk is the same session in the browser: the conversation, the files, the questions waiting for your answer. No account is needed.

- **From anywhere:** `/remote-control` opens a relay session, protected by a six-digit PIN for each device.
- **On your own machine only:** `anvil routined relay local` prints a link and a PIN for the browser on the same computer.

After a normal first setup, everything the relay carries is sealed end to end, so the relay cannot read it. If you skipped setup, connect your phone or browser first, then turn that on with `anvil devices seal on`.

## AnvilHub, your Anvils, your team

[AnvilHub](https://anvilhub.culpur.net) is the front door on the web. Run `anvil pair` once, and your Anvil is there when you sign in, from any computer.

<div align="center">
<a href="https://anvilhub.culpur.net"><img src="docs/readme/anvilhub-home.png" width="760" alt="The AnvilHub home page"></a>

<sub>The front door, before you sign in.</sub>

<img src="docs/readme/anvilhub-chat.png" width="680" alt="The same consult in AnvilHub after signing in, below the three answers. On the left four points on which all three agree, on the right three points on which they differ, such as how strict the order is. Compared by claude-opus-5-6, no winner chosen. At the bottom is the message box.">

<sub>After signing in: the consult from the top of this page, further down. Anvil lists where the three agree and where they differ, and leaves the choice to you.</sub>

<img src="docs/readme/anvilhub-anvils.png" width="760" alt="The list of Anvils on AnvilHub: four machines with their state, version and lead agent">

<sub>All your Anvils in one list. Machine names are made up.</sub>
</div>

- **Canvas.** Pages, documents and diagrams your Anvil makes appear with every version kept. Draw a circle around what is wrong, write what you want, and the next version arrives.
- **Runs.** Who asked for what, what changed in which file, and what it cost.
- **Teams.** Organisations with roles you define, encrypted rooms, and invitations.
- **Provider sync.** Set up a provider once and your other Anvils know it. AnvilHub passes the settings along without being able to read them.
- **[Marketplace](https://anvilhub.culpur.net/browse).** Skills, plugins, agents and themes, to install or to publish. The [Tool Atlas](https://anvilhub.culpur.net/atlas) shows every tool on a map.

Your files stay on your machine. An account is free, and optional: every tool, skill and provider works without one.

## Bots, teams and fleet

Give a bot a name, a job, a model and a ceiling, and it works for your team: in the room, under its own name.

> **do as reviewer:** look through yesterday's changes and list anything risky

It replies when it is done. If it needs something above its ceiling, it stops and asks a person. Bots pass work to each other, routines put them on a schedule, and `/fleet` finds which of your machines can do a job and reports how many were chosen and how many were skipped.

## Anvil for Chrome

Some work lives behind your own sign-ins. Hand Anvil a tab and it reads, fills in and clicks there, in your Chrome. A frame around the page shows that it is working, a Stop button is always in reach, and there is a chat inside the tab. It does not take over tabs you didn't give it.

<div align="center">
<img src="docs/readme/chrome-tab.png" width="760" alt="A web shop's order form in Chrome. Anvil has filled in quantities, address and a note. A label at the top says Anvil is working here; at the bottom are a chat field and a red Stop Anvil button">

<sub>Anvil for Chrome 0.5.1 filling in an order on a made-up shop page.</sub>
</div>

On a Mac:

```bash
anvil chrome install
```

Then open `chrome://extensions`, choose **Load unpacked** and pick the folder the command names.

## Task bar manager

A small icon in the menu bar or task bar shows whether Anvil is up and connected. Its menu tells you which sign-in needs attention, opens the viewer, AnvilHub or a chat, sets your default model, and installs updates.

It comes with Anvil on macOS, Linux, Windows and FreeBSD.

## Anvil MCP, lend your tools to ChatGPT, Claude and Grok

Keep the assistant you like and give it your workbench. Once connected, it can ask your Anvil to analyse a spreadsheet, check a contract or draw a part, and the work happens on your machine.

**On your Anvil**, with the machine paired to AnvilHub:

```text
/mcp-server enable
/mcp-server folders add ~/Documents/shared
```

**In the assistant**, add your Anvil's address. You find it on your Anvil's page on AnvilHub, under **Assistants**.

| Assistant | Where |
|---|---|
| **Claude** | Settings → Connectors → Add custom connector |
| **ChatGPT** | Settings → Apps → Advanced → turn on Developer mode, then create an app with the address and OAuth |
| **Grok** | grok.com/connectors → New Connector → Custom |

You approve each connection twice, once on AnvilHub and once on your own Anvil, by comparing six symbols. It starts with reading only, and you decide which folders it may see and whether it may do more. Treat it like handing over a key: share the folders this assistant should work with, and no others.

Steps with pictures, also for Gemini, Copilot Studio, Perplexity and Le Chat: [anvilhub.culpur.net/connect](https://anvilhub.culpur.net/connect).

## The vault

Anvil watches for passwords and keys pasted into the conversation. When it recognises one, it moves it into an encrypted vault and leaves a placeholder behind. Tools can use the secret; the model sees the placeholder.

The vault keeps API keys, SSH keys, certificates, database logins and one-time codes, encrypted with AES-256-GCM. Make a recovery key of 24 words with `/vault recovery-key new`, write it down, and `anvil restore <file>` brings your whole Anvil back on a new machine.

## Hosted Anvils

No machine to leave running? We run the same Anvil for you. Its data is encrypted with a key only you hold, it stays locked after every restart until you unlock it, and you can move back to your own machine at any time.

This is early access, by invitation: [anvilhub.culpur.net/hosted](https://anvilhub.culpur.net/hosted).

---

## Safety in plain words

An assistant that can change files deserves clear answers. These are ours.

**What may it do?** You decide when you start it:

| Start it with | Anvil may |
|---|---|
| `--permission-mode read-only` | Look, and nothing else |
| `--permission-mode workspace-write` | Change files in the current project; it asks before a command that could change something |
| *nothing* | Work without asking, with the rights of your user account |

The last line matters: without the option, the terminal works with **full access**. We recommend `workspace-write` for everyday work. On a Mac, commands also run in a sandbox from the start: they can write in your project and in temporary folders, and nowhere else.

**Who sees my work?** The model provider you choose sees what you send to it, under its own terms. With a model on your own machine, the conversation goes to nobody. AnvilHub keeps your account, the link to your Anvil, the record of team runs, and what you publish or share there.

**Does it report home?** Once a day Anvil sends us one small summary: counts and ranges, such as which built-in tools ran and which kinds of errors occurred. It never contains prompts, file names, secrets, names or addresses, and its random number changes every 90 days. It is on by default. `/telemetry vendor show` prints exactly what the next one says, and `/telemetry vendor off` ends it.

**What does it cost?** Anvil on your own machine is free, with every tool, skill and provider. You pay your model provider for what you use.

Found a security problem? Please tell us privately: [how to report it](https://anvilhub.culpur.net/security).

## More

| Where | What you find |
|---|---|
| [Documentation](https://anvilhub.culpur.net/docs) | Walkthroughs from the first session to a whole fleet |
| [Ways to run Anvil](https://anvilhub.culpur.net/ways-to-run) | Alone, with a relay, with AnvilHub, or hosted |
| [Changelog](CHANGELOG.md) | What every version brought to the platform |
| [Releases](https://github.com/culpur/anvil/releases) | Every download with its checksum |
| [Product page](https://culpur.net/anvil/) | Anvil at Culpur Defense |

**Licence.** Anvil is proprietary software, © 2024–2026 Culpur Defense Inc. All rights reserved. See [LICENSE](LICENSE).
