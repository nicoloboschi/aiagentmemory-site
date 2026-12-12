# Hermes Agent Memory: 2,200-Char Limit and Full Fix (2026)

> Hermes agent memory uses MEMORY.md (2,200 chars) and USER.md (1,375 chars), loaded once per session. If it says memory is full, the store hit that limit and new adds fail until the agent consolidates it. Also covers its external memory providers and why Hermes forgets.

Source: https://aiagentmemory.org/articles/hermes-agent-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Hermes Agent memory** is, as of 10 December 2026, two small, agent-curated files plus a searchable history. `MEMORY.md` (2,200 characters) holds the agent's own notes and `USER.md` (1,375 characters) holds your profile. Both load into the system prompt at session start. Older conversations live in SQLite and are searched on demand. One optional external provider can add more.

[Hermes Agent](https://github.com/NousResearch/hermes-agent) is an open-source (MIT) agent from Nous Research that runs in a terminal, the [Hermes Agent desktop app](/articles/hermes-agent-desktop/) or messaging apps (all sharing the same memory) and creates reusable skills from its own experience. This page covers each layer of its memory, the external providers, and what to check when memory seems broken. Details come from the official [Hermes memory docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory), re-read 10 December 2026 (the memory page, with its example error, the 80% rule and the skill advice) and the providers page, with the v0.23.6 source: the two file caps, the review budget and the memory tool's rules all match the page. Hermes v1.0.2 (11 December 2026, 08:05 UTC) is the latest stable release on GitHub, checked 11 December.

## What is Hermes Agent memory?

**Hermes Agent memory is a bounded, curated store that persists across sessions. The agent decides what to save, writes short entries into MEMORY.md and USER.md through a memory tool, and Hermes injects both files into the system prompt as a frozen block when each session starts.**

The design is small on purpose. Together the two files are about 1,300 tokens, always in context. Everything else (full transcripts, old tasks) stays out of the prompt until the agent searches for it. That split between always-loaded memory and on-demand recall is the same one described in [AI agent memory explained](/articles/ai-agent-memory-explained/). New to Hermes? The [Hermes Agent guide](/articles/hermes-agent/) covers install, setup and where each memory file lives.

## Hermes memory numbers, checked 6-12 December 2026

Each number below was read from its source on 6 December 2026. The memory-file rows were re-read on 10 and 12 December 2026 and still match: the 2,200 and 1,375 caps, the 80% rule and the 67% (1,474 of 2,200) example on the Hermes memory docs page. The memory docs are Hermes's own page for the memory feature.

| Number | Value | Source |
|---|---|---|
| MEMORY.md cap | 2,200 characters (~800 tokens) | [Hermes memory docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory), config block and "Char Limit" table |
| USER.md cap | 1,375 characters (~500 tokens) | same page |
| Consolidate once a file is above | 80% of its cap, shown in the memory header | same page, "best practice" in the full-memory section |
| Usage shown in the memory header (example) | 67%, 1,474 of 2,200 characters | same page, system prompt example |
| Background review input budget | 75% of the model's context window, capped at 600,000 tokens | same page, review settings |
| Latest stable Hermes release | v1.0.2, published 11 December 2026 08:05 UTC (v1.0.1 was 00:41 UTC that day; v1.0.0 was 8 December). Canary builds are prereleases | [GitHub releases page](https://github.com/NousResearch/hermes-agent/releases), read 12 December 2026 (the page's `latest` link goes to v1.0.2) |
| Hindsight recall cap per turn in Hermes | 4,096 tokens (`recall_max_tokens`) | [Hindsight's Hermes integration docs](https://github.com/vectorize-io/hindsight/blob/main/hindsight-docs/docs-integrations/hermes.md), read 7 December 2026; default 4096 and `recall_types` default `observation` both confirmed |
| Old session pruning | Off by default (`sessions.auto_prune`). When on, ended sessions idle for `sessions.retention_days` (default 90, at least 24 hours) are pruned at startup | [Hermes sessions docs](https://hermes-agent.nousresearch.com/docs/user-guide/sessions), read 9 December 2026 |

The cap is the number that decides most "memory is full" reports. The 80% rule is a docs suggestion, not a hard limit: Hermes refuses a write that goes over the cap and never trims memory by itself.

## The layers of Hermes memory

| Layer | Where it lives | Size | When it's in context |
|---|---|---|---|
| **MEMORY.md** | `~/.hermes/memories/` | 2,200 chars (~800 tokens) | Every session, as a frozen snapshot |
| **USER.md** | `~/.hermes/memories/` | 1,375 chars (~500 tokens) | Every session, as a frozen snapshot |
| **Session history** | `~/.hermes/state.db` (SQLite, FTS5) | Unlimited unless auto-prune is on | Only when the agent calls `session_search` |
| **Skills** | Skills directory | Per skill | When a skill is relevant |
| **External provider** | Depends on provider | Depends | Prefetched before each turn |

With profiles, the files sit under `~/.hermes/profiles/<name>/memories/` instead.

### MEMORY.md and USER.md

**MEMORY.md** is for the agent's working knowledge: environment facts, project conventions, tool quirks and techniques that worked. **USER.md** is for you: name, role, timezone, communication style, pet peeves and technical level. The docs say to skip trivial facts, things that are easy to look up again, raw data dumps, and anything already in `SOUL.md` or `AGENTS.md`.

Entries are separated by `§`. The injected block has a header showing usage (for example 67%, 1,474 of 2,200 characters), so the model knows how full the store is.

### The memory tool

The agent edits memory with one tool and three actions:

1. **add**: append a new entry.
2. **patch**: find a span inside one entry by a unique substring (`old_text`) and replace only that span. The rest of the entry stays. A span that appears twice in the entry is rejected, and a patch that makes an entry longer can still overflow the cap, so the new text must fit. Hermes used to have a `replace` action that overwrote the whole entry; the docs say it was removed because models used it to wipe other facts in multi-fact entries (checked 6 December 2026).
3. **remove**: delete the entry matching `old_text`.

There's no read action, since the content is already in the prompt. Exact duplicates are rejected. When a write would go over the limit, the tool returns an error with the current entries, and the agent must send one batch of operations that frees space and adds the new entry. Hermes never compacts memory on its own. The docs suggest consolidating once usage passes 80%.

Every entry is scanned for prompt injection, credential exfiltration, SSH backdoors and invisible Unicode before it's saved. That matters because memory is a known attack surface; see [AI memory injection](/articles/ai-memory-injection/).

### Session search

Past CLI and messaging sessions are stored in `~/.hermes/state.db`. The `session_search` tool runs full-text search (SQLite FTS5) over them and returns raw messages, and the agent can scroll through a found session. `hermes sessions list` shows them from the CLI. This is Hermes's answer to "what did we do last month": not stored in memory, but findable.

**One search beats a better summary.** The third-party [hermes-jev-skills](https://github.com/kerpopule/hermes-jev-skills) project (about 1,100 GitHub stars in October 2026) measured session handoffs on seven of its own Hermes working sessions, with a 15-question recall exam each. In its [scorecard](https://github.com/kerpopule/hermes-jev-skills/blob/main/evals/compaction/results/SCORECARD-2026-09-20.md), letting the next session make one `session_search` call raised recall by 20 to 33 points for every kind of handoff note. A session with no note and one search (56.7%) beat every note read without search. The best note was written from the whole dialogue with a 1,200-word budget: 58.7% recall alone and 75.0% with one search, against 37.5% and 68.3% for the 400-word note it replaced. These are the authors' own numbers on seven sessions, not an independent benchmark. The practical lesson: make sure a handoff names the old session id so the next session can search it, and don't prune sessions you may need to find. Their [handoff notes](https://github.com/kerpopule/hermes-jev-skills/blob/main/docs/hermes-compaction.md) also report that on Hermes 0.21, passing `query` and `session_id` together made `session_search` read the session from the top and ignore the query; search by keywords first, then open the hit with `around_message_id`.

That history is only findable while it exists. By default Hermes keeps every session, and the [sessions docs](https://hermes-agent.nousresearch.com/docs/user-guide/sessions) warn that `state.db` then "grows without bound", with multi-GB files reported on gateway and cron installs. Auto-prune is off by default (v0.22.3, October 21, 2026, put it back to opt-in):

```yaml
sessions:
  auto_prune: true      # delete ended sessions past retention_days, at startup
  retention_days: 90    # default
```

Only ended sessions are deleted, aged from their last activity, and pruning runs at most once a day. If `config.yaml` has no `auto_prune` key and the disk holding `state.db` runs low (under 2 GB free, or under 10% free with less than 20 GB left), Hermes asks once; answer with `/autoprune on`, `/autoprune off` or `/autoprune later`. For one-off cleanup there's `hermes sessions prune --older-than 30` (add `--dry-run` to preview), and `hermes sessions optimize` shrinks the file without deleting anything. The catch for memory: a pruned session is gone from `session_search`, so anything worth keeping past `retention_days` has to be in `MEMORY.md`, a skill, or an external provider, which stores its own copy.

### Background review and write approval

After a conversation, a background review can update memory and skills. It's on by default (`auxiliary.background_review.enabled`), uses the main model unless you set another, and caps input at 75% of the model's context window (up to 600,000 tokens). By default Hermes shows a short `💾 Memory updated` line in chat. Set it with `display.memory_notifications`: `off` hides the line (the memory is still saved), `on` (the default) shows it, and `verbose` adds a preview of what changed (Hermes memory docs, read 9 December 2026). If you want to approve writes, set `memory.write_approval: true`; staged writes then appear under `/memory pending` and can be approved or rejected.

Since v0.22.6 the review saves only facts the conversation supports: a user message or a tool result must back each one. Before, a one-off "make that one shorter" became a lasting "User prefers concise responses" in 3 of 3 test runs; now 0 of 3, while facts you state ("always use Celsius, remember that") and environment facts found while debugging are still saved ([PR #80788](https://github.com/NousResearch/hermes-agent/pull/80788), the PR author's own A/B with a deliberately weak model). A stated standing like or dislike ("stop doing Y") still counts.

## Configuring Hermes memory

Settings live in `~/.hermes/config.yaml`:

```yaml
memory:
  memory_enabled: true
  user_profile_enabled: true
  memory_char_limit: 2200
  user_char_limit: 1375
  write_approval: false
  # provider: honcho   # optional external provider
```

Turning off both `memory_enabled` and `user_profile_enabled` removes the memory tool entirely. You can raise the character limits, but every character is paid for on every turn, so bigger isn't free.

The `/journey` command (also `hermes journey`) shows a timeline of skills and memory entries, and `hermes journey delete <node>` removes one.

## External memory providers

Hermes can run **one external provider at a time** next to the built-in files. When one is active, Hermes prefetches relevant memories before each turn, syncs turns after each response, extracts memories at session end where supported, and mirrors built-in memory writes to it. The [memory providers page](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers) lists nine (re-read on 5 December 2026; the list is unchanged from October):

| Provider | What it does (per Hermes docs) | Hosting | Tools |
|---|---|---|---|
| **Honcho** (Plastic Labs) | Cross-session user modeling with dialectic reasoning | Cloud or self-hosted | 5 |
| **OpenViking** (Volcengine) | Context database with a filesystem-style hierarchy | Self-hosted (AGPL-3.0) or Volcengine cloud | 6 |
| **Mem0** | LLM fact extraction with semantic search and dedup | Cloud, self-hosted or in-process | 4 |
| **Hindsight** (Vectorize) | Long-term memory with knowledge graph and entity resolution | Cloud, embedded Postgres or local server | 3 |
| **Holographic** | Local SQLite fact store with FTS5, trust scoring and HRR algebra | Local only | 2 |
| **RetainDB** | Cloud memory API with hybrid search over seven memory types | Paid account; self-hosted URL possible. Since v1.0.0 a Hermes Labs plugin (not supported) | 10 (docs' comparison table) |
| **ByteRover** | Local-first memory via the `brv` CLI | Local, optional cloud sync. Since v1.0.0 a Hermes Labs plugin (not supported) | 3 |
| **Supermemory** | Semantic long-term memory with profile recall | Cloud or self-hosted | 4 |
| **Memori** (Memori Labs) | Structured long-term memory | Memori Cloud | 5 |

Providers are moving out of the Hermes tree into their maintainers' own repositories. Holographic used to ship in-tree; it's now maintained by itpartypattaya ([itpartypattaya/hermes-plugin-holographic](https://github.com/itpartypattaya/hermes-plugin-holographic)) and installs from the plugin catalog with the same name, settings and database. RetainDB and ByteRover used to ship inside Hermes. The docs (read 29 November 2026) say they now install from the plugin catalog with `hermes plugins install retaindb` or `byterover`, as Hermes Labs plugins that are not supported and likely not maintained going forward. Hermes v0.23.6 (2 December 2026) also removed the `byterover` and `retaindb` folders from the repo's `plugins/memory/` directory: the folders are present at the v0.23.5 tag and gone at v0.23.6, and the release notes say the providers are removed. The docs page, read the same day, still lists them as catalog plugins, so check the catalog before you install either one. Honcho, OpenViking, Mem0, Hindsight, Holographic and Supermemory install with `hermes plugins install <name>`; Memori uses its own `hermes-memori` CLI. Holographic uses holographic reduced representations, explained in [holographic memory for AI agents](/articles/holographic-memory-ai-agent/), and Honcho has its own page on [Honcho LLM memory](/articles/honcho-llm-memory/).

If a provider you use stops shipping with Hermes, you don't have to reinstall it by hand. Per the docs, `hermes update` installs its catalog plugin for every profile that names it (the desktop app does the same on first start), and the provider name, settings, data directory and tools stay the same. If the install can't happen (offline, declined, or `security.allow_lazy_installs: false`), Hermes prints the exact `hermes plugins install <name>` command.

**What a provider sees.** Hermes hands the provider each turn, the transcript including tool output, recall queries, session-end and pre-compression transcripts, mirrored memory writes, delegation results and the arguments of the provider's own tools. All of it first passes through the same secret scrub Hermes uses for chat delivery, even with `security.redact_secrets: false`, so an API key echoed into tool output is masked before the provider stores it. The docs add a limit: credentials with no recognisable shape, such as an arbitrary password, are not detected. If that matters, pick a provider you can self-host. The Mem0 entry in the same docs says its SDK sends anonymous usage telemetry unless `MEM0_TELEMETRY=false` is set in your shell or in `~/.hermes/.env` (providers page, re-read 8 December 2026).

OpenViking has published a test against Hermes's own built-in memory. In its May 2026 benchmark post, Hermes scored 33.38% on LoCoMo with native memory and 82.86% with OpenViking, using 34.3% fewer input tokens. Those are OpenViking's own numbers, without a stated judge model, and they compare against Hermes's 1,300-token files rather than against other providers. OpenViking's Hermes setup also offers a Quick Local server or Volcengine's hosted service, and memories show up only after background extraction finishes; details in [OpenViking agent memory](/articles/openviking-agent-memory/).

How these provider plugins install, update and hook into each turn, plus the 79 Memory-shelf entries in the catalog at v0.23.0, is covered in [Hermes Agent plugins](/articles/hermes-agent-plugins/). Stars and PyPI/npm downloads for the providers, and their DolphinBench results, are in [Hermes memory provider statistics](/articles/hermes-memory-provider-statistics/).

Setup is the same for each. Update Hermes first. The latest stable release is v1.0.2 (published 11 December 2026 at 08:05 UTC), the newest non-canary entry on GitHub's releases list, checked 12 December 2026 (a canary build from 12 December is a prerelease, not stable). Its notes name one memory-adjacent change, listed under v1.0.0 below. v1.0.0 (8 December 2026) is the release that moved ByteRover and RetainDB to Hermes Labs plugins. Canary builds in that list are prereleases, not stable releases. Per the v0.23.1 release notes, v0.23.0 and older clients read a plugin catalog capped at 2 MiB, so `hermes plugins install` could quietly install an old pinned copy of a plugin added after your last update. v0.23.1 raised the cap to 16 MiB (PR #151860), so anything from v0.23.1 on is enough.

```bash
hermes plugins install honcho   # or mem0, hindsight, supermemory, openviking
hermes memory setup             # interactive picker and credentials
hermes memory status            # confirm which provider is active
hermes memory off               # disable the external provider
```

### Best memory provider for Hermes Agent

There's no single best one; it depends on what the agent must remember. Hermes's [provider docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers) don't recommend one either, but they do say what sets each apart (checked October 28, 2026):

| If you need | Pick | What Hermes's docs say sets it apart | Runs where |
|---|---|---|---|
| Months of history, with memories merged into conclusions | **Hindsight** | `hindsight_reflect` "provides cross-memory synthesis that no other provider offers" | Cloud, embedded Postgres or local server |
| A model of the user across sessions | **Honcho** | "cross-session user modeling with dialectic reasoning" | Cloud or self-hosted |
| Memory you don't manage by hand | **Mem0** | Best for "hands-off memory management": Mem0 does extraction itself | Cloud, self-hosted server or in-process |
| Nothing leaves the machine, no extra services | **Holographic** | Best for "local-only memory ... no external dependencies" | Local SQLite |
| Recalled memories kept out of what gets stored | **Supermemory** | "Automatic context fencing" strips recalled memories from captured turns | Cloud or self-hosted |
| A filesystem-style context store | **OpenViking** | Context database with a filesystem hierarchy | Self-hosted or Volcengine cloud |
| Nothing beyond the two files | **No provider** | Built-in memory is always on | Local files |

Pick **Honcho** if modeling the user is the point, **Mem0** or **Supermemory** for a hosted fact store with little setup, **Hindsight** if you want memories consolidated into evidence-backed observations plus a reflect call, and **Holographic** (or Hindsight's embedded Postgres) if nothing may leave the machine. Avoid starting new setups on RetainDB or ByteRover until someone maintains them again. The plugin catalog also has a community plugin, `birkin-mnemosyne`, a local Markdown memory with no API key (`hermes plugins install birkin-mnemosyne`). It is a different project from the Mnemosyne SQLite library. If the built-in files already hold what you need, skip providers entirely; they add LLM calls and a dependency.

Of the nine, Hindsight and Mem0 are the two with published head-to-head numbers. On Mem0's own comparison page they tie on LongMemEval (94.6 vs 94.4) and LoCoMo (92 vs 92.5), and Hindsight leads on the long-history BEAM test: 73.9 vs 64.1 at 1M tokens and 64.1 vs 48.6 at 10M (all vendor-run). That matters for a Hermes agent that runs for months. Hermes's own provider docs also say Hindsight's `hindsight_reflect` tool "provides cross-memory synthesis that no other provider offers". [Hindsight](https://github.com/vectorize-io/hindsight) is MIT with every feature in the self-hosted server, and it can use local models through Ollama, LM Studio or llama.cpp, so it also works when nothing may leave the machine. The trade-off: Hindsight's server returns more context per retrieval than Mem0 at its own defaults (24K-44K vs under 7K tokens, by Mem0's measurement). The Hermes plugin caps that at 4,096 tokens per turn (`recall_max_tokens`) and recalls only consolidated observations by default, per Hindsight's Hermes integration docs; since Hermes prefetches recall every turn, lower that cap if prompt cost matters. Hermes's own memory docs (read 12 December 2026) say an external provider returns its full prefetched context by default, up to a ceiling of 10 times `hooks.output_spill.max_chars` (at least 100,000 characters), and they tell you to prefer the provider's own recall budget when it has one. For Hindsight, that budget is `recall_max_tokens`. By default each retain also calls an LLM, so writes cost more than a local FTS store. Details in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

**The one head-to-head run with Hermes itself: DolphinBench.** Mem0's team ran it (arXiv 2609.24971, Table 2, read 5 December 2026). It scores each memory system on 600 tasks that need earlier history, with Hermes and GPT-5.6-Luna as the agent. Mem0 leads on accuracy. Hindsight is second, cheaper than Mem0 and the slowest on median latency. Vectorize did not run this benchmark.

| Memory in Hermes (GPT-5.6-Luna) | Accuracy (%) | Total cost ($) | Median latency (s) |
|---|---|---|---|
| Mem0 | 70.67 | 96.21 | 37.69 |
| Hindsight | 69.50 | 84.65 | 55.31 |
| Honcho | 68.50 | 142.85 | 44.66 |
| Built-in files only | 65.67 | 61.48 | 44.35 |
| Supermemory | 59.17 | 345.64 | 52.68 |

The built-in files alone were the cheapest run here, and Hindsight was 3.8 points above them. Hindsight's team disputes the 69.50 figure in its 7 December 2026 post, "The bitter lesson of the bitter lesson for agent memory". The post calls that number wrong because, it says, Mem0's setup let no recall reach the agent. In the same post, Hindsight's own run scored 428 of 600 (71.3%) with Claude Haiku 5.5 at its default 4,096-token recall, and the raw log 422 (70.3%). That is a different model, so the table above is not a like-for-like rerun. With MiniMax M3 as the agent, Hindsight scored 41.00, Mem0 47.83 and the built-in files 26.50. DolphinBench has no Hindsight run with Claude Code.

For a side-by-side of the built-in files alone against Hindsight, with the DolphinBench rows and when the built-in files are enough, see [Hermes built-in memory vs Hindsight](/articles/hermes-memory-vs-hindsight/).

[Hindsight v1.2.0](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.0) (November 3, 2026) fixed the Hermes plugin's main gaps, per its PRs:

| Problem before v1.2.0 | Now | PR |
|---|---|---|
| An automatic save that failed (server down, timeout, 5xx) was logged and dropped | Kept and re-sent before the next save and at exit, up to 5 tries, without storing it twice. Failed saves are held in memory, so a crash while the server is down still loses them | [#6013](https://github.com/vectorize-io/hindsight/pull/6013) |
| A save the server accepted, then failed, counted as done | Watched until it settles; a failed one is retried on the server, up to 3 times | [#6013](https://github.com/vectorize-io/hindsight/pull/6013) |
| Kanban workers and `delegate_task` sub-agents were saved into the bank | Skipped, like cron runs | [#6000](https://github.com/vectorize-io/hindsight/pull/6000) |
| On Windows with a Chinese, Japanese or Korean locale the plugin failed to load | Loads | [#6000](https://github.com/vectorize-io/hindsight/pull/6000) |
| In the Hermes Docker image the plugin couldn't find `uvx` | Found | [#6000](https://github.com/vectorize-io/hindsight/pull/6000) |

The same release gives Hindsight's OpenClaw plugin the same three tools, so one bank works from both agents; see [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/#same-tools-in-both-agents-hindsight-v120).

Hindsight's Hermes plugin 2.0.0 (26 November 2026) adds per-chat settings keyed by platform, chat and thread, page tools, a date on every recalled memory, a mental model or page in the system prompt, a save before Hermes compresses the context, and a separate reflect budget. Three defaults changed: cron runs no longer auto-recall, kanban workers no longer write, and cloud mode needs an API key. Source: [Hermes plugin 2.0.0](https://hindsight.vectorize.io/blog/2026/11/26/hermes-plugin-2-0-0), Vectorize blog.

Hindsight 1.3.2 (10 December 2026) is the newest server release on GitHub. This page has not checked its full notes for Hermes changes. The change in 1.3.1 (2 December 2026) most relevant to Hermes memory is that recall reads dates in a question ("last Tuesday") with a small local model, in 16 languages. Vectorize's tests on that reader are its own, and its post names limits, such as no Hindu-calendar days yet.

## Hindsight plugin settings and their defaults

The Hindsight plugin reads `~/.hermes/hindsight/config.json`. It does not read a `memory.hindsight` block in `config.yaml`: a key there is ignored (Hermes provider docs, re-read 8 December 2026). These are the defaults in Hindsight's own Hermes integration doc (GitHub, `hindsight-docs/docs-integrations/hermes.md`, read 7 December 2026). They are the vendor's statement, not an outside test.

| Setting | Default | What it changes |
|---|---|---|
| `mode` | `cloud` | Hindsight Cloud, a local daemon (`local_embedded`) or your own server (`local_external`) |
| `memory_mode` | `hybrid` | `hybrid` adds memory to each turn and gives the agent tools; `context` only adds memory; `tools` only gives tools |
| `bank_id_template` | not set | Gives each profile, project, chat or thread its own bank, for example with `{project}` |
| `recall_types` | `observation` | Only consolidated observations come back. Set `observation,world,experience` to get raw facts too |
| `recall_max_tokens` | `4096` | Most tokens one recall can return |
| `recall_max_tokens_mode` | `per_bank` | With several recall banks, each bank gets the full `recall_max_tokens`; `split` shares that budget out between them (Hindsight's Hermes doc, read 9 Dec 2026) |
| `auto_retain` | `true` | Saves each conversation turn |
| `retain_cron` | `false` | Output of scheduled (cron) jobs is not saved |
| `recall_cron` | `false` | Scheduled jobs do not recall memory automatically |
| `retain_kanban` | `false` | Kanban workers can recall, but do not write to memory |
| `mirror_builtin_memory` | `true` | Copies `MEMORY.md` and `USER.md` writes into the bank, tagged `builtin-memory` |
| `idle_timeout` | `300` | Seconds before the local daemon stops (`local_embedded` only) |

What this means in practice: a scheduled job or kanban worker does not teach Hermes anything unless you change those settings. The `hindsight_retain` tool still works in cron runs. Hindsight's doc calls the recall default a behavior change: recall used to return all three fact types, and now the default returns only observations. Raw facts come back only if you set the wider list.

**Hindsight's limits in Hermes (Hindsight's docs, checked 3 and 8 December 2026).** Writes cost more than the built-in files: by default each saved turn calls an LLM to pull facts out of the text, and consolidation runs in the background after each save. You can turn the automatic consolidation off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false` and run it yourself. Recall is also bigger: by Mem0's own measurement on its comparison page, Hindsight returns 3.6 to 6.5 times more tokens per retrieval by default. If the context budget is tight, lower `recall_max_tokens` first.

## What changed for memory in Hermes v1.0.0

The v1.0.0 release (GitHub, published 8 December 2026, re-read 10 December 2026) has three memory items. Its notes list no change to `MEMORY.md` or `USER.md` themselves:

- **ByteRover and RetainDB moved out of core.** They are now Hermes Labs plugins. Existing users are switched over with a one-time notice; new users run `hermes plugins install byterover` or `retaindb` (PR #159622).
- **Memory providers get more input.** A provider now receives the model, the previous message and whether the session was resumed (same PR, #159622).
- **Three memory plugins load again.** OpenViking, Honcho and Holographic import modules that moved in this release. The fix stops them from quietly falling back to built-in memory (PRs #157478 and #157837).

The notes do not name the Hindsight plugin, so its changes are in its own section above.

v1.0.2 (11 December 2026, 08:05 UTC, GitHub release notes) has one memory-adjacent change: `hermes import` restores the files a memory provider keeps outside the profile, but only under the paths that provider declares. It also keeps an exact undo point for every file that `--keep-host` replaces (PR #167678).

## What changed for memory in Hermes v0.23.0

For the memory change in every stable release from v0.22.0 to v1.0.0, see the [hermes agent release notes](/articles/hermes-agent-release-notes-memory/).

[v0.23.0](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.0) (November 5, 2026) is the full release that documents the v0.22.1 to v0.22.7 patches, so everything in the v0.22.6 table below is in it too. These are the memory-related changes not covered there, from the release notes and the PR bodies:

| Change | Before | In v0.23.0 | Source |
|---|---|---|---|
| One gateway per profile | The CLI, TUI, Desktop, editors, bots and cron could each run their own agent and write the same conversation in `state.db` at once, so messages were written twice or went missing | One gateway process owns the profile's sessions; every surface attaches to it, with one queue and one writer per session | Release notes, [#106742](https://github.com/NousResearch/hermes-agent/pull/106742) |
| Compaction summaries | Hedges like "probably" were often lost, so a guess came back after compaction as a fact | Each summary has an "Unverified / Working Hypotheses" section with one `UNVERIFIED: <claim> — <basis>` line per uncertain claim; about 79 more prompt tokens per summary call in the PR's test | [#86019](https://github.com/NousResearch/hermes-agent/pull/86019) |
| Skills after compaction | Only skill bodies over 5,000 characters left a "reload" note; smaller ones vanished silently | Every skill compaction removes leaves a reload marker | [#138428](https://github.com/NousResearch/hermes-agent/pull/138428) |
| Plugin hooks for memory | A provider got `on_pre_compress` but no signal after compaction or when a session was deleted | `post_compaction` fires once per compaction that lands, so a provider can re-inject what was summarized away; `on_session_delete` fires on delete, archive and prune (no exactly-once guarantee) | [#141017](https://github.com/NousResearch/hermes-agent/pull/141017), [#140995](https://github.com/NousResearch/hermes-agent/pull/140995) |
| Memory shelf in the plugin catalog | 67 entries (October 21) | 79 entries at the v0.23.0 tag, all `community` tier; new ones include Mnemoverse, post-cortex, Membase, conxt, Inspeximus and nyx | Our count of `plugin-catalog/` at the tag |

The change most people will notice is the single gateway. Before it, the same chat open in two places could have two agents writing one history, which is where duplicated or missing messages came from. Now a chat opened anywhere is one conversation with one writer, so `session_search` reads one clean history. The `UNVERIFIED:` lines matter for long sessions: a guess the agent made before compaction no longer comes back as a fact it "remembers". More on the plugin side in [Hermes Agent plugins](/articles/hermes-agent-plugins/#what-changed-for-plugins-in-hermes-v0230).

## What changed for memory in Hermes v0.22.6

[v0.22.6](https://github.com/NousResearch/hermes-agent/releases/tag/v0.22.6) (November 2, 2026) is a patch release rolling up 776 merged PRs; v0.23.0 later documented it in full. The memory changes below are each checked against the PR and confirmed to be in the v0.22.6 tag:

| Change | Before | Now | PR |
|---|---|---|---|
| Background review | Guessed preferences from one-off requests and passing remarks | Saves only facts backed by a user message or tool result | [#80788](https://github.com/NousResearch/hermes-agent/pull/80788) |
| Kanban workers | Worker turns reached memory providers as the operator's own, so "work kanban task t_..." was filed as a fact about you | Worker turns carry a `kanban:dispatcher` author | [#144861](https://github.com/NousResearch/hermes-agent/pull/144861) |
| Lowering `memory_char_limit` / `user_char_limit` | An entry longer than the new limit blocked every replace and remove until you hand-edited the file | Removes go through (a `.bak` snapshot is taken first); only writes that add text are refused | [#144240](https://github.com/NousResearch/hermes-agent/pull/144240) |
| `hermes update` turns off a provider plugin | `memory.provider` was erased and Hermes fell back to built-in memory silently | The provider setting is kept, a later update turns the plugin back on once it fits, and `hermes memory status` and `hermes doctor` say it is off | [#144257](https://github.com/NousResearch/hermes-agent/pull/144257) |
| Desktop and dashboard memory pages | Showed only MEMORY.md / USER.md, so a working provider looked inactive | Show the active provider with its readiness, and label the two files as the built-in layer that is always on | [#145574](https://github.com/NousResearch/hermes-agent/pull/145574) |
| Compaction | The summary was written when compaction fired (a median 184-second pause in the linked issue) | Opt-in `compression.prepare_ahead: true` writes it in the background near the trigger; it turns itself off after the first compaction if the memory provider adds compaction context | [#144684](https://github.com/NousResearch/hermes-agent/pull/144684) |
| Skills | The agent could rewrite any skill | `hermes curator lock <skill>` stops every agent write path to it; see [Hermes Agent skills](/articles/hermes-agent-skills/#keeping-skills-healthy-curator-approval-and-limits) | [#147557](https://github.com/NousResearch/hermes-agent/pull/147557) |

The two that matter most for "Hermes remembers wrong things": the review no longer invents preferences, and Kanban runs no longer pollute your profile in an external provider. If you ran Kanban with a provider before v0.22.6, check it for task notes filed as facts about you.

## Hermes memory not working: what to check

Most "Hermes forgot" reports come from a handful of causes:

1. **The snapshot is frozen.** Writes save to disk at once but show up in the prompt only next session. Run `/new` to reload. Messaging gateways (Telegram, Discord) are one long session until you reset them. The docs warn that a chat left running can last weeks as one session, and each turn gets more expensive as compaction repeats. Run `/new` at a natural break, such as the end of a task.
2. **The store is full.** At 2,200 or 1,375 characters, new adds fail until the agent consolidates. Check usage in the header or open the files.
3. **Memory is disabled.** Confirm `memory_enabled` and `user_profile_enabled` in `config.yaml`, and that `memory` isn't listed under `agent.disabled_toolsets`. The Blank Slate choice in `hermes setup` turns off memory capture too (Hermes quickstart, read 8 December 2026).
4. **Writes are staged.** With `write_approval: true`, nothing lands until you approve it under `/memory pending`.
5. **Wrong profile.** Each profile has its own memory directory.
6. **The detail was never memory.** Long task history belongs in session search, so ask the agent to search past sessions. If auto-prune is on, sessions older than `retention_days` are gone.
7. **Provider problems.** Run `hermes memory status`. Only one provider can be active, and cloud providers need their credentials. Hindsight's settings go in its own `~/.hermes/hindsight/config.json`, so a `memory.hindsight` block in `config.yaml` does nothing (RetainDB, for example, reads `RETAINDB_API_KEY` from `~/.hermes/.env`). Since v0.22.6, `Plugin: turned off` there means an update parked the provider's plugin; the startup notice gives the reason, and `hermes plugins enable <name>` turns it back on. Before v0.23.6, a provider plugin whose module had moved (OpenViking, Honcho, Holographic) could fall back to built-in memory without a message. The fix is PRs #157478 and #157837, merged 18 and 19 November 2026. Both are in the v0.23.6 tag (2 December), and the v1.0.0 release notes (8 December) list them too (GitHub release, re-read 10 December 2026). The v0.23.6 release notes do not name them. So check `hermes memory status` after you update to v0.23.6 or later.

## Hermes compared with other agents

Hermes's built-in memory is closest to OpenClaw's markdown files and Claude Code's auto memory: plain text, small, loaded at start. It differs in the hard character caps and the frozen snapshot. Hermes can also import memory from other agents. Since v0.22.5 this is the official `agent-importers` plugin (`hermes plugins install agent-importers`, then `hermes import-agent`), and a fresh `hermes setup` offers it when it finds `~/.openclaw`, `~/.claude`, `~/.codex` or `~/.cursor`. OpenClaw's `MEMORY.md`, `USER.md` and daily notes merge into Hermes memory; Claude Code's `CLAUDE.md`, Codex's `AGENTS.md` and `memories/*.md`, and Cursor's rules become entries in `MEMORY.md`. Every import shows a preview first, and `hermes import-agent --sync` pulls in later changes ([Hermes docs](https://hermes-agent.nousresearch.com/docs/user-guide/import-from-other-agents)). Check `MEMORY.md` after a big import: the memory tool caps it at 2,200 characters, and a long `CLAUDE.md` alone can be bigger than that. For a side-by-side, see [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/).


## FAQ

### How does Hermes Agent memory work?

Hermes keeps two small files in ~/.hermes/memories/: MEMORY.md for the agent's notes (2,200 characters) and USER.md for the user profile (1,375 characters). Both load into the system prompt as a frozen snapshot at session start. Past sessions are stored in SQLite and searched on demand with the session_search tool.

### Why doesn't Hermes remember what I just told it?

Memory writes save to disk right away but only appear in the system prompt in the next session, because the snapshot is frozen to keep the prompt cache stable. Run /new to start a fresh session and reload it. Also check that memory_enabled is true and that the store isn't full. Open MEMORY.md to see whether the save happened at all: the model sometimes says it saved a fact without calling the memory tool, and the docs (read 7 December 2026) say small local models, roughly under 30B parameters, do this often. Ask it to use the memory tool, then check the file.

### Which external memory providers does Hermes Agent support?

As of 7 December 2026 the docs list Honcho, OpenViking, Mem0, Hindsight, Holographic, RetainDB, ByteRover, Supermemory and Memori. Hermes v0.23.6 (2 December 2026) removed the RetainDB and ByteRover folders from its repo. Hermes v1.0.0 (8 December 2026) moved both into Hermes Labs plugins, installed with `hermes plugins install retaindb` or `byterover`. Nous builds them but does not support them, and the ByteRover catalog entry says it is likely not maintained going forward. Holographic is now maintained by a community developer, not Nous. Only one external provider can be active at a time, and it runs alongside the built-in MEMORY.md and USER.md.

### What is the best memory provider for Hermes Agent?

It depends on the need; Hermes's docs don't name one. Hindsight for months of history, since its hindsight_reflect tool gives cross-memory synthesis that, per the docs, no other provider offers. Honcho for modeling the user, Mem0 for hands-off hosted extraction, Holographic for local-only memory with no extra services. On DolphinBench, a 600-task benchmark run by Mem0's team, Mem0 scored 70.67% and Hindsight 69.50% in Hermes with GPT-5.6-Luna. Hindsight disputes the 69.50 figure: its 7 December 2026 post says Mem0's setup let no recall reach the agent, and it reports 71.3% on its own Claude Haiku 5.5 run. Skip providers if the two built-in files are enough.

### Can Hermes Agent remember across sessions?

Yes, in two ways. MEMORY.md and USER.md load into every new session. Older conversations stay in a SQLite database (state.db), and the agent finds them with the session_search tool. Anything you never saved to those files has to come back through session search or an external provider.

### Why does Hermes say memory is full, and how do I optimize it?

Hermes's two memory files have hard caps: MEMORY.md at 2,200 characters and USER.md at 1,375. A write over the cap is refused with an error. The docs' example reads 'Memory at 2,100/2,200 chars; adding this entry (250 chars) would exceed the limit by 153 chars', and the agent then has to send one batch that removes or shortens entries to free that room. Per the docs Hermes never compacts memory on its own. Consolidate once usage passes 80%, which the memory header shows. Keep entries short, run one external provider at most, and turn on sessions.auto_prune only if you accept deleting ended sessions past retention_days (default 90).

### Are old Hermes sessions deleted automatically?

No. The Hermes sessions docs, read 9 December 2026, say auto-pruning is off by default. Old session archives stay on disk unless you turn on sessions.auto_prune. With it on, ended sessions that have been inactive for sessions.retention_days (default 90, never less than 24 hours) are pruned at CLI, gateway or cron startup. Pruning removes the sessions; it does not by itself say how much disk space comes back, so check state.db size after a run.

### Does Hermes Agent memory use a lot of RAM or leak?

The two memory files stay under their caps, so they are not the source of growth. The growth the Hermes docs describe is on disk: state.db can reach multiple GB on gateway and cron installs when pruning is off. For RAM, the closest report we found is open Hermes issue 150518 (opened 7 November 2026, on v0.22.5, macOS): the gateway froze for minutes while a full garbage-collection pass ran on a large, partly swapped-out heap. It is a bug report with thread samples, not a documented fix. We found no Hermes doc on heap snapshots or reachable-memory leaks. The general rule, not from Hermes's docs: an object still reachable from a live reference is not garbage, so the collector cannot free it; an unreachable one is garbage the collector will free when it runs.

### Why does Hermes save things about me I never said?

Before v0.22.6 (November 2, 2026) the background memory review could turn a one-off request into a standing preference, and Kanban worker turns reached external providers as if you had said them. v0.22.6 fixes both: the review saves only facts backed by a user message or tool result (PR #80788), and Kanban turns carry a kanban:dispatcher author (PR #144861). Run hermes update, then remove wrong entries with the memory tool or hermes journey delete.

### What goes in USER.md and what goes in MEMORY.md?

MEMORY.md holds the agent's own notes: environment facts, conventions and things it has learned. USER.md holds what you want it to know about you: preferences, communication style and expectations. Hermes's memory docs (read 10 December 2026) give those roles and the caps, 2,200 characters for MEMORY.md and 1,375 for USER.md, with typical sizes of 8 to 15 entries and 5 to 10 entries. Both load into every session.

### Should a recurring instruction go in memory or in a skill?

Hermes's memory docs, read 10 December 2026, say a location the agent needs on every run of a recurring task is often better as a skill than as a memory entry. A skill loads only when it is relevant and does not use up the 2,200-character budget. Two things do not make Hermes remember: variables in .env, which are credentials and settings, and facts you mention in passing without asking it to save them. Ask it to save the fact, or write it into a skill. The skills page on this site, Hermes Agent skills, covers how skills work.

### How do I see or edit what Hermes has saved?

MEMORY.md and USER.md are plain text in ~/.hermes/memories/, so cat ~/.hermes/memories/MEMORY.md shows the agent's notes. For a timeline of saved memory entries and skills, run hermes journey (also /journey inside a session; hermes memory-graph is an alias). hermes journey delete <node> removes a memory entry, and hermes journey edit <node> opens its content. The Hermes memory docs, read 10 December 2026, describe these commands. Deleting a skill archives it, so it can be restored; a memory entry is removed.

### What did Hermes v0.23.0 change for memory?

v0.23.0 (November 5, 2026) makes one gateway own every session in a profile, so the CLI, Desktop, bots and cron no longer write the same chat at once (PR #106742). Compaction summaries now list guesses on UNVERIFIED: lines so they don't come back as facts (PR #86019), and plugins get post_compaction and on_session_delete hooks. The catalog's Memory shelf grew to 79 entries.

### How do I manage what Hermes remembers?

Read the two files with cat ~/.hermes/memories/MEMORY.md and cat ~/.hermes/memories/USER.md. Ask the agent to change an entry, or change it yourself: the memory tool's patch and remove actions edit or delete one entry. hermes journey lists the saved entries and skills as a timeline, hermes journey edit <node> opens one, and hermes journey delete <node> removes it. Hermes never trims memory on its own, so consolidate a file once it passes 80% of its cap. To stop all memory writes, set memory_enabled and user_profile_enabled to false, which also removes the memory tool. The Hermes memory docs, read 10 December 2026, describe each step.

### What is a good memory size for Hermes, and what if I raise the limit?

The defaults are 2,200 characters for MEMORY.md and 1,375 for USER.md. The docs (read 10 December 2026) give typical sizes of 8 to 15 entries for MEMORY.md and 5 to 10 for USER.md. You can raise memory_char_limit and user_char_limit in config.yaml, but every character of both files is sent with every turn, so a bigger file costs more on each request. Keep entries short, and put long how-to material in a skill, which loads only when it is relevant.

