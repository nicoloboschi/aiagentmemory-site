# claude-mem: What It Is, Install, Cost and Limits

> claude-mem, a Claude Code memory plugin (Apache-2.0, 122,664 GitHub stars on 12 Dec 2026): what it stores, install, cost and limits.

Source: https://aiagentmemory.org/articles/claude-mem/ · Updated 2026-12-12 · aiagentmemory.org


**claude-mem (also written claude mem) is a free, Apache 2.0 plugin that gives Claude Code, and some other coding agents, a memory of their past sessions.** Install it with `npx claude-mem install`. The code costs nothing. The compression step calls a model on your sessions, and the installer's hosted observer starts with a 30-day trial. As of 12 December 2026 the latest release is **v17.3.7** (published 22:59 UTC on 11 December, per the GitHub API) and the repo has **122,664 stars** (GitHub API, 12 December 2026, about 13:50 UTC).

Lifecycle hooks capture what the agent does, an LLM compresses that into observations and summaries, a local worker stores them in SQLite, and the next session starts with the relevant parts already in context. The repo was created on 31 August 2025 by Alex Newman ([@thedotmack](https://github.com/thedotmack)). Every fact below comes from the [claude-mem README](https://github.com/thedotmack/claude-mem) and [docs.claude-mem.ai](https://docs.claude-mem.ai/), checked on 17 October 2026 (the install and trial wording re-read on 8 November, and the search, viewer and release lines re-read on 5 December 2026, and the trial, release and issue lines on 7 December 2026, and the stars, latest release and Claude Code memory docs on 8 December 2026; the install commands, the npm-only warning and the agent list on 11 December 2026); the release changes through v15.12.0 come from the [release notes](https://github.com/thedotmack/claude-mem/releases), checked on 8 November 2026, and v15.17 to v17.2.6 from the same page on 5 and 7 December. For Claude Code's own built-in memory, which is a separate thing, see [Claude Code memory](/articles/claude-code-memory/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## The numbers, checked 12 December 2026

| Fact | Value | Where it comes from |
|---|---|---|
| Stars | 122,664 (12 Dec 2026, about 13:50 UTC) | GitHub API, `thedotmack/claude-mem` |
| License | Apache-2.0 | GitHub API and README |
| Latest release | v17.3.7, published 11 Dec 2026 (22:59 UTC) | GitHub API, latest release (read 12 Dec 2026) |
| Agents it works with | 15 by the README's count, including Claude Code, Codex, Cursor and OpenCode | README |
| Requirements | Node.js 20.19+ or 22.12+; Bun and uv, installed if missing; SQLite 3 | README, System Requirements |
| Where memory lives | `~/.claude-mem` on your machine; cloud sync is opt-in | README |
| RAM or disk use | Not published in the README or the docs we read | README, docs.claude-mem.ai |
| Cloud Sync price | $12 a month with 30 days free and no card; $99 a year with no trial | cmem.ai/pricing, read 12 Dec 2026, unchanged (the 16.1.1 release notes gave the same $12 and $99) |

## What is claude-mem?

**claude-mem is a persistent memory layer for coding agents, built first for Claude Code. It hooks into the agent's session lifecycle, turns tool use into compressed observations, keeps them in a local SQLite database with hybrid vector and keyword search, and primes each new session with what matters. Nothing is written by hand; capture is automatic.**

The README's own summary: a second agent "takes notes while it works," and the next session starts with "a short index of what matters, and pulls in the details only when it needs them."

That is a different design from an instruction file. CLAUDE.md holds rules you write. claude-mem holds a searchable record of what happened, which you never write and mostly never read.

## How claude-mem works

The README lists six components:

1. **Lifecycle hooks.** SessionStart, UserPromptSubmit, PreToolUse, PostToolUse, Stop and SessionEnd. Each is a single command, `claude-mem hook claude-code <event>`, run through a small launcher the installer puts on your PATH. No shell scripting, so it works on Windows without Git Bash.
2. **Smart install.** A cached dependency checker that also runs on `claude --init` and `--maintenance`, plus `npx claude-mem install` and `npx claude-mem repair`.
3. **Worker service.** A local HTTP API with a web viewer, managed by Bun. It prints its URL on startup.
4. **SQLite database.** Sessions, observations and summaries, with FTS5 full-text search.
5. **mem-search skill.** Natural language queries over the history, using progressive disclosure so a search doesn't dump everything into context.
6. **Chroma vector database.** Semantic search combined with keyword search for retrieval.

Memory writes go through the worker, not the agent's own turn, so capture does not eat your context window. The [architecture overview](https://docs.claude-mem.ai/architecture/overview) documents the data flow in full.

## How to install claude-mem

claude-mem (also searched as claude mem with Claude Code) is a Claude Code plugin first. Two install paths. From inside a session, use the plugin marketplace:

```bash
/plugin marketplace add thedotmack/claude-mem
/plugin install claude-mem
```

Or from a terminal:

```bash
npx claude-mem install
```

Restart the agent afterwards. One thing to get right: `npm install -g claude-mem` installs the **SDK and library only**. It does not register the hooks or set up the worker, so the plugin will not actually run. Use `npx claude-mem install` or the `/plugin` commands.

For other agents, pass `--ide`:

| Agent | Command | Notes |
|---|---|---|
| OpenCode | `npx claude-mem install --ide opencode` | Needs OpenCode 1.3.4+, including OpenCode 2 |
| T3 Code (Codex and Claude Code providers) | `npx claude-mem install --ide t3code` | Discovers enabled providers, supports T3-managed Codex |
| [Grok Bot memory](/articles/grok-bot-memory/) | `npx claude-mem install --ide grok-bot` | No host hooks, so it watches the chat log files. The default observer is the hosted CMEM Pro; a local observer is opt-in with `--provider host` (README, read 9 December 2026) |
| Antigravity CLI | `npx claude-mem install --ide antigravity` | |
| OMP (Oh My Pi) | `npx claude-mem install --ide omp` | |
| Pi | `npx claude-mem install --ide pi` | Worker runtime |
| DeepSeek Harness | `npx claude-mem install --ide dsh --dsh-profile tui` | Worker runtime |
| OpenClaw gateway | `curl -fsSL https://install.cmem.ai/openclaw.sh \| bash` | Handles deps, provider config, worker startup |

Settings live in `~/.claude-mem/settings.json`, created with defaults on first run: model, worker port, data directory, log level and context injection. `CLAUDE_MEM_MODE` picks a workflow mode and the language of generated observations (`code`, `code--zh`, `code--ja`, following `code--<ISO 639-1>`). By default a session only sees observations from the current agent; set `CLAUDE_MEM_SESSION_START_INCLUDE_ALL_SOURCES` to `"true"` to pool them across harnesses. Since 15.10.0, `CLAUDE_MEM_OBSERVER_ENABLED=false` stops new observation and summary model calls while keeping existing memories, search and session-start context, and `CLAUDE_MEM_PROVIDER_BY_SOURCE` picks the observer model per agent (for example Codex sessions on Codex, Claude Code sessions on Claude).

Requirements (README, checked 6 December 2026): Node.js 20.19 or later in the 20.x line, or 22.12 or later; Bun and uv (both auto-installed if missing); SQLite 3 (bundled). `npx claude-mem doctor` checks them.

## Searching your history without burning context

claude-mem exposes its memory to the agent through a `mem-search` skill that works in three steps (index, timeline, details), because fetching whole observations is expensive:

1. **`search`** returns a compact index with IDs, roughly 50 to 100 tokens per result, filterable by type, date and project.
2. **`timeline`** shows what was happening chronologically around an interesting result.
3. **`get_observations`** fetches full detail, roughly 500 to 1,000 tokens per result, only for the IDs you picked.

The README says an index row is about a tenth the size of a full record (roughly 50 to 100 tokens against 500 to 1,000), and it adds that this ratio is **not a measured recall or end-to-end saving**. Since v15.0.0 this "Smart" three-step flow is the default, and the agent is told to reason about relevance between steps. The old guided one-call `mem_search` and `flash_search` were removed; the fast replacement is `dumb_search`, which only matches titles and is described in its own tool text as "Fast, but shallow." In practice the agent searches an index, decides what is relevant, then pulls two or three full records. The [search tools guide](https://docs.claude-mem.ai/usage/search-tools) has worked examples.

## What claude-mem costs

The code is free. The compression is not, because it calls a model on your sessions.

`npx claude-mem install` sets everything up and then asks you to sign in with an email magic link; no card is needed to sign in. Choosing the hosted **claude-mem observer** starts its **30-day free trial** on a checkout page that asks for a payment method (README, read 9 December 2026), and the installer then saves your memory key. After sign-in you pick a provider: the claude-mem observer, your own OpenRouter or Gemini key, or your Anthropic plan. The README says that when the trial ends, memory falls back to your Anthropic plan unless you subscribe. It also says the observer runs memory off your plan's usage, which it puts at up to 100% more usage; that is the vendor's claim, and we did not measure it.

To avoid the account step entirely, pass an explicit `--provider` flag, set `CLAUDE_MEM_ONLINE_OPTIN=false`, or run the installer in CI or a non-interactive shell.

Storage is local by default. Optional [cloud sync](https://docs.claude-mem.ai/cloud-sync) backs memories up to cmem.ai, with the worker syncing on write rather than through a daemon. **TeamBrain** adds an optional shared workspace with team work lists, member attribution and linked findings, where each person chooses what to share. For privacy, `<private>` tags keep content out of storage.

Prices on cmem.ai/pricing (read 12 December 2026, unchanged from 10 December; Heavy and Max hosted-token prices re-read too): Cloud Sync is $12 a month with 30 days free and no card to start, or $99 a year with no trial (the trial belongs to the monthly offer). Hosted tokens are a separate subscription, paid from day one with no trial: Pro $30 a month with a $30 monthly generation allowance, Heavy $70 with $49, and Max $100 with $70.

One oddity worth knowing: the README ends by noting that **CMEM**, a token created by a third party, is "officially embraced" by the author. The plugin does not require it, but it explains some of the project's promotion.

## What changed in claude-mem 14 and 15 (17 October to 7 November 2026)

claude-mem ships several releases a week (24 tagged releases in these three weeks). The memory-relevant changes since this page was first written, from the [release notes](https://github.com/thedotmack/claude-mem/releases):

| Version (date) | Change | What it means for memory |
|---|---|---|
| 14.0.0 (17 Oct) | **My Work** becomes the start page: one card per request you gave your agents, with status and summaries. **TeamBrain** goes self-serve at $50 per seat per month (release notes, 17 Oct; cmem.ai now shows the seat price only in team setup) | The memory is now also a task tracker. TeamBrain is the paid way to share it |
| 15.0.0 (20 Oct) | **Smart search is the default** (`search` → `timeline` → `get_observations`); `dumb_search` replaces the old one-call lookups | Recall costs a few steps but is meant to be more accurate. Refresh MCP connections after upgrading |
| 15.1.0 (25 Oct) | New React My Work viewer at `localhost:37777`; old viewer kept at `/viewer`. Per-prompt semantic injection in server mode | Server installs inject relevant memory on each prompt, not only at session start |
| 15.2.0 (25 Oct) | Browser setup flow on fresh installs: scans 30 days of local agent history and **uploads the filtered prompts to CMEM Cloud** for goal and rule extraction | A real privacy step. Excluded projects, agent-written prompts and private-tagged text are removed and redaction runs first |
| 15.3.0 (26 Oct) | Copies of files the agent made go to `~/.claude-mem/deliverables/`; opt-in local DB backups (`npx claude-mem backup`, `restore`); opt-in Notion export; Codex subagents get the memory timeline | First built-in backup of the SQLite store (off by default: `CLAUDE_MEM_BACKUP_ENABLED=true`) |
| 15.4.0 (28 Oct) | Focus areas in My Work; with CMEM Pro or your own OpenRouter key, the Jev model files new conversations under open requests (joins at a score of 0.8+, asks between 0.5 and 0.8) | Grouping of past work, not recall. Without Jev it works as before |
| 15.7.0 (30 Oct) | Fixes a My Work refresh bug that ran hidden `codex exec --ephemeral` jobs on the owner's ChatGPT account even with `CLAUDE_MEM_PROVIDER=claude` (about 230 runs in four days, issue #5189). Note-taker defaults to Claude Code's `haiku` alias instead of a pinned Haiku 4.5 ID. Named environments inside a parent git repo declare inheritance explicitly, so parent memory no longer leaks into them. Image-aware observations arrive, off by default. Worker logs pruned after 30 days | Check which account paid for your refreshes before this version. Project memory scoping gets stricter |
| 15.8.3 (2 Nov) | **Privacy fix**: the browser setup no longer uploads your prompts to cmem.ai without asking. The scan now reads local history, stops, and shows a consent panel listing each detected tool and its prompt count; only ticked tools are uploaded, and "Keep everything local" sends nothing. Prompts uploaded by 15.2.0 to 15.8.2 are not removed | The 15.2.0 upload described above is now opt-in. If you ran a fresh install between 25 October and 2 November, assume 30 days of prompts were sent |
| 15.9.0 (2 Nov) | Devin CLI and Desktop installer; `CLAUDE_MEM_WORKER_URL` for a remote worker (must be https off your machine); switching observer providers mid-session no longer duplicates observations; more secret types redacted before storage | Memory can run on another box. Fewer duplicate records |
| 15.10.0 (5 Nov) | `CLAUDE_MEM_OBSERVER_ENABLED=false` turns capture off while keeping search and context; `CLAUDE_MEM_PROVIDER_BY_SOURCE` picks the observer per agent; `CLAUDE_CODE_OAUTH_TOKEN` in `~/.claude-mem/.env` keeps capture running after the stored login expires; installers for Copilot CLI, Goose on Windows and Kimi; Devin context re-injected after compaction | First clean off switch. Capture no longer silently stops on an expired login |
| 15.10.1 to 15.11.1 (6 to 7 Nov) | Context reads survive missing SQLite WAL files; queued batches are kept on a 429; an over-budget condense reply is clamped instead of dropped; the Stop hook reads `last_assistant_message` instead of the transcript; installer screen telemetry (follows `DO_NOT_TRACK`, no prompts or paths) | Reliability of capture under rate limits. One more telemetry stream to opt out of |
| 15.12.0 (7 Nov) | **Screenshots and images the agent reads or makes are kept by default**, linked to that turn's observations and converted locally to WebP; they are not sent to a model (image inference stays off). A **Keep images** switch in the viewer's Settings stops new ones; kept images stay. cmem.ai stores up to 25 GiB of images per owner. `PreToolUse` memory lookups are scoped to the current platform, so one harness no longer gets another's observations. `CLAUDE_MEM_DATA_DIR` and `CLAUDE_MEM_WORKER_HOST` can no longer be changed through `POST /api/settings`. The README now says the observer trial goes through a checkout that asks for a payment method | A new kind of data lands on disk by default: screen captures. Turn Keep images off if your screens show secrets. The cross-harness context leak is closed |

The direction is clear: claude-mem is growing from a session log into a work tracker with a cloud tier, and the privacy defaults have moved twice in two weeks. The local core, hooks plus SQLite plus search, still works without an account.

## What changed in claude-mem 15.17 to 17.3.7 (11 November to 12 December 2026)

Releases after 7 November, from the [release notes](https://github.com/thedotmack/claude-mem/releases) (v17.2.4 only restored onboarding screens; the newest tags came out on 7, 8, 9, 10 and 11 December). Only the memory-relevant ones are listed.

| Version (date) | Change | What it means for memory |
|---|---|---|
| 17.3.7 (11 Dec, 22:59 UTC) | Fixes the My Work refresh, which could hang forever when gemini-cli was installed with an expired Google sign-in (#7112, #7117). A refresh now checks only the agents it may use, and the Gemini sign-in check never opens a browser | Nothing about what is stored or recalled. It concerns the My Work view and the Gemini check, not the memory store |
| 17.3.6 (11 Dec, 20:44 UTC) | Observer capture no longer fails with `Not logged in` before each OAuth refresh when `CLAUDE_MEM_OBSERVER_CLAUDE_CONFIG_DIR` is set (#7099). The worker no longer writes large amounts of SQLite temp files on big databases: the project-name lookup sorted every row on each call, and the reporter measured about 230 GB a day (#7091). Results are unchanged | If observations failed with `Not logged in` in the 15 minutes before a login expired, update. Capture on large databases stops spilling temp files |
| 17.3.5 (11 Dec, 00:43 UTC) | Windows: a launcher that was already in place before Smart App Control blocked it now also switches the hooks to Node, which is signed (#7068; follows 17.3.4). Restart Claude Code once when asked. With `CLAUDE_MEM_REDACT_ENABLED=true`, notes saved with `save_memory` are redacted before storage, so exports only see the cleaned copy (#7072). The maintainers say the Smart App Control path is not yet tested on a real machine with the block enforced | On Windows 11 with Smart App Control, hooks should stop failing after one restart. Ask on #7060 if it does not. Redaction stays off unless you turn it on |
| 17.3.4 (10 Dec, 23:26 UTC) | Windows 11 Smart App Control (or a WDAC policy) refused the unsigned hook launcher and every hook failed. Hooks now fall back to Node and ask for one restart. New `CLAUDE_MEM_LAUNCHER` setting (`auto`, `node`, `compiled`). A Claude quota or auth pause now follows the credential that hit it, so switching between a subscription and an API key resumes capture | If Windows Security shows a notice on each hook, update and restart once. Capture no longer stays paused after you change credentials |
| 17.3.3 (10 Dec, 20:10 UTC) | Long relevance-search prompts no longer freeze the worker: keyword reads for the search now run on a read-only thread with a timeout (#7021). My Work auto-refresh no longer blocks the worker on multi-GiB databases (#7012, #7050). Scheduled My Work refreshes pause after 3 failed runs in a row (#6993). The Claude observer gets its instructions as the system prompt (#7042): since 17.3.0, Claude Haiku had refused many end-of-session summaries | A long prompt no longer stalls every session's hooks, and failed background runs stop using up a Claude session limit. After upgrading, check that new observations are being saved |
| 17.3.2 (9 Dec, 19:32 UTC) | Shared My Work refreshes work again for multi-device Cloud Sync users: two devices that wrote different copy for the same record no longer block every later refresh (#6953). With `CLAUDE_MEM_DATA_DIR` set in `settings.json`, Pi and DSH capture stop getting 401 errors and work again (#6942). A full-history export no longer overwrites your archive with an empty file when the worker is older than the CLI (#6951). The v79 upgrade keeps the observation ID counter, so a deleted memory's ID is not reused (#6975) | Cloud Sync users with several devices, and anyone who moved the data directory, should update. Exports are safer |
| 17.3.1 (8 Dec, 18:41 UTC) | Observer behind a TLS-intercepting proxy works again: `NODE_EXTRA_CA_CERTS` now travels with the proxy settings (#6928), so every observer request through a corporate proxy had failed certificate checks and nothing was saved. Installs still pinned to the old Sonnet IDs (`claude-sonnet-4-5`, `claude-sonnet-4-6`) capture again: the API rejected both, and a settings migration moves them to the `sonnet` alias (#6936). `CLAUDE_MEM_HOOKS_MODULE_DISABLED=true` turns off the hooks module for Team and Enterprise accounts (#6932) | If capture stopped on an older install or behind a proxy, update, then check that new observations are being saved |
| 17.3.0 (8 Dec, 05:07 UTC) | Windows installer sign-in and checkout links open again (#6914); the notes say the bug had cut Windows sign-ins from 48% to 14% completed. The Settings page shows observer token usage and an estimated cost (#6821); observers can opt into paid Claude subscription usage (#6775); opt-in OpenRouter observation batching (#6810) | Windows installs complete again. You can see what the observer spends. The paid-subscription option is opt-in |
| 15.17.0 (11 Nov) | New `claude-mem/eve` export: a memory provider for eve, Vercel's agent framework. One search runs before every turn | A second way to plug the memory in, for eve agents |
| 15.18.4 (15 Nov) | Claude Code gets claude-mem's rules and tools from one path. Before, the same guidance came from up to three places | Fewer duplicate instructions in `CLAUDE.md` |
| 15.21.0 (17 Nov) | Code Mode starts with claude-mem enabled. Auto-clear stays off unless `CLAUDE_MEM_AUTO_CLEAR_ENABLED` is set to `true` | Auto-clear is opt-in |
| 16.1.1 (23 Nov) | Cloud Sync is $12 a month, or $99 upfront for the year, per the 16.1.1 notes. Later 16.1 releases changed the trial terms, so check the checkout page. Local setup stays free. The cloud-sync doc we read on 6 Dec names no price; cmem.ai/pricing lists it (read 10 Dec) | The paid tier is for syncing across devices |
| 17.1.3 (1 Dec) | `CLAUDE_MEM_SEARCH_MAX_DISTANCE` drops semantic matches above a set distance before they reach the per-prompt context. Exact keyword matches are always kept | Less unrelated memory in each prompt, if you set the cutoff |
| 17.2.2 (4 Dec) | Uninstall keeps a `CLAUDE_CODE_DISABLE_AUTO_MEMORY` value you set yourself. Screenshot uploads to the cloud pause when the server refuses the account (402, 403 or 409), instead of retrying about once an hour | Your own auto-memory setting survives an uninstall |
| 17.2.3 (4 Dec) | With `CLAUDE_MEM_DEDUP_ENABLED=true`, observations about opposite conditions (`retries > 0` and `retries < 0`) are no longer merged into one row. `CLAUDE_MEM_SKIP_BASH_PATTERNS` now also applies in the server runtime | Fewer wrongly merged notes; skip patterns work in both runtimes |
| 17.2.5 (7 Dec, 15:06 UTC) | A 30-day **Cloud Sync** trial that needs no card, started on its own. The notes say nothing about the observer trial, which the README (read 7 Dec) still describes with a checkout page that asks for a payment method | Two trials, two different terms. Read the checkout page for the one you pick |
| 17.2.6 (7 Dec, 19:10 UTC) | Observations were failing to save on databases created before the observation types grew (`security_alert`, `security_note`, `sensitive`); migration v79 fixes the table. Hooks read the local API token from the worker's own settings when `CLAUDE_MEM_DATA_DIR` is set in settings (before, every request got 401). Tunable fact granularity for Chroma indexing (#6819) | If you upgraded from 17.2.x before 7 Dec, check that new observations are being saved. The Chroma change is the one aimed at the memory-use report above |

Stars: 122,664 on 12 December 2026 (GitHub API, about 13:50 UTC; the release API gave v17.3.7, published 22:59 UTC on 11 December, as the latest). The star count above is the only pull this page uses; earlier pulls are in the git history. The table keeps only the memory-relevant changes. Licence re-read the same day: Apache-2.0.

## claude-mem vs built-in memory vs Hindsight

This is about memory for Claude Code. For the memory in Claude's chat apps, see [claude ai long-term memory](/articles/claude-ai-long-term-memory/). For the memory services you call from your own agent, see the [LLM memory comparison](/articles/llm-memory-comparison/).

| | CLAUDE.md + auto memory | claude-mem | [Hindsight](https://github.com/vectorize-io/hindsight) |
|---|---|---|---|
| What it is | Built into Claude Code | Plugin, Apache 2.0 | Memory server, MIT, full server included |
| What is stored | Instructions you write; short auto notes | Tool-use observations, AI-compressed session summaries | Facts, experiences, consolidated observations, mental models |
| Who writes it | You, plus Claude's own notes | Automatic, from hooks | Automatic, extracted and consolidated per write |
| Storage | Markdown files | Local SQLite + Chroma; optional cmem.ai sync | PostgreSQL with pgvector (embedded option), or Hindsight Cloud |
| Retrieval | Files load at session start | Context injection, then `search` / `timeline` / `get_observations` | Semantic, BM25 keyword, graph and temporal search in parallel, then rerank |
| Reasoning over memory | No | No | Yes, `reflect` returns a reasoned answer |
| Shared across machines | Only what you commit to git | Not by default; optional cloud sync, and TeamBrain, an optional shared workspace (seat price shown only in its team setup) | Yes, one server or Cloud serves many agents |
| Other agents | Claude Code only | Many, via `--ide` | 60+ integrations, including Claude Code, Codex, Cursor and Copilot; one Coding Agents package covers 22 CLI agents |
| Cost beyond the tool | None | Model calls for compression | LLM calls per write, more tokens per recall |

Sources: the [claude-mem README](https://github.com/thedotmack/claude-mem), the [Hindsight README](https://github.com/vectorize-io/hindsight).

### Where Hindsight fits

claude-mem keeps a compressed log of what happened. [Hindsight](/articles/ai-memory-hindsight/) tries to keep conclusions instead: each write extracts facts, times, entities and relationships, and related facts are merged into **observations**, evidence-backed beliefs with supporting quotes and a proof count that get refined as later sessions add evidence rather than overwritten. **Mental models** are standing answers kept current in the background, so reading one is a database read with no retrieval and no LLM call. `reflect` reasons across many memories to answer a question like "why did we drop the Redis cache?", which a log search cannot do.

That matters most as history grows. On the BEAM long-history benchmark, Hindsight reports 73.9 at 1M tokens and 64.1 at 10M, against 64.1 and 48.6 for Mem0's Platform. Those Mem0 figures are from [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight). Other vendors self-report higher scores under their own settings, so this is not a ranking. Every number in this space is vendor-run, including the "Agent Memory Benchmark" site, which Vectorize operates. Months of coding sessions on one repo are exactly this kind of history. For Claude Code specifically, the direct Hindsight option is its Coding Agents package: `npx @vectorize-io/hindsight-coding-agents install claude-code` captures sessions automatically, keeps one bank per repo, and since Coding Agents 0.9.0 (30 November 2026) brings memory back after a compaction. The same package covers 22 CLI agents. Its storage can be Hindsight Cloud, a server you run, or a local daemon. It also works with existing Claude and ChatGPT subscriptions without an API key, per its README. (Hindsight's own docs, read 12 November 2026, and its 0.9.0 release notes.)

Hindsight is also MIT with nothing held back: graph and temporal recall, consolidation, observations, mental models and `reflect` are all in the self-hosted server. It works with 25+ LLM providers, including local ones such as Ollama, LM Studio and llama.cpp (its README).

For coding-agent results, Hindsight's own benchmark (AMB's sdebench, run by Vectorize and Hindsight, so not independent) shows fewer corrections, not more solved tasks: with Claude Code (claude-sonnet-5) and the Coding Agents package, corrections per task fell from 0.85 to 0.36 and agent cost per task from $0.445 to $0.338. Every run solved 60 or 61 of 61 tasks with or without memory (re-computed from the benchmark's results API on 6 December 2026). There is no comparable published test for claude-mem, so the two cannot be ranked on those numbers.

Privacy is the other place the two differ. claude-mem's README says `<private>` blocks are kept out of automatic capture, search and Cloud Sync (explicit saves are kept as sent), and since 15.9.0 it redacts more secret types before storage. Hindsight's README describes Memory Defense: an opt-in setting per bank that scans each write against 45 secret and PII patterns, then redacts the match or blocks the item before storage. Hindsight's pricing page lists Memory Defense under Enterprise (hindsight.ai/pricing, read 11 December 2026), so check your plan before you count on it. The scan covers what Hindsight stores (each retain), not the files on your disk.

Its limits are real too. By default it returns more context per retrieval than Mem0. Mem0's own figures put Hindsight at 23.9K to 43.6K tokens against under 7K for Mem0, or 3.6x to 6.5x, so set `max_tokens` lower. Each write calls an LLM, which costs more than appending to a log. Its README says it "may be overkill" for simple n8n-style workflows, and it publishes no compliance certifications, where Mem0 lists SOC 2 Type 1 and HIPAA. A side-by-side is on [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## When claude-mem is the right choice, and when it isn't

Pick claude-mem if you work mostly on one machine, want zero configuration, and the question you keep asking is "what did I do last week on this repo". The hook capture is thorough, the install is one command per agent, and the search sends compact index rows first, so you pay for full records only when you open them.

Look further if any of these apply:

- **Several people or machines share the work.** Local SQLite is the default; sharing means cloud sync or TeamBrain, and the memory is still a per-person log.
- **You want the agent to reason over history, not search it.** Nothing in claude-mem consolidates conflicting records or answers "why" questions.
- **You rely on `<private>` tags to keep secrets out.** The README (read 8 December 2026) says `<private>` blocks are removed before automatic capture, search and Cloud Sync. For explicit saves on the local worker it says the text is kept as sent. Issue #6899 (opened 7 December 2026) is a user's report that a note saved with the `save_memory` tool or `POST /api/memory/save` kept its `<private>` block; v17.3.1 scopes the private-tags promise to automatic capture (#6909). Do not put secrets into explicit saves.
- **You cannot send code summaries to a model you don't control.** Check which provider the installer selected, and prefer your own key. From 15.2.0 to 15.8.2 the fresh-install setup uploaded 30 days of filtered prompts to CMEM Cloud without asking; since 15.8.3 it asks first and "Keep everything local" sends nothing.
- **You want no vendor account at all.** Possible, but you have to opt out explicitly.

Other options are compared in [open-source memory systems compared](/articles/open-source-memory-systems-compared/) and [the best AI memory framework](/articles/best-ai-memory-framework/). For how Cursor, Copilot and Codex handle this, see [AI coding agent memory](/articles/ai-coding-agent-memory/) and [Codex memory](/articles/codex-memory/).


## FAQ

### How do I install claude-mem?

Run npx claude-mem install in a terminal, then restart your agent. Inside Claude Code you can instead run /plugin marketplace add thedotmack/claude-mem and then /plugin install claude-mem. Do not rely on npm install -g claude-mem alone: that installs the library only, without the hooks or the worker. The installer then asks you to sign in with an email link; an explicit --provider flag or CLAUDE_MEM_ONLINE_OPTIN=false skips the sign-in. An agent installing it for you can run npx claude-mem install --setup browser, which opens the browser to choose agents, skills and model; --setup defer prepares the runtime only (README, read 8 December 2026). On Windows, v17.3.0 (8 December 2026) fixed sign-in links that did not open; its notes say they had cut installer sign-ins from 48% to 14% completed. v17.3.4 and v17.3.5 (10 and 11 December) fix hooks that Windows 11 Smart App Control blocked; they fall back to Node, and you restart Claude Code once.

### Is claude-mem a memory tool the agent calls?

Partly. Its hooks record each session and inject context at the start of the next one, with no call from the agent. When the agent needs something from the past, it calls the mem-search skill: a search for an index, then timeline, then get_observations for full records. You can also ask for it in plain words. The README (read 8 December 2026) describes the three steps.

### What are the alternatives to claude-mem?

For Claude Code, the built-in layers are CLAUDE.md (rules you write) and auto memory (notes Claude writes), both plain Markdown and free. For a memory that merges facts and keeps conclusions rather than a session log, Hindsight's Coding Agents package installs one memory setup into 22 CLI agents, including Claude Code, with one bank per repo. Hindsight is MIT, but each write calls an LLM, and it returns more context per retrieval by default. Its limits are in the table in this article.

### What is claude mem?

claude mem is the same plugin as claude-mem, written without the hyphen. It is a free, Apache 2.0 memory plugin for coding agents, built first for Claude Code. It records each session through hooks, has a model write short notes about it, and loads the relevant notes at the start of the next session. It is not Claude Code's own memory, which is CLAUDE.md and auto memory. Checked 10 December 2026 against the README and the v17.3.2 release (9 December).

### Is claude-mem related to ultracontext or elephant-goldfish-model?

We found no mention of either. A GitHub issue search of thedotmack/claude-mem for 'ultracontext' and for 'elephant-goldfish-model' returned no issues (10 December 2026), and neither term appears in the README we read. The memory-overhead question is answered in the RAM and disk FAQ above: issue #6818 reported about 2.8 GB for chroma-mcp on a long history, and v17.2.6 added tunable fact granularity for the Chroma index (#6819).

### What does claude-mem do?

It records what your coding agent did in each session through lifecycle hooks, compresses those records into observations and summaries with an LLM, stores them in a local SQLite database with a Chroma vector index, and injects relevant context back at the start of the next session. The agent can also search that history on demand with a mem-search skill.

### Is claude-mem free?

The code is Apache 2.0 and free to self-host, but the compression step costs model calls. Choosing the claude-mem observer in the installer starts a 30-day free trial on a checkout page that asks for a payment method. To skip sign-in, pass an explicit --provider flag or set CLAUDE_MEM_ONLINE_OPTIN=false. After sign-in you pick a provider: the claude-mem observer, your own OpenRouter or Gemini key, or your Anthropic plan. The README (read 9 December 2026) says that when the trial ends, memory falls back to your Anthropic plan unless you subscribe.

### What changed in claude-mem 15?

Version 15.0.0 (20 October 2026) made Smart search the default: the agent runs search, then timeline, then get_observations and judges relevance between steps; the old one-call lookup is now dumb_search. Later 15.x releases added a browser setup flow that scans 30 days of local agent history and uploads filtered prompts to CMEM Cloud for goal extraction (15.2.0, made opt-in with a consent panel in 15.8.3), copies of files agents make plus opt-in local database backups (15.3.0), focus areas in the My Work view (15.4.0), a capture off switch CLAUDE_MEM_OBSERVER_ENABLED and per-agent observer choice (15.10.0), a remote worker URL (15.9.0), and screenshots kept by default with a Keep images switch (15.12.0).

### Does claude-mem upload my prompts?

Capture and storage stay local by default. From 15.2.0 to 15.8.2 the fresh-install setup flow uploaded your filtered prompts from the last 30 days (gzip) to CMEM Cloud for hosted intent extraction without asking; 15.8.3 (2 November 2026) added a consent panel that lists each detected tool and its prompt count, uploads only ticked tools, and sends nothing if you pick Keep everything local. Prompts already uploaded by earlier versions are not removed. Excluded projects, agent-written prompts and private-tagged content are filtered out and redaction runs before any upload. Anonymous usage analytics are on by default; `npx claude-mem telemetry disable` turns them off (README, read 8 December 2026).

### How is claude-mem different from Claude Code's built-in memory?

Claude Code has two built-in layers, both plain Markdown. CLAUDE.md files are instructions you write, and auto memory is notes Claude writes itself from your corrections; auto memory loads the first 200 lines or 25KB of its MEMORY.md (Claude Code memory docs, read 8 December 2026). claude-mem is a separate plugin by a third party. Its hooks record each session's tool use, a model compresses it into observations, and a local SQLite store with a Chroma index serves the search.

### Does claude-mem only work with Claude Code?

No. The README says it works with 15 agents, including Claude Code, Codex, Cursor and OpenCode. It documents installers for OpenCode, Codex through T3 Code, Grok Bot, Antigravity CLI, OMP, Pi, DeepSeek Harness and OpenClaw gateways, alongside the Claude Code plugin. Claude Code is the primary target and gets the most complete hook coverage.

### How do I use claude-mem day to day?

You mostly don't. The hooks record and inject context on their own. To find something, ask the agent, and it uses the mem-search skill: a search for an index, a timeline around a hit, then full details for the IDs it picks. To look at the history yourself, open the worker URL printed when the worker starts (My Work), or /viewer for memory, sessions and settings (README, checked 5 December 2026). To pause new capture without losing old memories, set CLAUDE_MEM_OBSERVER_ENABLED to false (since 15.10.0).

### Which agents does claude-mem record, and which only search?

The README says Copilot CLI, Goose, Roo Code, Warp, Zed and Amp get memory search only, so their sessions do not add to the memory. Other supported agents record their sessions. To set up one agent directly, pass its name to --ide, for example npx claude-mem install --ide opencode. Claude-mem README, read 6 December 2026.

### How many tokens does claude-mem use?

The README gives sizes per search result: about 50 to 100 tokens for an index row and 500 to 1,000 for full details. It does not publish a total per session. The real cost is the compression step, where a model reads your session and writes observations, so the bill depends on your provider and how much you work. Since v17.3.0 (8 December 2026) the Settings page shows the observer's token usage and an estimated cost (release notes, #6821), so you can check it on your own sessions.

### Does claude-mem fill up my agent's context or slow it down?

Recording does not use the agent's own turn. The worker takes the hook events, so new notes do not enter the agent's context. Context comes back in two places: the start-of-session index, which obeys an observation count limit, and, in server mode, matches for each prompt (since 15.1.0). Two settings cut the noise: CLAUDE_MEM_SEARCH_MAX_DISTANCE drops weak semantic matches (since 17.1.3), and CLAUDE_MEM_SKIP_BASH_PATTERNS skips the commands you name. Measured effects on speed are not published.

### How much RAM and disk does claude-mem use?

The README does not publish a RAM or disk figure for the worker, the viewer or the Chroma index (read 7 December 2026). One user reported in issue #6818 (opened 6 December, closed 7 December) that the local chroma-mcp process held 2.4 to 3.0 GB on a history of about 120,000 observations, because every fact of every observation is stored as its own vector: about 834,000 vectors for about 120,000 observations. The issue title says about 2.8 GB (re-read 9 December 2026). The v17.2.6 release (7 December) adds tunable fact granularity for Chroma indexing (#6819). Your numbers depend on your history: check the size of ~/.claude-mem and the chroma-mcp process after a week of sessions. It runs a local Bun worker and stores everything under ~/.claude-mem. Cloud sync is opt-in, so nothing is uploaded unless you turn it on.

