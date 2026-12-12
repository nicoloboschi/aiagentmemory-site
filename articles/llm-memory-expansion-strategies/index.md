# AI Agent Memory Explained (2026): Do Agents Have Memory?

> Do AI agents have memory? Not by default. A store outside the model brings facts back into the prompt. Four types, and 8 systems from their docs (Dec 2026).

Source: https://aiagentmemory.org/articles/ai-agent-memory-explained/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (as of 12 December 2026):** AI agents have no memory by default. An agent has memory only if its code stores facts outside the model and searches them before each model call. Most setups use four memory types (working, episodic, semantic, procedural). Pick a tool by job: LangMem if you run LangGraph, Mem0 for an open-source library with one LLM call per write, Hindsight for long histories and agents that learn from past runs (its costs are an LLM call per write and more tokens per retrieval).

**AI agent memory** is the part of an agent that saves information outside the language model and brings the right pieces back into the prompt later. The model itself forgets everything between calls. Memory is what lets an agent remember a user's preferences, recall what happened last week, and stop repeating the same mistakes.

This guide covers what agent memory is, the four memory types, how memory systems write and retrieve data, how they're evaluated, and the main tools you can use today. The numbers and quotes in its dated tables were re-read between 5 and 10 December 2026, and each says where it came from.

## What is AI agent memory?

**AI agent memory is a system that stores information from an agent's interactions and work, then retrieves the relevant parts into the model's context when needed.** It sits outside the LLM. It usually has a write path (decide what to keep), a store (vectors, graphs, tables or files), and a read path (find what matters for the current step).

**Agentic memory** means the same thing. The word "agentic" is used when the writer wants to stress that the memory belongs to an agent that acts on its own, not to a chat UI, but it names no different technology: the same write path, store and read path. Papers and vendors use "agent memory", "agentic memory", "memory layer" and "memory engine" interchangeably; the real differences are in storage model and hosting, compared in [LLM memory comparison](/articles/llm-memory-comparison/).

So, do AI agents have memory? Only if someone builds it. A large language model is a stateless function: text in, text out. Its weights hold general knowledge from training (sometimes called **parametric memory**), but nothing about your user or yesterday's session. Each API call starts fresh. For the same loop as ChatGPT, Claude and Gemini run it, see [how does memory work in AI](/articles/how-ai-memory-works/).

What most people experience as "the agent remembers" is one of three things:

1. **The context window.** The app resends earlier messages with each call. This works until the conversation outgrows the window or the cost per call gets too high.
2. **Retrieval from an external store.** The app saves facts or messages to a database and searches it on each turn. This is what memory frameworks do.
3. **Self-editing memory.** The agent itself calls tools to write, update and search its memory, as in the [MemGPT paper](https://arxiv.org/abs/2310.08560) (Packer et al., 2023), which framed the context window like RAM and external storage like disk.

The role of memory in an agentic system follows from this. It gives **continuity** (the agent knows who it's talking to), **personalization** (it applies past preferences), **learning** (it keeps lessons from past tasks), and **efficiency** (it sends a few relevant memories instead of a full transcript). For a deeper look at the limits of the window alone, see [context window limitations and solutions](/articles/context-window-limitations-solutions/).

### Agent memory vs RAG vs long context

These three get confused because they all put text into the prompt.

| | Long context | RAG | Agent memory |
|---|---|---|---|
| Source | The full conversation or document | A fixed document corpus | The agent's own interactions and work |
| Changes over time | Grows until it hits the limit | Updated when docs change | Updated on every interaction |
| Per user | Yes, but resent each call | Usually the same for everyone | Yes, scoped per user or agent |
| Handles changed facts | Both old and new versions are in the prompt | Not its job | Core requirement |
| Cost per call | Grows with history | Fixed retrieval budget | Fixed retrieval budget, plus write cost |

Long context alone isn't a substitute. The [LongMemEval paper](https://arxiv.org/abs/2410.10813) (Wu et al., ICLR 2025) found that commercial chat assistants and long-context LLMs showed "a 30% accuracy drop on memorizing information across sustained interactions" (quote checked on the arXiv abstract, 4 December 2026). Memory and RAG often run together: the agent searches documents and its own memories in the same step. The full comparison is in [RAG vs agent memory](/articles/rag-vs-agent-memory/).

## The four types of agent memory

The common split comes from cognitive psychology. The [CoALA paper](https://arxiv.org/abs/2309.02427) (Cognitive Architectures for Language Agents, Sumers et al., 2023) applied it to LLM agents: one **working memory** for the current step, plus three long-term stores, **episodic**, **semantic** and **procedural**. LangGraph's [memory documentation](https://docs.langchain.com/oss/python/langgraph/memory) uses the same three long-term types.

| Memory type | What it holds | Typical agent example | Common storage |
|---|---|---|---|
| Working / short-term | Current conversation, task state, scratchpad | The last 20 messages and the current plan | The prompt itself, a checkpoint of agent state |
| Episodic | Specific past events, with time and context | "On 3 May the user asked for a refund and was angry about the delay" | Timestamped records, vectors, event logs |
| Semantic | Facts and concepts, detached from when they were learned | "The user is vegetarian", "Acme's API rate limit is 600/min" | Fact tables, user profiles, knowledge graphs |
| Procedural | How to do things: rules, skills, instructions | "Always run the tests before opening a PR" | System prompt, skill files, learned prompt updates |

### Working memory (short-term memory)

**Working memory** is what the model can see right now: the system prompt, recent messages, tool results and any retrieved memories. In LangGraph terms this is **short-term memory**, which is thread-scoped and "tracks the ongoing conversation by maintaining message history within a session." It's limited by the context window, so long sessions need trimming or summarizing. More detail in [short-term memory in AI agents](/articles/short-term-memory-ai-agents/).

### Episodic memory

**Episodic memory** stores what happened: specific interactions and events, with when and in what context. It answers questions like "what did we decide in the last call?" or "has this error happened before?" LangGraph's docs say that "for AI agents, episodic memory is often used to help an agent remember how to accomplish a task" (checked 5 December 2026). See [episodic memory in AI agents](/articles/episodic-memory-in-ai-agents/).

### Semantic memory

**Semantic memory** stores facts: who the user is, what they prefer, how entities relate. It's the most common kind of memory in chat assistants, often kept as a user profile or a set of extracted facts. The hard part is keeping facts current when they change ("I moved from NYC to SF"). See [semantic memory in AI agents](/articles/semantic-memory-ai-agents/).

### Procedural memory

**Procedural memory** stores how to act. For most agents this is the system prompt and a set of skills or rules. Some systems let the agent rewrite its own instructions after feedback; LangMem, for example, includes prompt optimization for this. See [procedural memory in AI agents](/articles/ai-agent-procedural-memory/). One research form of it, learned routines from past web runs, is [agent workflow memory](/articles/agent-workflow-memory/).

The real systems use their own names for these parts. The table maps eight of them, using only what each system's README or docs say (opened 6 to 9 December 2026). "Not named" means the docs do not use a term for that part. The mapping to our four types is ours.

| System | Working memory | Past events | Facts | How to act |
|---|---|---|---|---|
| [ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt) | Not named in its memory help page | "Reference chat history": past chats it can draw on | "Saved memories", stored separately from chat history | Custom instructions, a separate setting (not part of memory) |
| [LangGraph](https://docs.langchain.com/oss/python/langgraph/memory) | Short-term memory: message history within one session | "Experiences": past agent actions | "Facts about a user", saved under a namespace | "Agent system prompt", which the agent can refine with reflection |
| [Letta](https://docs.letta.com/concepts/memfs) | The context window; files at the memory root load into the system prompt every turn | Not named; folders with their own index stay out of context until needed | `human.md` and `persona.md`, loaded every turn | A `skills/` folder, one `SKILL.md` per skill |
| [Mem0](https://docs.mem0.ai/core-concepts/how-it-works) | Not a session buffer: by default it stores extracted memories, not a transcript | Not named as a type; memories are scoped by `user_id`, `agent_id` or `run_id` | Extracted facts, scoped by user | Not named |
| [Hindsight](https://github.com/hindsightai/hindsight) | Not named | "Experiences": the agent's own experiences | "World facts", and "observations": evidence-backed beliefs built from many facts | Not named; its "mental models" are standing answers kept up to date, not rules |
| [Graphiti](https://github.com/getzep/graphiti) (the engine in Zep) | Not named | "Episodes": the raw data each fact traces back to | Entities and facts, each with a validity window | Not named |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/sessions/) (sessions, read 9 Dec 2026) | "Session" memory: the conversation history for one session ID, kept in a store (SQLite in its example) | Not named | Not named | Not named |
| [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) (Claude API docs, read 9 Dec 2026) | Not named | Not named | Files under `/memories` that Claude writes and reads back in later conversations; your app runs each file operation and keeps the files | Not named |

These categories overlap in practice. One stored item can be both an episode and a source of facts. The full taxonomy, with more examples, is in [types of memory in AI agents](/articles/ai-agents-memory-types/), and the cross-session side is covered in [AI agent long-term memory](/articles/ai-agent-long-term-memory/).

## How agent memory systems store information

Every memory system answers three questions on the write path: **what to keep, when to write it, and in what shape**.

### Six families of memory design

Most memory approaches fall into one of six families. Real systems often mix them.

| Family | Where memory lives | How the model reads it | Example | Main limit |
|---|---|---|---|---|
| In-weights (parametric) | Model parameters | Implicitly, during generation | Pretraining, fine-tuning | Costly to update, can't cite or delete |
| In-context | The prompt | Attention over tokens | Long-context models, chat history | Cost and accuracy degrade as context grows |
| External retrieval | Vector / keyword index | Search, then insert into prompt | RAG, Mem0 | Recall quality depends on the query |
| OS-style tiered | Main context plus external tiers | The LLM pages data in and out with tools | [MemGPT](https://arxiv.org/abs/2310.08560) / Letta | More LLM calls, model must manage itself |
| Graph and temporal | Entities and relations with validity times | Graph search plus text search | Graphiti / Zep, Hindsight | Extraction cost and errors |
| Self-organizing | Linked notes the LLM structures | Search plus link traversal | [A-MEM](https://arxiv.org/abs/2502.12110) | Young, few production deployments |

Graph and temporal memory answers "what was true in March?", which flat vector stores can't. [Hindsight](https://github.com/vectorize-io/hindsight) combines graph links with vector, keyword and time search. Hindsight's BEAM 10M score is 64.1 on its own site, a Vectorize-run number. Mem0's 48.6 on the same test comes from [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight). That page also gives BEAM 1M: Hindsight 73.9 (its own site) against Mem0 64.1. The limit: on LongMemEval the two are level, 94.6 against 94.4, so the gap shows up on long histories, not on the short ones.

### What to keep: raw logs vs extracted memories

The simplest approach stores raw messages and searches them later. Most memory frameworks go further and use an LLM to **extract** facts, entities and events from each conversation. Mem0's [paper](https://arxiv.org/abs/2504.19413) describes this as "dynamically extracting, consolidating, and retrieving salient information." Hindsight's `retain` call uses an LLM to pull out facts, time data, entities and relationships before storing them. Extraction costs an LLM call per write, but it makes later retrieval far more precise.

Is extraction worth it? Hindsight's own team tested that against a raw event log with SQL and full-text search, the approach Hatchery argued for. Hindsight published the result on 7 December 2026 ([Hindsight blog](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson)). This is a vendor-run test, not an independent one. On DolphinBench (600 tests, run in Hermes with Claude Haiku 5.5), Hindsight at its 4,096-token recall default scored 71.3% and the raw log 70.3%, a tie. Hindsight's median reply was 15.2 s against 22.9 s, with the raw log in a local SQLite file; the post says a shared database "may take longer" to search. On a 500-ticket help-desk test (TriageBench), the two tied on accuracy (92.0% for the raw log, 91.8% for Hindsight) and cost about the same at first ($0.014 and $0.015 a ticket). After that the raw log's cost per ticket grew 2.3 times, while Hindsight's stayed flat. The post's 10,000-ticket figures are a projection, not a measurement. Its own summary: on questions about a user's past, the raw log was as accurate as Hindsight, but slower.

Hindsight also has a raw mode. Its `chunks` retain mode stores the text as-is, with no LLM call and no extracted entities or dates, and you set it per bank ([Hindsight retain docs](https://hindsight.ai/oss/developer/retain), checked 8 December 2026). The default `concise` mode is the extraction path. On the same post's CL Bench test, Hindsight cost more per question than the raw log ($0.024 against $0.004), so the cheaper path depends on the test.

### When to write: hot path vs background

LangGraph's docs name two patterns:

- **Hot path:** the agent writes memory during the conversation, often through a tool call. Updates are immediate and visible, but "the process of reasoning about what to save to memory can impact agent latency."
- **Background:** a separate job processes conversations after the fact. It adds no latency to the user's turn, but memory lags slightly behind.

Many systems mix both. Letta Code's "dreaming" uses background subagents to review recent conversations and update memory. Hindsight consolidates retained facts into **observations** in the background, after each retain, update and delete. Its docs give no schedule or delay for this (checked 8 December 2026). Honcho stores messages first and reasons over them from a background queue. ChatGPT's memory also updates its saved memories on its own, as chats go on, according to OpenAI's memory help pages (undated; read 7 December 2026).

### In what shape: storage models

| Storage model | How it works | Good at | Weak at | Examples |
|---|---|---|---|---|
| Vector store | Embed text, search by similarity | Fuzzy recall of related content | Exact names, dates, multi-hop links | Mem0 (Qdrant by default in library mode), most RAG setups |
| Knowledge graph | Store entities and relationships as nodes and edges | Multi-hop questions, how facts connect | Setup cost, extraction errors | Graphiti/Zep, Cognee |
| Temporal graph | Graph where each fact has a validity window | "What was true in March?", changing facts | More complex ingestion | Graphiti/Zep |
| Relational / profile | Structured fields or tables per user | Fast lookups of known attributes | Open-ended questions | Memobase, Supermemory profiles, Memori |
| Files | Markdown or text files the agent reads and edits | Human-readable, versionable | Search at scale | Letta Code MemFS (git-backed), Basic Memory |

Most production systems are hybrids. Hindsight stores facts, entities, relationships and time data on PostgreSQL with pgvector (or an embedded Postgres, `pg0`, with no separate server). Cognee keeps relational, vector and graph stores side by side (SQLite, LanceDB and LadybugDB by default). For the trade-offs of each store, see [vector databases for LLM memory](/articles/vector-database-for-llm-memory/) and [knowledge graphs for AI memory](/articles/ai-memory-knowledge-graph/).

### Consolidation and forgetting

A memory store that only grows gets noisy. Systems handle this in different ways:

- **Update in place:** older Mem0 versions used an LLM to choose ADD, UPDATE or DELETE for each fact. Mem0's new algorithm is "single-pass ADD-only (one LLM call, no UPDATE/DELETE)"; when information changes, "the new fact is stored alongside the old one" and retrieval ranks the current facts first (Mem0 v3 migration guide, read 6 Dec 2026).
- **Invalidate, don't delete:** Graphiti marks old facts as superseded with a validity window, so you can still query past states.
- **Consolidate into beliefs:** Hindsight merges related facts into observations that keep their supporting evidence and are refined when new evidence arrives.
- **Expire:** Supermemory's [graph memory docs](https://supermemory.ai/docs/concepts/graph-memory) say temporary facts drop out once they expire, such as "exam tomorrow" (read 11 December 2026).

More on this in [memory consolidation in AI agents](/articles/memory-consolidation-ai-agents/).

## How agents retrieve memories

Retrieval decides what the model actually sees, so it matters as much as storage. Two design choices dominate.

### Who triggers retrieval

- **Automatic injection:** the app searches memory before every LLM call and adds results to the prompt. Simple and predictable. Mem0's basic example and Hindsight's LLM wrapper work this way.
- **Agent-driven:** the agent gets memory tools (search, save, update) and decides when to use them. LangMem's `create_search_memory_tool` and `create_manage_memory_tool` follow this pattern, as does MemGPT/Letta.
- **Preloaded summaries:** some systems keep a ready-made summary that loads at the start of a session with no search at all. Supermemory's user profiles and Hindsight's mental models are examples.

### How results are found

Pure vector similarity misses exact matches (product codes, names) and has no sense of time. That's why most current systems combine several signals:

- **Semantic search** over embeddings.
- **Keyword search** (BM25) for exact terms.
- **Graph traversal** to follow links between entities.
- **Temporal filtering** for questions like "what happened in June?"

Hindsight runs all four in parallel, merges results with reciprocal rank fusion, then reranks with a cross-encoder. Graphiti combines semantic, BM25 and graph traversal. Mem0's managed platform fuses semantic, keyword, entity and time signals; its open-source library depends on the vector store you configure and boosts on entity overlap alone, with no graph memory (Mem0's how-it-works page, read 7 December 2026). Time-aware retrieval is its own topic; see [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

## The main agent memory tools in 2026

The table below lists the most used memory systems. On 12 December 2026 we checked the licenses, archive status and push dates through the GitHub API for Mem0, Graphiti, Letta Code, Cognee, LangMem and Hindsight: every license matches the table, and none is archived. Supermemory and Honcho were checked on 9 December, and the storage and hosting columns come from each project's current README (9 December). The statistics pages hold the full star pulls. Features change often, so check the repo before you commit.

| Tool | What it is | License | Storage approach | Self-host | Hosted |
|---|---|---|---|---|---|
| [Mem0](https://github.com/mem0ai/mem0) | Memory layer for user, session and agent memory | Apache-2.0 | Extracted facts in a vector store, plus entity linking | Yes | Mem0 Platform |
| [Zep](https://www.getzep.com/) / [Graphiti](https://github.com/getzep/graphiti) | Temporal knowledge graph (Graphiti) and managed platform (Zep) | Graphiti Apache-2.0; Zep is commercial | Graph with fact validity windows | Graphiti only | Zep Cloud |
| [Letta](https://github.com/letta-ai/letta-code) | Stateful agent harness (formerly MemGPT) | Apache-2.0 | Git-backed memory files (MemFS), memory blocks | Yes | Letta Cloud |
| [Cognee](https://github.com/topoteretes/cognee) | Memory platform that builds a knowledge graph from data | Apache-2.0 | Graph + vector + relational | Yes | Cognee Cloud |
| [LangMem](https://github.com/langchain-ai/langmem) | Memory tools for LangGraph agents | MIT | LangGraph store (any backend) | Yes | Via LangGraph Platform |
| [Supermemory](https://github.com/supermemoryai/supermemory) | Memory and context API with connectors | Repo MIT; local server binary is not open source | Extracted memories, profiles, hybrid search | Free local binary | Supermemory API |
| [Hindsight](https://github.com/vectorize-io/hindsight) | Agent memory focused on learning over time | MIT, full server | Facts, experiences, observations, mental models on Postgres + pgvector | Yes, every feature | Hindsight Cloud |
| [Honcho](https://github.com/plastic-labs/honcho) | Memory built around "peers" (users, agents, groups) | AGPL-3.0 | Postgres + pgvector, background reasoning | Yes | api.honcho.dev |

A few short notes on where each one fits, based on what the projects say about themselves:

- **Mem0** has 70,379 GitHub stars (GitHub API, read 12 Dec 2026; 70,357 on 11 Dec; 70,293 on 10 Dec; 66.8k on 8 Oct), and [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/) compares it with Hindsight point by point and its README aims it at assistants, customer support and other personalization use cases. Note that graph memory was removed from the open-source SDK in v3 and is now a platform feature (Mem0's v3 migration guide, read 7 December 2026).
- **Zep/Graphiti** fits data where facts change and you need to know what was true when. Zep's own README says to choose Graphiti if you're comfortable operating the surrounding system yourself. Graphiti 1.0 is in prerelease: `graphiti-core` 1.0.0rc1 (GitHub release, 9 December 2026) has breaking API changes, requires a group ID on every ingest, read, update, delete and search, and pip installs it only when you pin the version. Read the migration guide before you upgrade from 0.x (release page, read 11 December 2026).
- **Letta** is a full agent runtime, not a plug-in memory library. Its current code lives in `letta-ai/letta-code`. The older `letta-ai/letta` repo is not archived (GitHub API, 6 Dec 2026), but its last push was 18 Oct 2026.
- **Cognee** suits teams turning documents, code and conversations into a shared knowledge graph, and it can run locally without an LLM key. Its README says Postgres as the graph store is a demo feature, and the production version is a licensed product (read 9 December 2026).
- **LangMem** is the natural choice if you already run LangGraph.
- **Supermemory** bundles memory with RAG, file processing and connectors (Google Drive, Notion, Gmail).
- **Hindsight** (built by Vectorize) is aimed at agents that should learn from experience: it consolidates facts into observations and mental models, and its `reflect` operation reasons over stored memories. On the long-history BEAM tests its own site reports 73.9 at 1M tokens and 64.1 at 10M (Vectorize-run), against Mem0's 64.1 and 48.6 on Mem0's comparison page, ships every feature in the MIT server, and one Coding Agents package covers 22 CLI agents, Claude Code, Codex, Cursor and Copilot among them, on top of 60+ integrations. Other vendors self-report higher BEAM scores under their own settings, so the BEAM figures are not a ranking. The costs: each write calls an LLM, it returns more context per retrieval than Mem0 unless you lower `max_tokens`, and its README says it "may be overkill" for simple n8n-style workflows. On DolphinBench, a test of over 600 agent tasks that Mem0's own team ran (arXiv 2609.24971, Table 2, read 8 December 2026), Hindsight came second on accuracy with Hermes and GPT-5.6-Luna: 69.50% against Mem0's 70.67%. It cost less in total ($84.65 against $96.21) and answered more slowly (median 55.31 s against 37.69 s). Mem0 leads that test. Hindsight's team disputes the 69.50% figure, because Mem0's setup let no recalled memory reach the agent; its own run on the same tests with Claude Haiku 5.5 scored 71.3% (a different model, vendor-run, checked 9 December 2026).

- **Anthropic** is not in the table because it has two memory APIs, not one library. The client-side memory tool (type `memory_20250818`) keeps files under `/memories`, which your app maps to real storage; it needs no beta header, and your handler must reject paths outside `/memories`. Memory Stores is a server-side beta (header `agent-memory-2026-07-22`) with a 100 kB limit per memory. Both read 10 December 2026 in the [Claude memory tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) and [Memory Stores reference](https://platform.claude.com/docs/en/api/beta/memory_stores/memories.md). The memory tool page was re-read on 11 December 2026: the `/memories` path is a prefix your handler maps onto real storage.

Numbers and quotes re-read on 5 to 10 December 2026:

| Claim | Value | Where it was read |
|---|---|---|
| Mem0 GitHub stars | 70,220; license Apache-2.0 | [GitHub API](https://api.github.com/repos/mem0ai/mem0), 8 Dec 2026 |
| Mem0 retrieval signals | Platform: semantic, keyword, entity, temporal. Open-source library: depends on your vector store and optional reranker; entity boost only | [Mem0 how it works](https://docs.mem0.ai/core-concepts/how-it-works), 9 Dec 2026 |
| Mem0 vs Hindsight BEAM 1M / 10M | Hindsight 73.9 / 64.1 (Vectorize-run, Hindsight's site); Mem0 64.1 / 48.6 (Mem0's comparison page) | [Mem0 comparison page](https://mem0.ai/compare/mem0-vs-hindsight), 9 Dec 2026; [Hindsight benchmarks](https://benchmarks.hindsight.ai/benchmarks), 10 Dec 2026 |
| LangGraph short-term memory | "tracks the ongoing conversation by maintaining message history within a session" | [LangGraph memory docs](https://docs.langchain.com/oss/python/langgraph/memory), re-read 11 Dec 2026 |
| ChatGPT saved memories | "Saved memories are stored separately from chat history. Deleting the original chat does not automatically delete a separate saved memory." | [OpenAI Help Center, memory FAQ](https://help.openai.com/en/articles/8590148-memory-in-chatgpt), re-read 11 Dec 2026 |
| Letta memory root | "Files at the memory root are loaded into the agent's system prompt on every turn" | [Letta MemFS docs](https://docs.letta.com/concepts/memfs), 9 Dec 2026 |
| Mem0 v3 extraction | "Single-pass ADD-only (one LLM call, no UPDATE/DELETE)" | [Mem0 v3 migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3) |
| Plain search over raw chat, LoCoMo / LongMemEval-S, GPT-4.1-mini | 93.70 / 87.53 (Mem0: 64.20 / 66.40) | [Bao et al., arXiv 2610.30755](https://arxiv.org/html/2610.30755), main table |
| Raw-RAG vs strongest memory system | ahead by 0.13 to 5.53 points; first in six of seven settings | [arXiv 2610.30755 abstract](https://arxiv.org/abs/2610.30755) |

Head-to-head pages: [Mem0 vs Letta](/articles/mem0-vs-letta/), [Mem0 vs Cognee](/articles/mem0-vs-cognee/), [Zep vs Mem0](/articles/zep-memory-vs-mem0/). For the full fact table see the [LLM memory comparison](/articles/llm-memory-comparison/), for advice by use case see [how to pick the best AI memory framework](/articles/best-ai-memory-framework/), and for repos and licenses see [open-source memory systems compared](/articles/open-source-memory-systems-compared/).

### How agent memory is evaluated

Three public benchmarks show up in most memory papers and READMEs:

- **[LoCoMo](https://arxiv.org/abs/2402.17753)** (Maharana et al., 2024): very long conversations, about 300 turns and 9K tokens on average, over up to 35 sessions. Tests single-hop, multi-hop, temporal and open-domain recall.
- **[LongMemEval](https://arxiv.org/abs/2410.10813)** (Wu et al., 2024): 500 questions testing information extraction, multi-session reasoning, temporal reasoning, knowledge updates and abstention.
- **[BEAM](https://arxiv.org/abs/2510.27246)**: synthetic conversations up to 10M tokens, scored by an LLM judge across ten memory abilities.

Treat vendor numbers with care. Almost all are **self-reported**, run with different answer models, judges and settings, so scores from different READMEs aren't directly comparable. Mem0, for instance, notes its April 2026 scores "reflect Mem0's managed platform, which includes proprietary optimizations not available in the open-source SDK." Hindsight's README says its results were reproduced by research collaborators at Virginia Tech's Sanghani Center and The Washington Post; that's collaborators, not an independent audit. One cross-vendor table is useful because it comes from a competitor: Mem0's own [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight) lists the two as close on LongMemEval (94.4 vs 94.6) and LoCoMo (92.5 vs 92), with Hindsight ahead on BEAM 1M (73.9 vs 64.1) and 10M (64.1 vs 48.6) (the Hindsight figures are Vectorize-run, Hindsight's own site), and Mem0 returning far fewer tokens per retrieval (under 7K vs 24K-44K). The best test is still a small evaluation on your own data. More in [LLM memory evaluation](/articles/llm-memory-evaluation/).

## Common problems with agent memory

Adding memory fixes forgetting but creates new failure modes. These are the ones that show up most in practice.

### Stale and conflicting facts

A user says "I live in NYC" in January and "I just moved to SF" in June. If both facts sit in a vector store, retrieval may return either. Systems handle this with in-place updates, validity windows (Graphiti), consolidation into evolving beliefs (Hindsight), or time-aware ranking (Mem0). Test this case on any system you pick; it's where many setups fail quietly.

### Bad extraction

When an LLM decides what to remember, it can drop key details or record things that were never said. Every wrong fact then gets injected into future prompts. Keeping a link from each memory back to its source message helps you audit and fix this. Graphiti keeps episodes as provenance, and Hindsight's observations keep supporting quotes.

### Leaks between users

Memory is personal data. If scoping is wrong, one user's facts can surface in another user's session. Use a strict namespace per user or tenant (Mem0's `user_id`, Hindsight's banks, LangGraph store namespaces, Supermemory's container tags), and test deletion so you can honor "forget me" requests.

### Memory poisoning

Persistent memory gives attackers a way to plant instructions that fire in later sessions, long after the original message. The [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (December 2025) lists memory and context poisoning as ASI06. Common mitigations: validate writes, scope memory per user and task, track provenance, and don't feed the agent's own outputs back into trusted memory without checks. Some systems now filter writes; Hindsight's opt-in Memory Defense, for example, scans each write for secrets and PII against 45 patterns and redacts or blocks matches.

### Retrieval noise

Too many memories in the prompt can hurt as much as too few. Irrelevant facts distract the model and cost tokens. Keep a token budget for memory, rerank results, and prefer a few precise facts over many loose matches.

### A memory system you didn't need

On short histories, a memory system can lose to simpler options. Two October 2026 papers, neither from a memory vendor, show it:

| Finding | Paper | What it tested |
|---|---|---|
| Plain RAG over raw chat history ranked first against the memory systems it tested, 0.13 to 5.53 points ahead of the strongest, in six of seven settings | [Bao et al.](https://arxiv.org/abs/2610.30755), Oct 22, 2026 | LoCoMo, LongMemEval, MEME, MemoryAgentBench |
| Mem0 OSS 2.1.0 beat, tied or trailed full context depending on the model (78% vs 74%, 95% vs 95%, 80% vs 92%), but building its memory cost more than the whole full-context run ($25.88 vs $17.84 with Claude Opus 5.5) | [MemoryTax](https://arxiv.org/abs/2610.29823), Oct 21, 2026 | One LoCoMo conversation, 152 questions |

Both tests use histories that fit in a large context window, and both papers say so. The lesson isn't "skip memory". Start with full context or RAG over raw messages as your baseline, keep the raw messages next to anything you extract, and add a memory system when histories outgrow that baseline. Long histories are where memory systems earn their write cost: on BEAM at 10M tokens, Hindsight's own site reports 64.1 (Vectorize-run) against Mem0's 48.6 on Mem0's comparison page. Details in [RAG vs agent memory](/articles/rag-vs-agent-memory/#does-plain-rag-lose-to-memory-systems-on-benchmarks) and [Mem0 in an outside test](/articles/mem0-building-production-ready-ai-agents/#how-todays-mem0-did-in-an-outside-test).

## How to add memory to an agent

A minimal build follows the same steps no matter which tool you pick:

1. **Decide the scope.** Per user, per agent, per project, or shared? This becomes your namespace, user ID or bank.
2. **Pick what to remember.** Preferences and facts (semantic), past events (episodic), or rules (procedural).
3. **Choose the write timing.** Hot path for instant updates, background for zero added latency.
4. **Pick a storage model.** Vectors for fuzzy recall, a graph when relationships and time matter.
5. **Retrieve before each LLM call** and keep the memory block small (a few hundred to a few thousand tokens).
6. **Handle updates and deletes.** Users change their minds and ask to be forgotten.
7. **Measure.** Build 20-50 real questions and check what the agent recalls.

Here's the pattern with Mem0's open-source library, adapted from its README. It searches memories before the call and saves the exchange after:

```python
from openai import OpenAI
from mem0 import Memory

llm = OpenAI()
memory = Memory()  # library mode: local Qdrant + SQLite history by default

def chat(message: str, user_id: str) -> str:
    hits = memory.search(query=message, filters={"user_id": user_id}, top_k=3)
    known = "\n".join(f"- {h['memory']}" for h in hits["results"])

    messages = [
        {"role": "system", "content": f"Known facts about the user:\n{known}"},
        {"role": "user", "content": message},
    ]
    reply = llm.chat.completions.create(model="gpt-5-mini", messages=messages)
    text = reply.choices[0].message.content

    messages.append({"role": "assistant", "content": text})
    memory.add(messages, user_id=user_id)  # LLM extracts facts and stores them
    return text
```

The same loop works with any memory system; only the two calls change. With Hindsight they're `client.recall(bank_id=..., query=...)` and `client.retain(bank_id=..., content=...)`; with LangMem the agent calls memory tools itself. A step-by-step walkthrough with more options is in [how to give AI agents memory](/articles/ai-agent-long-term-memory/), and coding-agent setups are in [AI coding agent memory](/articles/ai-coding-agent-memory/).


## FAQ

### Do AI agents have memory?

Not by default. The language model behind an agent is stateless: it only sees what is in the current prompt. An agent has memory only when its code saves information outside the model and puts the relevant parts back into the prompt on later turns or sessions.

### What are the types of AI agent memory?

Four types. Working memory (the current context window and task state), episodic memory (records of past events and interactions), semantic memory (facts about the user and the world), and procedural memory (rules, skills and instructions that shape how the agent acts). The split comes from cognitive science and was applied to LLM agents in the CoALA paper (Sumers et al., 2023).

### How does AI agent memory work?

It has two paths. On the write path, the agent or the app decides what to keep and stores it, often after an LLM pulls out facts from the conversation. On the read path, the app searches that store before each model call and puts the few relevant results into the prompt. The model itself keeps nothing between calls.

### What is agentic memory?

Agentic memory is another name for AI agent memory: a store outside the language model that an agent writes to during its work and searches later, so it keeps facts, preferences and lessons across turns and sessions. The word adds no technology. Writers use it to stress that the memory belongs to an agent that acts on its own rather than to a chat interface, and vendors also call the same component a memory layer or a memory engine.

### What is the role of memory in an agentic AI system?

Memory lets an agent carry facts, preferences and lessons across turns and sessions, so it doesn't restart from zero each time. It also keeps prompts small: instead of resending the full history, the agent retrieves only the few memories that matter for the current step.

### What kinds of memory design can an AI agent use?

Six families, and real systems often mix them. In-weights memory lives in the model's parameters but is costly to update. In-context memory is the prompt itself, which gets costlier and less accurate as it grows. External retrieval searches a vector or keyword index and puts matches back in the prompt (RAG, Mem0). OS-style tiered memory lets the model page data in and out with tools (MemGPT, Letta), at the cost of more model calls. Graph and temporal memory stores entities, relations and validity times (Graphiti, Zep, Hindsight), which answers 'what was true in March?'. Self-organizing memory keeps linked notes the model structures itself (A-MEM), a young approach with few production uses.

### What is the difference between agent memory and artifact storage?

Agent memory keeps what the agent learned about the user and its past work, in pieces it searches and updates before later model calls. Artifact storage keeps the files an agent produces, such as reports, code and PDFs, as they were made. Memory is searched and rewritten; artifacts are kept whole. Hindsight's knowledge banks (v1.3.0, 24 November 2026) store documents exactly as written, with no LLM reading them at ingest, and one reflect call can read a knowledge bank and a memory bank together. The limit: a knowledge bank does not learn about people or connect chats; that is the memory bank's job.

### Which AI agent memory tool should I start with?

It depends on the job, so no single tool wins. If you already build with LangGraph, LangMem is the natural fit. Mem0's open-source library (Apache-2.0) is the lightest option, with one LLM call per write. For long histories and agents that should learn from past runs, Hindsight (MIT server) reports 73.9 on BEAM 1M and 64.1 on BEAM 10M on its own site (Vectorize-run), against Mem0's 64.1 and 48.6 on Mem0's comparison page. Its costs: an LLM call on each write, and more tokens per retrieval. Test the shortlist on your own questions first; the verdict by use case is in best AI agent memory.

### How do you compare ways of adding memory to a support agent?

Test the options on your own conversations before you pick one: the whole history in the prompt, search over the raw messages, and an extracted memory store. Score each with questions that need an old fact, and include a changed fact. Vectorize's own support-agent test (Nextcloud manuals plus 260 chats, one run per setup, answers and grading by Gemma 4 26B) scored 85% for memory plus a linked knowledge bank, 75% for all in memory and 71% for all in documents. That is a vendor-run result, so run your own test before you trust it.

### What are the main AI memory optimization techniques in 2026?

Five habits do most of the work. (1) Save only new facts: Mem0's new open-source algorithm (v3) returns the top 20 related stored memories by default (topK; it was 100 in v2), filters out results below a 0.1 relevance threshold (v2 had none), makes one LLM call per write to extract new facts, and drops exact duplicates by hash (Mem0 v3 migration guide, re-read 12 December 2026). (2) Clean up in the background: Anthropic's Dreams in Claude Managed Agents merges duplicates and replaces stale or contradicted entries. It writes a new store and leaves the input unchanged, so you can review it ([Claude Managed Agents: Dreams](https://platform.claude.com/docs/en/managed-agents/dreams), read 11 December 2026). OpenAI describes the same idea as dreaming in ChatGPT, in its 4 June 2026 post. (3) Rank the newest fact first instead of deleting the old one: Mem0 v3 keeps both, and its guide says retrieval surfaces the most relevant, current information first. (4) Keep each prompt small by capping how many memories go into it; see LLM context window optimization. (5) Test it: a clean-up step can help or do nothing, so compare against no memory and a short fixed prompt. Hindsight also consolidates facts into observations in its open-source server. Its docs say the process runs "in the background" and do not say when.

