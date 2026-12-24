# Changelog

What every version of Anvil contributes to the platform, newest first. The platform itself is described in the [README](README.md).

Each entry is sorted by the parts of the platform: **Anvil** (the terminal), **anvild** (the background service), **Viewers**, **AnvilHub**, **Bots**, **Anvil for Chrome**, **Task bar manager**, **Anvil MCP**, **Vault** and **Hosted Anvils**. Security fixes are named where they were made. Dates are the publishing dates on GitHub (UTC).

---

## v2.3.2
<!-- in work -->

**In work, not released.**

- **Viewers.** Answers you can use: charts, calculators and maps with real streets, designed for one question and drawn while you wait.
- **Anvil, making things.** Characters for the printer, circuit boards together with their case, and one sourced table of materials, tools and machine profiles behind the checks.
- **Anvil MCP.** Claude, ChatGPT and Grok get the same finished visuals from your Anvil. Private records stay closed to connected assistants until you switch them on.
- **Task bar manager.** A new panel for this machine and every Anvil on your account: health, connection and traffic at a glance.
- **Hosted Anvils.** Upgrades that arrive without you doing anything.
- **Control.** Tighter control over what each person, bot and assistant may do.

## v2.3.1

*21 December 2026.* **Atlas, tightened.**

- **Apple Intelligence helper.** `anvil-apple-model` ships with every release. On Apple silicon with macOS 26.4 or later the installer downloads it, checks its SHA-256 and puts it next to `anvil`; Homebrew installs it too. It runs Apple's on-device model on your Mac.
- **Provider sync, end to end.** A new Anvil no longer refuses its own introduction when it checks in early, a settled group writes nothing, and `anvild sync now` runs a pass on demand. The viewers gain **Settings › Providers › Provider sync**.
- **No false sign-in banner.** Anvil re-sends its sign-in health every 30 minutes, so a healthy Anvil stops showing "hasn't reported recently", and a stopped monitor still raises it.
- **Matrix bots keep their keys.** Every bot keeps a server-side backup of its room keys. The recovery key stays in your Anvil's vault, never on AnvilHub. Team bots are invited with the room's history.
- **`anvil upgrade` and `--help` behave.** `anvil upgrade --help` and `--check` change nothing. An upgrade installs by an atomic rename and restarts a running daemon at the end of its turn. An unknown word followed by `--help` is "unknown command", never a prompt to the model.
- **Smaller.** Text-recognition models are downloaded once, on first use, and hash-checked; `anvil models import <folder>` serves machines without internet, `/models` shows them. Apple silicon **198 MB** (was 268), Intel Mac **227 MB** (was 290), Windows **289 MB** (was 354), Linux x86_64 **241 MB** (was 260).
- **Reproducible builds.** The build date is the day of the commit, and no build paths end up in the program.
- **By the numbers:** 202 slash commands, 36 providers, 558 built-in tools, 763 skills.

## v2.3.0

*20 December 2026.* **Atlas.**

- **Anvil.** The built-in toolbox of 558 tools and 763 skills, for finance, documents, data, mail, media, electronics, 3D printing and more. `/osint` turns public sources into a print-ready dossier.
- **AnvilHub.** Provider sync: set a provider up once, and your other Anvils know it.
- **Anvil for Chrome.** Version 0.5.1, with a chat inside the tab.
- **Task bar manager.** Linux, FreeBSD and Windows, next to macOS.
- **Anvil MCP.** ChatGPT, Claude and Grok connect to your Anvil and use its tools.
- **Vault.** A recovery key of 24 words, and an encrypted backup every day.
- **Hosted Anvils.** Early access, by invitation.
- **Usage summary.** Once a day Anvil sends Culpur a summary of counts. It is on by default; `/telemetry vendor show` prints it and `/telemetry vendor off` ends it.

## v2.2.33

*7 September 2026.* **Canvas, projects and runs.**

- **AnvilHub.** Canvas: draw on a page, say what should change, and the next version arrives. Runs record which files changed and what the work cost. Teams can be published as bundles that never contain a secret.
- **Viewers.** Browse your projects, comment on a line and send it back to the bot that wrote it.
- **Bots.** Routines on the Team board.
- **Vault.** Credentials are sealed in the browser before they leave it.
- **Fixed.** A run without a workspace no longer works inside Anvil's own state folder, and a one-shot run is reported done only when it is.

## v2.2.32

*5 September 2026.* **Bots and teams.**

- **Bots.** `do …` in a room is an order: a real session with real tools, the result posted back, and a ceiling your Anvil enforces. Every bot has a name, a role, a model and its own identity in the chat, and can hand work to another. A refused tool waits for a person.

## v2.2.31

*3 September 2026.* **A room for your team.**

- **AnvilHub.** An end-to-end encrypted Matrix room for every organisation, with your Anvil in it by name.
- **anvild.** Part of the one `anvil` file, so there is nothing extra to install.
- **Anvil.** A setup of four short screens.
- **Security.** Eight tools that could write in plan mode no longer can. Secret screening recognises credentials inside JSON and in dropped files. `anvil init` no longer writes a full-access default.

## v2.2.30

*19 August 2026.* **Ask more than one.**

- **Anvil.** `/consult` puts one question to several models and shows where they disagree; `/relay` passes one problem down a chain of them. Every turn has a price, and a budget refuses the next turn before the money is spent.
- **AnvilHub.** Roles for organisations, and a verified identity behind every action.
- **Vault.** Pasted secrets that Anvil recognises move into the vault and leave a placeholder.

## v2.2.29

*25 July 2026.* **Manage your Anvil.**

- **AnvilHub.** Name, watch and equip an Anvil you have paired. Install skills, plugins and agents from the web, and publish your own after a private draft.
- **Anvil.** Setup installs no outside software.

## v2.2.28

*18 July 2026.* **A viewer worth looking at.**

- **Viewers.** Message cards, readable code panels, a lit mind map and a memory browser.
- **Anvil.** `/atmosphere`, the starfield behind the terminal.

## v2.2.27

*16 July 2026.* **The mind map.**

- **Anvil and viewers.** `/mindmap` draws a map of your day: an outline in the terminal and a graph in the browser, both on the same document. Learning from memories is opt-in.

## v2.2.26

*14 July 2026.* **Skills from habits, and a record you can check.**

- **Anvil.** Offers to turn work you repeat into a skill. `ANVIL_TLS_TRUST=system` makes it work behind a corporate TLS proxy. An audit log that shows tampering.
- **Releases.** A software bill of materials with every version.
- **Fixed.** Browser sign-in on Windows.

## v2.2.25

*8 July 2026.* **Security hardening.**

- **Security.** Fifteen audit findings closed: 2 high, 6 medium, 6 low, 1 informational, none critical.
- **anvild.** Checks a viewer's pairing itself (CWE-306/862), and reconnecting no longer resets the limit on pairing attempts (CWE-307).
- **Vault.** Secret files on Windows are readable by their owner only (CWE-732/284).
- **Anvil.** An active sandbox blocks credential folders (CWE-522/668). Connections to remote MCP servers are limited in size and refuse private addresses (CWE-400/918).

If you run something older than 2.2.25, please upgrade.

## v2.2.24

*6 July 2026.* **Stability and Grok.**

- **anvild.** Fixed a crash that dropped sessions at the moment of connecting. `anvil daemon reap` clears runaway background processes.
- **Anvil.** Live Search with Grok, copying that takes exactly what you selected, and three levels for the sandbox (`strict`, `preferred`, `off`), enforced on macOS.

## v2.2.23

*29 June 2026.* **Voice and remote tools.**

- **Anvil.** `/voice` or `Ctrl+E` types while you speak, with your own key or a local whisper.cpp. MCP servers can be remote, with browser sign-in.

## v2.2.22

*26 June 2026.* **Memory you can read.**

- **Anvil and viewers.** Browse, edit, move and forget memories with `/memory`. Only memories that fit the question go with it.

## v2.2.21

*14 June 2026.* **Sessions that outlive the terminal.**

- **anvild.** The background service that holds your sessions: close the terminal, come back, carry on.
- **Viewers.** A browser joins a running session through an encrypted relay.
- **Anvil.** Reading tools run in parallel, and search skips ignored files.
- **Fixed.** Tools called through anvild reached an empty stub instead of the tool.

## v2.2.20

*31 May 2026.* **Skills with a signature.**

- **Anvil.** Skills carry a signed history, and a new one has to beat the old in a comparison. Failed approaches are remembered. Memory synchronises between your machines, encrypted.
- **anvild.** Routines start when a file changes or a webhook calls.

## v2.2.19

*22 May 2026.* **More languages, whole memory.**

- **Anvil.** Eleven more interface languages, and all seven layers of memory at work.
- **Fixed.** Promoting a memory really saves it, and long MCP lists are no longer cut off.
- **Security.** Allow rules for MCP tools are respected, and a variable in front of a command no longer slips past its rule.

## v2.2.18

*20 May 2026.* **Tabs in the browser.**

- **Viewers.** Tabs, and the features of the terminal.
- **Anvil.** Mouse capture is off by default, so copy and paste work.
- **Fixed.** Long conversations were shortened far too early, at about 6,000 tokens.

## v2.2.17

*18 May 2026.* **Setup, reflection, isolation.**

- **Anvil.** A guided first run, and a loop that notices when Anvil is stuck and tries another way.
- **AnvilHub.** Source code to read for each marketplace package, and `anvil-sandbox-runner`, which tries packages out in isolation.
- **Fixed.** A flicker during streaming that was a hazard for photosensitive people. Repairs to the installers.

## v2.2.16

*17 May 2026.* **Layouts.**

- **Anvil.** Four screen layouts, each with or without tabs, switched while you work with `/layout`. The rail on the left and the conversation on the right is the default. `Ctrl+C` stops an answer from any provider.

## v2.2.15

*15 May 2026.* **Any model.**

- **Anvil.** Twenty-six more providers, among them Bedrock, Azure, Copilot and Cursor, with one `/model` picker across all of them. `anvil import claude-code` brings memories, settings, skills and past sessions along.
- **Fixed.** The response caches of 2.2.11 are switched on.

This version also carries the work of 2.2.14.

## v2.2.14

*Never published.* **Internal only.**

Never published: an incident in the release process damaged it. Its work is in 2.2.15, and there is nothing to download.

## v2.2.13

*11 May 2026.* **Seven platforms.**

- **Anvil.** FreeBSD and NetBSD join macOS, Linux and Windows. The Windows build, withheld in 2.2.12, is included.
- **Releases.** A failed build stops the release instead of publishing part of it.

## v2.2.12

*11 May 2026.* **Tabs that work side by side.**

- **Anvil.** Each tab works on its own while you use another. Every tool call has a card that shows what it is doing. `/ssh` opens a remote shell in a tab.
- **Fixed.** Scrollback shows whole lines, and `/quit` no longer hangs.
- **Withdrawn.** The Windows file: its build had failed and an outdated file was published in its place.

## v2.2.11

*9 May 2026.* **Hooks, goals and profiles.**

- **Anvil.** Hooks for seven events, `/effort`, goals that survive a cleared conversation, named profiles, output styles, OpenTelemetry, a second agent as reviewer, and rules set by an administrator.
- **Anvil MCP.** The first `anvil mcp-server`.

## v2.2.10

*7 May 2026.* **Easier to read.**

- **Anvil.** Long lines wrap, text can be selected with Shift and drag, and tool summaries summarise.
- **Releases.** Checksums are rebuilt and verified for every version.

## v2.2.9

*6 May 2026.* **For scripts and habits.**

- **Anvil.** `--print` and `--agent` for scripts, summaries from subagents, clearer API errors and clickable long links.

## v2.2.8

*22 April 2026.* **Composed agents.**

- **Anvil.** `/agent compose` builds an agent from thirty traits. Skills suggest themselves, and load only when you agree. One broken plugin no longer stops the whole program.

## v2.2.7

*21 April 2026.* **Installers.**

- **Anvil.** `install.sh` and `install.ps1` with checksum verification, `anvil upgrade`, uninstalling, and completion for four shells.
- **Fixed.** Opening a session in the browser. A check compares the version inside each file with its name, because the Windows file of 2.2.6 called itself 2.2.1.

## v2.2.6

*20 April 2026.* **Settings in the browser.**

- **Viewers.** Settings panels in the browser.
- **Anvil.** `/tab`, `/fork`, `/share` and `/audit`, and completion for subcommands.
- **Fixed.** Eight commands that were listed but did not work, among them `/mcp`, `/plugins` and `/session`.

The Windows file of this version carries the wrong version number; see 2.2.7.

## v2.2.5

*19 April 2026.* **Memory in layers.**

- **Anvil.** Memory in layers, from the current turn to lasting knowledge.

## v2.2.4

*16 April 2026.* **Security hardening.**

- **Security.** Seventeen audit findings fixed, among them signature checks that leaked timing, commands injected through a plugin, access to paths outside the project and session numbers that could be guessed.

## v2.2.3

*15 April 2026.* **See your work.**

- **Anvil.** `/productivity`, `/history-archive`, `/mcp` for managing MCP servers, panels for plugins and agents, and an editor for the status line.

## v2.2.2

*14 April 2026.* **A status line of your own.**

- **Anvil.** Widgets and presets for the status line, from minimal to cost-focused.

## v2.2.1

*14 April 2026.* **The right key for the project.**

- **Vault.** Chooses credentials by project.
- **Anvil.** Links in the terminal display correctly.

## v2.2.0

*14 April 2026.* **A vault that knows what it holds.**

- **Vault.** Tells 21 kinds of credential apart, from API keys to TLS certificates.
- **Viewers.** Manage the vault in the browser.

## v2.1.4

*14 April 2026.* **Gemini.**

- **Anvil.** Google Gemini.
- **Viewers.** A settings page, and the slash commands in the browser.

## v2.1.3

*14 April 2026.* **Focus.**

- **Anvil.** `/focus` leaves only the conversation, `/loop` repeats a prompt, a warning comes before a conversation is shortened, and stuck answers recover.

## v2.1.2

*14 April 2026.* **Branches, exports, prices.**

- **Anvil.** `/fork`, export to Markdown, signed transcripts, a list of allowed network domains, and prices for OpenAI, xAI and Ollama.
- **Vault.** Finds credentials that are already on the machine.

## v2.1.1

*13 April 2026.* **Live answers.**

- **Anvil.** Answers appear word by word, and `/think` allows longer reasoning.
- **Viewers.** `/remote-control` shares a session with a browser by a six-digit code.

## v2.1.0

*8 April 2026.* **Encryption and boundaries.**

- **Vault.** AES-256-GCM and Argon2id.
- **Anvil.** A mode that limits writing to the project folder, and direct support for Ollama.

## v2.0.0

*8 April 2026.* **Agents in parallel.**

- **Anvil.** Agents and teams work side by side, each in isolation. Tabs, fast mode, pasted pictures, notifications and pull-request reviews.

## v1.0.4

*7 April 2026.* **Agents.**

- **Anvil.** Specialised agents, a first-run wizard, automatic discovery of Ollama models, and sign-ins that renew themselves.

## v1.0.3.1

*7 April 2026.* **Notifications.**

- **Anvil.** `/notify`. This version is a tag without a release page.

## v1.0.3-3

*7 April 2026.* **Security fixes, and a furnace.**

- **Security.** Security fixes.
- **Anvil.** The furnace, a screensaver for the terminal: `/sleep`.

## v1.0.3-2

*7 April 2026.* **Settings.**

- **Anvil.** `/configure` covers more of the settings.
- **Fixed.** A wrong download address.

## v1.0.3

*7 April 2026.* **The vault.**

- **Vault.** The encrypted vault, with one-time codes.

## v1.0.2

*7 April 2026.* **Languages.**

- **Anvil.** An interface in seven languages, and completion for all commands.

## v1.0.1a

*3 April 2026.* **Themes.**

- **Anvil.** `/theme`, with five themes.
- **AnvilHub.** Packages to install.
- **Fixed.** Where skills are looked for.

## v1.0.1

*3 April 2026.* **First public release.**

- **Anvil.** The assistant in your terminal, on macOS, Linux and Windows, with Claude, GPT, Grok and Ollama. `/search`, `/generate-image`, and `/failover` to another provider when one fails.

## v1.0.0

*2 April 2026.* **The first Anvil.**

- **Anvil.** A full-screen assistant for the terminal, with memory that lasts and `/configure`.
- **AnvilHub.** Its beginning.

Never published as a download; 1.0.1 was the first.
