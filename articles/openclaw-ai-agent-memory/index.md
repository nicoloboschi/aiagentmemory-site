# OpenClaw Memory: Files, Search and Embedding Models

> How OpenClaw memory works: MEMORY.md and daily notes, hybrid memory_search, embedding models, dreaming, and 8 memory plugins compared (OpenViking, Hindsight).

Source: https://aiagentmemory.org/articles/openclaw-ai-agent-memory/ · Updated 2026-12-12 · aiagentmemory.org


**OpenClaw memory** (checked 12 December 2026) is a folder of Markdown files the agent writes and reads. `MEMORY.md` holds durable facts and decisions, `USER.md` holds your preferences, and dated daily notes hold running context. The first two load at session start. Everything is indexed in SQLite, and the agent finds older notes with `memory_search`, a hybrid of vector and keyword search. The default embedding provider is OpenAI, and `memory.search.provider: "none"` turns embeddings off for keyword-only search.

[OpenClaw](https://github.com/openclaw/openclaw) is an open-source (MIT) personal AI assistant built by Peter Steinberger and contributors and now stewarded by the OpenClaw Foundation. It runs on your own machine and talks to you through WhatsApp, Telegram, Slack, Discord, iMessage and 20+ other channels. Facts on this page come from the official [memory docs](https://docs.openclaw.ai/concepts/memory) and [memory search docs](https://docs.openclaw.ai/concepts/memory-search), re-read on 12 December 2026 (the memory, memory-search and dreaming pages match the numbers below; the fallback default is not on those pages and rests on the config reference, read 8 December). The memory docs changed since October: dreaming can now merge and replace entries, and untrusted memory files are kept out of context. New to OpenClaw? Start with the [OpenClaw guide](/articles/openclaw-guide/) for install, onboarding and the Gateway.

## What is OpenClaw memory?

**OpenClaw memory is file-based. The model remembers only what is written to disk as Markdown in the agent workspace. A memory plugin (memory-core by default) indexes those files and gives the agent tools to search and read them, so knowledge survives restarts, compaction and new sessions.**

Because memory is plain text, you can open, edit, diff and back it up like any other file. That's the main difference from memory layers that keep facts inside a database. For the general pattern, see [AI agent memory explained](/articles/ai-agent-memory-explained/).

## The memory files

| File | What goes in it | When it loads |
|---|---|---|
| `MEMORY.md` | Curated long-term facts and decisions | At session start |
| `USER.md` (optional) | Stable preferences, style, relationships, active projects | At session start, with a smaller budget |
| `memory/YYYY-MM-DD.md` | Daily notes and running context | Today's and yesterday's on a bare `/new` or `/reset`; otherwise via search |
| `memory/YYYY-MM-DD-<slug>.md` | Slugged daily notes, such as from the session-memory hook | Same as daily notes |
| `DREAMS.md` (optional) | Dreaming summaries for human review | Not injected |

The workspace defaults to `~/.openclaw/workspace`. Memory files that OpenClaw records as untrusted, and remote files with no valid source identity, are left out of automatic context. The Gateway logs one warning per excluded file, and `openclaw doctor` lists each one. If `MEMORY.md` grows past the bootstrap budget, the file on disk stays whole but the injected copy is truncated. `/context list`, `/context detail` and `openclaw doctor` show sizes and truncation.

The docs add a useful rule for notes that affect actions: record when it's safe to act (approval needed, expiry, who said so), not just the fact. They also say plainly that memory "guides behavior but does not enforce policy." Hard limits belong in approval settings and sandboxing.

### Importing memory from other agents

The Control UI has **Settings → Import Memory**. It copies Markdown memory from Codex (`~/.codex/memories`), Claude Code (`~/.claude/projects/*/memory`) and Hermes (`MEMORY.md` and `USER.md`) into `memory/imports/`. Imports are searchable but aren't merged into `MEMORY.md`, and a backup is made first.

## How memory_search works

The default memory-core plugin gives the agent three tools:

- **`memory_search`**: semantic search over notes, optionally also session transcripts.
- **`memory_get`**: read a specific file or line range.
- **`intent`**: create, list or cancel event-triggered standing intents.

With an embedding provider configured, search is **hybrid**. A vector search (meaning) and a BM25 keyword search (exact tokens like IDs, env vars and code symbols) run in parallel, plus a filename search. If one path fails, the other runs alone.

The final score multiplies three things: hybrid relevance, a **recency decay** and an importance score set at write time. Decay has a 30-day half-life, so a note from last month counts half as much. `MEMORY.md`, `USER.md` and undated files never decay. A fixed MMR step (lambda 0.7) then removes near-duplicate snippets so results aren't five copies of one note. The memory-search docs (re-read 11 December 2026) give the 30-day half-life, an MMR lambda of `0.7`, and 200 candidates per retrieval leg by default, at most 400 unique candidates before MMR. The default source list is `["memory"]`, so transcripts stay out unless you add them.

Transcripts are opt-in: add `"sessions"` to `sources` and set `experimental.sessionMemory: true`. For more on how ranking by time works in memory systems, see [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

## Which embedding model OpenClaw uses

OpenAI is the default embedding provider. The memory-search docs (read 8 December 2026) say that when `memory.search.provider` is unset or `"auto"`, embeddings go to the OpenAI provider's endpoint. You change it with `memory.search.provider`:

| Provider | Config ID | API key | Default model or note |
|---|---|---|---|
| OpenAI | `openai` | Depends | API key or eligible Codex OAuth |
| Gemini | `gemini` | Yes | Default `gemini-embedding-001`; `gemini-embedding-2` also supported, and it embeds images and audio (memory config reference and memory-search docs, 8 Dec 2026) |
| Voyage | `voyage` | Yes | Default model not named in the memory docs (8 Dec 2026) |
| Mistral | `mistral` | Yes | Default model not named in the memory docs (8 Dec 2026) |
| DeepInfra | Not in the provider ID list | Yes | Named in the memory overview (read 11 Dec 2026). The memory-search provider list does not include it, so check the current docs for its ID |
| Bedrock | `bedrock` | No | AWS credential chain |
| GitHub Copilot | `github-copilot` | No | Copilot subscription |
| Local | `local` | No | Managed llama.cpp GGUF: OpenClaw installs a verified llama-server and downloads the embedding model |
| oMLX | `omlx` | Not stated | Listed in the memory docs' config example; the docs give no setup details |
| Ollama / LM Studio | `ollama` / `lmstudio` | No | Your local model |
| OpenAI-compatible | `openai-compatible` | Usually | Any `/v1/embeddings` endpoint |

Set `none` for keyword-only search, or `auto` to let OpenClaw pick and fall back to keywords if embeddings fail. For local embeddings with no API key, the docs say to configure the bundled llama.cpp provider and set `provider: "local"`. Choose llama.cpp once in interactive setup, and OpenClaw installs a verified `llama-server` and downloads the embedding GGUF.

How to pick: stay on the default if you already use OpenAI. Use **local** or **Ollama** if notes must never leave the machine. Use **Gemini** if you want images and audio indexed. Changing provider or model means rebuilding the index with `openclaw memory index --force`, because vectors from different models aren't comparable. Background on choosing models is in [embedding models for RAG](/articles/vector-database-for-llm-memory/#embedding-models-for-agent-memory).

## Memory settings and their defaults

The memory keys live under the top-level `memory` block in `openclaw.json`. The memory config reference and the memory-search docs list these defaults (re-read 9 to 11 December 2026):

| Key | Default | What it does |
|---|---|---|
| `memory.search.enabled` | `true` | Turns memory search on or off |
| `memory.search.provider` | `"openai"` | The embedding provider from the table above |
| `memory.search.fallback` | `"none"` | Provider to try if the main one fails |
| `memory.search.sources` | `["memory"]` | Add `"sessions"` to also search transcripts (also needs `experimental.sessionMemory: true`) |
| `memory.search.rememberAcrossConversations` | on for personal installs; off with configured DM isolation | Lets the agent use its other private chats. Groups and channels are never used as sources |
| `plugins.entries.memory-core.config.dreaming.enabled` | `true` | Background consolidation of daily notes into `MEMORY.md` (dreaming docs, read 11 Dec 2026) |
| `plugins.entries.memory-core.config.dreaming.frequency` | `0 3 * * *` | Cron cadence of the full dreaming sweep (dreaming docs, read 11 Dec 2026) |
| Recency decay half-life | 30 days | A note from last month scores at half weight. `MEMORY.md` and `USER.md` never decay (memory-search docs, read 11 Dec 2026) |
| MMR diversity lambda | `0.7` | Removes near-duplicate snippets from results (memory-search docs, read 11 Dec 2026) |
| Candidates per retrieval leg | 200 | At most 400 unique candidates before MMR (memory-search docs, read 11 Dec 2026) |

For every key, including the agent-level ones, see the [OpenClaw config file reference](/articles/openclaw-config-reference/).

## Flush, dreaming and compaction

Two background processes keep memory current:

1. **Memory flush.** Before [compaction](https://docs.openclaw.ai/concepts/compaction) shrinks the conversation, OpenClaw runs a silent turn asking the agent to save anything important. It's on by default. You can turn it off with `agents.defaults.compaction.memoryFlush.enabled: false`. Read-only sandbox sessions skip it. The memory docs (5 December 2026) say the flush uses the active session model and its fallback chain, so to keep extraction on your machine, use a local model for the session and local fallbacks. During a flush, the write can only append to the daily note, and replayed notes are rejected.
2. **Dreaming.** On by default, with one full sweep at 03:00 every day (cron `0 3 * * *`). The dreaming docs at docs.openclaw.ai/concepts/dreaming say "Dreaming is enabled by default" (read 11 December 2026). Some older copies of those docs say it is off, so check the version you run. A recurring job scores short-term recall signals and promotes items into `MEMORY.md` only if they pass score, frequency and query-diversity thresholds. A model call can also merge entries or replace an old one with a newer one; if that decision is invalid, the sweep only appends. Untrusted and system-derived candidates never reach that step. Summaries go to `DREAMS.md` for you to review. Disable it with `plugins.entries.memory-core.config.dreaming.enabled: false`. The concepts/memory page (read 12 December 2026) also says that Dreaming JSON journals from before July 2026 are no longer imported, so old journal files won't feed a sweep.

Dreaming is OpenClaw's version of [memory consolidation](/articles/memory-consolidation-ai-agents/): turning a pile of daily notes into a small set of durable facts.

## Memory engines and plugins

The memory slot is pluggable, and since some plugins also take over context assembly, there are three places a memory option can sit: the memory slot, the `contextEngine` slot, or beside both.

| Option | Slot | Where memory lives | What it adds |
|---|---|---|---|
| Builtin memory-core (default) | Memory | SQLite in the workspace | Keyword, vector and hybrid search over Markdown notes; no extra dependencies |
| memory-core on PostgreSQL | Memory | Your PostgreSQL agent database | Same search; needs `unaccent`, `pg_trgm` and, for vectors, `pgvector` |
| Honcho | Memory (plugin) | Honcho server | Cross-session user modeling, semantic search, multi-agent awareness |
| LanceDB | Memory (plugin) | LanceDB | OpenAI-compatible or local Ollama embeddings, auto-recall, auto-capture |
| Memory Wiki (bundled) | Beside memory | Wiki vault | Claims with evidence, contradiction and freshness tracking; doesn't replace the memory plugin |
| OpenViking | Context engine | OpenViking server (`viking://` tree) | Session archiving and summaries, recall before every reply, owns compaction |
| Mem0 | Memory (plugin) | Mem0 Platform or self-hosted | Extracted facts instead of file search |
| Knowledge | Memory (plugin, takes the slot) | Its own store, with a read-only Control UI | Knowledge records and evidence files, automatic recall, a memory flush before compaction |
| Hindsight | Memory (plugin) | Hindsight Cloud, your server, or a local embedded daemon | Extracted facts, consolidated observations, `reflect` |
| Active memory | Beside memory | Whichever backend you picked above | A blocking recall sub-agent before a reply; default escalate mode runs only for questions about the past |

Sources: the [OpenClaw memory docs](https://docs.openclaw.ai/concepts/memory) for the first five rows (re-read 10 December 2026; the rows still match, and the docs list Honcho, LanceDB and the Memory wiki as memory options), the [Knowledge memory provider page](https://docs.openclaw.ai/plugins/knowledge/memory-provider) and the [Active Memory page](https://docs.openclaw.ai/concepts/active-memory) for the last two (read 8 December 2026), OpenViking's [OpenClaw integration guide](https://github.com/volcengine/OpenViking/blob/main/docs/en/agent-integrations/03-openclaw.md), and each vendor's plugin listing.

The **PostgreSQL option** is the newest built-in choice. SQLite stays the default, but memory-core can index and search a PostgreSQL agent database instead. Keyword-only search works with `memory.search.provider: "none"` and then doesn't need the `vector` extension.

**OpenViking** works differently from the rest. Its plugin (`openclaw plugins install clawhub:@openviking/openclaw-plugin`, OpenClaw 2026.5.27 or later, Node.js 22+) occupies OpenClaw's `contextEngine` slot. Before each turn it builds the model's context from a server-side session summary, recent messages, the user profile and recalled memories. After each turn it captures the conversation and commits it to the OpenViking server once pending tokens pass half the token budget. It also sets `ownsCompaction: true`, so OpenViking, not OpenClaw, does compaction. A `peer_role` setting decides whether memory is shared per user or split per assistant or per sender. The [OpenViking page](/articles/openviking-agent-memory/) covers the server itself.

OpenViking's own May 2026 benchmark post reports OpenClaw going from 24.20% on LoCoMo with native memory to 82.08% with the plugin, using 91.0% fewer input tokens. Those are the project's own numbers: the judge and answer models aren't stated, and the baseline is OpenClaw's file memory, not another memory system.

Mem0 (`@mem0/openclaw-mem0` on [ClawHub](https://clawhub.ai/mem0/plugins/openclaw-mem0)) and Hindsight (`@vectorize-io/hindsight-openclaw`) replace file search with an extraction-based store. Like OpenViking, they add LLM calls per turn, so they're worth it mainly when the agent has months of history that daily notes and `MEMORY.md` no longer cover. Mem0's comparison page gives the context each system returns per retrieval (its own measurement): Hindsight 43.6K tokens at BEAM 1M against 6.7K for Mem0.

For that months-of-history case, [Hindsight](https://github.com/vectorize-io/hindsight) reports 73.9 on BEAM at 1M tokens and 64.1 at 10M, on its own site (Vectorize-run). [Mem0's comparison page](https://mem0.ai/compare/mem0-vs-hindsight) gives Mem0 64.1 at 1M tokens and 48.6 at 10M. The limit is size: by Mem0's token count, Hindsight returns 23.9K tokens per retrieval on LongMemEval against 6.7K for Mem0, so lower `max_tokens` if your prompt has little room. Other vendors report higher BEAM scores under their own settings (Cognee's README, and past.dev's 1M run), so Hindsight does not top BEAM at every size. Hindsight is MIT-licensed, and its full server is open source, including graph recall, consolidation and reflect. Its **observations** are evidence-backed beliefs that get refined rather than overwritten, and consolidation runs in the background after each save (Hindsight's docs, read 8 December 2026). The plugin is installed with `openclaw plugins install npm:@vectorize-io/hindsight-openclaw --force` on OpenClaw 2026.11 and later. Its setup wizard offers Hindsight Cloud, your own server, or an embedded local daemon, and the daemon's LLM can be Ollama, so extraction can stay on your machine (plugin README on npm, read 9 December 2026). The limits: each write calls an LLM, and each recall returns more context than Mem0 (Mem0's measurement: 43.6K tokens against 6.7K at BEAM 1M; 3.6x to 6.5x across its benchmarks), so set `max_tokens` lower if prompt cost matters. Memory also moves out of Markdown files you can read and edit into a database.

For a side-by-side of the built-in files and the plugin, including what the plugin takes over from `memory_search`, see [OpenClaw built-in memory vs Hindsight](/articles/openclaw-memory-vs-hindsight/).

**What changed in the OpenClaw plugin (Hindsight v1.2.0, 3 November 2026).** The plugin now gives OpenClaw the same three tools as the Hermes plugin, `hindsight_retain`, `hindsight_recall` and `hindsight_reflect`, with the same names and parameters ([#5965](https://github.com/vectorize-io/hindsight/pull/5965)). A `memoryMode` setting picks `hybrid` (the default: automatic recall plus tools), `context` (automatic recall only) or `tools` (tools only). Seven knowledge-base tools were added, and deleting needs `allowKnowledgeDelete: true` ([#6004](https://github.com/vectorize-io/hindsight/pull/6004)). Cron, heartbeat and sub-agent sessions stay out of memory unless you set `skipOperationalSessions: false` ([#5963](https://github.com/vectorize-io/hindsight/pull/5963)). Source: the [Hindsight v1.2.0 release notes](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.0), read 2026-11-05. The npm package's latest version is 1.2.3, published 25 November 2026 (npm registry, read 12 December 2026); this section covers 1.2.0. The same release's retry change (failed saves re-sent up to 5 times, held in memory only) is in the Hermes plugin's notes; the OpenClaw plugin's retry behavior is not in them, so check it before you rely on it.

## What changed in OpenClaw 2026.10.10 (November 2026)

OpenClaw 2026.10.10 shipped on 3 November 2026. Its [changelog](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.10.10.md) has a long "Memory and search" section. Two changes can make memory behave differently after you upgrade: search ranking moved, and new conversation text takes longer to become searchable.

| Change | What you notice | What to do | Source |
|---|---|---|---|
| Hybrid search gives weak keyword overlap less weight than a closer match in meaning | Results reorder; rare IDs or filename matches can move down | If you set a minimum search score, lower it when useful results disappear | [#177450](https://github.com/openclaw/openclaw/pull/177450), [#167004](https://github.com/openclaw/openclaw/pull/167004) |
| Natural-language fallback when strict body and filename searches find nothing; keyword matches outside the first vector window can score | Questions that used to return nothing can now find notes | Nothing | [#161165](https://github.com/openclaw/openclaw/pull/161165) |
| Relevant older dated notes stay eligible despite recency decay | Old daily notes show up again, though newer ones may still rank first | Nothing | [#168692](https://github.com/openclaw/openclaw/pull/168692) |
| Session transcripts are indexed after a quiet period, not during active turns; searches use the published index | Something said a moment ago may not be in `memory_search` yet | Wait for the agent to go idle, or check `openclaw memory status` | [#170404](https://github.com/openclaw/openclaw/pull/170404) |
| Growing transcripts only embed and write changed chunks; mostly unchanged sources reuse vectors | Less re-embedding work on long sessions | Nothing | [#103201](https://github.com/openclaw/openclaw/pull/103201), [#171402](https://github.com/openclaw/openclaw/pull/171402) |
| A failed rebuild keeps the previous usable index; failed full reindexes retry with backoff | Search keeps working during a broken rebuild instead of going empty | Fix the embedding error; `openclaw doctor` explains it | [#168263](https://github.com/openclaw/openclaw/pull/168263), [#138786](https://github.com/openclaw/openclaw/pull/138786) |
| Invalid, empty or all-zero query embeddings now show an error or Gateway warning | Before, vector matches were silently dropped | Check the embedding service and retry | [#168263](https://github.com/openclaw/openclaw/pull/168263), [#183475](https://github.com/openclaw/openclaw/pull/183475) |
| A query embedding with the wrong vector size errors with an agent-specific force-rebuild command | Clear error after a model change instead of bad results | Run the rebuild command it prints | [#168465](https://github.com/openclaw/openclaw/pull/168465) |
| Memory embeddings follow the provider's private-network rules, including redirects | A self-hosted embedding server on a private address can be refused | Allow that route explicitly on the embedding provider's ID | [#169847](https://github.com/openclaw/openclaw/pull/169847), [#170173](https://github.com/openclaw/openclaw/pull/170173) |
| Private memory reads enforce role and admin checks; owner sessions and cross-agent subagents get access back | Automations linked to older chats can read memory again | Nothing | [#181359](https://github.com/openclaw/openclaw/pull/181359) |
| Memory Wiki keeps handwritten text inside the marked Notes section when regenerating concept pages | Hand edits outside that section on older generated pages are not protected | Move hand edits into the Notes section | [#175707](https://github.com/openclaw/openclaw/pull/175707) |

The changelog is careful to say the ranking change is "not a guarantee that every exact match comes first". The [report on exact recall](https://github.com/openclaw/openclaw/issues/162764) is still open. If your agent looks up exact tokens such as ticket numbers or env var names, test those queries after upgrading.

### OpenClaw 2026.12.9 (11 December 2026, 21:59 UTC) and the newest prerelease

The newest stable release is [2026.12.9](https://github.com/openclaw/openclaw/releases/tag/v2026.12.9), published 11 December 2026 at 21:59 UTC (GitHub releases API, read 12 December 2026). Its release notes have no memory line. The one before it, [2026.12.8](https://github.com/openclaw/openclaw/releases/tag/v2026.12.8) (10 December 2026, 21:49 UTC), has no memory line either.

The newest prerelease, 2026.12.12-beta.1 (12 December 2026, 02:44 UTC), changes the memory flush: eligible chats now compact while idle by default and still run the pre-compaction memory flush (changelog item #217081). It is a beta, not a stable release, so check its notes again before you rely on it.

### OpenClaw 2026.12.7 (9 December 2026, 23:57 UTC)

The release before it was [2026.12.7](https://github.com/openclaw/openclaw/releases/tag/v2026.12.7), published 9 December 2026 at 23:57 UTC (GitHub releases API, read 10 December 2026). Its one memory change: role restrictions now apply to agent workspace and memory lookups (a permissions fix, listed under "Workspace and tool permissions"). The only other notes line that mentions memory is a fix that cuts RAM use on the idle Welcome screen, which is not agent memory.

### OpenClaw 2026.12.6 (9 December 2026)

Before 2026.12.7, the newest stable release was [2026.12.6](https://github.com/openclaw/openclaw/releases/tag/v2026.12.6), published 9 December 2026 at 05:44 UTC and not a prerelease (GitHub releases API, read 9 December 2026). Its changelog has a Memory section with the changes below. Checked 9 December 2026 against [CHANGELOG/2026.12.6.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.6.md).

| Change | What you notice | Source |
|---|---|---|
| `MEMORY.md` and `USER.md` that were kept out of automatic context after an untrusted write become eligible again once you edit them in the Control UI or an editor | Saving identical content does not count; daily memory files stay excluded | [#206005](https://github.com/openclaw/openclaw/pull/206005) |
| `USER.md` can be shared by several agents through the `sharedUserDir` setting | Edits apply on the next turn; a missing shared file shows a warning and does not fall back to the workspace copy | [#206090](https://github.com/openclaw/openclaw/pull/206090) |
| `memory.search.multimodal.allowPartial: true` indexes only the media types the embedding model supports | Without the setting, an unsupported media type still stops indexing | [#206615](https://github.com/openclaw/openclaw/pull/206615) |
| Memory search through ClawRouter can use Voyage, Cohere, Google and Amazon Bedrock embedding offers | Google Embedding 2 offers can embed images and other media; Bedrock is used only for nine qualified models | [#191874](https://github.com/openclaw/openclaw/pull/191874), [#192301](https://github.com/openclaw/openclaw/pull/192301) |
| Active Memory recognizes Italian and Portuguese requests about past habits and earlier decisions | Those questions can start a deeper memory search; questions about future reminders stay quiet | [#191806](https://github.com/openclaw/openclaw/pull/191806), [#195859](https://github.com/openclaw/openclaw/pull/195859) |

### OpenClaw 2026.12.5 (8 December 2026)

The stable release before 2026.12.6. Its notes name no memory change (GitHub releases API, read 8 December 2026).

### OpenClaw 2026.12.4 (7 December 2026)

The 2026.12.4 changelog has one memory line, checked 7 December 2026 against [CHANGELOG/2026.12.4.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.4.md).

| Change | What you notice | Source |
|---|---|---|
| Embedding commands honor the selected agent's configuration | Embedding commands use the settings of the agent you selected | Changelog, "Changes" (#211972) |

### OpenClaw 2026.12.3 (5 December 2026)

An earlier stable release is [2026.12.3](https://github.com/openclaw/openclaw/releases/tag/v2026.12.3), published 5 December 2026 and not a prerelease. Its changelog has few memory changes, but two affect search and maintenance. Checked 5 December 2026 against [CHANGELOG/2026.12.3.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.3.md).

| Change | What you notice | Source |
|---|---|---|
| Memory and transcript searches return what is already indexed, without waiting on the indexing backlog | A search during a long re-index returns results sooner, possibly from older text | Changelog, "Memory and Knowledge" |
| Embedding requests honor their deadline across loaders | A slow embedding call ends at its deadline instead of stalling the search | Changelog, "Memory and Knowledge" |
| Long chats keep the first-turn facts in their checkpoints | A long session keeps what was agreed at the start after a summary | Changelog, highlights |
| Plugin reloads no longer time out during memory maintenance | A dreaming or flush run no longer makes the plugin reload hang | Changelog, "Plugin runtime" |

### OpenClaw 2026.12.2 (3 December 2026)

The stable release before 2026.12.3 was [2026.12.2](https://github.com/openclaw/openclaw/releases/tag/v2026.12.2). Its changelog has a Memory section, with three changes to long chats. Checked 4 December 2026 against [CHANGELOG/2026.12.2.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.2.md).

| Change | What you notice | Source |
|---|---|---|
| A long chat on a model with a small context window keeps going when the history goes over the limit: more of the older conversation is summarized, and the pending message is kept | Long chats can resume on small-context models instead of stopping; recovery can still fail if the fixed prompt leaves too little room | [CHANGELOG/2026.12.2.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.2.md) |
| No false context-overflow errors or extra compaction at the start of a turn when the model and pinned prompt stay the same | Fewer unneeded summaries | [CHANGELOG/2026.12.2.md](https://github.com/openclaw/openclaw/blob/main/CHANGELOG/2026.12.2.md) |
| Manual compaction works in CLI and harness-backed sessions, using the configured compaction model | Manual compaction no longer fails in those sessions | [#210168](https://github.com/openclaw/openclaw/issues/210168) |

### OpenClaw 2026.11.1 (5 November 2026)

The next stable release, [2026.11.1](https://github.com/openclaw/openclaw/releases/tag/v2026.11.1), has no new memory features. It fixes how long conversations survive compaction and how big transcripts are read, which is what memory search and the memory flush work from.

| Change | What you notice | Source |
|---|---|---|
| Compaction keeps the human request that is still being worked on, across repeated summaries. Before, a later internal update (a tool result, a background run) could replace it, or finished work could come back | After several compactions in one long task, the agent still knows what you asked for | [#180214](https://github.com/openclaw/openclaw/pull/180214) |
| Memory indexing waits until an archived transcript is fully written before indexing it | Old sessions are indexed from the complete text, not a half-written copy | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.11.1) |
| Very long transcripts are read in pages instead of all at once (earlier failures at 8 MiB, worker out-of-memory on "Resume in new session") | Big sessions resume and load instead of crashing | [#188450](https://github.com/openclaw/openclaw/pull/188450), [#182091](https://github.com/openclaw/openclaw/pull/182091), [#190690](https://github.com/openclaw/openclaw/pull/190690) |

None of these change ranking or what gets saved, so there is nothing to re-test after upgrading. The search changes in 2026.10.10 above still apply.

### OpenClaw 2026.10.35 (extended-stable patch, 6 December 2026)

OpenClaw 2026.10.35 is a patch on the October line, marked extended-stable (its release notes call that OpenClaw's equivalent of LTS). It is not the newest release; 2026.12.7 is (9 December 2026, 23:57 UTC), see below. Its one memory fix: memory wiki search stays responsive during large imports, and heading-only files no longer produce oversized chunks ([#188256](https://github.com/openclaw/openclaw/pull/188256), [#198996](https://github.com/openclaw/openclaw/pull/198996)). The GitHub release feed shows it on 6 December 2026. Source: [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.10.35).

### OpenClaw 2026.10.33 (18 November 2026) and 2026.11.7 (23 November 2026)

Two newer releases have memory lines in their notes. We read the memory lines of both release pages on 2026-11-24. The full notes are at the links.

| Release | Memory change | Source |
|---|---|---|
| 2026.10.33 | Memory providers now run on one provider-neutral memory runtime, and each provider can run its own flush before compaction | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.10.33) (#162175, #162176, #162177) |
| 2026.10.33 | First-run setup can offer an optional memory-embedding setup, including an embedding-only local setup | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.10.33) (#169628, #163693, #170153) |
| 2026.10.33 | Trimming, indexing, memory export and Doctor repair work in bounded pieces, to avoid running out of memory on long histories | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.10.33) (#194066, #196158, #195459, #196480) |
| 2026.11.7 | Indexing recovers after an embedding timeout, and a configured local Ollama hostname is supported | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.11.7) (#191556, #191479) |
| 2026.11.7 | Interrupted Knowledge writes recover without repeating repair work | [release notes](https://github.com/openclaw/openclaw/releases/tag/v2026.11.7) (#193116, #198146) |

If you point OpenClaw at a local Ollama server, check the 2026.11.7 hostname line after upgrading.

## Useful commands and fixes

```bash
openclaw memory status          # index status and active provider
openclaw memory search "query"  # search from the command line
openclaw memory index --force --agent <id>   # rebuild the index for one agent (memory index docs, read 9 Dec 2026)
```

If search returns nothing, check that the files aren't empty, that the provider is set, then force a reindex. The docs also suggest a reindex when CJK text isn't found. If the agent ignores something you know is in `MEMORY.md`, check for truncation with `/context detail`. To compare OpenClaw with Nous Research's agent, see [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/).


## FAQ

### How does OpenClaw memory work?

OpenClaw stores memory as plain Markdown files in the agent workspace (default ~/.openclaw/workspace): MEMORY.md for durable facts, USER.md for preferences, and dated daily notes under memory/. MEMORY.md and USER.md load at session start; daily notes are indexed and found with the memory_search tool.

### What embedding model does OpenClaw use for memory?

OpenAI is the default embedding provider. You can set memory.search.provider to Gemini, Voyage, Mistral, Bedrock, DeepInfra, Ollama, LM Studio, GitHub Copilot, a generic OpenAI-compatible endpoint, or a local llama.cpp model (provider local, from the bundled llama.cpp provider). Set it to none for keyword-only search.

### Is there a free embedding provider for OpenClaw memory?

Yes, if you run the model yourself. Provider local uses OpenClaw's bundled llama.cpp: it installs a verified llama-server and downloads the embedding model, with no API key. Ollama and LM Studio also work if you already run them. Hosted providers such as OpenAI, Gemini and Voyage need an API key. Set memory.search.provider to none for keyword-only search, with no embedding model at all. Source: OpenClaw memory-search docs, read 10 December 2026.

### Where is the embedding provider set in OpenClaw config?

Under memory.search.provider, for example {"memory": {"search": {"provider": "local"}}}. The memory-core plugin entry is a different setting: plugins.entries.memory-core.config.dreaming.enabled turns dreaming on or off. Source: OpenClaw memory-search and dreaming docs, read 10 December 2026.

### Why is OpenClaw memory_search returning nothing?

Check the index and provider with openclaw memory status, confirm the memory files aren't empty, and rebuild with openclaw memory index --force. If the embedding provider fails, OpenClaw falls back to keyword-only search, so exact words still match.

### Why did OpenClaw memory search results change after updating to 2026.10.10?

OpenClaw 2026.10.10 (3 November 2026) changed hybrid search so weak keyword overlap counts less than a closer match in meaning, so results reorder and rare IDs can move down. If you set a minimum search score, lower it. Session transcripts are also now indexed after a quiet period, so text from the current turn may not be searchable yet.

### What happens to OpenClaw memory search if the embedding provider goes down?

The fallback key (memory.search.fallback, default "none") names a second provider to try. If an outage switches to a fallback that cannot read the existing index, later searches retry the main provider with a 30-second cooldown between recovery attempts. When the main provider comes back and matches the stored provider, model and settings, search resumes with no restart and no rebuild. An index built on the fallback stays on that compatible provider, so recovery never silently replaces its embeddings. If the provider, model or sources change, search may pause or re-embed the corpus, which costs provider fees. Checked in OpenClaw's memory config reference on 8 December 2026.

### Does OpenClaw remember me across chats and restarts?

Yes, for what is written to disk. MEMORY.md and USER.md load at the start of every new session, so facts there reach every chat. Daily notes are found with memory_search after a restart. Whether the agent can use notes from your other private chats is the rememberAcrossConversations setting, on for personal installs; groups and channels are never used as sources.

### What is OpenClaw personal agent memory?

It is the Markdown files that hold what the agent knows about you: USER.md for preferences, MEMORY.md for durable facts, and dated daily notes for running context. They sit in the agent workspace on the machine that runs OpenClaw. With rememberAcrossConversations on, the agent can use notes from your other private chats; that is the default for personal installs. Group chats and channels are never used as sources. Checked 11 December 2026 against the OpenClaw memory-search and memory docs.

### Hat OpenClaw ein persistentes Gedächtnis, auch wenn es 24/7 läuft?

Ja. Die Erinnerungen sind Markdown-Dateien im Workspace (Standard: ~/.openclaw/workspace) auf dem Rechner, auf dem das Gateway läuft. Sie überstehen Neustarts. MEMORY.md und USER.md werden bei jeder neuen Sitzung geladen; ältere Notizen findet der Agent mit memory_search. Für den Dauerbetrieb lässt sich das Gateway als Dienst einrichten: openclaw onboard --install-daemon. Quelle: OpenClaw-Dokumentation, gelesen am 11. Dezember 2026.

### Does memory.md persist when OpenClaw runs 24/7 on a server or in the cloud?

Yes. The memory files live in the workspace on the machine that runs the Gateway, so they persist across restarts. The README says onboarding can install the Gateway as a daemon (openclaw onboard --install-daemon). The security docs say container images bind to the network by default, so pair the Gateway with auth before you expose it. Checked 5 December 2026.

### Which memory plugins work with OpenClaw?

Besides the default SQLite memory-core (which can also use PostgreSQL), OpenClaw's docs list Honcho, LanceDB, Knowledge and the bundled Memory Wiki. Knowledge takes the memory slot (plugins.slots.memory: "knowledge"), so it replaces the default memory-core rather than running beside it. Mem0 and Hindsight publish memory plugins, and OpenViking's plugin takes OpenClaw's contextEngine slot, handling recall, session summaries and compaction.

### What is OpenClaw Active Memory?

Active Memory is OpenClaw's deep-recall lane. Its default escalate mode runs a blocking recall sub-agent only when the message asks about the past and the rule-based memory lane finds no strong trigger match, so ordinary replies stay fast. It reads the memory backend you pick (built-in memory, LanceDB or Lossless Claw). Source: OpenClaw's Active Memory docs (docs.openclaw.ai/concepts/active-memory), read 8 December 2026.

### How do I delete what OpenClaw remembers from a chat?

Run openclaw memory forget with the agent and session, first with --dry-run to see what would go. Without that flag it deletes at once. It removes the memory entries that came from the selected sessions and records those sessions as forgotten, so later ingestion does not bring them back. It does not delete the original session transcripts, any freeform memory edit you made, or copies outside the memory stores it scans. Admission policy is a separate setting: it keeps matching sessions out of future dreaming. Source: OpenClaw's memory provenance docs (docs.openclaw.ai/concepts/memory-provenance), read 9 December 2026.

### Does OpenClaw memory need a vector database?

No. The default memory-core plugin keeps its index in SQLite in the agent workspace, with no extra service. It can index a PostgreSQL agent database instead, which needs the unaccent and pg_trgm extensions, plus pgvector for vector search. With memory.search.provider set to none, search is keyword-only and needs no vector extension. Plugins such as LanceDB and Honcho bring their own store. Source: OpenClaw memory and memory-search docs, read 12 December 2026.

### Can Hindsight keep secrets out of OpenClaw memory?

Only for what Hindsight stores. Memory Defense is opt-in per bank. It scans each retain against 45 secret and PII patterns, then redacts the match or blocks the item before storage. Hindsight's pricing page lists it under Enterprise (read 10 December 2026). It does not scan the MEMORY.md, USER.md or daily-note files on disk.

