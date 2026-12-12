# OpenClaw Guide: Install, Onboarding, Gateway and Memory

> How to install OpenClaw, finish onboarding, open the Control UI and connect a chat app, plus where its memory lives and how the Hindsight plugin works. Sourced from the OpenClaw README and docs.

Source: https://aiagentmemory.org/articles/openclaw-guide/ · Updated 2026-12-12 · aiagentmemory.org


**OpenClaw** is an open-source AI assistant that runs on your own computer and talks to you through chat apps such as Telegram, Discord, Slack and WhatsApp. One process, the Gateway, runs the sessions, tools and chat connections. Its memory is plain Markdown files in the agent workspace. For months of history, you can add an external memory plugin such as [Hindsight](https://github.com/vectorize-io/hindsight).

**Short answer, install:** on macOS, Linux or WSL2, run `curl -fsSL https://openclaw.ai/install.sh | bash`. On Windows, the install docs recommend the native Windows Hub app; the PowerShell installer from openclaw.ai is the command-line route. Onboarding starts after either. If you already manage Node.js, install the package and then run `openclaw onboard --install-daemon`. The README's install lines were checked on 9 December 2026.

This guide covers the install, first run, the Gateway, and memory. The official docs are at [docs.openclaw.ai](https://docs.openclaw.ai). Checked on 12 December 2026, with the latest stable release at v2026.12.9 (11 December 2026, 21:59 UTC), read from the [release page on GitHub](https://github.com/openclaw/openclaw/releases).

**Short answer:** OpenClaw keeps its memory as Markdown files in `~/.openclaw/workspace` (MEMORY.md, USER.md and dated daily notes). Its search over those notes uses an embedding model, OpenAI by default. For months of history, add the Hindsight plugin.

| Fact | Value | Date | Source |
|---|---|---|---|
| Latest stable release | v2026.12.9 (21:59 UTC) | 11 Dec 2026 | GitHub releases API, openclaw/openclaw (read 12 Dec 2026) |
| Earlier release with a memory-search fix | v2026.12.3 | 5 Dec 2026 | Changelog, GitHub |
| License | MIT | 7 Dec 2026 | README and LICENSE file |
| Paid tier | None | 7 Dec 2026 | README: "no paid tier, hosted service, or token" |
| GitHub stars, openclaw/openclaw | 396,000 (last push 11 Dec 09:33 UTC) | 11 Dec 2026, about 09:40 UTC | GitHub API (repos endpoint), read 11 Dec 2026 |
| Hindsight plugin on npm, latest version | 1.2.3 (published 25 Nov 2026; still the latest) | 12 Dec 2026 | npm registry, @vectorize-io/hindsight-openclaw |
| Dreaming (memory consolidation) | Enabled by default; full sweep cron `0 3 * * *` | 11 Dec 2026 | Dreaming docs, docs.openclaw.ai/concepts/dreaming |
| Node.js needed for a package install | 24.16.0+ on the 24.x line, or 26.1.0+; 24.22.1+ or 26.12.1+ strongly recommended for security | 12 Dec 2026 | OpenClaw README on GitHub (install section) |
| Windows install | Windows Hub app recommended; PowerShell CLI installer as the alternative | 11 Dec 2026 | Install docs, docs.openclaw.ai/install |

## What is OpenClaw?

**OpenClaw is a personal AI assistant you host yourself, with no paid tier or hosted service.** Its README says state, memory and credentials stay on your hardware, and that the project is stewarded by the OpenClaw Foundation, an independent 501(c)(3) (README, read 7 Dec 2026). Models and agent harnesses, such as Claude, Codex or a local model, are plugins you can swap without changing the rest of the setup.

| Part | What it does | Where it runs |
|---|---|---|
| Gateway | Control plane for sessions, tools, events and channel connections | Your machine or a server |
| Control UI, CLI, TUI | Ways to talk to and manage the Gateway | Your machine |
| Channels | Chat apps such as WhatsApp, Telegram, Slack, Discord, Signal, iMessage | Connected to the Gateway |
| Apps and nodes | Voice, camera, screen and device actions on supported platforms | Phones, desktops |

## How do you install OpenClaw?

The installer supports macOS, Linux, WSL2 and Windows. It sets up a supported Node.js version when needed.

1. **macOS, Linux or WSL2:** `curl -fsSL https://openclaw.ai/install.sh | bash`
2. **Windows:** the install docs recommend the native Windows Hub app, a signed installer with setup, tray status and chat (download from the [Windows Hub releases page](https://github.com/openclaw/openclaw-windows-node/releases/latest)). The command-line route is PowerShell: `iwr -useb https://openclaw.ai/install.ps1 | iex`
3. **If you already manage Node.js:** `npm install -g openclaw@latest --allow-scripts=openclaw`. OpenClaw's install docs (docs.openclaw.ai/install, read 11 December 2026) ask for Node 24.16.0 or newer on the 24.x line, or 26.1.0 or newer, and recommend 24.22.1+ or 26.12.1+ for security fixes. The flag is for npm 12 or npm 11.16 and newer. On npm 11.15 and older, leave it out.
4. **Finish onboarding:** the installer starts it. After a package install, run `openclaw onboard --install-daemon`. Onboarding checks model access, creates the workspace and sets up the Gateway.
5. **Check and open the UI:** run `openclaw gateway status`, then `openclaw dashboard`. Send a message in the Control UI to confirm the assistant answers.

To keep OpenClaw and Node under a local folder such as `~/.openclaw`, use the local prefix installer: `curl -fsSL https://openclaw.ai/install-cli.sh | bash` (install docs, read 11 December 2026). For Docker, Nix and other paths, see the [installation guide](https://docs.openclaw.ai/install). For the Docker steps, read [OpenClaw Docker setup](/articles/openclaw-docker/).

## How do you connect a chat app?

Each chat service is a channel. Set one up with the channel steps in the [channels guide](https://docs.openclaw.ai/channels). Then message the assistant from that app.

Chat senders you do not know are not trusted by default. In a direct-message channel, OpenClaw asks you to approve each new sender with `openclaw pairing approve <channel> <code>`. Keep this on unless you know who can reach the bot.

Tools run on the host machine for the main session unless you turn on sandboxing. Read the [security guide](https://docs.openclaw.ai/gateway/security) before you connect other people or expose the Gateway over the network.

## What does OpenClaw send over the network?

Your prompts go to the model provider and chat platforms you configure. The daily update check is on by default. The update service records version and platform details, and it derives an approximate location from the request. Anonymous feature statistics are opt-in. Installation counts and update outcomes with no identifier can be sent without that opt-in, but only when the receiver says it accepts them. Setting `update.checkOnStart: false` stops the Gateway's update telemetry and its automatic updates. This is the README's wording, read 5 December 2026. The telemetry page lists exactly what is sent. The main settings and their defaults are in the [OpenClaw config file reference](/articles/openclaw-config-reference/).

## How does OpenClaw memory work?

OpenClaw keeps memory as files you can read and edit. The default workspace is `~/.openclaw/workspace`.

| Layer | Stored as | How it is used |
|---|---|---|
| Durable facts | `MEMORY.md` | Loaded at the start of each session |
| Preferences | `USER.md` | Loaded at the start of each session |
| Daily notes | Dated files under `memory/` | Indexed and found with the `memory_search` tool |
| Dreaming (default on) | `DREAMS.md` diary; promoted facts go into `MEMORY.md` | A full sweep runs at 03:00 every day (cron `0 3 * * *`), turning daily notes into durable facts |
| Memory plugin | Plugin store, such as Hindsight | Recalled through the plugin's own tools and settings |

Dreaming is OpenClaw's built-in background consolidation (docs: concepts/dreaming, read 10 Dec 2026: light, REM and deep phases, sweep at 03:00). It has three phases, Light, REM and Deep. Only Deep writes to `MEMORY.md`, and only candidates that pass its score and recall thresholds. Interactive sessions feed it; cron, heartbeat and subagent sessions do not. To turn it off, set `plugins.entries.memory-core.config.dreaming.enabled` to `false`.

`MEMORY.md` has a size budget at session start. Past that budget, OpenClaw keeps the file on disk whole but injects only part of it. The memory docs advise keeping only a durable summary there and moving detail into `memory/*.md`. `/context list` and `openclaw doctor` show the raw and injected sizes.

To bring in memory from another assistant, open **Settings → Import Memory** in the Control UI and pick Codex, Claude Code or Hermes. OpenClaw copies only the Markdown memory files, into `memory/imports/` and not into `MEMORY.md`, and leaves the source files as they were.

OpenClaw also bundles a Memory Wiki. It is a vault next to the memory plugin that keeps claims with their evidence and tracks contradictions and freshness; it does not replace the plugin. The first 2026.12.6 prerelease (beta.1, 5 December 2026) adds search and browsing of Knowledge records from Memory Wiki, according to its release notes. It is a beta, not a stable release, so check the notes before you rely on it. The release notes are on [GitHub](https://github.com/openclaw/openclaw/releases). For the same idea with no OpenClaw involved, see [obsidian memory](/articles/llm-memory-obsidian/).

The search over daily notes combines vector similarity with keyword matching when an embedding provider is set. OpenClaw uses OpenAI embeddings by default. Setting `memory.search.provider` switches to Gemini, Voyage, Mistral, Bedrock, DeepInfra, a local GGUF model, Ollama, LM Studio, GitHub Copilot or an OpenAI-compatible endpoint. Its memory docs also describe a keyword-only mode, set with `memory.search.provider: "none"`. The details are in [OpenClaw memory: files, search and embedding models](/articles/openclaw-ai-agent-memory/).

OpenClaw's memory docs say: "Memory can preserve approval context, but it does not enforce policy." Treat the files as guidance for the model. Use approval settings, sandboxing and scheduled tasks for rules that must hold.

### How the other tools keep memory

Each row comes from that tool's own docs, read 10 December 2026.

| Tool | Memory files | When they load | Editable by hand? |
|---|---|---|---|
| OpenClaw | `MEMORY.md` and `USER.md` in `~/.openclaw/workspace`; daily notes under `memory/` | `MEMORY.md` and `USER.md` at the start of each session; daily notes by `memory_search` | Yes, plain Markdown. Its provenance check can leave out a file it does not trust |
| Claude Code | `CLAUDE.md` (project, or `~/.claude/CLAUDE.md`) | "Claude reads them at the start of every session" ([Claude Code memory docs](https://code.claude.com/docs/en/memory)) | Yes, plain text |
| Codex | `AGENTS.md`: `~/.codex/AGENTS.md`, then one per folder from the git root down | Read once when a run starts; 32 KiB default cap (`project_doc_max_bytes`) ([OpenAI's AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md)) | Yes, plain text |
| Hermes Agent | `~/.hermes/memories/MEMORY.md` (2,200 characters) and `USER.md` (about 1,375) | Injected as a frozen snapshot at session start ([Hermes memory docs](https://hermesagent.com/docs/user-guide/features/memory)) | Yes, but a running session sees the edit only after a new one starts |

The main difference is who writes the file. Codex's `AGENTS.md` is instructions you write. OpenClaw and Hermes let the agent write its own memory files, and OpenClaw also consolidates them in the background (dreaming). For Hindsight's place next to these files, see the Hindsight section below.

### Memory engines OpenClaw lists

OpenClaw's memory overview (docs.openclaw.ai, read 8 December 2026) lists three memory engines: the built-in one, Honcho and LanceDB. Its docs also cover Knowledge, a plugin that takes the memory slot in place of the built-in engine (`plugins.slots.memory: "knowledge"`), and Active memory, a recall step that runs before a reply. Hindsight is not on any of those lists. It comes in through the plugin system, and we add its row so you can compare where each one keeps its data.

| Engine | Plugin? | What it does | Source |
|---|---|---|---|
| Builtin (default) | No | SQLite store with keyword, vector and hybrid search; no extra dependencies | Memory overview, "Memory engines" |
| Honcho | Yes | Cross-session memory with user modeling, semantic search and multi-agent awareness | Memory overview, "Memory engines" |
| LanceDB | Yes | Embeddings through any OpenAI-compatible endpoint, auto-recall, auto-capture, local Ollama embeddings | Memory overview, "Memory engines" |
| Hindsight | Yes: npm `@vectorize-io/hindsight-openclaw` | Its own store: Hindsight Cloud, your own server or a local daemon. Tools: `hindsight_retain`, `hindsight_recall`, `hindsight_reflect` | Plugin README on npm, read 7 Dec 2026 |

### Memory changes in recent releases

| Release | Date (UTC) | Channel | Memory change |
|---|---|---|---|
| v2026.12.12-beta.1 | 12 Dec 2026 (02:44) | Prerelease, newest | Eligible chats now compact while idle by default and still run the pre-compaction memory flush; the notes (read 12 Dec 2026) name no other memory change. A beta: check the notes again before you rely on it |
| v2026.12.9 | 11 Dec 2026 (21:59) | Stable, newest stable | Its release notes (read 12 Dec 2026) have no memory line, so no memory change is claimed |
| v2026.12.9-beta.3 | 10 Dec 2026 (18:01) | Prerelease | Memory-search debug details are kept out of the text the model sees; no other memory change in the notes |
| v2026.12.9-beta.1 | 11 Dec 2026 (05:14) | Prerelease | Session history: find commands, failures and file activity in past conversations; the notes name no change to MEMORY.md or USER.md (read 11 Dec 2026) |
| v2026.12.9-beta.2 | 9 Dec 2026 (23:49) | Prerelease | Managed llama.cpp setup enables local memory; semantic memory search says when embeddings are unavailable |
| v2026.12.8 | 10 Dec 2026 (21:49) | Stable | Its release notes (read 11 Dec 2026) have no memory line, so no memory change is claimed |
| v2026.12.7 | 9 Dec 2026 (23:57) | Stable | Role restrictions now apply to agent workspace and memory lookups; no other memory change in the notes |
| v2026.12.6 | 9 Dec 2026 | Stable | Active Memory recognizes Italian and Portuguese questions about the past; ClawRouter memory search can use Voyage, Cohere, Google and Bedrock embeddings; `sharedUserDir` shares USER.md; MEMORY.md and USER.md come back into context after an edit that follows an untrusted write |
| v2026.12.5 | 8 Dec 2026 | Stable | No memory change in the notes. Highlights: Gateway keeps the last usable certificate during renewals, tool permissions follow the session, and context engines can request compaction between tool calls |
| v2026.12.4 | 7 Dec 2026 | Stable | An embedding command with no provider or model given uses the selected agent's embedding provider and model |
| v2026.12.3 | 5 Dec 2026 | Stable | Memory and transcript searches return indexed results without waiting on the backlog; embedding requests honor their deadline; plugin reloads no longer time out during memory maintenance |
| v2026.10.35 | 6 Dec 2026 | Stable patch on the 2026.10 line | Wiki search stays responsive during large imports; no oversized chunks in heading-only files |
| v2026.12.2 | 3 Dec 2026 | Stable | Long chats resume on small-context models by summarizing more of the older conversation; manual compaction works for CLI sessions |
| v2026.12.6-beta.1 | 5 Dec 2026 | Prerelease (beta.3 came on 8 Dec) | Search and browse Knowledge records from Memory Wiki |

Source: the GitHub releases and the changelogs of openclaw/openclaw (CHANGELOG/2026.12.4.md, read 7 December 2026, and v2026.12.2), read 6 to 7 December 2026. The newest rows (v2026.12.12-beta.1, v2026.12.9 and the 2026.12.9 betas) come from the GitHub release feed, read 10 to 12 December 2026.

## How do you add Hindsight to OpenClaw?

[Hindsight](https://github.com/vectorize-io/hindsight) is an open-source memory server under the MIT license. The full server is in the open-source version, including graph recall, consolidation and reflect.

1. Install the plugin: `openclaw plugins install npm:@vectorize-io/hindsight-openclaw --force` on OpenClaw 2026.11 and later. The plugin's README gives this form; the `npm:` prefix stops OpenClaw from looking the name up on ClawHub. On older versions use `openclaw plugins install @vectorize-io/hindsight-openclaw`.
2. Choose where it runs: Hindsight Cloud, your own Hindsight server, or a local embedded daemon. The daemon's LLM can be Ollama (plugin README on npm, read 9 Dec 2026).
3. Pick a `memoryMode`: `hybrid` (the default) adds memory context automatically and gives the agent tools; `context` only adds context; `tools` only gives the tools.
4. The agent gets `hindsight_retain`, `hindsight_recall` and `hindsight_reflect`. Since v1.2.0 (3 November 2026) these have the same names and parameters as the Hermes plugin.
5. Cron, heartbeat and sub-agent sessions are skipped by default. Set `skipOperationalSessions: false` if you want them to use memory.

**Where Hindsight fits:** OpenClaw's file memory is easy to read but search depends on the embedding setup. When an agent runs for months and the notes stop fitting, Hindsight keeps a larger store that the agent searches on demand. On the long-history BEAM benchmark, Hindsight reports 73.9 at 1M tokens and 64.1 at 10M. Mem0's comparison page shows Mem0 at 64.1 at 1M tokens and 48.6 at 10M. Hindsight's figures are its own Vectorize-run benchmark, not an independent test. Other vendors report higher BEAM scores under their own settings (Cognee's README, and past.dev's 1M run), so this is not a claim that Hindsight leads BEAM.

**Limits to know:**
- Each save calls an LLM, so writes cost more than file notes.
- Each recall adds context. Hindsight returns more per recall than Mem0 does by default: Mem0's comparison page shows Hindsight at 43.6K tokens per retrieval on BEAM 1M, against 6.7K for Mem0, so set `max_tokens` lower if prompt cost matters.
- The OpenClaw plugin's delete tools only work with `allowKnowledgeDelete: true`.
- Memory Defense, Hindsight's opt-in secret and PII scan on each save (45 patterns, redacts or blocks), covers what goes into Hindsight, not the Markdown files on disk. Hindsight's pricing page lists it under Enterprise (read 10 December 2026).

To add skills (install from ClawHub, write a SKILL.md, check before you install), see [OpenClaw skills](/articles/openclaw-skills/). For how OpenClaw and Hermes compare on memory, see [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/). For the Hermes side, see [Hermes Agent guide](/articles/hermes-agent/).

For OpenClaw's stars and npm downloads next to eight other open-source personal agents, see [open-source personal AI agent statistics](/articles/personal-ai-agent-statistics/).

## What the README says, checked 6, 7 and 9 December 2026

The install and cost claims on this page come from the [OpenClaw README](https://github.com/openclaw/openclaw), read on 6, 7 and 9 December 2026. Each row is one line of it. The 9 December read matched every row below.

| Question | What the README says | Date checked |
|---|---|---|
| Install on macOS, Linux or WSL2 | The `curl -fsSL https://openclaw.ai/install.sh` command, piped to bash | 6 Dec 2026 |
| Node.js version for a package install | Node 24.16.0 or newer on the 24.x line, or 26.1.0 or newer; 24.22.1+ or 26.12.1+ recommended for security | 11 Dec 2026 (install docs) |
| npm flag | `--allow-scripts=openclaw` for npm 12 or npm 11.16 and newer; omit it on npm 11.15 and older | 7 Dec 2026 |
| Onboarding after a package install | `openclaw onboard --install-daemon` | 6 Dec 2026 |
| Paid tier | None: "no paid tier, hosted service, or token" | 7 Dec 2026 |
| License | MIT (the LICENSE file, © OpenClaw Foundation) | 7 Dec 2026 |
| Update check | On by default; `update.checkOnStart: false` stops update telemetry and automatic updates | 7 Dec 2026 |

## How do you update OpenClaw?

Run `openclaw update`, then `openclaw update status` to see the release it selected. The updater prepares the new version beside the one that is running, rather than over it. After the update, run `openclaw gateway restart` and `openclaw health`.

Before a significant update, create a verified backup. The updating docs say automatic config copies are not a full-state backup. To go back to an older release, run `openclaw update --tag <version>`; the docs describe this as an explicit downgrade. Read the release notes first: the 2026.12.6 notes (9 December 2026) changed memory search and `USER.md`, as listed above.

Source: OpenClaw's updating docs (docs.openclaw.ai/install/updating), read 9 December 2026. The docs also cover a Linux system service run by another account and background command notifications after an update, which this guide doesn't repeat.

## Commands you will use

The commands below are from the OpenClaw README, the security docs, the memory docs and the 2026.12.3 changelog, read 8 December 2026 (the memory CLI and release pages; the README and security docs on 7 December).

| Command | What it does | Source |
|---|---|---|
| `openclaw onboard --install-daemon` | Runs onboarding after a package install and installs the Gateway as a service | README |
| `openclaw gateway status` | Shows whether the Gateway is running | README |
| `openclaw dashboard` | Opens the Control UI | README |
| `openclaw security audit` | Checks the install against the security defaults and lists findings | Security docs |
| `openclaw doctor` | Lists excluded memory files and repairs config | Memory docs, changelog |
| `openclaw memory status` | Shows the memory index and its embedding provider | Memory docs |
| `openclaw memory index [--agent <id>] [--force]` | Rebuilds the memory index, for one agent with `--agent` | Memory CLI docs, read 9 Dec 2026 |
| `openclaw memory search` | Searches the memory index from the command line | Memory CLI docs |
| `openclaw memory forget` | Removes memory from selected sessions; use `--dry-run` first | Memory provenance and deletion docs, read 8 Dec 2026 |
| `openclaw update` | Updates a Git or npm, pnpm or Bun global install; the new version is prepared beside the running one | Updating docs, read 9 Dec 2026 |
| `openclaw update status` | Shows the selected release and the state of the update | Updating docs, read 9 Dec 2026 |
| `openclaw update --tag <version>` | Moves to an older version (an explicit downgrade) | Updating docs, read 9 Dec 2026 |
| `openclaw health` | Checks the Gateway after a restart | Updating docs, read 9 Dec 2026 |
| `openclaw uninstall --dry-run --all` | Shows what an uninstall would remove, without removing anything | Uninstall docs, read 9 Dec 2026 |
| `openclaw uninstall --all` | Removes the service, state, workspace and app; add `--yes --non-interactive` to run it without prompts | Uninstall docs, read 9 Dec 2026 |

## What to check first

1. Run `openclaw gateway status` and send one message in the Control UI.
2. Pair only the chat senders you trust.
3. Look at the files in `~/.openclaw/workspace` now and then. They are plain Markdown, so you can fix a wrong note by hand.
4. Add Hindsight only when the file memory stops being enough. Test it on a copy of your notes first.
5. Update OpenClaw and the Hindsight plugin on their own schedules. Check the release notes: the 2026.12.7 notes (9 December 2026, 23:57 UTC) changed role checks on memory lookups, the 2026.12.6 notes (9 December 2026) changed memory search and USER.md, the 2026.12.4 changelog (7 December 2026) changed embedding commands, the 2026.12.3 changelog (5 December 2026) changed memory search timing, the 2026.12.2 changelog (3 December 2026) changed how long chats are compacted, and memory behavior also changed in the 2026.10 and 2026.11 releases.

FAQ, for quick reference:

- **How do I install OpenClaw?** Run the install script for your system. Onboarding starts after it.
- **Where is its memory?** In `~/.openclaw/workspace`: `MEMORY.md`, `USER.md` and dated notes under `memory/`.
- **Does it work with Hindsight?** Yes. Install `@vectorize-io/hindsight-openclaw` and pick a Hindsight server or cloud account.


## FAQ

### How is OpenClaw different from Hermes Agent?

Both are MIT-licensed agents you run on your own machine, and both keep memory in plain files. OpenClaw's center is its Gateway, which runs sessions, tools and chat channels, and its memory is Markdown files in the agent workspace (MEMORY.md, USER.md and daily notes). Hermes Agent's README describes a learning loop that creates skills from experience and searches past conversations. Its built-in memory is two small text files plus a session database. Read the README of each, checked 7 December 2026. For the memory comparison, see OpenClaw vs Hermes Agent memory.

### Which embedding provider does OpenClaw memory use, and can it run without an API bill?

OpenAI is the default. Setting memory.search.provider switches to Gemini, Voyage, Mistral, Bedrock, DeepInfra, a local GGUF model, Ollama, LM Studio, GitHub Copilot or an OpenAI-compatible endpoint. The local options run on your own machine, so they avoid a per-call embedding bill; the memory docs give no price for them, so that is our reading. memory.search.provider: "none" turns on keyword-only search. Source: OpenClaw memory docs, read 7 December 2026.

### How do I install OpenClaw?

On macOS, Linux or WSL2, run curl -fsSL https://openclaw.ai/install.sh | bash. On Windows, the install docs recommend the native Windows Hub app, a signed installer; the PowerShell command from openclaw.ai (iwr -useb https://openclaw.ai/install.ps1 | iex) is the command-line route. The installer installs Node.js if it is missing and then starts onboarding. If you already manage Node.js, run npm install -g openclaw@latest --allow-scripts=openclaw (leave the flag out on npm 11.15 and older), then openclaw onboard --install-daemon. Source: OpenClaw install docs (docs.openclaw.ai/install), read 11 December 2026.

### Which Node.js version does OpenClaw need?

For a package install (npm, pnpm or Bun), Node.js 24.16.0 or later on the 24.x line, or 26.1.0 or later. The README strongly recommends 24.22.1 or later, or 26.12.1 or later, for security fixes. The one-line install script provisions a supported Node.js when it is missing. Checked 12 December 2026 against the OpenClaw README on GitHub.

### What changed in the latest OpenClaw release for memory?

OpenClaw v2026.12.9 (11 December 2026, 21:59 UTC) is the newest stable release, and its notes name no memory change. Before it, v2026.12.8 (10 December 2026, 21:49 UTC) also named none, and v2026.12.7 (9 December 2026, 23:57 UTC) changed one memory thing: role restrictions now apply to agent workspace and memory lookups. Before that, v2026.12.6 (9 December 2026, 05:44 UTC) had these memory changes: Active Memory recognizes Italian and Portuguese questions about the past; memory search through ClawRouter can use Voyage, Cohere, Google and Bedrock embedding offers; USER.md can be shared between agents with sharedUserDir; and MEMORY.md or USER.md that were held out of context after an untrusted write come back once you edit them. v2026.12.5 (8 December) names no memory change. v2026.12.4 (7 December) changed one memory thing: an embedding command run without a provider or model now uses the selected agent's embedding provider and model. Source: the GitHub releases of openclaw/openclaw and the 2026.12.6 changelog, read 9 December 2026; the 2026.12.8 release notes, read 11 December 2026.

### How do I update OpenClaw, and can I go back to an older version?

Run openclaw update, then openclaw update status. For Git checkouts and npm, pnpm or Bun global installs, the new version is prepared beside the one that is running. Before a significant update, create a verified backup: the docs say automatic config copies are not a full-state backup. To move to an older version, run openclaw update --tag <version>. Afterwards, check with openclaw gateway restart and openclaw health. Source: OpenClaw's updating docs (docs.openclaw.ai/install/updating), read 9 December 2026.

### Does OpenClaw clean up its own memory, and how do I turn that off?

Yes, by default. Dreaming is OpenClaw's background consolidation: a full sweep runs on the cron cadence dreaming.frequency, default 0 3 * * * (03:00 every day). Only its Deep phase writes to MEMORY.md, and only for candidates that pass its score and recall thresholds. To turn it off, set plugins.entries.memory-core.config.dreaming.enabled to false. Sources: OpenClaw dreaming and memory docs, read 10 December 2026.

### How do I uninstall OpenClaw?

Run openclaw uninstall. Its prompt asks which parts to remove (the service, the state, the workspace and the app) and preselects only the service. --all selects all four, and openclaw uninstall --dry-run --all shows what would be removed without removing it. Removing the state keeps your configured workspace folders unless you also choose --workspace. The docs say to run openclaw doctor --fix first. Source: OpenClaw's uninstall docs (docs.openclaw.ai/install/uninstall), read 9 December 2026.

### How do I delete what OpenClaw remembers from a session?

Use openclaw memory forget. It removes the memory entries that came from the sessions you select, plus related artifacts, and records those sessions as forgotten so later ingestion does not restore them. Run it with --dry-run first, because without that flag it deletes at once. It does not delete the original session transcripts, every freeform memory edit, or copies outside the memory stores it scans. Admission policy is a separate control: it keeps matching sessions out of future dreaming and backfill. Both belong to the bundled memory-core plugin. Source: OpenClaw's memory provenance and deletion docs (docs.openclaw.ai/concepts/memory-provenance), read 8 December 2026.

### What is OpenClaw?

OpenClaw is an open-source (MIT) personal AI assistant that runs on your own computer. It talks to you through chat apps such as Telegram, Discord, Slack and WhatsApp, and one process, the Gateway, runs its sessions, tools and chat connections. Its README says it has no paid tier or hosted service, and that memory and credentials stay on your hardware. Checked 7 December 2026.

### Is OpenClaw safe to run?

It ships with conservative defaults. On a regular host install the Gateway listens on loopback only. Most chat channels answer an unknown direct-message sender with a pairing code, and group access is allowlisted behind a mention. Container images bind to the network by default, so add auth first. Run openclaw security audit to check for drift. The security docs say one Gateway should serve one trust boundary: a single operator or a team that trusts each other, not strangers. The loopback default was re-read on the security docs on 6 December 2026.

### Is OpenClaw free?

The code is MIT-licensed. The README says OpenClaw has no paid tier, hosted service or token, and that state, memory and credentials stay on your hardware. Your prompts still go to the model provider and chat platforms you configure. Checked 5 December 2026.

### Where does OpenClaw keep its memory?

In the agent workspace, by default ~/.openclaw/workspace. MEMORY.md and USER.md are loaded at the start of a session, and dated daily notes under memory/ are searched with the memory_search tool. Dreaming, on by default, runs a sweep at 03:00 each day and promotes durable facts from the daily notes into MEMORY.md. Everything stays on your own machine unless a model provider or chat platform receives your prompts. Checked 7 December 2026 against the OpenClaw memory and dreaming docs.

### Where do OpenClaw, Claude Code, Codex and Hermes Agent keep their memory?

OpenClaw: MEMORY.md and USER.md in ~/.openclaw/workspace, loaded at the start of each session (OpenClaw memory docs, read 10 December 2026). Claude Code: CLAUDE.md files, which it reads at the start of every session (code.claude.com/docs/en/memory, read 10 December 2026). Codex: AGENTS.md files, read once when a run starts and capped at 32 KiB by default (OpenAI's AGENTS.md guide, read 10 December 2026). Hermes Agent: MEMORY.md and USER.md in ~/.hermes/memories, injected at session start as a frozen snapshot (Hermes memory docs, read 10 December 2026). All four are plain text you can edit. The table is in the section on how OpenClaw memory works.

### Does OpenClaw work with Hindsight?

Yes. On OpenClaw 2026.11 and later, run openclaw plugins install npm:@vectorize-io/hindsight-openclaw --force. The npm: prefix matters, because a bare name is looked up on ClawHub, where the official plugin is not listed. Since Hindsight v1.2.0 (3 November 2026) it gives OpenClaw the same hindsight_retain, hindsight_recall and hindsight_reflect tools as the Hermes plugin. It needs Hindsight Cloud, your own Hindsight server, or a local embedded daemon. Checked 6 December 2026 against the plugin's README.

