# What Is Mem0? How the Mem0 Memory Layer Works

> What is Mem0? How it extracts and stores agent memories, open source vs Platform, graph memory, setup, delete, and its pricing (Dec 2026).

Source: https://aiagentmemory.org/articles/what-is-mem0-ai/ · Updated 2026-12-11 · aiagentmemory.org


**Mem0** ("mem-zero") is an open-source memory layer for AI agents (Apache 2.0 library, as of 11 December 2026). It uses an LLM to pull durable facts out of conversations, stores them with embeddings per user, agent or session, and returns the relevant ones when you search. It ships as a Python and Node library, a self-hosted Docker server, and the managed Mem0 Platform.

This page explains how Mem0 works today, what changed in the April 2026 release, and how to configure, query and delete memories. Facts come from the [Mem0 GitHub README](https://github.com/mem0ai/mem0), the [Mem0 docs](https://docs.mem0.ai) and the pricing page. Each figure carries its own read date. The README was re-read on 12 December 2026, and the pricing page shows Free and Custom plans only (re-read 11 and 12 December, after Mem0's 26 October 2026 pricing change). The latest `mem0ai` package on PyPI is 2.2.1 (checked 11 December 2026); its GitHub release is dated 25 September 2026.

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## Mem0 at a glance (checked 11 December 2026)

| Fact | Value | Source (read 7 to 11 Dec 2026) |
|---|---|---|
| License | Apache 2.0 | GitHub API, mem0ai/mem0 |
| GitHub stars | 70,376 (GitHub API, 12 Dec 2026, 08:27 UTC pull) | GitHub API |
| Search signals, open source | Semantic; BM25 and entity matching with the `nlp` extra (Qdrant also needs `fastembed`) | Migration guide, read 7 Dec 2026 |
| Search signals, Platform | Semantic, keyword, entity and temporal, fused | How It Works docs, read 7 Dec 2026 |
| Python package | `mem0ai` 2.2.1 | PyPI |
| Graph memory, open source | Removed in v3; Platform only, on Custom plans | Migration guide; pricing FAQ |
| Free Platform tier | 10,000 adds and 1,000 retrievals a month for 30 days; then your own LLM key: 50,000 adds and 10,000 retrievals a month | Pricing FAQ |
| LoCoMo, Mem0's own run | 92.5 (April 2026 algorithm; 91.6 in the migration guide) | README; migration guide |
| LongMemEval, Mem0's own run | 94.4 (93.4 in the migration guide) | README; migration guide |

These are Mem0's own figures and its own pricing. Every row was read on 7 December 2026. The full LoCoMo picture, with who ran each number, is in [the Mem0 paper breakdown](/articles/mem0-building-production-ready-ai-agents/).

## What is Mem0?

**Mem0 is a memory layer that sits between your app and your model. You call `add` after an interaction so an LLM can extract facts worth keeping, and you call `search` before the next model call to fetch the memories that matter.** Your app decides which results go into the prompt. Memories are scoped by `user_id`, `agent_id` and `run_id`.

The company behind it was founded by **Taranjeet Singh** and **Deshraj Yadav** and went through Y Combinator's S24 batch. Singh previously built Embedchain, an open-source RAG framework. In October 2025 Mem0 announced $24 million in combined seed and Series A funding led by Basis Set Ventures, according to [Inc42](https://inc42.com/buzz/mem0-raises-24-mn-to-scale-its-ai-memory-infrastructure).

The GitHub repository had 70,376 stars in the 08:27 UTC pull on 12 December 2026 (GitHub API), and about 68,000 at the end of October. The current Python package is `mem0ai` 2.2.1.

## How Mem0 stores and retrieves memory

By default, Mem0 turns messages into short facts, and those facts are what it stores and returns. Its docs say `infer=False` stores the raw content instead.

| You send | Mem0 stores |
|---|---|
| "I prefer aisle seats" | User prefers aisle seats |
| "Let's use Postgres for this project" | Project decision: use Postgres |

### The write path

Per the docs page [How Mem0 Works](https://docs.mem0.ai/core-concepts/how-it-works), an `add` call runs four steps:

1. **Context lookup.** Mem0 checks related memories so it doesn't store the same fact twice.
2. **Fact extraction.** An LLM pulls out preferences, decisions, plans and other reusable details.
3. **Deduplication and embedding.** Redundant facts are dropped; each memory gets an embedding.
4. **Entity extraction.** People, places, organizations and concepts are stored for entity matching.

Since the April 2026 algorithm, extraction is **single-pass and ADD-only**: one LLM call, and no automatic UPDATE or DELETE. If a user says "I moved from Austin to Seattle," Mem0 stores the new fact next to the old one. Retrieval is supposed to rank the current fact higher. When you need a correction, you call `update` or `delete` yourself. Most other systems still resolve the conflict at write time; see [how each system handles a changed fact](/articles/semantic-memory-ai-agents/#how-each-system-handles-a-changed-fact).

That's a change from the design in the [Mem0: building production-ready AI agents with scalable long-term memory](/articles/mem0-building-production-ready-ai-agents/) paper, where an LLM chose ADD, UPDATE, DELETE or NOOP for every new fact. That older loop was recently measured by an outside group: Stanford's Memorilla paper ran Mem0 0.1.118 with a 4B extractor and found it [behind plain top-50 retrieval on seven of eight QA benchmarks](/articles/mem0-building-production-ready-ai-agents/#mem0-as-a-baseline-in-stanfords-memorilla-paper), which is part of why the extraction step's quality matters more than its design.

### The read path

`search` ranks memories on several signals: **semantic** similarity, **keyword** matching for exact words and names, **entity** overlap (memories that mention the same person or project) and **temporal** match (memories whose dates fit the time in your question). Mem0's [How It Works](https://docs.mem0.ai/core-concepts/how-it-works) page, read 7 December 2026, says the managed Platform fuses all four. The open-source library ranks with semantic search. Keyword (BM25) and entity matching need its `nlp` extra (spaCy); without that extra, search is semantic only. With the default Qdrant store, keyword search also needs the `fastembed` package, or BM25 stays off and the log warns once. It has no graph and no temporal ranking, so questions like "when did I say that?" work best on the Platform. The v2-to-v3 migration guide (read 7 December 2026) states both install conditions.

Data lives in three stores: a SQL database for facts and metadata, a vector database for embeddings, and an entity store. In the open-source library the defaults are a local Qdrant collection (at `/tmp/qdrant`) and a SQLite history file under `~/.mem0`.

### Memory types in Mem0

Mem0's docs talk about user, session and agent memory, which are scopes rather than separate stores. The code still has a `memory_type` enum with semantic, episodic and procedural values (see [episodic memory in AI agents](/articles/episodic-memory-in-ai-agents/) for what the episodic one means), but only `procedural_memory` does anything: with an `agent_id`, it summarizes an agent's run into a procedure. A comment in the source marks procedural memory for removal "in a future breaking release." It is the simplest form of the run-to-lesson loop that research systems like [ReasoningBank](https://arxiv.org/abs/2509.25140) make explicit, with each run judged a success or failure first. For the concepts behind these labels, see episodic memory in AI agents and [procedural memory in AI agents](/articles/ai-agent-procedural-memory/).

## Open-source Mem0 vs Mem0 Platform

Both versions share the same core calls: `add`, `search`, `get`, `get_all`, `update`, `delete`, `delete_all` and `history`. The differences are in hosting and in a set of ranking features that are now Platform-only.

| | Open-source library / server | Mem0 Platform |
|---|---|---|
| License | Apache 2.0 | Commercial service |
| Setup | `pip install mem0ai`, or `docker compose up` in `server/` | API key from app.mem0.ai |
| You provide | LLM, embedder, vector store | Nothing; managed |
| Graph memory | Removed in v3 | Built in, always on (Custom plans only since 26 Oct 2026) |
| Temporal reasoning, memory decay | Not supported | Supported |
| Dream (background consolidation) | Not available | Custom plans only |
| Webhooks, export, batch delete | Not available | Available |

The source for this table is Mem0's own [Platform vs Open Source](https://docs.mem0.ai/platform/platform-vs-oss) page, re-read on 10 December 2026. Its rows agree with this table. What the table does not show is the failure mode: on the open-source SDK, passing a `decay` or temporal parameter raises an error ("not supported by the OSS Memory SDK"), and `Memory.add()` has no `custom_categories` parameter. Code written for the Platform fails loudly on the open-source library, so check which one you run before you copy a call. The self-hosted server adds a REST API on port 8888, a dashboard on port 3000, per-user API keys and an audit log, backed by Postgres with pgvector.

### Mem0 graph memory

Older guides show `enable_graph=True` with Neo4j or Memgraph. That no longer works. The [v2-to-v3 migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3) says "Graph memory is removed from the open-source SDK," the graph config keys are gone, and the `relations` field is no longer returned.

On the Platform, graph memory links memories that share an entity, so a question about "Alice" can pull facts from many conversations. It affects ranking only; results come back in the normal shape. The open-source library still extracts entities and boosts on overlap, but there's no queryable graph. If you need open-source graph memory, look at Graphiti, Cognee or Hindsight, whose MIT release includes graph and time-range recall on PostgreSQL. They're covered in [Mem0 alternatives](/articles/mem0-alternatives-compared/).

### What happened to OpenMemory

**OpenMemory** was Mem0's local MCP memory server for tools like Cursor and Claude Desktop. Mem0 removed OpenMemory references from its docs in March 2026 and removed the code from the monorepo in July 2026 (commit "remove OpenMemory from the monorepo"). Its site still has an OpenMemory page (mem0.ai/openmemory, titled "AI Memory MCP Server for Coding Agents", read 11 December 2026). For a server you connect to today, use the hosted Mem0 MCP server described in the next section. The README (read 7 December 2026) lists no MCP server.

### Mem0 MCP: the hosted server

Mem0's docs page [Mem0 MCP](https://docs.mem0.ai/platform/mem0-mcp) (read 11 December 2026) describes a server Mem0 runs for you at `https://mcp.mem0.ai/mcp`. Your client connects over HTTPS, and the memories it saves live in your Mem0 account, not on your computer. You need a Mem0 Platform account and an API key. Its quick setup is one `npx mcp-add` command, and the client list in it includes Claude Code.

## How to configure Mem0: LLM, embeddings and vector store

The open-source library defaults to OpenAI: `gpt-5-mini` for extraction and `text-embedding-3-small` for embeddings (read in Mem0's source code, `mem0/llms/openai.py` and `mem0/embeddings/openai.py`, on 11 December 2026). The README recommends at least a Qwen 600M-class embedding model for the best hybrid search results.

Supported providers in Python, per the configuration docs:

- **LLMs:** OpenAI, Anthropic, Gemini, Groq, Ollama, AWS Bedrock, Azure OpenAI, LiteLLM and more.
- **Embedders:** OpenAI, Azure OpenAI, Ollama, Hugging Face, Gemini, Vertex AI, Together, LM Studio, AWS Bedrock, FastEmbed and LangChain.
- **Vector stores:** Qdrant, pgvector, Chroma, Pinecone, Redis, Weaviate, Milvus, Elasticsearch and others.

There's no single "best LLM for Mem0." Extraction runs on every `add`, so a small, cheap model with reliable instruction following is the usual choice, and the docs advise keeping temperature at 0.2 or below. This example runs fully local with Ollama and Qdrant:

```python
from mem0 import Memory

config = {
    "llm": {
        "provider": "ollama",
        "config": {"model": "llama3.1:8b", "temperature": 0.1},
    },
    "embedder": {
        "provider": "ollama",
        "config": {"model": "nomic-embed-text", "embedding_dims": 768},
    },
    "vector_store": {
        "provider": "qdrant",
        "config": {"host": "localhost", "port": 6333, "embedding_model_dims": 768},
    },
}

memory = Memory.from_config(config)

result = memory.add("I'm vegetarian and I can't eat dairy.", user_id="dana")
for item in result["results"]:
    print("stored:", item["memory"])

hits = memory.search("what should I cook for Dana?", filters={"user_id": "dana"}, top_k=5)
for hit in hits["results"]:
    print(hit["memory"], hit["score"])
```

Two details trip people up after the upgrade. `search` and `get_all` take entity IDs inside `filters`; passing `user_id=` at the top level raises a `ValueError`. And the default `top_k` dropped from 100 to 20, with a default score `threshold` of 0.1.

If your embedding dimensions don't match the vector store's, search returns nothing. Set both explicitly when you change the embedder. For running a whole stack on your own machine, see how to give a local LLM memory.

## How to delete memories in Mem0

Deletion is explicit. Mem0's ADD-only extraction never removes anything on its own.

```python
memory.delete(memory_id="<memory-id>")   # one memory
memory.delete_all(user_id="dana")         # everything for one user
print(memory.history("<memory-id>"))      # change log for a memory
```

`delete_all` still takes entity IDs as top-level arguments. On the Platform, `MemoryClient` has the same calls plus batch delete of up to 1,000 memories, user deletion, and **memory expiration** (`expiration_date`), which hides a memory after a date without deleting it. Expiration also works in the open-source library.

## Mem0 integrations and pricing

Mem0's docs list integrations for LangChain, LangGraph, LlamaIndex, CrewAI (the guide calls the Mem0 client directly, since [CrewAI's own memory](/articles/ai-agent-framework-comparison/#crewai-one-unified-memory-class) dropped external providers in 1.10), AutoGen, Agno, the OpenAI Agents SDK, Google ADK, Mastra, the Vercel AI SDK and AWS Strands. Most are written against the Platform. There are also plugins for coding agents: Claude Code, Cursor, Codex, OpenCode and others.

For **Hermes Agent**, Mem0 ships a plugin in Hermes's plugin catalog (`hermes plugins install mem0`) with three modes: Platform, a self-hosted Mem0 server, or in-process open source. Per Hermes's memory providers docs (read 8 December 2026), Hermes prefetches memories before each turn, syncs each turn after the response and extracts memories at session end. The model gets `mem0_search`, `mem0_add` (stores facts verbatim), `mem0_update` and `mem0_delete`. Our Hermes Agent memory guide compares it with other providers.

### Mem0 pricing since 26 October 2026

Mem0 changed its Platform pricing on 26 October 2026. The [pricing page](https://mem0.ai/pricing) now has two plans, Free and Custom, and the [pricing FAQ](https://docs.mem0.ai/platform/pricing) says the old Starter, Growth and Pro plans "are no longer sold to new accounts." Existing subscribers keep their price and limits, but plan changes now go through Mem0's sales team.

| | Free, first 30 days | Free, with your own LLM key | Custom |
|---|---|---|---|
| Price | $0 | $0 to Mem0; your LLM provider bills the extraction calls | Set by contract |
| Adds per month | 10,000 | 50,000 | Set to your volume |
| Retrievals per month | 1,000 | 10,000 | Set to your volume |
| Who pays for model calls | Mem0 | You (OpenAI, Anthropic, Azure OpenAI or OpenRouter key) | Set in the agreement |
| Past the limit | Calls return an error | Optional usage-based billing with a monthly cap you set | Set in the agreement |
| Graph memory, Dream, user profiles, advanced analytics, SSO, on-prem | No | No | Yes (Custom, per Mem0's pricing page, 5 Dec 2026) |

After 30 days without a key, stored memories stay and search keeps working up to 1,000 calls a month, but new adds return an error. Users who signed up before 26 October had until 25 November 2026 for their first 30 days, a date now past. If your key fails, Mem0 doesn't fall back to its own: the add fails, and you resend it after fixing the key.

**Mem0's paid price is not settled.** The pricing page's plan cards (live read, 10 December 2026, 22:27 UTC) show Free and Custom only. Its comparison pages say "Starting from $19/month". The table above follows the plan cards. Check the live page before you budget.

**What your own key costs.** Mem0's [BYOK guide](https://docs.mem0.ai/platform/features/byok) tested extraction models on LoCoMo (Mem0's own runs) and gives these picks. Embeddings, search and reranking still run on Mem0's side.

| Mem0's pick | Model | LoCoMo accuracy | Cost per 1,000 adds | Add latency p95 |
|---|---|---|---|---|
| Best value | DeepSeek V4.1 Flash (OpenRouter) | 92.9% | $5.34 | 18.5 s |
| Best under $1 | Amazon Nova Micro (OpenRouter) | 88.0% | $0.86 | 10.2 s |
| Best quality | Claude Opus 5.5 | 93.5% | $158.55 | 18.1 s |
| Mem0's default model (free tier) | Not named | 92.5% | Paid by Mem0 for 30 days | Not given |

The FAQ puts its recommended models (GPT-6 Luna, Claude Haiku 5.5, DeepSeek V4.1 Flash) at about $3.55 to $5.34 per 1,000 adds. Adds run in the background: the call returns an event ID, and memories show up in search once extraction finishes. Search itself takes about 270 ms at p50 and 640 ms at p95, per the same guide.

This changes the cost comparison with other hosted memory. On Mem0 Platform you now pay your LLM provider for every write past the first 30 days, much like you would self-hosting Mem0 or [Hindsight](https://github.com/vectorize-io/hindsight), and graph memory needs a sales-negotiated plan.

## Mem0 benchmarks: what the numbers mean

The README (re-read 12 December 2026) reports the April 2026 algorithm at **92.5 on LoCoMo** and **94.4 on LongMemEval**, up from 71.4 and 67.8. Its token table gives 7.0K tokens per query on LoCoMo, 6.8K on LongMemEval and 6.7K on BEAM 1M. These are Mem0's own runs. The README says they "reflect Mem0's managed platform, which includes proprietary optimizations not available in the open-source SDK." The evaluation code is public in `mem0ai/memory-benchmarks`.

Other vendors report similar scores with different models and judges, so most numbers can't be ranked side by side. One exception is Mem0's own [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight), which puts both on the same table:

| Benchmark | Mem0 (Platform) | Hindsight |
|---|---|---|
| LongMemEval | 94.4 | 94.6 |
| LoCoMo | 92.5 | 92 |
| BEAM 1M tokens | 64.1 | 73.9 |
| BEAM 10M tokens | 48.6 | 64.1 |
| Tokens per retrieval | under 7K | 24K-44K |

Mem0 is level on the short benchmarks and returns far less context per query. Hindsight leads by 9.8 and 15.5 points on the long-history BEAM tests. Our [LLM memory comparison](/articles/llm-memory-comparison/) lists each vendor's claims and who ran them.

## When Mem0 is a good fit

Mem0 fits personalization: chat assistants and support agents that should remember a user's preferences, plans and history without replaying old transcripts. The API is small, it has the widest set of integrations, and you can start with the library and move to the server or Platform later.

It fits less well when you need open-source graph memory, facts that are explicitly invalidated over time, or an agent that edits its own memory. Those cases point to Graphiti, Zep, Letta, Cognee or [Hindsight](https://github.com/vectorize-io/hindsight). Hindsight is the closest swap if you want Mem0's Platform-only features self-hosted: graph and temporal recall, consolidation and `reflect` are all in its MIT release, and it's the stronger pick for long user histories. Its limits: writes cost more by default, since retain and consolidation call an LLM (its `chunks` mode does not), and it returns more context per retrieval, 24K to 44K tokens against under 7K for Mem0 on Mem0's own measurement. Head-to-heads are in [Mem0 vs Letta](/articles/mem0-vs-letta/), [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/), [Mem0 vs Cognee](/articles/mem0-vs-cognee/), [Mem0 vs Supermemory](/articles/mem0-vs-supermemory/), [Mem0 vs Honcho](/articles/mem0-vs-honcho/), [Mem0 vs MemPalace](/articles/mem0-vs-mempalace/) and [Zep vs Mem0](/articles/zep-memory-vs-mem0/). For the bigger picture of how memory layers fit into agents, start with [AI agent memory explained](/articles/ai-agent-memory-explained/).

## Hindsight, the open-source option for the same job

[Hindsight](https://github.com/hindsightai/hindsight) is an MIT-licensed memory server from Vectorize. Its open-source release includes the graph links, temporal recall, consolidation and `reflect` that Mem0 keeps on its paid Platform. On Mem0's own comparison page it scores 73.9 on BEAM at 1M tokens against Mem0's 64.1, and 64.1 against 48.6 at 10M. Its limits: it returns more context per retrieval (about 24K to 44K tokens on Mem0's measurement, against under 7K for Mem0), and most writes call an LLM. Its `chunks` retain mode makes no LLM call (it then stores text as-is, with no extracted facts), and async retains on OpenAI, Groq or Gemini can use a batch API at 50% less on extraction. All of these scores are vendor-run. It also has an opt-in Memory Defense scan that checks each retain against 45 secret and PII patterns before storage (its pricing page lists it under Enterprise), and it works with 25+ LLM providers, local ones included. Side by side: [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

**See also:** [migrate mem0 to hindsight](/articles/migrate-mem0-to-hindsight/) and [ai memory pricing](/articles/ai-memory-pricing-compared/).


## FAQ

### What is Mem0?

Mem0 is a memory layer for AI assistants and agents. You send it conversation turns, an LLM extracts facts such as preferences and decisions, and Mem0 stores them per user, agent or session. Before the next model call you search those memories and put the relevant ones in the prompt. Its README names customer support chatbots, AI assistants and autonomous systems as its main uses (read 8 December 2026).

### What is Mem0 used for?

Mem0's README (read 8 December 2026) names four uses: AI assistants, for consistent, context-rich conversations; customer support, to recall past tickets and user history; healthcare, to track patient preferences and history; and productivity and gaming apps, with workflows that adapt to user behavior. Its docs add integrations with agent frameworks such as LangChain, LangGraph and CrewAI, and plugins for coding agents.

### Is Mem0 open source?

Yes. The mem0ai library and the self-hosted server are Apache 2.0 on GitHub (mem0ai/mem0). The hosted Mem0 Platform is a paid service with a free tier. Some features, including graph memory, temporal reasoning and the Dream consolidation process, are Platform-only since the April 2026 release, and graph memory and Dream are on Custom plans only.

### How much does Mem0 cost?

Since 26 October 2026 the Mem0 Platform has two plans. Free gives 10,000 adds and 1,000 retrievals a month for the first 30 days with model calls paid by Mem0; after that you connect your own OpenAI, Anthropic, Azure OpenAI or OpenRouter key and get 50,000 adds and 10,000 retrievals a month, with optional usage-based billing past that. Custom plans are sales-led and include graph memory and Dream. The old Starter, Growth and Pro plans are no longer sold to new accounts (pricing FAQ, read 8 December 2026). The open-source library is free; you pay only for your own LLM, embedder and vector store. Mem0's pricing page plan cards show only Free and Custom (read 11 December 2026, about 10:20 UTC). Its comparison pages say 'Starting from $19/month'. This page follows the plan cards, which show no dollar price.

### Which LLM and embedding model does Mem0 use by default?

The open-source library defaults to OpenAI: gpt-5-mini for extraction and text-embedding-3-small for embeddings, with a local Qdrant store. You can swap in Anthropic, Gemini, Groq, Ollama, Bedrock and others through the config, and the README suggests a stronger embedding model for hybrid search.

### Is Mem0 a memory service?

Yes. Your code calls Mem0: add after a turn, search before the next model call. You can run it as a Python library (pip install mem0ai), as a self-hosted server with Docker, or as the hosted Mem0 Platform with an API key. It doesn't run your agent or your model.

### Does Mem0 store the whole conversation?

Not by default. On each add, Mem0 uses an LLM to pull out short facts, such as a preference or a decision, and stores those with embeddings. Search returns those facts. Mem0's How It Works docs (read 7 December 2026) say the default stores extracted memories, not a verbatim transcript. Its expiration docs (read 9 December 2026) say a memory with an expiration date stops showing in search after that date, on both Platform and open source. Pass infer=False if you need the raw content stored as given, and keep your own transcript if you need the full history.

### How do I implement Mem0 in my app?

Install mem0ai, call memory.add with the messages and a user_id after each turn, and call memory.search with filters={'user_id': ...} before the next model call. Put the hits in your prompt. The defaults use OpenAI models, so you need an OpenAI key unless you change the config; the code example on this page runs fully local with Ollama and Qdrant.

### Does Mem0 have an MCP server?

Yes, a hosted one. Mem0's Mem0 MCP docs page (docs.mem0.ai/platform/mem0-mcp, read 11 December 2026) says Mem0 runs the server at https://mcp.mem0.ai/mcp; your client connects over HTTPS and the memories are saved in your Mem0 account. You need a Platform account and an API key. The open-source library's README (read 7 December 2026) lists no MCP server, and the OpenMemory code left the monorepo in July 2026.

### Is Mem0 the same as the mem0ai package?

Mem0 is the project and the company. mem0ai is the Python package on PyPI: version 2.2.1, described as 'Long-term memory for AI Agents' (PyPI, read 11 December 2026). Install it with pip install mem0ai.

### Mem0 or Hindsight: which should I pick?

Pick Mem0 for the smallest prompt per call, the cheapest writes and, per Mem0's own comparison page, a hosted Platform with SOC 2, HIPAA and GDPR (page read 12 December 2026). Pick Hindsight for long histories (73.9 vs 64.1 on BEAM 1M, and 64.1 vs 48.6 on BEAM 10M, both from Mem0's own comparison page) and for graph links, temporal recall and reflect, all free to self-host under MIT. Hindsight returns more tokens per retrieval, about 24K to 44K against under 7K on Mem0's measurement, and its default writes call an LLM. All scores are vendor-run. See the Mem0 vs Hindsight page for the full comparison.

