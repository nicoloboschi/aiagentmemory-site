# LLM Memory Comparison: 11 Memory Systems Side by Side

> LLM memory comparison table: Mem0, Zep/Graphiti, Letta, Cognee, LangMem, Supermemory, Hindsight, Honcho: license, storage, retrieval, hosting, benchmarks.

Source: https://aiagentmemory.org/articles/llm-memory-comparison/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (checked 10 December 2026):** No memory system wins on every axis, and every benchmark score here is the vendor's own. Pick by need: Hindsight if you want an MIT server with the full feature set and the largest published lead over Mem0 on long histories (73.9 vs 64.1 on BEAM 1M, both figures from Mem0's own comparison page). Mem0 if the smallest prompt per retrieval matters most (under 7K tokens by its own measure, against Hindsight's 24K to 44K). Zep, a managed temporal graph, or Letta, agents that edit their own memory files, if you want a hosted service or a different shape of memory.

This **LLM memory comparison** puts eleven memory systems for LLM agents side by side: what license they use, how they store memories, how they retrieve them, whether you can self-host, and which benchmarks they publish. Each table row was checked against the project's GitHub README or docs on 8 October 2026, and the rows marked with a date were re-read on 4 to 7 December 2026. On 12 December Cognee's BEAM report was re-read for its tuning and 10M wording. On 12 December the READMEs of Mem0, Honcho and Hindsight were re-read for the storage, retrieval and hosting cells: Honcho (Postgres with pgvector, AGPL-3.0), Hindsight (MIT; Docker, pip, Helm and embedded pg0) and Mem0 (ADD-only extraction, entity linking, fused retrieval) all match. On 10 December: the stars, licences and last push dates of all eleven repos (GitHub API, about 11:30 UTC), the Mem0 plan cards (Free and Custom, matching the table below), and the Letta and Hindsight pricing pages (plans and free credits match). On 10 December: the pricing pages of Mem0, Zep, Letta, Hindsight, Supermemory and Cognee (table in the section on cost; every price there matches). Honcho's pricing page had no text when we read it, so its prices come from its home page (read 10 December). On 11 December: Mem0's pricing page (its free plan has two tiers: 30 days with Mem0's model calls, then your own key), Zep's pricing page (Flex $125 for 50,000 credits, free 10,000 credits a month, Agent Skills free until 4 January 2027) and the star counts of Honcho and Letta Code; all match the tables. At 21:07 UTC on 11 December, the star counts and last push dates of all eleven repos were pulled again from the GitHub API. On 12 December, about 03:20 UTC, they were pulled once more, and the repo table below uses that pull. On 8 December: the Honcho evals page, the Mem0 README and comparison page (ADD-only extraction, LoCoMo, LongMemEval, BEAM 1M and 10M), and the pricing pages of Hindsight and Honcho. On 6 December: Supermemory's README and docs (95% Recall@15, local binary). Where a number is self-reported, the table says so.

This page is the reference table. For advice on which one to pick, see [how to choose the best AI memory framework](/articles/best-ai-memory-framework/). For the concepts behind the columns, see [AI agent memory explained](/articles/ai-agent-memory-explained/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What is an LLM memory system?

**An LLM memory system stores information from an agent's conversations and work outside the model, then retrieves the relevant parts into the prompt on later calls.** It usually extracts facts or events with an LLM, keeps them in a vector, graph or relational store, and searches them per user or agent. It's what gives a stateless model long-term memory.

### Memory engine, memory layer, memory system: the same thing

**"AI agent memory engine", "AI memory layer" and "LLM memory system" all name the same component: the service that decides what an agent keeps, where it is stored, and what comes back into the prompt.** Vendors pick different words for it. Cognee calls itself a memory engine, Mem0 and Memori call themselves a memory layer, Supermemory describes a "memory engine" inside its API, Hindsight calls itself a memory server. None of those labels implies a different architecture: to compare them you still have to look at the write path, the store and the retrieval method, which is what the tables below do. The only real split is where the engine runs: a library inside your process (Mem0, LangMem, Cognee), a server you host (Hindsight, Graphiti, Honcho, MemOS), or a cloud API you call (Zep, Supermemory, Vertex AI [Agent Engine Memory Bank](/articles/vertex-ai-agent-engine-memory-bank/)).

## LLM memory comparison table: license, storage and hosting

Checked 10 December 2026: Graphiti's newest GitHub release is v1.0.0rc1 (9 December, a release candidate with breaking changes; PyPI's newest stable is still 0.32.1). Checked 9 December 2026: the licence of Mem0, Graphiti, Cognee and Supermemory, the Letta price and the Graphiti database list were re-read from the vendor's own README or pricing page that day. Other cells carry the 6 to 8 December reads, and a cell marked "not stated in its docs" could not be confirmed.

| System | License (checked 9 December 2026) | Storage model | Retrieval | Self-host | Hosted option |
|---|---|---|---|---|---|
| [Mem0](https://github.com/mem0ai/mem0) | Apache-2.0 | Extracted facts in a vector store (Qdrant by default per the 8 October read; the vector store docs read 12 December list Qdrant as one option among many, and the default was not restated; Postgres + pgvector for the server), plus an entity collection | Semantic + BM25 + entity matching, fused (README, read 12 December: ADD-only extraction, entity linking, parallel fused retrieval) | Library or Docker server | Mem0 Platform |
| [Graphiti](https://github.com/getzep/graphiti) | Apache-2.0 | Temporal knowledge graph: entities, facts with validity windows, episodes | Semantic + BM25 + graph traversal | Yes (Neo4j, FalkorDB, Neptune or Relate; the README, read 10 December 2026, lists no Kuzu driver) | No (that's Zep) |
| [Zep](https://www.getzep.com/) | Commercial | Graphiti-based context graphs on Zep's own graph engine | Same as Graphiti, pre-tuned | Community Edition deprecated | Zep Cloud, or in your cloud |
| [Letta](https://github.com/letta-ai/letta-code) | Apache-2.0 | Git-backed memory files (MemFS) and memory blocks the agent edits; the Docker server for the letta/letta image keeps its data in PostgreSQL (Letta's Docker guide, read 11 December 2026) | Agent-driven: message search, files in context | Yes (local backend) | Letta Cloud |
| [Cognee](https://github.com/topoteretes/cognee) | Apache-2.0 | Knowledge graph + vectors + relational. Earlier docs reads named SQLite, LanceDB and LadybugDB as defaults; the README read on 9 December does not name them | Graph, vector, summary or hybrid; auto-routed | Yes (README: runs locally for free, no API key) | Cognee Cloud |
| [LangMem](https://github.com/langchain-ai/langmem) | MIT | LangGraph store (in-memory, Postgres or other backends) | Agent tool search over the store's vector index | Yes | Through LangGraph Platform |
| [Supermemory](https://github.com/supermemoryai/supermemory) | Repo MIT (README, 9 Dec); its docs say the local server's source is not public (docs read 6 Dec) | Extracted memories, user profiles, documents | Hybrid search (documents + memories), profiles | Free local binary ("lite license") | Supermemory API |
| [Hindsight](https://github.com/vectorize-io/hindsight) | MIT, full server included | World facts, experiences, observations, mental models on Postgres + pgvector (or Oracle) | Semantic + BM25 + graph + temporal in parallel, RRF fusion, cross-encoder rerank | Docker, pip, Helm, embedded | Hindsight Cloud |
| [Honcho](https://github.com/plastic-labs/honcho) | AGPL-3.0 | Messages and per-peer representations on Postgres + pgvector | Peer representations, search, natural-language queries | Yes | api.honcho.dev |
| [MemOS](https://github.com/MemTensor/MemOS) | Apache-2.0 | Graph-structured memory "cubes"; server uses Neo4j + Qdrant, local plugin uses SQLite | Hybrid (full-text + vector) | Yes | MemOS Cloud |
| [Memori](https://github.com/MemoriLabs/Memori) | Apache-2.0 | Structured state in your own database (BYODB) or Memori Cloud | Automatic recall through a wrapped LLM client | BYODB | Memori Cloud |

### What each system costs to start, read 7 to 10 December 2026

Each price below is from the vendor's own pricing page, read on 7 to 10 December 2026 (the date is in each row). Open-source libraries have no hosted price, so the table says so. Prices change; check the page before you budget.

| System | Free or self-hosted | Paid plans named on its pricing page |
|---|---|---|
| Mem0 | Free: 50,000 adds and 10,000 retrievals a month with your own LLM key. For the first 30 days the free plan gives 10,000 adds and 1,000 retrievals with Mem0's model calls (mem0.ai/pricing, read 10 December 2026) | Custom, by contact, with a monthly cap you set: graph memory, user profiles and Dream (consolidation) are on Custom. The pricing page's plan cards list Free and Custom only; its comparison page still says "Starting from $19/month" (both read 10 December 2026) |
| Graphiti | Free, Apache-2.0 framework you run yourself | None (Zep is the hosted product) |
| Zep | Free: "Start free with 10,000 credits a month. Limits apply" (the pricing page does not say about rollover) | Flex $125 a month for 50,000 credits; Flex Plus $375 for 200,000; Agent Skills free until 4 January 2027 (Zep pricing page, re-read 12 December 2026: Flex and Flex Plus prices and credits unchanged) |
| Letta | Free: $0, up to 3 stateful agents, Letta Code is Apache-2.0 | Pro $20 a month with $20 of credits and up to 20 stateful agents; Teams Pro $20 a seat (docs.letta.com/pricing, re-read 12 December 2026, unchanged) |
| Honcho | Self-hosting is free apart from your own LLM and database | Managed: $2.00 per 1M tokens stored (ingestion, storage and reasoning); context() reads free; every new account gets $5 of credits, and adding a card adds $5 a month (honcho.dev, read 10 December 2026) |
| Hindsight | Self-hosting is free, MIT | Cloud: retain $10 per 1M tokens, recall $0.75 per 1M; $5 of free credit for new accounts |
| Cognee | Open source, run it yourself | Standard: $0 a month with $10 of free usage to start, then $0.10 per 1M tokens; Premium $99 a month |
| Supermemory | Free: $0 with $5 of usage a month; local binary | Pro $19 a month ($20 of usage); Max $100 ($130); Scale $399 ($600) |
| LangMem | Free library (MIT), runs on LangGraph's store | No hosted price on its page we read |
| MemOS | Open source (Apache-2.0); the free plan is hosted | MemOS Cloud (memos.openmem.net/pricing, read 8 December 2026, prices in CNY): free plan ¥0 a month; the two paid tiers are shown as "limited-time free" with their list price (¥150 and ¥2,000 a month); enterprise by contact |
| Memori | Open source (Apache-2.0); self-host with your own database (BYODB) | Memori Cloud (memorilabs.ai/pricing, read 8 December 2026): Team from $60K a year, Business from $150K a year, Enterprise custom; no free plan is listed on that page |
| OpenViking | Open source (AGPL-3.0) | The Volcengine OpenViking Service: the docs page we could open (updated 16 September 2026) lists no price, so none is quoted here |

Sources: mem0.ai/pricing, the Zep pricing page, docs.letta.com/pricing (the older letta-code/pricing address redirects there), honcho.dev (home page prices), hindsight.ai/pricing, Cognee's pricing page and supermemory.ai/pricing.

### Repo check, 12 December 2026

Stars, licences and last-push dates were read on 12 December 2026 for all eleven repos, between about 03:10 and 03:25 UTC (GitHub API; part of the run was read through the gh CLI after the API's rate limit stopped it; the API's last-push times are in UTC). Stars move daily and measure attention, not quality. "Last push" is the last commit to the default branch. Hindsight's count rose from 69,002 at about 11:30 UTC on 10 December to 70,744 at 21:07 UTC on 11 December and 70,892 on 12 December.

| Project (GitHub repo) | Stars (12 Dec) | License | Last push |
|---|---|---|---|
| mem0ai/mem0 | 70,372 | Apache-2.0 | 11 Dec 2026 |
| getzep/graphiti | 33,489 | Apache-2.0 | 11 Dec 2026 |
| letta-ai/letta-code | 4,004 | Apache-2.0 | 12 Dec 2026 |
| topoteretes/cognee | 33,965 | Apache-2.0 | 11 Dec 2026 |
| langchain-ai/langmem | 1,822 | MIT | 10 Dec 2026 |
| supermemoryai/supermemory | 32,176 | MIT | 11 Dec 2026 |
| hindsightai/hindsight (old vectorize-io link redirects) | 70,892 | MIT | 11 Dec 2026 |
| plastic-labs/honcho | 8,469 | AGPL-3.0 | 11 Dec 2026 |
| MemTensor/MemOS | 12,623 | Apache-2.0 | 11 Dec 2026 |
| MemoriLabs/Memori | 18,440 | None shown by GitHub (its LICENSE file is Apache 2.0 text) | 3 Oct 2026 |
| volcengine/OpenViking | 43,563 | AGPL-3.0 | 11 Dec 2026 |

Three notes the table can't hold. Mem0's open-source README does not describe graph memory, so the table lists its SDK without one. Letta's main repo now points to `letta-ai/letta-code`; the Letta V1 API server lives on an archive branch. And Memori's GitHub page shows no license name, but its LICENSE file is the Apache 2.0 text (checked 6 December 2026). For download counts of the memory libraries in this table, see [memory library statistics](/articles/memory-library-statistics/).

## How each system writes memory

The write path is where these systems differ most. It decides cost per message and how well memory handles changed facts.

| System | Core API | Who decides what to save | How updates are handled |
|---|---|---|---|
| Mem0 | `add`, `search` | Your code calls `add`; an LLM extracts facts | Since April 2026, ADD-only: "nothing is overwritten," time-aware retrieval picks the current fact |
| Graphiti / Zep | `add_episode`, search | Your code adds episodes; an LLM extracts entities and edges | Old facts are invalidated with an end date, not deleted |
| Letta | Agent tools, `/remember` | The agent itself, plus background "dreaming" | The agent rewrites its memory files; changes are git-tracked |
| Cognee | `remember`, `recall`, `improve`, `forget` | Your code; `improve` applies feedback and session lessons | Enrichment and feedback stages; explicit `forget` |
| LangMem | Memory tools + background manager | The agent (hot path) or a background manager | Manager "extracts, consolidates, and updates" memories |
| Supermemory | `add`, `profile`, `search` | Your code; extraction is automatic | Resolves contradictions, expires temporary facts |
| Hindsight | `retain`, `recall`, `reflect` | Your code (or an LLM wrapper that does it per call) | Background consolidation into observations that are refined, not overwritten |
| Honcho | Messages on sessions, then query | Your code stores messages; Honcho reasons in the background | Peer representations updated from a queue |
| MemOS | Unified add, retrieve, edit, delete | Your code; async ingestion through MemScheduler | Natural-language feedback can correct or replace memories |

## Published benchmark results

Most memory vendors report scores on [LoCoMo](https://arxiv.org/abs/2402.17753) (long multi-session conversations) and [LongMemEval](https://arxiv.org/abs/2410.10813) (500 questions on extraction, multi-session reasoning, temporal reasoning, knowledge updates and abstention). Some now add BEAM, which goes up to 10M tokens.

**Read this table as a list of claims, not a ranking.** Each vendor ran its own evaluation, with its own answer model, judge model, retrieval budget and prompt. A two-point gap between vendors means little.

| System | Benchmark results it publishes | Source | Who ran it |
|---|---|---|---|
| Mem0 | LoCoMo 92.5 (7.0K tokens per retrieval), LongMemEval 94.4 (6.8K), BEAM 1M 64.1 (6.7K), BEAM 10M 48.6 (6.9K) | [Mem0 README](https://github.com/mem0ai/mem0), read 10 Dec 2026; its benchmark table gives these four scores and token counts | Self-reported; on the managed platform, which "includes proprietary optimizations not available in the open-source SDK." Eval code is open source |
| Mem0 (paper) | On LoCoMo: 26% relative gain over OpenAI's memory on LLM-as-judge, 91% lower p95 latency and 90%+ token savings vs full context | [Mem0: building production-ready AI agents with scalable long-term memory](/articles/mem0-building-production-ready-ai-agents/), [arXiv 2504.19413](https://arxiv.org/abs/2504.19413), 2025 | Self-reported |
| Zep | DMR 94.8% vs MemGPT's 93.4%; on LongMemEval, accuracy gains up to 18.5% and 90% lower latency vs baseline | [arXiv 2501.13956](https://arxiv.org/abs/2501.13956), 2025 | Self-reported |
| Hindsight (paper) | LongMemEval 91.4%, LoCoMo up to 89.61%; with a 20B open model, 83.6% vs 39% for full context on the same model | [arXiv 2512.12818](https://arxiv.org/abs/2512.12818), Dec 2025 | Vendor-run; README says research collaborators at Virginia Tech's Sanghani Center and The Washington Post reproduced the results |
| Hindsight (site) | LongMemEval-S 94.6%, LoCoMo10 92%, BEAM 100K 73.4, BEAM 1M 73.9, BEAM 10M 64.1, PersonaMem 32K 86.6 | [benchmarks.hindsight.vectorize.io](https://benchmarks.hindsight.vectorize.io/) (notes checked 10 Dec 2026) | Vectorize-run on its own Agent Memory Benchmark harness, not independent; answers by Gemini 3.1 Pro, graded by Gemini 2.5 Flash-Lite. [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight) lists the same LongMemEval, LoCoMo, BEAM 1M and BEAM 10M scores |
| Supermemory | Claims #1 on LongMemEval, LoCoMo and ConvoMem; 95% Recall@15 on LongMemEval with ~720 tokens of context. LongMemEval S answer accuracy: 81.6 (GPT-4o), 84.6 (GPT-5), 85.2 (Gemini-3 Pro) | [Supermemory README](https://github.com/supermemoryai/supermemory); the accuracy figures are from Supermemory's own report, as copied in Hindsight's paper, [arXiv 2512.12818](https://arxiv.org/abs/2512.12818), Table 3 | Self-reported. Recall@15 is a retrieval metric, not answer accuracy. The accuracy figures are not re-run by us; that report used a GPT-4o judge, so they are not like-for-like with Hindsight's own runs |
| MemOS | LoCoMo 88.83, LongMemEval 89.20, BEAM-10M 56.75 | [MemOS README](https://github.com/MemTensor/MemOS) | Self-reported, via its own OmniMemEval harness |
| Memori | LoCoMo 87% with an average 721 tokens per query | [Memori README](https://github.com/MemoriLabs/Memori) | Self-reported |
| Cognee | BEAM 100K: 0.79; BEAM 10M: 0.67 | [Cognee BEAM report](https://github.com/topoteretes/cognee/blob/main/cognee/eval_framework/beam/REPORT.md) | Self-reported. The 100K prompts and retriever settings were tuned on two conversations and checked on two more, with one conversation held out. The 10M routing was picked on the same questions it scores, so Cognee calls that result "exploratory" (its report, read 12 December 2026) |
| Honcho | LongMemEval-S 90.4, LoCoMo 89.9, BEAM 100K 0.630, BEAM 500K 0.646, BEAM 1M 0.618, BEAM 10M 0.409 (Honcho's scale, 0 to 1) | [honcho.dev/evals](https://honcho.dev/evals/), re-read 10 December 2026 (same figures) | Self-reported; its own page says "LongMem is no longer well suited" and "LoCoMo is not well suited" to test memory systems (evals page, checked 6 December 2026) |
| Letta, LangMem | No memory benchmark scores in their READMEs | | |

### A competitor's table that puts Hindsight first

Every row above is the vendor scoring itself, which is the main reason the table can't be read as a ranking. One partial exception is worth knowing, and it is worth being precise about what it is and isn't.

[Mnemosyne](https://github.com/mnemosyne-oss/mnemosyne), an MIT-licensed SQLite memory layer (MIT per its README, checked 6 December 2026), ran BEAM on itself and published the result next to Hindsight's: **Mnemosyne 65.2%, Honcho 63.0%, Hindsight 73.4%, LIGHT 35.8%, plain RAG 32.3%** at the 100K scale. Its README states plainly: "Hindsight leads on this benchmark as published."

What that is: a competing project putting a rival ahead of itself in its own README, which a vendor comparison page rarely does. What it is **not**: an independent re-run. Mnemosyne measured its own 65.2% and took Hindsight's 73.4% from Hindsight's published results, and its own README says the two runs did not share a setup (Mnemosyne's run used Llama 3.3 70B with a DeepSeek V4 Flash judge; its README names Llama-4-Maverick as the setup behind Hindsight's published 73.4%, checked 11 December 2026), so the scores in that row are not directly comparable. Mnemosyne also labels its figures as measured on v3.0.0 (May 2026) and not re-run since. We found no run of BEAM across these systems under one judge by anyone outside the vendors, which is the measurement the field is still missing. The two systems are compared in full in [Mnemosyne vs Hindsight](/articles/mnemosyne-vs-hindsight/).

Two patterns stand out. First, the top claimed scores on both main benchmarks are now in the high 80s to mid 90s, so these tests may be close to saturated for separating systems. Second, larger tests like BEAM 10M show much bigger spreads, though only a few vendors report them: Cognee 0.67 (its own "exploratory" run), Hindsight 64.1, MemOS 56.75 and Mem0 48.6. For how these benchmarks work and where they fall short, see [LLM memory evaluation](/articles/llm-memory-evaluation/).

## Per-system notes

### Mem0

The most adopted memory layer by GitHub stars. Three deployment modes: Python/npm library, self-hosted server, and hosted platform. Its April 2026 algorithm moved to single-pass ADD-only extraction with entity linking. Hybrid BM25 and entity search in the open-source library need the `[nlp]` extra and a spaCy model; without it, search is semantic-only. More in [what is Mem0](/articles/what-is-mem0-ai/).

### Zep and Graphiti

Graphiti is the open-source temporal graph framework; Zep is the managed product built on it, with users, threads, a dashboard and a proprietary graph engine. Zep's README (read 10 December 2026) gives no latency number; an "under 200 milliseconds" claim on its homepage could not be found again, so we don't repeat it. Its paper reports 90% lower latency than its baseline, and Mem0's Zep comparison page puts 189 ms next to Zep's LoCoMo score (Mem0's own measurement, read 10 December 2026). Graphiti also ships an MCP server. Compare in [Zep vs Mem0](/articles/zep-memory-vs-mem0/).

### Letta

Letta Code is a stateful agent harness from the MemGPT authors. Agents keep memory in a git-backed filesystem and rewrite their own memory, skills and prompts. It's a runtime more than a memory library.

### Cognee

Builds a knowledge graph from text, code and conversations, and runs locally with small models and no LLM key. Supports Python, TypeScript, Rust and a REST API. Running the whole layer on Postgres is a demo feature; the production version is licensed.

### LangMem

A memory toolkit for LangGraph: hot-path memory tools, a background memory manager, and prompt optimization. It works with any storage through a functional core, with native LangGraph store support.

### Supermemory

Memory, RAG, user profiles, connectors and file processing behind one API. The GitHub repo is MIT, but its docs state the local server's "source is not in the public repository," so self-hosting means running a free binary, not building from source.

### Hindsight

Built by Vectorize. Separates world facts from the agent's experiences, consolidates them into observations with evidence, keeps mental models (standing answers refreshed in the background), and adds `reflect` for reasoning over memory. Graph and temporal recall, consolidation, observations and mental models are all in the MIT release. Memory Defense, a secret and PII scan on writes, is among the items Hindsight's pricing page lists under Enterprise. It works with 25+ LLM providers, local ones included, and 60+ integrations, with one Coding Agents package that covers 22 CLI agents, including Claude Code, Codex and Cursor, plus an MCP server. Since v1.3.0 (24 November 2026) it also keeps documents, such as PDFs, spreadsheets and audio, in knowledge banks that a memory bank can link to. In Vectorize's own support-agent test (its benchmark, not independent), a memory bank linked to a knowledge bank scored 85%, against 75% with everything in memory and 71% with everything in documents. The limit: a knowledge bank does not learn about people; that is the memory bank's job.

Its clearest data-backed lead is on long histories: 73.9 vs Mem0's 64.1 on BEAM 1M and 64.1 vs 48.6 on BEAM 10M, by Mem0's own comparison. The cost: Mem0 measured it returning 24K-44K tokens per retrieval against Mem0's under 7K, so set `max_tokens` lower if prompt size matters. Its README also notes it may be overkill for simple workflows. Its default retain modes call an LLM on every write, so writes cost more than in a plain store; its `chunks` mode stores text with no LLM call. More in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). Vectorize's own comparisons, such as [Hindsight vs Mem0](https://vectorize.io/articles/hindsight-vs-mem0), are vendor-written.

### Honcho, MemOS and Memori

**Honcho** (Plastic Labs) models users, agents and groups as peers and reasons about them in the background; see [honcho memory](/articles/honcho-llm-memory/) for its pricing ($2 per 1M tokens stored), self-hosting and the DolphinBench row where it trails Hindsight on cost. **MemOS** (MemTensor) frames memory as an operating system with composable memory cubes and plugins for OpenClaw and Hermes Agent. **Memori** (Memori Labs, formerly under GibsonAI) wraps your LLM client and stores structured state in your own database or its cloud. Three things to know, from its GitHub README, paper and docs (checked 2026-10-25):

- **Extraction still goes to Memori's servers by default.** In BYODB mode, the Python SDK sends conversations to Memori's hosted augmentation API and writes the results to your database. Your own database keeps the stored memory, not the extraction step. Hindsight runs extraction on your own server, with any of 25+ LLM providers, including local ones.
- **The LoCoMo numbers are Memori Labs' own runs.** The README and results page say 87.0% at 721 tokens per query. The paper says 81.95% at 1,294 tokens. Mem0's own comparison page lists Mem0's platform at 92.5, against the 62.47 Memori measured for Mem0. Hindsight's vendor-reported LoCoMo score is 92.
- **The API changed.** Code written for the old `memorisdk` package (`conscious_ingest=True`, `memori.enable()`) does not run on the current `memori` package (3.3.6, May 2026). The OpenClaw and Hermes integrations store memory in Memori Cloud only; running them on your own database is on the roadmap.

## Which is the best LLM memory?

No system wins on every axis, and the published benchmarks can't settle it. The deciding factors are usually license and hosting, the shape of your data, and how much infrastructure you're willing to run. If your agent's histories run into the millions of tokens, Hindsight reports the clearest lead over Mem0 (73.9 vs 64.1 on BEAM 1M). If you want graph, temporal recall and consolidation in a fully open-source server, Hindsight's MIT release includes them. Two limits to weigh: Hindsight publishes no compliance certifications that we found, where Mem0's site lists SOC 2 Type I and HIPAA Ready; and Memory Defense, its secret and PII scan, is listed under Enterprise on its pricing page (hindsight.ai/pricing, read 11 December 2026), so check your plan before you rely on it. If the smallest prompt per retrieval matters most, Mem0. The [decision guide by use case](/articles/best-ai-memory-framework/) walks through those choices, and [open-source memory systems compared](/articles/open-source-memory-systems-compared/) covers repo activity, stars and languages.


## FAQ

### Which LLM memory system scores best on LoCoMo and LongMemEval?

Several vendors claim the top score, including Mem0, Supermemory, Hindsight and MemOS. Nearly all of these numbers are self-reported and run with different answer models, judges and settings, so they can't be ranked against each other directly. All are vendor-run; Hindsight's README adds that research collaborators reproduced its results. Two rivals' own pages put Hindsight ahead of themselves: Mem0's comparison page gives Hindsight 9.8 and 15.5 points on BEAM 1M and 10M, and Mnemosyne's README places Hindsight's published 73.4% above its own 65.2% on BEAM 100K, with the caveat that the two runs used different judge models.

### What is the difference between Mem0 and Zep?

Mem0 extracts facts from conversations into a vector store with entity linking and hybrid search. Zep stores facts in a temporal knowledge graph (built on its open-source Graphiti framework) where each fact has a validity window, so it can answer questions about what was true at a given time.

### Mem0 vs Zep vs Letta: which should I pick?

Mem0 is a library you call, or a hosted platform, that extracts facts into a vector store. It is the only one of the three with a BEAM 1M score in this table (64.1, on its own comparison page). Zep is a managed product built on the temporal graph of its open-source Graphiti: each fact has a validity window, and its free plan gives 10,000 credits a month. Letta is an agent runtime: each agent edits its own Markdown memory files, and its READMEs publish no memory benchmark score. Pick Mem0 for per-user fact recall, Zep for facts that change over time, and Letta for an agent that manages its own memory. Hindsight is the third serious option: MIT with the full server, and 73.9 on BEAM 1M on its own site (Vectorize-run).

### What is OpenViking, and how does it compare?

OpenViking (volcengine/OpenViking, AGPL-3.0, 43,563 GitHub stars on 12 December 2026, about 03:20 UTC) organizes context as a virtual filesystem under viking:// instead of a flat fact store. Agents browse memories, documents and skills as files, and the server needs an embedding model and a vision-language model (VLM), per its README. Its server is AGPL, so a modified copy run as a network service must publish its changes. Hindsight is MIT, and its full server is open source. Its own page is /articles/openviking-agent-memory/.

### What is Honcho's memory, and how does it score?

Honcho (Plastic Labs, AGPL-3.0, 8,469 GitHub stars on 12 December 2026, about 03:20 UTC) models each user, agent or group as a peer and reasons about them in the background, so its answers describe the peer rather than a list of facts. Its own evals page gives LongMemEval-S 90.4 and LoCoMo 89.9, and says those tests are no longer well suited to memory systems. These are Honcho's own runs, not independent ones. Compare systems on your own data.

### Where does claude-mem fit in an LLM memory comparison?

It is not in the table above, because it is a Claude Code plugin, not a memory service your own agent calls. Its hooks record what Claude Code does, a local worker compresses that into summaries and stores them in SQLite, and the next session starts with the relevant parts. The repository (thedotmack/claude-mem) is Apache-2.0 with 122,664 GitHub stars on 12 December 2026 (GitHub API, about 13:50 UTC). For its install steps and limits, see [claude-mem](/articles/claude-mem/).

### Which LLM memory project has the most GitHub stars?

On 12 December 2026 (GitHub API, about 03:20 UTC), Hindsight had 70,892 stars and Mem0 had 70,372, so the two are almost level, with Hindsight 520 ahead. OpenViking has 43,563, Cognee 33,965, Graphiti 33,489 and Supermemory 32,176. Letta Code has 4,004. Stars measure attention, not quality, and they change every day, so check the repo on the day you need the number.

### What is an AI agent memory engine?

It is the component that stores what an agent learns outside the model and retrieves the relevant parts into later prompts. 'Memory engine', 'memory layer' and 'memory system' are marketing words for the same thing: Cognee says memory engine, Mem0 and Memori say memory layer, Hindsight says memory server. What actually differs is how memories are written, where they are stored, how they are searched, and whether you can self-host, which is what the tables on this page compare.

### Which LLM memory systems are fully open source?

Hindsight (MIT, with the full server, graph and mental models included), Letta Code (Apache-2.0), Graphiti (Apache-2.0), Cognee (Apache-2.0), Mem0's open-source SDK (Apache-2.0; its README does not describe graph memory), MemOS (Apache-2.0), Memori (Apache-2.0), and Honcho (AGPL-3.0, which asks you to publish changes if you run a modified copy as a network service). Zep is commercial. Supermemory's local server is a free binary whose source is not public (its docs, read 6 December 2026).

### Which LLM memory system is free to start?

Several have a free tier or a free self-hosted option. Letta's free plan is $0 for 3 stateful agents, Zep's gives 10,000 credits a month, and Mem0's gives 50,000 adds and 10,000 retrievals a month with your own LLM key, or 10,000 adds and 1,000 retrievals a month for the first 30 days with Mem0's model calls (mem0.ai/pricing, read 11 December 2026). Cognee's Standard plan is $0 a month with $10 of free usage, and Supermemory's is $0 with $5 of usage a month. Hindsight and Honcho are free to self-host apart from your own LLM and database, and the open-source libraries Graphiti and LangMem have no hosted price. Prices change, so check each pricing page before you budget.

### Which LLM memory systems can I self-host?

Hindsight (MIT, by Docker, pip or Helm), Graphiti (Apache-2.0, on Neo4j, FalkorDB, Neptune or Relate), Cognee, LangMem, Honcho (AGPL-3.0), MemOS, Memori (Apache-2.0, on your own database) and Letta (local backend) can all run on your own infrastructure. Mem0 self-hosts as a library or a Docker server. Zep's self-hosted edition is deprecated, and Supermemory's local server is a free binary whose source is not public. Per the table above.

### Mem0 or Hindsight: which should I pick?

Hindsight has the higher published scores on BEAM 1M (73.9 vs 64.1) and BEAM 10M (64.1 vs 48.6), both from Mem0's own comparison page. Mem0's team ran DolphinBench and reports Mem0 at 70.67 against Hindsight's 69.50. Hindsight's team disputes the 69.50 figure. Its post of 7 December 2026 (read 9 December) says Mem0's setup let no recalled memory reach the agent (its claim, not checked by us). Its own run, on Claude Haiku 5.5 with the default 4,096-token recall, scores 71.3% on the same 600 tasks. That is a different model, so the runs are not comparable. Mem0 returns fewer tokens per retrieval (under 7K against 24K-44K by Mem0's measure), which matters for prompt size. Hindsight's full server is MIT. Choose by your data and your budget, and test both.

### Which memory system gives an agent a persistent persona?

Letta is built around that: each agent keeps its persona and user notes as Markdown memory files, such as persona.md and human.md, that it edits itself, with every change in git. Honcho models each user as a peer and reasons about them in the background, so its answers describe the person. Mem0 and Hindsight store facts and experiences per user or bank; you decide what the agent's persona text looks like.

### Can an LLM memory system run locally on SQLite?

Some can. Cognee's README (read 9 December 2026) says it runs locally for free with no API key, and earlier docs reads named SQLite, LanceDB and LadybugDB as its defaults. Mnemosyne is an MIT-licensed memory layer on SQLite. Hindsight can run with an embedded Postgres (pg0) and no separate server, but its stores are PostgreSQL with pgvector, not SQLite. Check the current docs before you choose.

### Which LLM memory systems can use a local model such as Ollama?

Hindsight runs with 25+ LLM providers, including local ones such as Ollama, LM Studio and llama.cpp (its README). Cognee's README (read 9 December 2026) says it runs locally with free small models and no API key; the Ollama setup is not confirmed in that read. Graphiti's README names Ollama, vLLM, llama.cpp and LM Studio as local servers for its LLM, and Honcho's README reaches Ollama through an OpenAI-compatible endpoint. The READMEs for Mem0, LangMem, MemOS, Memori and Letta Code name no local model server (read 8 December 2026). Check each project's docs before you rely on one. For a step-by-step local build on Ollama and SQLite in Python, see [how to give a local LLM memory](/articles/how-to-give-local-llm-memory/).

### What do Letta and Zep cost to start with?

Letta's free plan is $0 and covers 3 stateful agents. Pro is $20 a month, with $20 of credits and up to 20 agents (Letta pricing page, read 7 December 2026). Zep's free plan gives 10,000 credits a month, and Flex is $125 a month for 50,000 credits (Zep pricing page, read 7 December 2026). Both have hosted plans, and Letta can also run on your own machine.

### Which LLM memory system is best for coding agents?

Hindsight has the most direct package: one npm package, @vectorize-io/hindsight-coding-agents, installs memory into 22 CLI agents, including Claude Code, Codex CLI and Cursor CLI. In Vectorize's own coding benchmark (61 repository tasks, three runs each), it cut corrections per task (Claude Code 0.85 to 0.36, Codex CLI 1.34 to 0.47), but the agents solved 60 to 61 of 61 tasks with or without it. Vectorize ran that benchmark. We did not find a coding-agent result for the other systems in this table.

### What is the best long-term memory for an LLM?

It depends on the job. Fact extraction systems like Mem0 or Supermemory suit user personalization, temporal graphs like Zep or Graphiti suit changing facts, and systems like Hindsight or Letta target agents that learn over time. For very long histories, Hindsight reports 73.9 on BEAM 1M, against 64.1 for Mem0 on Mem0's own comparison page. past.dev's own run reports 90.65 on BEAM 1M, so no single BEAM number settles the choice. Test two candidates on your own data.

### How do I cut memory cost and prompt size in an LLM memory system?

Five levers, each from a vendor's own docs. (1) Cap what comes back: Hindsight returns about 24K to 44K tokens per retrieval by default, by Mem0's own measure, so set max_tokens lower; Mem0 measures under 7K. (2) Skip the LLM call on write: Hindsight's chunks retain mode stores text without an extraction call, while its default modes call an LLM on every write. (3) Turn off background consolidation: HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false stops it, and you call its consolidate endpoint yourself when you want it. (4) Keep the always-loaded part small: Letta loads only the root memory files on every turn and opens subfolders on demand, and Honcho's context() reads are free on its pricing page. (5) Batch the extraction calls: with async retain and OpenAI, Groq or Gemini, Hindsight's HINDSIGHT_API_RETAIN_BATCH_ENABLED=true sends fact extraction to the provider's Batch API, which costs 50% less and can take up to 24 hours; sync retain is not covered (retain docs, checked 8 December 2026). Measure each change on your own workload. The only cost-per-task figures on this page come from one harness each: DolphinBench (run by Mem0's team) and Vectorize's coding benchmark.

### How do I compare LLM memory systems fairly?

Start with the facts you can check on each vendor's own page: license, where memories are stored, whether you can self-host, and the price (the tables above, read 8 December 2026). Treat every benchmark as the vendor's own run, with its own answer model, judge and settings. Then test two candidates on your own data, with the same write and read calls your agent makes, and compare cost and latency as well as answer accuracy.

### Which companies sell hosted long-term memory for AI agents?

The hosted options in this table, each from its own product or pricing page (read 7 to 12 December 2026): Mem0 Platform, Zep Cloud (the managed product built on Graphiti), Letta Cloud, Cognee Cloud, Supermemory's API, Hindsight Cloud, Honcho's managed API at api.honcho.dev, MemOS Cloud and Memori Cloud. Google's Vertex AI Agent Engine Memory Bank is covered on its own page. Most of them have a free tier or free starting credit; Memori's pricing page lists none. Graphiti and LangMem are open-source libraries with no hosted price. The price section above gives each plan.

