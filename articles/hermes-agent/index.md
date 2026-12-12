# Hermes Agent Install Guide (2026): Setup, Memory, Plugins

> Install Hermes Agent with one command on Linux, macOS, WSL2 or Windows PowerShell, run hermes setup, and set up its memory and Hindsight plugin. Sourced from the official docs, checked 2026-12-11.

Source: https://aiagentmemory.org/articles/hermes-agent/ · Updated 2026-12-12 · aiagentmemory.org


**Hermes Agent** is Nous Research's open-source (MIT) AI agent, as of 11 December 2026. You install it with one command (`curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash` on Linux, macOS or WSL2), then run `hermes setup`. It runs in your terminal and in chat apps such as Telegram, Discord and Slack. You can switch its model with one command, and it saves skills and notes from past work. Its built-in memory is two small text files plus a searchable log of past sessions. For a larger memory layer, you can add an external provider such as [Hindsight](https://github.com/vectorize-io/hindsight), which is also MIT-licensed.

This guide covers the install, first run, gateway, updates and memory. The official docs are at [hermes-agent.nousresearch.com/docs](https://hermes-agent.nousresearch.com/docs/). Checked on 11 December 2026: the installer addresses. Checked on 12 December 2026 (03:37 UTC): the latest stable release, still v1.0.2 (published 11 December 2026 at 08:05 UTC, on the GitHub API), and the memory docs. v1.0.0 (8 December 2026) moved the ByteRover and RetainDB memory providers into Hermes Labs plugins. Canary builds are test builds, not releases. Every release's memory change is listed in the [hermes agent release notes](/articles/hermes-agent-release-notes-memory/).

**Hermes agent in short:** install it with the one-line script below, run `hermes setup` (or `hermes setup --portal` for a single Nous Portal sign-in that covers a model and four tools), and keep its built-in memory on. Add the Hindsight plugin only when you need a store the agent can search across many sessions.

| Fact | Value | Date | Source |
|---|---|---|---|
| Latest Hermes Agent release | v1.0.2 (desktop builds; v1.0.1 was 11 Dec 00:41 UTC, v1.0.0 was 8 Dec 2026) | 11 Dec 2026, 08:05 UTC | GitHub releases, NousResearch/hermes-agent |
| ByteRover and RetainDB memory | Removed from core in v0.23.6 (2 Dec 2026); Hermes Labs plugins in v1.0.0 (8 Dec 2026) | `hermes plugins install byterover` or `retaindb` | v1.0.0 release notes; plugin-catalog entries at the v1.0.0 tag |
| Hindsight plugin for Hermes | 2.0.0 | 26 Nov 2026 | Hindsight release notes |
| Hindsight server | 1.3.2 | 10 Dec 2026 | GitHub releases, hindsightai/hindsight (published 17:25 UTC) |
| Plugin catalog size limit | 16 MiB (2 MiB in v0.23.0 and older) | 10 Nov 2026 (v0.23.1) | Hermes v0.23.1 release notes, PR #151860 |
| GitHub stars, NousResearch/hermes-agent | 270,508 | 11 Dec 2026, about 09:40 UTC | GitHub API, repos endpoint (269,862 on 10 Dec at 12:45 CET) |
| Windows install (native, PowerShell) | `iex (irm https://hermes-agent.nousresearch.com/install.ps1)` | 9 Dec 2026 | Hermes README; the installation docs give `https://hermesagent.com/install.ps1`, and both addresses returned the script on 9 Dec 2026; both `install.sh` and `install.ps1` returned HTTP 200 on 10 Dec 2026 |
| License | MIT text, plus a notice on Google OAuth client credentials for forks (GitHub's license field shows none as of 8 Dec 2026) | 8 Dec 2026 | LICENSE file in the repo, read 8 Dec 2026 |

## What is Hermes Agent?

**Hermes Agent is a self-improving agent that you run on your own machine or a server.** It has a terminal UI (`hermes`), a messaging gateway, and a skill system where it writes reusable skills after complex tasks. It works with many model providers, including Nous Portal, OpenRouter, OpenAI, and your own endpoint. Its README says you can switch models "with no code changes, no lock-in."

| Part | What it does | Where it runs |
|---|---|---|
| Terminal UI | Chat in the terminal with `hermes` | Your machine |
| Messaging gateway | One process that serves Telegram, Discord, Slack, WhatsApp, Signal and email | Your machine or a VPS |
| Terminal backends | Where commands run: local, Docker, SSH, Modal, Daytona, Vercel Sandbox | Local or remote |
| Desktop app | Native app over the same state, see [Hermes Agent Desktop](/articles/hermes-agent-desktop/) | Your machine |

## How do you install Hermes Agent?

Run one command. The installer sets up Python, Node.js and the other tools Hermes needs.

1. **Linux, macOS or WSL2:** `curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash`. A copy of the script is also in the repo at `scripts/install.sh` on the main branch (checked 6 December 2026). The README gives the `hermes-agent.nousresearch.com` address above. The installation docs (read 9 December 2026) give `https://hermesagent.com/install.sh` instead. Both returned the installer on 9 December, so either works.
2. **Native Windows:** run this in PowerShell: `iex (irm https://hermes-agent.nousresearch.com/install.ps1)`. It is the same script as `irm ... | iex`. Files go under `%LOCALAPPDATA%\hermes`. WSL2 installs use `~/.hermes`, as on Linux.
3. **Android (Termux):** use the Termux guide and the APT package, not the desktop script.
4. **Run the setup wizard:** `hermes setup` configures everything at once. To change only the model, run `hermes model`. The docs' faster path is `hermes setup --portal`, which uses one Nous Portal sign-in.
5. **Start chatting:** run `hermes`. To use a chat app, see the next section.

Useful commands after install: `hermes tools` (turn tools on and off), `hermes config set` and `hermes config get` (read and write single settings), and `hermes gateway` (start the messaging gateway).

## Which model provider do you pick?

Hermes's first setup question is how you want to power it. Nous Portal is the zero-config choice: one OAuth sign-in, with 300+ models and the Tool Gateway tools on one subscription. Any other provider works through `hermes model`, which lists each one's login method. The quickstart's table, checked 6 December 2026, shows the main paths:

| Provider | How it is set up (per the Hermes quickstart) |
|---|---|
| **Nous Portal** | OAuth login via `hermes model`, or `hermes setup --portal` |
| **OpenAI Codex** | ChatGPT or Codex subscription, device code auth via `hermes model` |
| **Anthropic** | Max plan with extra usage credits (OAuth via `hermes model`), or an Anthropic API key |
| **OpenRouter** | Enter your OpenRouter API key |
| **Google AI Studio** | Set `GOOGLE_API_KEY` or `GEMINI_API_KEY` |
| **xAI** | Set `XAI_API_KEY`, or use xAI Grok OAuth with a SuperGrok or Premium+ plan |

The quickstart's full table lists about two dozen more, including Fireworks AI, Z.AI, Kimi, MiniMax, Alibaba Cloud, Hugging Face and AWS Bedrock, each with its own key name. Switch providers at any time with `hermes model`. Local models work too: LM Studio is a listed provider, and Ollama runs through the Custom Endpoint choice at `http://localhost:11434/v1` (see the FAQ below). If replies come back empty or broken, the quickstart's first fix is to run `hermes model` again and check the provider, model and auth.

## How do you connect a chat app?

The messaging gateway is one process that serves your chat apps. The steps below are from the Hermes messaging docs, read 5 December 2026:

1. Run `hermes gateway setup` and choose the platforms (Telegram, Discord, Slack, WhatsApp and others).
2. Run `hermes gateway install`. On Linux it installs a user service (add `--system` for a boot-time service on a server); on macOS it installs a launchd agent.
3. Run `hermes gateway start`, then `hermes gateway status` to check it.
4. Message the bot. An unknown sender gets a one-time pairing code. Approve it with `hermes pairing approve telegram <CODE>`. Without an approval, the gateway denies the user.

To run Hermes on a second machine, start its gateway with the Webapp listener (`hermes webapp --host 0.0.0.0 --no-open`, port 9120) under systemd, launchd or Docker, then add its URL in Hermes Desktop. Desktop can keep several machines connected at once. The Desktop docs (read 10 December 2026) mark the older `hermes serve` process (port 9119) as deprecated. Keep remote backends behind Tailscale or a VPN.

## How do you update Hermes Agent?

In a source install, run `hermes update`. It moves to the latest release by default, and `hermes update --check` says whether a newer one exists. After an update, run `hermes gateway restart` once, so the running service picks up the new service file. Desktop and Store installs update through their own update control.

## Where does Hermes keep its state?

Everything lives under `~/.hermes`. That includes the config file (`config.yaml`), API keys, skills, memory files and the session database. A session started in the desktop app can be resumed in the terminal, because both read the same folder. For what each `config.yaml` key does, see the [Hermes Agent config.yaml reference](/articles/hermes-agent-config-reference/).

Hermes can also import from other agents. During `hermes setup` it looks for `~/.openclaw`, `~/.claude`, `~/.codex` and `~/.cursor`. It can copy settings, memories and skills, and it shows a preview first. For OpenClaw, it can also copy API keys, but only when you ask.

## How does Hermes Agent memory work?

Hermes has two layers of built-in memory and one optional external layer.

| Layer | Stored as | Size limit | How it is used |
|---|---|---|---|
| Agent notes | `~/.hermes/memories/MEMORY.md` | 2,200 characters (about 800 tokens) | Loaded into the system prompt at the start of each session |
| User profile | `~/.hermes/memories/USER.md` | 1,375 characters (about 500 tokens) | Same, for your preferences |
| Past sessions | `~/.hermes/state.db`, full-text search (FTS5) | No fixed limit | The agent searches it with `session_search` when it needs history |
| External provider | Plugin such as Hindsight | Set by the provider | Recalled before or during each turn |

The character limits are real. When a write would go over the limit, the memory tool returns an error and the agent has to shorten an entry first. Memory does not compact itself. Hermes writes these files automatically, and the agent curates them as it works.

The files load into the system prompt once, at the start of a session. A save made during a session is on disk at once, but it reaches the prompt only in the next session. The memory docs (5 December 2026) call this a frozen snapshot, kept so the model's prompt cache stays valid. With `memory.write_approval: true`, saves from outside the interactive CLI wait for `/memory approve all`.

The docs also warn about one setup mistake: do not point two agent processes at the same Hermes home folder. Their memory writes will mix. Give a second agent its own profile, or use an external memory provider.

For the details of the built-in files and how to tune them, see [Hermes Agent memory](/articles/hermes-agent-memory/).

## How do you add Hindsight to Hermes Agent?

Hindsight is a separate memory system. Hermes has a plugin for it, and the plugin is in Hermes's plugin catalog.

1. Install it: `hermes plugins install hindsight`. Hermes removed its bundled copy on 23 September 2026, so install it from the catalog by name; the catalog plugin reads the same config and your memories stay in the bank (Hindsight's Hermes doc, read 21 October 2026). Update Hermes first (v0.23.1 or later; the latest is v1.0.2, 11 December 2026). On v0.23.0 and older, the plugin catalog was too large for the client's 2 MiB cap, so the install could fall back to an older pinned copy of a plugin added after your last update. v0.23.1 raised that cap to 16 MiB.
2. Choose a mode in `~/.hermes/hindsight/config.json`:
   - `cloud` (the default) uses a Hindsight cloud account.
   - `local_embedded` runs a local daemon with its own Postgres. It needs an LLM key and stops after 5 minutes idle.
   - `local_external` connects to a Hindsight server you run yourself.
3. Pick a `memory_mode`: `hybrid` (the default) adds memory context automatically and gives the agent tools; `context` only adds context; `tools` only gives the tools.
4. The agent gets three tools: `hindsight_retain` (save), `hindsight_recall` (search) and `hindsight_reflect` (a synthesized answer from memory).
5. To give each project or profile its own memory bank, set `bank_id_template`, for example with `{profile}` or `{project}`. The plugin picks the bank in this order: a per-chat `bank_id` in the `chats` settings, then a `.hindsight/config.toml` in a trusted repository, then `bank_id_template`, then `HINDSIGHT_BANK_ID` or `bank_id`. Hindsight's Hermes doc (read 7 December 2026) lists these; reads of more than one bank are merged, but reflect uses the main bank only.
6. Update the plugin later with `hermes plugins update hindsight`. Running the install command again does not update it.

**Put Hindsight settings in its own file.** Hindsight reads `~/.hermes/hindsight/config.json` (and `HINDSIGHT_*` variables in `.env`). It does not read a `memory.hindsight` section in `config.yaml`, so a key written there is ignored. The Hermes provider docs say this, read 6 December 2026.

**Where Hindsight fits:** the built-in memory is small and always loaded, so it suits a few key facts. Hindsight keeps a larger store that the agent searches on demand, which suits long histories across many projects. Its server is MIT-licensed and can run on your own machine (`local_external` or `local_embedded` mode), so the memory does not have to leave your hardware. Its own docs and README list the full server as open source. The plugin's `recall_max_tokens` default is 4,096 tokens, so each recall adds prompt cost. Set a lower limit if you care about token use.

**What Hindsight wins on (its own benchmark runs, Vectorize-run, not independent):** `hindsight_reflect` reads the stored memories and returns one reasoned answer, not a list of matches. On BEAM, a long-history test, Hindsight reports 73.9 at 1M tokens and 64.1 at 10M. Mem0's comparison page shows Mem0 at 64.1 at 1M tokens and 48.6 at 10M, so the 10M gap is 15.5 points in Hindsight's favour on that page.

**A test with Hermes as the agent (DolphinBench, arXiv 2609.24971, Table 2; Mem0's team ran it, so it is not independent).** Task completion over 600 tasks, Hermes with GPT-5.6-Luna:

| Memory | Accuracy | Total cost | Median latency |
|---|---|---|---|
| Mem0 | 70.67% | $96.21 | 37.69 s |
| Hindsight | 69.50% | $84.65 | 55.31 s |
| Hermes built-in memory | 65.67% | $61.48 | 44.35 s |

In this test Hindsight beats Hermes's built-in memory on accuracy (69.50% against 65.67%) and costs less than Mem0 ($84.65 against $96.21). The limits: the built-in memory was cheaper ($61.48) and faster (44.35 s median), Hindsight was the slowest of the three (55.31 s), and Mem0 leads on accuracy. With MiniMax M3 instead, Hindsight scored 41.00% against Mem0's 47.83% and the built-in memory's 26.50%. Hindsight's team disputes the 69.50% figure in its 7 December 2026 post, "The bitter lesson of the bitter lesson for agent memory". The post says the number is wrong because, it says, Mem0's setup let no recall reach the agent. Its own DolphinBench run with Claude Haiku 5.5 is 71.3%. That is a different model, so the table above is not a like-for-like rerun.

**Limits to know:**
- Plugin 2.0.0 (26 November 2026) changed some defaults: cron runs no longer recall memory automatically, kanban workers no longer write to memory, and cloud mode needs an API key.
- In the v1.2.0 plugin release notes, retries for failed saves live only in memory. If the Hindsight server is down and Hermes crashes, those saves are lost.
- Kanban workers and sub-agents created by `delegate_task` are not saved to memory, per the same release notes.
- Hindsight does not replace the built-in files. Both run side by side.
- More context per retrieval: by Mem0's measurement, Hindsight returns 23.9K tokens on LongMemEval, against 6.7K for Mem0 on the same test (3.6 times more). On BEAM 1M it is 43.6K. Lower `recall_max_tokens` if that is too much for your prompt. Hermes's own memory docs (read 12 December 2026) say an external provider returns its full prefetched context by default, up to a ceiling of 10 times `hooks.output_spill.max_chars` (at least 100,000 characters), and tell you to prefer the provider's own recall budget when it has one.
- What the provider sees (Hermes's memory providers page, read 11 December 2026, applies to every provider): each turn, tool output included, goes to the provider. Secrets with a known shape are masked first, even with `security.redact_secrets: false`. A password with no known shape is not caught. Hindsight can keep the store on your own machine (`local_external` or `local_embedded`). Its fact extraction still calls an LLM, though: `local_embedded` needs an LLM key, and a local model through Ollama is the way to keep that call local too.

For a full comparison of how Hermes and OpenClaw handle memory, see [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/). New to OpenClaw? Start with the [OpenClaw guide](/articles/openclaw-guide/). For the plugin, see [Hermes Agent plugins](/articles/hermes-agent-plugins/).

## How do skills and MCP fit in?

Skills are reusable instructions that Hermes can write after a complex task and improve during later use. Skills follow the open [agentskills.io](https://agentskills.io) standard. You can browse them with `/skills` and run one with `/<skill-name>`. See [Hermes Agent skills](/articles/hermes-agent-skills/).

Hermes also connects to MCP servers, which add tools from outside the agent. The MCP setup is in the official docs under MCP Integration. Cron jobs are set up the same way: they run a task on a schedule and send the result to a chat platform.

For Hermes Agent's stars next to eight other open-source personal agents, see [open-source personal AI agent statistics](/articles/personal-ai-agent-statistics/).

## What to check first

1. Run `hermes setup` and confirm the model works with one short question.
2. Turn on only the tools you need with `hermes tools`. Fewer tools means a shorter prompt.
3. Keep the built-in memory on. Add Hindsight only when you need a store the agent can search across many sessions.
4. Look at `~/.hermes/memories/MEMORY.md` now and then. It is plain text, so you can fix a wrong entry by hand. If the agent says "saved", check the file too: the memory docs (read 7 December 2026) say that small local models, roughly under 30B parameters, often confirm a save without calling the memory tool.
5. Recheck the plugin after each Hermes release, since the plugin and the agent change together.

FAQ, for quick reference:

- **How do I install Hermes Agent?** Run the install script for your system, then `hermes setup`.
- **Where is its memory?** In `~/.hermes/memories/`, with past sessions in `~/.hermes/state.db`.
- **Does it work with Hindsight?** Yes, through the Hindsight plugin. It needs a Hindsight cloud account or your own server.
- **What is the latest Hermes Agent version?** v1.0.2, published on GitHub on 11 December 2026 (08:05 UTC). It ships desktop builds; the one memory-adjacent change is that `hermes import` restores files a memory provider keeps outside the profile. v1.0.1 (11 December, 00:41 UTC) and v1.0.0 (8 December 2026) came before it.

**See also:** [hermes memory providers](/articles/hermes-memory-provider-statistics/) for which external memory providers people use with Hermes Agent, with stars, downloads and DolphinBench results.


## FAQ

### What is Hermes Agent?

Hermes Agent is an open-source (MIT) agent from Nous Research that you run on your own machine or a cheap server. You talk to it in the terminal or through Telegram, Discord, Slack, WhatsApp, Signal or CLI, and you switch models with hermes model. Its README, read 7 December 2026, describes an agent that creates skills from experience and searches its past conversations.

### How do I install Hermes Agent?

On Linux, macOS or WSL2, run curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash. On native Windows, run `irm https://hermes-agent.nousresearch.com/install.ps1 | iex` in PowerShell (same as `iex (irm ...)`). Then run hermes setup for the full setup wizard, or hermes model to pick a provider. The README uses the nousresearch.com addresses; the installation docs, read 9 December 2026, use hermesagent.com. Both returned the installer on 9 December.

### Which Windows install should I use for Hermes Agent?

On Windows 11 22H2 or later, the Windows Desktop Bundle (Microsoft Store or an appinstaller MSIX package) is an option. On Windows 10, or Windows 11 before 22H2, use the install.ps1 source script or WSL2. The script puts files under %LOCALAPPDATA%\hermes, and it takes -HermesHome and -InstallDir if you want other paths. Source: Hermes Agent installation docs, read 6 December 2026.

### Where does Hermes Agent store its memory?

Built-in memory is two plain text files, MEMORY.md (agent notes, about 2,200 characters) and USER.md (your profile, about 1,375 characters), under ~/.hermes/memories/. Every CLI and messaging session is also stored in ~/.hermes/state.db with full-text search.

### What is the latest Hermes Agent version?

v1.0.2, published 11 December 2026 at 08:05 UTC. It ships desktop builds and carries v1.0.1 (11 December, 00:41 UTC, a patch) and v1.0.0 (8 December, "The Olympus Release"), which moved the ByteRover and RetainDB memory providers out of core into Hermes Labs plugins. v1.0.2's notes name one memory-adjacent change: hermes import restores files a memory provider keeps outside the profile. Checked on the GitHub releases page on 11 December 2026; the canary builds are test builds, not releases.

### Does Hermes Agent work with Hindsight?

Yes. Hermes has a Hindsight plugin, installed with hermes plugins install hindsight. It adds hindsight_retain, hindsight_recall and hindsight_reflect tools and can save and recall memories automatically. It runs in one of three modes: Hindsight Cloud (the default, needs an API key), a local daemon with embedded Postgres (local_embedded, needs an LLM key, stops after 5 minutes idle), or a Hindsight server you run (local_external). Source: Hindsight's Hermes integration doc (hindsight-docs/docs-integrations/hermes.md), read 8 December 2026.

### How do Hermes Agent plugins work?

Hermes has four plugin kinds: general plugins (tools, hooks, slash commands), memory providers (one active at a time), context engines (one active at a time) and model providers. A user plugin lives in ~/.hermes/plugins/ or comes from hermes plugins install. Third-party code stays off until its name is in plugins.enabled in ~/.hermes/config.yaml, or you run hermes plugins enable <name>. Source: the Hermes plugin docs, read 7 December 2026.

### Is there a memory.md plugin for Hermes Agent?

No plugin has that name. Hermes's built-in memory is the file ~/.hermes/memories/MEMORY.md, which the agent writes itself, plus USER.md. The plugins folder in the Hermes repo at v1.0.0 has no memory.md plugin (checked on GitHub, 8 December 2026). For an external store, install a memory provider by name, for example hermes plugins install hindsight. Your built-in files stay in place when you do.

### Is there an agent-questions or Unity plugin for Hermes Agent?

Not in the plugins folder of the Hermes repo. We read that folder on its main branch on 10 December 2026 through the GitHub contents API, and it has no agent-questions or Unity plugin. hermes plugins install reads a plugin catalog that can list more than that folder, and we did not open the catalog, so this does not prove that no such plugin exists. Check the name with hermes plugins install <name> before you rely on one.

### How do I connect Hermes Agent to Telegram or Discord?

Run hermes gateway setup, then hermes gateway install (a user service on Linux, a launchd agent on macOS) and hermes gateway start. Unknown senders get a one-time pairing code, and you approve one with hermes pairing approve telegram <CODE>. Checked on the Hermes messaging docs, 5 December 2026.

### Do Telegram and the terminal share one Hermes Agent session?

Not as one shared chat. Each chat on a messaging platform has its own session store, and each terminal session is saved too. Hermes's sessions docs (read 10 December 2026) say every conversation, from the CLI or any platform (Telegram, Discord, Slack, WhatsApp, Signal, Matrix, Teams), is stored as a session with its full history. To pick one up again, use /resume to list sessions, /resume <name or number> to open one, or /resume search <query> to find one. We found no doc that says the terminal and Telegram share one live session, so do not plan on that.

### How do I update Hermes Agent?

In a source install, run hermes update. To follow the main branch instead of releases, use hermes update --set-channel main. After an update, run hermes gateway restart once so the running gateway picks up the new service file. Desktop and Store installs update through their own update control. Checked on the Hermes updating docs, 5 December 2026.

### Why did Hermes Agent forget what I just told it?

Its built-in memory is a frozen snapshot. A save is written to disk at once, but it appears in the system prompt only in a new session. If memory.write_approval is on, saves wait until you run /memory approve all. Checked on the Hermes memory docs, 5 December 2026.

### What does hermes setup ask first, and how do I change the model later?

hermes setup asks one question first: How do you want to power Hermes? The choices are Free, start now (no account or API key, shown only when available), Sign in to Nous Portal (OAuth, 300+ models plus the Tool Gateway tools), Use my own API key or subscription (the hermes model picker), Full Setup (every option) and Blank Slate. Blank Slate turns off memory capture, along with web, browser and code tools, so pick another choice if you want memory. Change the model later with hermes model, and add the messaging gateway later with hermes setup gateway. Checked on the Hermes quickstart, 8 December 2026.

### Does Hermes Agent have a memory_notifications setting?

Yes. The Hermes memory docs, read 9 December 2026, set display.memory_notifications to off (no chat line; the review still writes), on (the default, which shows a short 💾 Memory updated line in chat) or verbose (which adds a preview of the change). The example memory section has nudge_interval, which reminds the agent to consider saving memory every N user turns (the example sets 10; 0 turns it off). Its display section has suppress_warning_notifications, which hides automatic warnings such as compression and retry notices.

### How do I run Hermes Agent on a second computer or set up a remote gateway?

Run the Hermes gateway on each machine with its Webapp listener turned on: hermes webapp --host 0.0.0.0 --no-open (default port 9120). Keep it running under systemd, launchd or Docker (hermes gateway install), then add its URL, such as http://<backend-host>:9120, in Hermes Desktop, which can keep connections to several machines open at once. The Desktop docs (hermesagent.com/docs/user-guide/desktop, read 10 December 2026) call a separate hermes serve process (port 9119) deprecated. Put a remote backend behind Tailscale or a VPN, not the open internet. The v0.23.0 release notes say one gateway owns each profile's sessions, so the CLI, Desktop, bots and cron attach to it instead of each running its own agent.

### What does Hermes Agent include?

Per the Hermes docs (hermesagent.com/docs, read 10 December 2026): persistent memory that grows across sessions; skills, which the agent creates and reuses as procedures; a gateway that connects one background process to Telegram, Discord, Slack, WhatsApp, Teams and more; built-in cron scheduling with delivery to any platform; and plugins and hooks for custom tools and integrations. Hindsight is one of the memory plugins.

### What did Hermes v0.23.1 change for plugin installs?

It raised the plugin catalog size limit from 2 MiB to 16 MiB (PR #151860), so hermes plugins install reads the live catalog again. Before that, installs silently fell back to a pinned copy that was missing plugins added since your last update. Source: the v0.23.1 release notes on GitHub, published 10 November 2026, read 6 December 2026.

### What is ollama launch hermes?

It is Ollama's one-command setup for Hermes Agent. Run ollama launch hermes: if Hermes is not installed, Ollama offers to install it; then it points Hermes at Ollama's endpoint, http://127.0.0.1:11434/v1, sets your model as the main one, can connect a messaging app, and starts the chat. Ollama's Hermes page (docs.ollama.com/integrations/hermes, read 11 December 2026) also gives the manual route: install Hermes with its install.sh, let its setup wizard run, and set the API base URL to Ollama's OpenAI-compatible endpoint, with no API key. That page says to leave the context length blank so it auto-detects. It does not say what size that gives on a given card, so check ollama ps after the first run.

### Can Hermes Agent run on a local model with Ollama or LM Studio?

Yes. The Hermes inference providers docs (hermesagent.com/docs/integrations/providers, read 11 December 2026) list LM Studio as a provider in hermes model (provider lmstudio, with an optional LM_API_KEY). For Ollama, choose Custom Endpoint in hermes model and enter the base URL http://localhost:11434/v1 with no key. Ollama Cloud is a separate provider (OLLAMA_API_KEY) for models too big for your machine. The same docs warn that small local models can fail with an empty-stream error when the full default toolset and system prompt go past a 32k context window on llama.cpp-family servers. Their fix: restrict the toolset (for example -t file,web) or load the model with a larger context.

