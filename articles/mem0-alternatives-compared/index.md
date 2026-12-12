# Mem0 Alternatives: 7 Agent Memory Tools Compared

> Mem0 alternatives compared: Zep, Graphiti, Letta, Cognee, Hindsight, Supermemory and LangMem: licenses, self-hosting, memory models and pricing (Dec 2026).

Source: https://aiagentmemory.org/articles/mem0-alternatives-compared/ · Updated 2026-12-12 · aiagentmemory.org


**Pick by job.** Pick Hindsight for long histories and for a full memory server you can self-host for free under MIT. Pick Graphiti or Cognee for self-hosted graph memory (both Apache 2.0). Pick Zep for managed temporal memory. Pick Letta if the agent should edit its own memory. Pick LangMem if you already run LangGraph. Stay with Mem0 for per-user memory in a chat app, where the prompt stays small.

**Mem0 alternatives** (as of 12 December 2026) are other memory layers that give AI agents long-term memory: Zep, Graphiti, Letta, Cognee, Hindsight, Supermemory and LangMem. Teams usually look for one when they need self-hosted graph memory (removed from open-source Mem0 in v3), temporal facts, an agent that edits its own memory, or different pricing. If Zep is the other option you are weighing, read [Zep vs Mem0](/articles/zep-memory-vs-mem0/) first.

For long histories, Hindsight reports the widest lead over Mem0 on BEAM, the long-history benchmark. Mem0's own [comparison page](https://mem0.ai/compare/mem0-vs-hindsight) puts it 9.8 points ahead of Mem0 Platform on BEAM at 1M tokens and 15.5 points ahead at 10M, with the two level on LongMemEval. Other vendors self-report BEAM scores too, under their own settings; the table below lists them.

Below: what Mem0 does today, a comparison table, a short honest section on each alternative, and a way to choose. Every fact comes from the project's own README, docs or pricing page. Every price in the table was re-read from the vendor's own pricing page. Mem0, Zep, Cognee and Supermemory were re-read on 12 December 2026 (Mem0 and Zep as raw HTML that day); Hindsight on its pricing page on 10 December; and Letta on its Letta Code pricing page (docs.letta.com/letta-code/pricing), which its pricing link now redirects to; also re-read on 12 December 2026. Cognee's price changed after October; the table has the new one. For every product's plans side by side, see [ai memory pricing](/articles/ai-memory-pricing-compared/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What Mem0 does, and why people look for Mem0 alternatives

**Mem0 is an Apache 2.0 memory layer for AI agents. It extracts facts from conversations with an LLM, stores them with embeddings, and returns the relevant ones on search.** It runs as a Python or Node library, a self-hosted Docker server, or the managed Mem0 Platform. Memories are scoped to users, sessions and agents.

In April 2026 Mem0 shipped a new algorithm, described in its [README](https://github.com/mem0ai/mem0):

- **Single-pass, ADD-only extraction.** One LLM call per add. Old facts are no longer updated or deleted; new ones are stored beside them, and retrieval ranks the most current higher.
- **Multi-signal retrieval.** Semantic, BM25 keyword and entity matching, scored in parallel and fused.
- **Entity linking** across memories to boost retrieval.

The same release changed the open-source SDK in ways that push some users to look elsewhere. The [v2-to-v3 migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3) states "Graph memory is removed from the open-source SDK," the `enable_graph` and `graph_store` options are gone, and "OSS has no graph memory replacement." Graph memory now lives on the Platform, where the [pricing page](https://mem0.ai/pricing) lists it only on the Custom plan (checked 10 December 2026).

Mem0 is still a solid default for user-preference memory in chat apps. It also still leads on two measures in this article: the smallest context per retrieval (under 7K tokens on BEAM 10M, by its own measurement) and the top accuracy in DolphinBench, a test its team ran (see the table below). For how the library works, see [what is Mem0](/articles/what-is-mem0-ai/). The common reasons to switch are:

1. You need **graph or temporal memory you can self-host**.
2. You want facts that are **invalidated over time**, not only appended.
3. You want the **agent itself** to manage memory, not a side service.
4. You need **document and code ingestion** into a knowledge graph, not only chat facts.
5. The hosted **limits and billing** don't fit: on Mem0's pricing page, checked 11 December 2026, the free plan gives 10,000 adds and 1,000 retrievals a month for the first 30 days, with Mem0 paying for the model calls, or 50,000 adds and 10,000 retrievals a month with your own LLM key; anything more, including graph memory, is a sales-negotiated Custom plan.

## Mem0 alternatives at a glance

| Tool | What it is | License | Self-host | Memory model | Hosted pricing (10-12 Dec 2026) |
|---|---|---|---|---|---|
| **Zep** | Managed context graph service | Proprietary service | Enterprise BYOC only | Temporal context graph per user or account | Free 10,000 credits/mo; Flex $125/mo (50,000 credits, then $25 per 10,000) |
| **Graphiti** | Zep's open-source graph framework | Apache 2.0 | Yes, with Neo4j, FalkorDB or Neptune | Bi-temporal knowledge graph with episodes | None (library) |
| **Letta** | Stateful agent harness | Apache 2.0 | Yes, local or App Server | Agent-edited memory files (MemFS), message search, dreaming | Free (3 stateful agents); Pro $20/mo with $20 of credits, up to 20 agents |
| **Cognee** | Knowledge graph memory engine | Apache 2.0 | Yes, pip or Docker | Graph + vector + relational stores | Standard $0 with $10 of free usage to start, then $0.10 per 1M tokens; Premium $99/mo ($10 of usage to start); Business $499/mo ($250 of usage every month) |
| **Hindsight** | Memory server with retain/recall/reflect | MIT, full server included | Yes, Docker, pip, Helm or embedded; every feature included | Facts, experiences, observations, mental models | Hindsight Cloud: pay as you go, retain $10 and recall $0.75 per 1M tokens, $5 of free credit to start |
| **Supermemory** | Memory, RAG and user-profile API | Engine closed source; plugins MIT, SDKs Apache 2.0 | Free local binary up to 10,000 documents (not open source); self-hosted option on Scale ($399/mo) and Enterprise | Extracted facts, user profiles, hybrid search | Free ($5 usage); Pro $19/mo ($20 usage); Max $100/mo; Scale $399/mo |
| **LangMem** | Memory library for LangGraph | MIT | Yes (library) | Extracted memories in LangGraph's store | None (library) |

Sources for the prices: each vendor's pricing page, all re-read on 10 to 12 December 2026 (Supermemory's licence and self-hosting cells were corrected on 7 December). Hindsight's Cloud prices are per operation (retain, recall, reflect, storage), so the table shows the two that matter most for a memory layer. Prices change often, so check the linked pricing page before you commit.

**Honcho** is not in the table. It is the alternative for peer-centric modelling: AGPL-3.0 (GitHub API, 9 December 2026), self-hosted on PostgreSQL with the pgvector extension (its README). Under the AGPL, a modified copy run as a network service must publish its changes. See [Honcho memory](/articles/honcho-llm-memory/) for its price, self-hosting and LLM setup, and [Mem0 vs Honcho](/articles/mem0-vs-honcho/).

**MemPalace, Memori and MemOS** are also open-source (MIT, Apache-2.0, Apache-2.0) and get compared with Mem0 in searches, but they are not in the table either. MemPalace keeps conversations and files verbatim on your machine, with no LLM needed. Memori stores memory in your own SQL database. MemOS is a memory "operating system" with plugins for OpenClaw and Hermes Agent. Stars, licences and last pushes for all three are in [open-source memory systems compared](/articles/open-source-memory-systems-compared/), and MemPalace has its own [Mem0 vs MemPalace](/articles/mem0-vs-mempalace/) page.

For all eleven systems in one table, with the license, storage, hosting and benchmark each vendor states, see the [LLM memory comparison](/articles/llm-memory-comparison/).

## Zep and Graphiti

**Zep** is now a managed service. Its README (read 6 December 2026) calls it "the enterprise context layer for reliable agents". Context Lake unifies business data into governed context graphs, and Zep Agent Skills turns agent tasks into skills. Its pricing page (read 9 December 2026) lists connectors for Google Drive, Slack, Notion, Gmail and Granola from the Flex plan ($125 a month) up; Hindsight has no such connectors. Official SDKs exist for Python, TypeScript and Go. For the head-to-head with Mem0 specifically, see [Zep vs Mem0](/articles/zep-memory-vs-mem0/).

The getzep/zep repo no longer holds the server: it now has examples and integrations for Zep Cloud (README, 6 December 2026). Its open-source work goes into **Graphiti**, the temporal knowledge graph framework inside Zep. In [Graphiti](https://github.com/getzep/graphiti), every fact has a validity window. When information changes, the old fact is invalidated rather than deleted, so you can ask what was true at any point. Every fact traces back to the raw "episode" that produced it.

- **Pick Zep** if you want managed temporal memory with SLAs and don't need to self-host. Credits are spent on ingestion (1 credit per 350 bytes); retrieval and storage are unmetered.
- **Pick Graphiti** if you want the same graph model on your own infrastructure and can run a graph database.
- **Look elsewhere** if you don't want to operate a graph DB, or want a simple user-memory API.

Graphiti's quality depends on the model that builds the graph. In an October 2026 university study (MemoryTax, one LoCoMo conversation), Graphiti scored 43% when GPT-4o-mini built the graph and 87% with Claude Opus 5.5, while Mem0 scored 78% and 95%. Details and limits are in [what Zep memory is](/articles/what-is-zep-memory/#how-zeps-open-source-engine-did-in-an-outside-test); Mem0's side, including a memory build that cost more than the whole full-context run, is in [the Mem0 paper explained](/articles/mem0-building-production-ready-ai-agents/#how-todays-mem0-did-in-an-outside-test).

See our [Zep alternatives guide](/articles/zep-alternatives/) for more on this split.

## Letta

**Letta** (formerly MemGPT) is not a memory layer you call from your agent. It is the agent runtime. Letta Code agents keep memory as Markdown files in a git-backed store called MemFS, search their own message history, and run background "dreaming" to consolidate lessons. It's Apache 2.0.

- **Pick Letta** if you're building a long-lived agent from scratch and want it to edit its own memory and skills.
- **Look elsewhere** if you need memory inside an existing LangGraph, CrewAI (which has its own [built-in memory](/articles/ai-agent-framework-comparison/#crewai-one-unified-memory-class)) or custom Python agent.

Details, setup and pricing are in our [letta ai guide](/articles/letta-ai-guide/); if you're choosing between Letta and LangChain's memory, see [Letta vs LangChain memory](/articles/letta-vs-langchain-memory/).

## Cognee

**Cognee** turns documents, code and conversations into a self-hosted knowledge graph plus vector index. Its API is four verbs: `remember`, `recall`, `improve` and `forget`. Since v1.6 (September 2026) it can build and search text memory with local models and no LLM key, per the [Cognee README](https://github.com/topoteretes/cognee). Its pricing page, read on 12 December 2026, starts at $0 with $10 of free usage, then $0.10 per 1M tokens, and its $499 Business plan lists $250 of free usage every month (its $99 Premium plan starts with $10), so a small test costs little. Its latest release, v1.6.12 (4 December 2026), adds an Azure Blob Storage backend and limits databases kept on object storage to LanceDB or server-hosted databases. That change is breaking, per the release notes.

- **Pick Cognee** if your memory is mostly documents and code, you want graph retrieval, and you want it open source and self-hosted. It can also import memory from Mem0, Letta, Zep and Graphiti.
- **Look elsewhere** if you only need per-user chat facts. A graph pipeline is more machinery than that job needs.

Our [Cognee alternatives page](/articles/cognee-alternatives/) compares it in depth, and [Mem0 vs Cognee](/articles/mem0-vs-cognee/) covers the head-to-head.

## Hindsight

**[Hindsight](https://github.com/vectorize-io/hindsight)** is an MIT-licensed memory server built around three operations. `retain` uses an LLM to extract facts, entities, time data and relationships. `recall` runs four searches in parallel (semantic, BM25, graph and time range) and merges them with rank fusion and a cross-encoder reranker. `reflect` reasons over stored memories to answer harder questions.

In the background it consolidates facts into **observations** that keep their supporting evidence and get refined, not overwritten, when new facts arrive. It stores data in PostgreSQL with pgvector, ships an MCP server, and runs as Docker, pip, Helm or embedded in a Python process.

Unlike Mem0, it keeps graph recall, temporal recall, consolidation and `reflect` in the open-source release, so self-hosting doesn't lose features. It works with 25+ LLM providers, including local ones like Ollama, and has 60+ integrations, including one Coding Agents package for 22 CLI agents (Claude Code, Codex, Cursor, Copilot and more). Its Coding Agents 0.9.0 package (30 November 2026) also brings memory back after a context compaction, for Claude Code, Codex and others.

Head to head with Mem0 Platform, from [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight) (vendor-run numbers):

| | Hindsight | Mem0 Platform |
|---|---|---|
| LongMemEval | **94.6** | 94.4 |
| LoCoMo | 92 | **92.5** |
| BEAM 1M tokens | **73.9** | 64.1 |
| BEAM 10M tokens | **64.1** | 48.6 |
| Tokens per retrieval (Mem0's measurement) | 24K-44K | **under 7K** |

- **Pick Hindsight** if your users have long histories, you want temporal and entity-aware recall plus consolidated beliefs fully self-hosted under MIT without a separate graph database, or you're building coding agents.
- **Look elsewhere** if you need SOC 2 or HIPAA from the vendor. Mem0's comparison page lists SOC 2 (Type 1) and HIPAA for Mem0; Hindsight publishes no compliance certifications, so ask Vectorize before you rely on it for an audit.
- **Look elsewhere** if you need a turnkey agent runtime (Letta) or a document knowledge graph (Cognee). By Mem0's measurement it returns 3.6x to 6.5x more context per retrieval (23.9K to 43.6K tokens against Mem0's 6.7K), so set `max_tokens` lower if prompt size matters. Retain and consolidation usually call an LLM. Two ways to cut that: retain's `chunks` mode stores text with no LLM call and no extracted facts, and async retains on OpenAI, Groq or Gemini can use the provider's Batch API for 50% less on fact extraction, with results up to 24 hours later. The README itself says Hindsight may be "overkill" for simple n8n-style workflows.

More in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). Moving Mem0 data across is a re-import, not a copy: Hindsight has no official import tool from Mem0, and its retain re-reads each memory with an LLM. The steps are in [migrate Mem0 to Hindsight](/articles/migrate-mem0-to-hindsight/).

## Supermemory

**Supermemory** is a hosted memory and context API. It extracts facts, keeps auto-maintained user profiles, and combines RAG over your files with personal memory in one query. It ships connectors (Google Drive, Gmail, Notion, OneDrive, GitHub) and plugins for Claude Code, Cursor, Codex and others.

- **Pick Supermemory** if you want memory, RAG and connectors from one API with little setup.
- **Look elsewhere** if fully open, self-run infrastructure is a hard requirement. Its pricing page (read 7 December 2026) says the memory engine is not open source: it runs in its cloud, as the free `supermemory local` binary (up to 10,000 stored documents, on your machine), or in your own infrastructure on Scale and Enterprise. Only the plugins (MIT) and SDKs (Apache 2.0) are open source. Air-gapped self-hosting is listed under Enterprise.

See our [Supermemory alternatives](/articles/supermemory-alternatives/) for its own comparison.

## LangMem

**LangMem** from LangChain gives LangGraph agents tools to manage memory in the hot path (`create_manage_memory_tool`, `create_search_memory_tool`) and a background manager that extracts and consolidates memories. It stores data in LangGraph's long-term memory store.

- **Pick LangMem** if you're already on LangGraph and want memory without a new service.
- **Look elsewhere** if you're not on LangGraph. Also note the last PyPI release (0.0.30) was on 27 October 2025. The GitHub repo (MIT, 1,822 stars on 12 December 2026, about 08:27 UTC) shows a last push on 10 December 2026 at 18:56 UTC (GitHub API, `pushed_at`, which also counts side-branch pushes), so the code moves while releases do not. Check activity before you depend on it.

**Documents.** Since v1.3.0 (24 November 2026) Hindsight also keeps documents in knowledge banks: PDFs and other files stored as written, searched by meaning and keyword, with no LLM at ingest. In Vectorize's own runs it ranks first on LegalBench-RAG (87.2) and second on ViDoRe V3. Memory and document search are different jobs; see [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

## Published benchmark scores, and who ran them

Each vendor's own scores, as of 12 December 2026 (Zep's paper and Letta's blog re-read that day). Vendor-run, different models and judges, so read across rows with care.

| System | LongMemEval S | LoCoMo | BEAM (long histories) | Who ran it |
|---|---|---|---|---|
| Hindsight | 94.6 | 92 | 73.9 at 1M, 64.1 at 10M | Vectorize, run on its own Agent Memory Benchmark (AMB), shown on its [benchmark site](https://benchmarks.hindsight.vectorize.io/) |
| Mem0 Platform | 94.4 | 92.5 | 64.1 at 1M, 48.6 at 10M | Mem0, on its [comparison page](https://mem0.ai/compare/mem0-vs-hindsight) |
| Supermemory | 85.2 with Gemini-3; 81.6 with GPT-4o | not listed | not listed | Supermemory's report, copied in Hindsight's paper (Table 3) |
| Zep | 71.2 with GPT-4o (63.8 with gpt-4o-mini) | not listed | not listed | Zep, in its [paper](https://arxiv.org/abs/2501.13956) (Table 2, Jan 2025); Hindsight's paper copies the 71.2 (Table 3) |
| Letta | not listed | 74.0 with gpt-4o-mini | not listed | Letta, in its [blog](https://www.letta.com/blog/benchmarking-ai-agent-memory) (12 Aug 2025): a file-based agent, not a memory product |
| Cognee | not listed | not listed | 0.79 at 100K, 0.67 at 10M (0-1 scale) | Cognee's [README](https://github.com/topoteretes/cognee), which calls the runs exploratory |

LangMem and Graphiti have no score in the sources checked for this table, so none is shown.

- **Same comparison page:** only the Hindsight and Mem0 rows come from one page, and that page is Mem0's. Its Hindsight figures match Vectorize's.
- **Copied numbers:** the Supermemory row is Supermemory's own report, which Hindsight's paper copies (Table 3). Its judge is GPT-4o or Gemini-3, not the same judge as the others. The Zep row is Zep's own paper, and its LongMemEval setup uses about 1.6k context tokens against 115k for full context (Table 2).
- **Letta's number is a test of files, not of a memory tool.** Letta's blog gives the 74.0 for an agent that searches LoCoMo history stored as files, and says that comparing agent frameworks and memory tools "is like comparing apples to oranges."
- **Other BEAM runs:** past.dev reports 90.65 on BEAM 1M with its own setup (GPT-5.6 Luna answers and judges), so Hindsight does not lead BEAM at every size. Read the [BEAM benchmark notes](/articles/memory-benchmark-statistics/) before you quote a BEAM lead.

### DolphinBench: the one test run by Mem0's team

DolphinBench (arXiv 2609.24971) has a Hermes agent answer 600 questions from months of chat. Mem0's team made and ran it, so Mem0 leads this table. Figures are Table 2 of the paper, read 9 December 2026, for the Hermes agent with GPT-5.6-Luna:

| Memory system | Accuracy (%) | Total cost | Median latency |
|---|---|---|---|
| Mem0 | **70.67** | $96.21 | **37.69 s** |
| Hindsight | 69.50 (disputed, see below) | **$84.65** | 55.31 s |
| Honcho | 68.50 | $142.85 | 44.66 s |
| Built-in Hermes memory | 65.67 | $61.48 | 44.35 s |
| Supermemory | 59.17 | $345.64 | 52.68 s |

Hindsight's team disputes the 69.50 figure: its post says that in this setup no recalled memory reached the agent. Its own run, on Claude Haiku 5.5 with its default recall of 4,096 tokens, scores 71.3% on the same 600 questions (its post of 7 December 2026, Vectorize-run). That is a different model from the table, so the two are not comparable. The fair summary: Mem0 leads this test, and Hindsight is close and cheaper, but slower.

## How active each project is

Stars and the last push, from the GitHub API on 12 December 2026 (about 08:27 UTC, one pull for every row; Hindsight's count moves through the day). Stars show attention, not quality. The last-push column shows whether the code is moving.

| Project | Repository | Stars | Last push (UTC) | What the repo holds |
|---|---|---|---|---|
| Mem0 | mem0ai/mem0 | 70,376 | 11 Dec 2026, 12:50 | Apache 2.0 library and server |
| Hindsight | hindsightai/hindsight (was vectorize-io/hindsight) | 71,054 | 11 Dec 2026, 17:32 | MIT memory server |
| Cognee | topoteretes/cognee | 33,965 | 11 Dec 2026, 19:31 | Apache 2.0 engine |
| Graphiti | getzep/graphiti | 33,496 | 11 Dec 2026, 17:02 | Apache 2.0 graph framework |
| Supermemory | supermemoryai/supermemory | 32,177 | 12 Dec 2026, 05:02 | Plugins and SDKs; the engine is not in this repo |
| Letta | letta-ai/letta | 25,719 | 18 Oct 2026, 22:28 | Apache 2.0 agent runtime; no push since 18 October |
| LangMem | langchain-ai/langmem | 1,822 | 10 Dec 2026, 18:56 | MIT library; last PyPI release 27 Oct 2025 |

Letta's repo has had no push since 18 October, so check its activity before you build on it. Supermemory's stars belong to its public plugin and SDK repo, not to the closed engine behind its hosted API. Zep's own repo (getzep/zep) now holds examples only, so it is left out.

## How to choose a Mem0 alternative

Start from the shape of your memory, not from benchmark charts. Mem0, Supermemory, Zep and Hindsight all publish strong LongMemEval or LoCoMo scores, but with different models and setups. Mem0 itself notes its scores reflect the managed platform, not the open-source SDK. Test on your own conversations. For the stars and package downloads of these memory libraries, see [memory library statistics](/articles/memory-library-statistics/).

| If you need... | Look at |
|---|---|
| Per-user preferences in a chat app, simple API | Mem0 (stay), Supermemory |
| Smallest token cost per retrieval | Mem0 (stay) |
| Long histories (1M+ tokens per user) | Hindsight |
| Graph, temporal recall and consolidation self-hosted, free | Hindsight |
| Memory for coding agents (Claude Code, Codex, Cursor) | Hindsight, Supermemory |
| Facts that change over time, with history | Graphiti, Zep, Hindsight |
| Self-hosted graph memory, open source | Graphiti, Cognee, Hindsight |
| Memory over documents and code | Cognee, Supermemory |
| An agent that edits its own memory | Letta |
| Consolidated beliefs and reasoning over memory | Hindsight |
| Memory inside LangGraph with no new service | LangMem |

Two practical checks before you switch:

1. **Who runs it?** A library (LangMem, Mem0 OSS), a server you deploy (Hindsight, Cognee, Graphiti plus a graph DB), or a hosted API (Zep, Supermemory, Mem0 Platform).
2. **What does a write cost?** Mem0 v3 makes one LLM call per add. Graphiti and Hindsight's default retain also use an LLM to extract facts (Hindsight's `chunks` mode skips it), and Hindsight's consolidation adds more LLM calls. Cognee can extract with a small local model when no LLM key is set. At high message volume, extraction is usually the biggest bill. Hindsight's batch retain mode (`HINDSIGHT_API_RETAIN_BATCH_ENABLED=true`, async retain with OpenAI, Groq or Gemini) sends those extraction calls to the provider's Batch API: 50% less, up to 24 hours, sync retain not covered (its retain docs, read 8 December 2026).

**See also:** [best AI agent memory](/articles/best-ai-memory-framework/) for a verdict by use case, [ai memory pricing](/articles/ai-memory-pricing-compared/) for every product's plans side by side, and [migrate mem0 to hindsight](/articles/migrate-mem0-to-hindsight/).


## FAQ

### What is the best open-source alternative to Mem0?

It depends on what you need. For self-hosted graph or temporal memory, Graphiti (Apache 2.0) and Cognee (Apache 2.0) are the closest fits. For an agent that manages its own memory, Letta. For long histories, or for graph, temporal recall and consolidation all free to self-host, Hindsight (MIT), which leads Mem0 by 9.8 and 15.5 points on BEAM 1M and 10M in Mem0's own comparison. LangMem fits teams already on LangGraph.

### Does open-source Mem0 still have graph memory?

No. Mem0's v2-to-v3 migration guide says 'Graph memory is removed from the open-source SDK' and that OSS has no replacement. Graph memory (entity linking) is now a Mem0 Platform feature, listed only on the Custom plan on Mem0's pricing page, checked 10 December 2026.

### Is Mem0 free?

The Mem0 library and self-hosted server are Apache 2.0 and free to run. The hosted Mem0 Platform has a Free plan. Its pricing page (read 11 December 2026, raw HTML) says: for the first 30 days, 10,000 adds and 1,000 retrievals a month with Mem0 paying for the model calls; with your own LLM key, 50,000 adds and 10,000 retrievals a month. Past those limits, usage is billed, up to a monthly cap you set. Graph memory and higher limits are on sales-led Custom plans. Its comparison pages say 'Starting from $19/month'. Mem0 has not settled the paid price on its own pages, so we give no Mem0 paid price.

### Which Mem0 alternative is cheapest?

Self-hosting is free for Hindsight, Graphiti, Cognee and LangMem, so you pay only for LLM calls and the database. Hindsight needs PostgreSQL and Graphiti needs a graph database. On hosted plans, Cognee's Standard plan is $0 with $10 of free usage to start, then $0.10 per 1M tokens. Zep's free plan gives 10,000 credits a month. Mem0's free plan gives 10,000 adds a month for the first 30 days with Mem0 paying for the model calls, and 50,000 adds a month with your own LLM key (its pricing page, read 11 December 2026). Prices from each vendor's pricing page, read 10 to 12 December 2026.

### Is Hindsight's benchmark lead over Mem0 fair?

Read it with care. The BEAM and LongMemEval rows come from Mem0's own comparison page (Mem0 Platform) and from Hindsight's own site, so neither is independent. In DolphinBench, a test run by Mem0's team (arXiv 2609.24971, read 9 December 2026), Mem0 scores 70.67% and Hindsight 69.50%, with Hindsight cheaper ($84.65 against $96.21) but slower (55.31 s against 37.69 s median). Hindsight's team disputes the 69.50 figure: it says that in this setup no recalled memory reached the agent. Its own run on Claude Haiku 5.5 scores 71.3%, a different model, so it doesn't compare with the table.

### Which Mem0 alternative can run fully on a local model?

Hindsight and Cognee. Hindsight's server works with 25+ LLM providers, including Ollama, LM Studio and llama.cpp, and its self-hosted embedding default is a local model (BAAI/bge-small-en-v1.5). Its decision model, hs-decide-1-flash (0.8B), has open weights you can run yourself. Cognee's README says since v1.6 (September 2026) it can build and search text memory with local models and no LLM key. Mem0's open-source library also runs on Ollama, with a local Qdrant store. Zep's self-hosting is enterprise-only.

### Is Honcho a Mem0 alternative, and can I self-host it?

Yes, for peer-centric memory. Honcho models users, agents, groups and projects as 'peers' and reasons over their stored messages in the background. Its code is AGPL-3.0 (its README and GitHub API, read 12 December 2026), so a modified copy run as a network service must publish its changes. Self-hosting needs PostgreSQL with the pgvector extension; a managed service is at api.honcho.dev. In DolphinBench, a test run by Mem0's team, Honcho scores 68.50%, against Mem0's 70.67% and Hindsight's 69.50%, at $142.85 total cost against Hindsight's $84.65 (arXiv 2609.24971, Table 2). Honcho's README calls its own results a 'Pareto Frontier'; that is its claim, not a test we ran.

### Can I move my Mem0 memories into Hindsight?

Yes, but as a re-import, not a copy. Hindsight has no official import tool from Mem0 (checked its docs and README, 3 December 2026). Export the memories from Mem0 first, then load them with batch retain. By default retain does not store the text as written: it splits it, an LLM extracts facts, and those facts are stored, so the import costs LLM calls. Set each item's timestamp to the old date and reuse a document_id so a re-run does not duplicate. The steps are on the migrate page.

