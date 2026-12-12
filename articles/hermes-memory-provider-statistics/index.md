# Hermes Agent Memory Provider Statistics (December 2026)

> GitHub stars, license, last push and PyPI/npm downloads for seven Hermes Agent memory providers (Mem0, Hindsight, OpenViking, Supermemory, Memori, Honcho, Holographic), collected 12 Dec 2026, with what the Hermes docs say each one is for and how Hindsight does on DolphinBench.

Source: https://aiagentmemory.org/articles/hermes-memory-provider-statistics/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer:** Hindsight beats Hermes's built-in memory files on accuracy in both DolphinBench setups: 69.50% against 65.67% with GPT-5.6-Luna, and 41.00% against 26.50% with MiniMax M3. With GPT-5.6-Luna it is also the cheapest external provider. DolphinBench is a benchmark run by Mem0's team, not an independent test, and Mem0 scored higher on accuracy and speed in both setups. On adoption (pull of 12 December 2026, 08:08 UTC), **Hindsight** has the most GitHub stars of the seven providers (71,045), just ahead of **Mem0** (70,376), and **Mem0** has the most PyPI downloads (2,285,053 a month) with Hindsight second (1,191,743). Stars and downloads show how many people use a project, not which provider remembers best. The full results are in the DolphinBench table below.

Hermes Agent runs one external memory provider at a time, next to its built-in `MEMORY.md` and `USER.md` files. The providers and their install commands come from the [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), read 10 December 2026. The old nousresearch.com address of that page now redirects there. For the setup and the built-in files, see [Hermes Agent memory](/articles/hermes-agent-memory/).

## Providers, with stars and downloads

Collected 2026-12-12 08:08 UTC from the GitHub REST API, pypistats.org (last month) and api.npmjs.org (last month). Stars and forks are for the whole repository. Downloads are for the client library each provider's Hermes plugin uses, one library per provider. The 16:41 UTC table of 11 December is in the git history of this page.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Hindsight | hindsightai/hindsight | 71,045 | 8,781 | 2025-10-30 | 2026-12-11 | MIT | 1,191,743 | 293,401 |
| 2 | Mem0 | mem0ai/mem0 | 70,376 | 8,411 | 2023-06-20 | 2026-12-11 | Apache-2.0 | 2,285,053 | 968,375 |
| 3 | OpenViking | volcengine/OpenViking | 43,568 | 3,676 | 2026-01-05 | 2026-12-11 | AGPL-3.0 | 419,339 | - |
| 4 | Supermemory | supermemoryai/supermemory | 32,177 | 2,823 | 2024-02-27 | 2026-12-12 | MIT | 222,244 | 1,056,392 |
| 5 | Memori | MemoriLabs/Memori | 18,459 | 4,478 | 2025-07-24 | 2026-10-03 | NOASSERTION | 20,844 | - |
| 6 | Honcho | plastic-labs/honcho | 8,468 | 1,027 | 2023-09-10 | 2026-12-11 | AGPL-3.0 | 267,076 | 129,112 |
| 7 | Holographic | itpartypattaya/hermes-plugin-holographic | 56 | 22 | 2026-10-10 | 2026-12-12 | MIT | - | - |

Notes on the rows:

- **Holographic** has only its plugin repository, not a memory library, so its 56 stars measure the plugin alone. It has no PyPI or npm package to count.
- **Memori** has no license GitHub can detect (shown as NOASSERTION). Its last push was on 3 October 2026, the oldest in the table.
- **OpenViking** and **Honcho** are AGPL-3.0, which matters if you plan to modify and host them. Hermes installs OpenViking from the plugin catalog, and its repository holds the Hermes plugin under `examples/hermes-plugin`.
- The PyPI and npm names are the client packages: `mem0ai` (Python and npm), `hindsight-client` and `@vectorize-io/hindsight-client`, `supermemory`, `memori`, `honcho-ai` and `@honcho-ai/sdk`, `openviking`.
- Hindsight's repository moved from `vectorize-io/hindsight` to `hindsightai/hindsight`; the star count is for the new name.

## What the Hermes docs say each one is for

The Hermes docs (read 8 December 2026) describe each provider in their own words. The table copies their "best for", setup and storage lines. It does not rank the providers.

| Provider | Hermes docs: best for | Needs | Data storage | Cost (per the docs) |
|---|---|---|---|---|
| Honcho | Multi-agent systems with cross-session context, user-agent alignment | `hermes plugins install honcho`; API key or self-hosted instance | Honcho Cloud or self-hosted | Honcho pricing (cloud) / free (self-hosted) |
| OpenViking | Self-hosted knowledge management with structured browsing | `hermes plugins install openviking` plus an OpenViking server (the plugin starts one locally if none is listening) | Self-hosted (local or cloud) | Free (open source, AGPL-3.0) |
| Mem0 | Hands-off memory management; Mem0 handles extraction automatically | `hermes plugins install mem0`; a Mem0 API key, a running Mem0 server, or an LLM and vector store | Mem0 Cloud, your own Mem0 server, or in-process (open source) | Mem0 pricing (platform) / free (self-hosted) |
| Hindsight | Knowledge graph-based recall with entity relationships | `hermes plugins install hindsight`; a Hindsight Cloud API key, or an LLM key for local mode | Hindsight Cloud, local embedded PostgreSQL, or an external local Hindsight server | Hindsight pricing (cloud) or free (local) |
| Holographic | Local-only memory with advanced retrieval, no external dependencies | `hermes plugins install holographic`; nothing else (SQLite is always available) | Local SQLite | Free |
| Supermemory | Semantic recall with user profiling and session-level graph building | `hermes plugins install supermemory`; a cloud API key, or a self-hosted server | Supermemory Cloud or self-hosted | Supermemory pricing (cloud) / free (self-hosted) |
| Memori | Agent-controlled recall with structured project and session attribution | An externally supplied `hermes-memori` CLI and provider integration, plus a Memori API key (not `hermes plugins install`) | Memori Cloud | Memori pricing |

## Hermes docs comparison table, read 10 December 2026

The Hermes docs have their own comparison table. It lists storage, cost, tool count, dependencies and the one feature each provider is known for. The rows below are copied from the [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), read 10 December 2026. The docs do not rank the providers, and the tool count is a count of tools, not a quality score.

| Provider | Storage | Cost | Tools | Install | Unique feature (per the docs) |
|---|---|---|---|---|---|
| Honcho | Cloud or self-hosted | Paid or free | 5 | `hermes plugins install honcho` | Dialectic user modeling, session-scoped context |
| OpenViking | Self-hosted | Free | 6 | `hermes plugins install openviking`, plus a server | Filesystem hierarchy, tiered loading |
| Mem0 | Cloud or self-hosted | Free or paid | 4 | `hermes plugins install mem0` | Server-side LLM extraction, self-hosted or open-source modes |
| Hindsight | Cloud or local | Free or paid | 3 | `hermes plugins install hindsight` | Knowledge graph, reflect synthesis |
| Holographic | Local | Free | 2 | `hermes plugins install holographic` | HRR algebra, trust scoring |
| Supermemory | Cloud or self-hosted | Free or paid | 4 | `hermes plugins install supermemory` | Context fencing, session graph ingest, multi-container |
| Memori | Memori Cloud | Free or paid | 5 | `hermes-memori` CLI, not the plugin catalog | Tool-aware memory, structured recall |

The same docs table also lists ByteRover and RetainDB as Hermes Labs plugins marked "unsupported". We left them out of the rows above, for the reason in the FAQ.

## How each one saves memory

The Hermes docs (read 8 December 2026) describe what each provider writes and when. Hermes itself prefetches memory before each turn and, for providers that support it, extracts memories when the session ends. The rows below say what each provider does on top of that.

| Provider | When it writes | What it stores or extracts | Default setting (per the docs) |
|---|---|---|---|
| Honcho | Messages are saved to the Honcho API | Messages, and a model of each peer built from them | `saveMessages` is true |
| OpenViking | Extracts memories when a session commits | Six categories: profile, preferences, entities, events, cases, patterns | Automatic |
| Mem0 | An LLM extracts facts from each turn (server-side on Mem0 Cloud) | Facts, with automatic deduplication; each message is cut to `sync_max_chars` (450) before extraction | Automatic |
| Hindsight | Each turn is retained, and the server processes the retain in the background; recall runs before each turn | Full conversation turns, including tool calls, with entity extraction (`hindsight_retain`) | `retain_async` and `auto_recall` are true; `retain_cron` is false |
| Holographic | The agent saves explicitly, or facts are extracted at session end | Facts in local SQLite | `auto_extract` is false |
| Supermemory | Each completed turn is written as it happens | One document per session per 4-hour window | `auto_capture` is true |
| Memori | Completed turns are captured in the background | Structured memory in Memori Cloud | Automatic capture |

Hindsight's retain step calls an LLM to extract facts, so each saved turn has a model cost. Mem0 and OpenViking also call a model you supply for extraction, so their writes cost model calls too.

Before any provider sees a turn, Hermes runs the same secret scrub it uses for chat delivery. A key echoed into tool output is masked before a provider can store it, and credential-named URL parameters (such as `?api_key=`) and the user name and password in a URL are masked too. Tool arguments keep their URLs whole, because a tool may fetch the link it is given. The docs say a credential with no recognisable shape, such as an arbitrary password, is not detected, and your local transcript keeps the original text. This is Hermes's own rule, read on 11 December 2026 from the [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers); none of the seven providers adds it.

## How each one installs in Hermes

Per the Hermes docs (read 8 December 2026), these install from the plugin catalog with the same command:

```bash
hermes plugins install honcho
hermes plugins install openviking
hermes plugins install mem0
hermes plugins install hindsight
hermes plugins install holographic
hermes plugins install supermemory
```

Memori is different. The docs say it needs an externally supplied `hermes-memori` CLI and provider integration, plus a Memori API key, so it does not use `hermes plugins install`.

## DolphinBench results for each provider

DolphinBench is a benchmark made and run by Mem0's team, so it is not an independent test. Its 600 tasks are graded on task completion. The table copies Table 2 of [arXiv 2609.24971](https://arxiv.org/abs/2609.24971) (v2, read 7 December 2026). Accuracy is the share of tasks passed. Cost is the total for ingestion and tests, in dollars. Latency is the median time per task, in seconds.

| Memory system | Hermes + GPT-5.6-Luna: accuracy | cost ($) | latency (s) | Hermes + MiniMax M3: accuracy | cost ($) | latency (s) |
|---|---|---|---|---|---|---|
| Built-in files (MEMORY.md, USER.md) | 65.67 | **61.48** | 44.35 | 26.50 | **107.03** | 51.40 |
| Mem0 | **70.67** | 96.21 | **37.69** | **47.83** | 148.02 | **46.95** |
| Honcho | 68.50 | 142.85 | 44.66 | 47.33 | 211.85 | 80.33 |
| Hindsight | 69.50 | 84.65 | 55.31 | 41.00 | 158.33 | 144.28 |
| Supermemory | 59.17 | 345.64 | 52.68 | 20.00 | 497.70 | 137.52 |

Bold marks the best value in each column. Hindsight's team disputes the 69.50% figure, because Mem0's setup let no recalled memory reach the agent; its own run on the same tests with Claude Haiku 5.5 scored 71.3% (a different model, vendor-run). With Claude Code and Claude Sonnet 5 (a different harness), the paper reports the built-in files at 26.33%, Mem0 at 32.33% and Honcho at 35.83%, the best of the three. Hindsight was not run on that setup.

What the table says: Mem0 has the best accuracy and speed on both Hermes setups. Hindsight beats the built-in files on accuracy in both, and it is the cheapest external provider with GPT-5.6-Luna. On MiniMax M3 it costs more than the built-in files and is the slowest external provider.

## Where Hindsight fits

[Hindsight](https://github.com/vectorize-io/hindsight) is MIT-licensed, and its full server is in the open-source release, so you can run the whole memory store on your own machine. Its Hermes plugin is listed in the Hermes catalog, and Hindsight's Hermes integration page describes it ([Hindsight Hermes integration](https://hindsight.vectorize.io/sdks/integrations/hermes)). Its plugin reached 2.0.0 on 26 November 2026, according to Hindsight's own release notes. The release adds per-chat settings, a date on every recalled memory, a mental model or page in the system prompt, and a save before Hermes compresses the context. Three defaults changed: cron runs no longer recall memory automatically, kanban workers no longer write memory, and cloud mode needs an API key.

The plugin has three memory modes, set in its config. `hybrid` is the default: it adds recalled memory to each turn and gives the agent the tools. `context` only adds recalled memory. `tools` leaves recall to the agent, which calls `hindsight_retain`, `hindsight_recall` and `hindsight_reflect` itself (Hindsight's Hermes plugin docs). Choose `tools` if you want to control when memory is read and written.

What the numbers show, with who ran each one:

- **DolphinBench** (a benchmark run by Mem0's team, not independent; table above): Hindsight beat the built-in memory on accuracy in both Hermes setups, and was second to Mem0 with GPT-5.6-Luna, 1.2 points behind. Details on the [Hermes built-in memory vs Hindsight page](/articles/hermes-memory-vs-hindsight/).
- **Raw event log test** (Hindsight's own run, not independent; its blog post of 7 December 2026, [The bitter lesson of the bitter lesson](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson)): on DolphinBench in Hermes with Claude Haiku 5.5 (high effort), Hindsight scored 71.3% and a raw log with SQL and full-text search scored 70.3%. That is a tie, and it is a different model from the table above, so the numbers do not compare with it. The post says the raw log's cost per ticket grew with history until it was 40% above Hindsight's, which stayed flat, on a separate help-desk test.
- **BEAM** (Hindsight's own figures): 73.9 at 1M tokens and 64.1 at 10M. Mem0's comparison page shows 64.1 and 48.6 for Mem0 on the same two sizes. Both sets of numbers are vendor-run, so read them as claims, not as independent results. Other vendors publish higher BEAM scores under their own settings.

Limits to weigh:

- Hindsight's Hermes plugin adds recalled memory to every turn. It caps recall at 4,096 tokens by default (`recall_max_tokens`, and `recall_types` defaults to `observation`; Hindsight's Hermes page, checked 7 December 2026). We did not measure how that compares with the size of your built-in files. Hermes prefetches memory every turn, so lower that cap if prompt cost matters.
- Each write calls an LLM to extract facts, so writes cost more than a local file store.
- On a plain event log, the same memory test was a tie: a raw log with SQL search matched Hindsight within 1 point on Hindsight's own run (Claude Haiku 5.5). The benchmarks mostly test single answers, which the post itself says.
- On DolphinBench, Mem0 scored 1.2 points higher on accuracy with GPT-5.6-Luna and was faster (37.69 s median per task against Hindsight's 55.31 s).
- With MiniMax M3, Hindsight costs more than the built-in files ($158.33 against $107.03) and takes longer (144.28 s median against 51.40 s). It still scored higher on accuracy (41.00% against 26.50%).
- Built-in memory is enough for many setups. If `MEMORY.md` and `USER.md` already hold what the agent needs, skip the provider.

## Other providers in one line each

- **Mem0** has the most downloads in the table in total (PyPI and npm together). Its own benchmark page is the source for the Mem0 numbers in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). Its pricing page (read 11 December 2026) lists Free and Custom only, with no fixed monthly price; its comparison pages say "Starting from $19/month".
- **Honcho** models the user over time. Its pricing (honcho.dev, checked 8 December 2026): $2.00 per 1M tokens stored, with context reads unlimited. A new account gets $5 of credits, and $5 more each month once a card is added. See [Honcho LLM memory](/articles/honcho-llm-memory/).
- **OpenViking** is a context database with a filesystem-style layout. See [OpenViking agent memory](/articles/openviking-agent-memory/).
- **Supermemory** is a hosted or self-hosted fact store. See [Supermemory alternatives](/articles/supermemory-alternatives/).
- **Holographic** is a local SQLite store. See [holographic memory for AI agents](/articles/holographic-memory-ai-agent/).

## What we re-checked on 8 to 12 December 2026

Each source below was opened between 8 and 12 December 2026 for this update. The table says what we saw.

| Source (opened 8 Dec 2026 unless marked) | What it says | Matches this page |
|---|---|---|
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), opened 12 Dec 2026 | The "best for" line of each of the seven providers, including Holographic and Memori | Yes: the "What the Hermes docs say" table; no change |
| GitHub releases API for `NousResearch/hermes-agent`, read 12 Dec 2026 (about 09:00 CET) | Latest stable is still v1.0.2 (11 Dec 2026, 08:05 UTC). A canary build (12 Dec, 07:26 UTC) is not a stable release, so this page does not use it | Yes: no change to the provider rows |
| Stars, forks, downloads (the same seven projects as above) | Pulled 12 Dec 2026, 08:08 UTC (the table above) | Yes: the table above |
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), opened 11 Dec 2026 | Seven catalog providers plus Memori in the comparison table; Hindsight's config defaults (`mode` cloud, `memory_mode` hybrid); the secret-scrub paragraph; the docs do not describe Hindsight's local daemon mode in detail; the FAQ on local mode cites Hindsight's own Hermes page | Yes: the comparison table, the Hindsight rows, and the new secret-scrub note |
| Stars, forks, downloads (the same seven projects as above) | Pulled 11 Dec 2026, 16:41 UTC (the table is in git history; the 12 Dec 08:08 UTC pull replaces it) | Superseded by the 12 Dec row above |
| GitHub releases API for `NousResearch/hermes-agent`, read 11 Dec 2026 (about 10:00 UTC) | Latest stable is v1.0.2 (published 11 Dec 2026, 08:05 UTC; release notes dated 10 Dec): a patch that ships desktop builds and a backup/import fix. Its notes name no memory-provider change, so the provider rows above are unchanged | Yes: no change to the provider rows |
| [arXiv 2609.24971](https://arxiv.org/html/2609.24971v2), Table 2 (HTML, opened 9 Dec 2026) | All 15 accuracy, cost and median-latency values for the five Hermes rows with GPT-5.6-Luna and MiniMax M3, plus the three Claude Code accuracy values (26.33, 32.33, 35.83); Hindsight has no Claude Code row | Yes: every value in the DolphinBench table and the Claude Code sentence |
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), opened 9 Dec 2026 | Seven "Best for" lines, one per provider | Yes: the "best for" column matches all seven |
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers) | Seven catalog providers and the Hermes Labs ByteRover and RetainDB plugins; "best for", install and storage lines | Yes: the "What the Hermes docs say" table copies them |
| [Hermes v1.0.0 release](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0), published 8 Dec 2026 12:23 UTC | ByteRover and RetainDB moved to Hermes Labs plugins; new users run `hermes plugins install byterover` or `retaindb` | Yes: the FAQ on removed providers |
| GitHub releases API for `NousResearch/hermes-agent`, read 11 Dec 2026 (evening, CET) | v1.0.1 (dated 10 Dec 2026; GitHub published it 11 Dec 00:41 UTC) rolls up about 311 PRs; its notes name no memory-provider change | Yes: no change to the provider rows |
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), opened 11 Dec 2026 (Hindsight config table, secret-scrub paragraph) | Hindsight defaults: `mode` cloud, `memory_mode` hybrid, `recall_budget` mid, `retain_async` true, `auto_retain` and `auto_recall` true; the scrub also covers URL user names and passwords | Yes: the "How each one saves memory" row and the scrub note |
| [Hindsight Hermes integration page](https://hindsight.vectorize.io/sdks/integrations/hermes), opened 11 Dec 2026 | `recall_max_tokens` 4096, `recall_types` observation, `retain_cron` false; the old `hindsight-hermes` pip plugin is deprecated and its tools fail on current Hermes builds; no removal date for the bundled copy | Yes: the cost FAQ and the hindsight-hermes FAQ (the 23 September date was dropped: this page does not give it) |
| Hermes repo, `plugins/memory` at tag v0.23.5 | Folders `byterover` and `retaindb` present | Yes |
| Hermes repo, `plugins/memory` at tag v0.23.6 | Both folders gone; only `__init__.py`, `config_schema.py`, `query_rewrite.py` | Yes |
| Stars and downloads | Pulled 10 Dec 2026, 12:23 UTC (table above; the 06:57 UTC table is in git history) | Yes |
| [Hermes memory providers docs](https://hermesagent.com/docs/user-guide/features/memory-providers), opened 10 Dec 2026 (the old nousresearch.com address redirects here) | Seven catalog and Memori rows with storage, cost, tool count, install and unique feature; ByteRover and RetainDB listed as Hermes Labs, unsupported; Mem0 pricing page shows Free and Custom plans | Yes: the new comparison table, and the Mem0 pricing line |

## Related

- [Hermes Agent memory](/articles/hermes-agent-memory/): the built-in files and the provider rules.
- [Hermes built-in memory vs Hindsight](/articles/hermes-memory-vs-hindsight/): the head-to-head with the DolphinBench rows.
- [Hermes Agent plugins](/articles/hermes-agent-plugins/): how providers install and update.
- [Hermes Agent install guide](/articles/hermes-agent/): install, setup, gateway and the Hindsight plugin steps for [hermes agent](/articles/hermes-agent/).
- [Agent memory statistics](/articles/agent-memory-statistics/): the same kind of table for the wider market.


## FAQ

### How many memory providers does Hermes Agent support?

Seven external providers are in the Hermes memory providers docs (read 8 December 2026): Honcho, OpenViking, Mem0, Hindsight, Holographic, Supermemory and Memori. Hermes runs one of them at a time, next to its built-in MEMORY.md and USER.md files. ByteRover and RetainDB moved to Hermes Labs plugins in v1.0.0 (8 December 2026). Memori needs its own CLI, so it does not install with hermes plugins install.

### Which memory provider has the most adoption for Hermes Agent?

Hindsight had the most GitHub stars (71,045) of the seven providers we measured, collected 12 December 2026 at 08:08 UTC, just ahead of Mem0 (70,376). Mem0 had the most PyPI downloads (2,285,053 last month). Hindsight had 1,191,743 PyPI and 293,401 npm downloads a month; on npm, Supermemory had the most (1,056,392). Stars and downloads measure adoption, not how well a provider remembers.

### Which Hermes memory provider costs the least to run?

The built-in MEMORY.md and USER.md files cost least in both DolphinBench setups ($61.48 with GPT-5.6-Luna and $107.03 with MiniMax M3, total for ingestion and tests). Among external providers, Hindsight is cheapest with GPT-5.6-Luna ($84.65, against Mem0's $96.21), but Mem0 is cheapest with MiniMax M3 ($148.02, against Hindsight's $158.33). These are totals in one benchmark run by Mem0's team (arXiv 2609.24971, Table 2, read 7 December 2026), not a price for your own use.

### Does Mem0 cost money when it is the Hermes memory provider?

It depends on where Mem0 runs. Hermes's docs say Mem0 can run on Mem0 Cloud, on your own Mem0 server, or in-process as open source, and they price it as Mem0 pricing for the platform and free when self-hosted. Mem0's pricing page (read 11 December 2026) lists Free and Custom only, and its comparison pages say 'Starting from $19/month'. The Hermes plugin uses the `mem0ai` library, which is 2,285,053 PyPI downloads last month (collected 12 December). That SDK also sends anonymous usage telemetry unless `MEM0_TELEMETRY=false` is set (Hermes memory provider docs, read 11 December 2026).

### Which Hermes memory providers did we leave out of the table, and why?

RetainDB and ByteRover. Both are Hermes Labs plugins, and the repository that holds them (NousResearch/hermes-labs-plugins) also holds other plugins, so its star count does not belong to either provider. Hermes v0.23.6 (2 December 2026) removed the byterover and retaindb folders from its repo; we checked the folder list at v0.23.5 and v0.23.6 on 7 December. Hermes v1.0.0 (8 December 2026) moved both into Hermes Labs plugins: `hermes plugins install byterover` and `hermes plugins install retaindb`. The v1.0.0 release notes say the Hermes Labs plugins are built by Nous and are not supported. Mnemosyne is a catalog provider that Hermes does not ship, so we did not measure it either.

### Does the Hermes documentation recommend a memory provider?

No. The Hermes memory provider docs list the providers and say what each one is best for, but they do not name a best one. Only one external provider can be active at a time, next to the built-in MEMORY.md and USER.md files (Hermes memory provider docs, read 8 December 2026).

### How do I switch or turn off the Hermes memory provider?

Run hermes memory setup for the interactive picker, or set it directly with hermes config set memory.provider followed by the name, for example mem0. hermes memory status shows which provider is active, and hermes memory off turns the external one off. The built-in MEMORY.md and USER.md files keep working either way (Hermes memory provider docs, read 8 December 2026).

### Is Hindsight the best memory provider for Hermes?

It is a strong option. On DolphinBench, a benchmark run by Mem0's team (arXiv 2609.24971, Table 2, read 7 December 2026), Hindsight beat Hermes's built-in memory on both Hermes setups: 69.50% against 65.67% with GPT-5.6-Luna, and 41.00% against 26.50% with MiniMax M3. Mem0 scored higher on both (70.67% and 47.83%). With GPT-5.6-Luna, Hindsight was the cheapest external provider ($84.65 against Mem0's $96.21) but the slowest in median time (55.31 s). Its Hermes plugin recalls up to 4,096 tokens per turn by default (`recall_max_tokens`), and each write calls an LLM.

### What is the best memory provider for Hermes Agent?

It depends on the job. Mem0 if you want hands-off extraction (its Hermes docs say it handles extraction automatically) and the top DolphinBench score (70.67% with GPT-5.6-Luna). Hindsight if you want graph-style recall over entities and relationships, an MIT-licensed server you can run yourself, and beat the built-in files on accuracy (sources: Hermes memory provider docs, DolphinBench Table 2). Honcho for context that carries across sessions and several agents. OpenViking for a self-hosted knowledge store you browse like folders (AGPL-3.0). Holographic if nothing may leave the machine. Supermemory if you want hosted recall with user profiles, but it scored lowest on DolphinBench (59.17%) and cost most ($345.64 with GPT-5.6-Luna). The built-in MEMORY.md and USER.md files need no provider at all.

### What is Honcho memory in Hermes Agent?

Honcho is one of the seven external providers. The Hermes docs (read 8 December 2026) say it is for multi-agent systems with cross-session context and user-agent alignment. Install it with hermes plugins install honcho, then use an API key or a self-hosted instance. On DolphinBench with GPT-5.6-Luna it scored 68.50%, third of the external providers, at $142.85 total, second most expensive after Supermemory. With MiniMax M3 it scored 47.33%, close to Mem0's 47.83%.

### Is hindsight-hermes still how to install Hindsight in Hermes?

No. The standalone hindsight-hermes pip plugin is deprecated, and on current Hermes builds its tools fail with a timeout error. Install Hindsight from the Hermes catalog with `hermes plugins install hindsight`, then run `hermes memory setup` and select hindsight. The catalog plugin reads the same `~/.hermes/hindsight/config.json`, and your memories stay in the same bank. Hindsight's Hermes integration page (read 11 December 2026) names the migration steps and does not give a removal date for the bundled copy.

### Does Hermes have memory without installing a provider?

Yes. MEMORY.md and USER.md are built in and always on. An external provider is optional and adds to them; Hermes runs only one external provider at a time. hermes memory status shows whether one is active (Hermes memory provider docs, read 8 December 2026). See Hermes Agent memory for the built-in files.

### How do I cut the memory cost or prompt size of a Hermes provider?

Lower how much context the provider injects each turn. For Hindsight, recall_max_tokens defaults to 4,096 and recall_types defaults to observation only (Hindsight's Hermes integration page, read 11 December 2026). The Hermes docs default memory_mode to hybrid, which both injects recall and gives the agent its tools; memory_mode tools turns off the automatic recall and leaves it to the agent. In plugin 2.0.0 cron runs no longer recall memory automatically. For Honcho, contextTokens caps the context injected per turn (uncapped by default), and contextCadence and dialecticCadence set how often it calls the API and its LLM (Hermes Honcho docs, read 7 December 2026; Hindsight's Hermes plugin docs and 2.0.0 release notes).

### How do I install a memory provider for Hermes Agent?

Install it from the Hermes plugin catalog with hermes plugins install followed by the name, for example hermes plugins install hindsight. Then run hermes memory setup to pick it and enter its settings. Memori is the exception: it needs an externally supplied hermes-memori CLI and a Memori API key (Hermes memory provider docs, read 8 December 2026).

### What is Holographic memory in Hermes Agent?

Holographic is the local-only memory provider. The Hermes docs describe it as memory with advanced retrieval and no external dependencies, stored in local SQLite and free to run. It is maintained by itpartypattaya and installed with hermes plugins install holographic. Its 56 GitHub stars count the plugin repository alone, and it has no PyPI or npm package to count (Hermes memory provider docs and the table above, read 8 December 2026).

### Does OpenViking need its own server running for Hermes?

Not always. If the OpenViking endpoint is local and nothing is listening, the Hermes plugin starts openviking-server in the background. The Hermes memory provider docs (read 8 December 2026) say that server inherits the full Hermes environment, minus PYTHONPATH, including any bot, gateway or relay tokens set there. If that matters to you, start openviking-server yourself before Hermes, so the plugin never launches one. The docs say the fix is tracked upstream in volcengine/OpenViking#5553.

### What is OpenViking and how does it store memory for Hermes?

OpenViking is an open-source context database under AGPL-3.0 that you host yourself, locally or in the cloud. It keeps memory in a filesystem-style layout you can browse like folders. The Hermes docs (read 8 December 2026) say it is for self-hosted knowledge management with structured browsing, and that it extracts memories when a session commits, into six categories: profile, preferences, entities, events, cases and patterns. DolphinBench Table 2 has no OpenViking row, so there is no benchmark number for it.

### Can Hindsight run fully on my own machine inside Hermes?

Yes, in two ways. `local_embedded` starts a local daemon with built-in PostgreSQL; embeddings and reranking run locally, but it needs an LLM provider API key. `local_external` connects to a Hindsight server you run yourself, with Docker or on your own host. The default `cloud` mode needs a Hindsight Cloud API key. Install with `hermes plugins install hindsight`, then `hermes memory setup` (Hindsight's Hermes integration page, read 10 December 2026; Hindsight's own docs, not independent).

