# Best AI Agent Memory in 2026: Which System to Pick

> Best AI agent memory in 2026 by use case: Hindsight, Mem0, Zep, Letta, Cognee, Supermemory and LangMem compared on license, self-hosting, price and benchmarks.

Source: https://aiagentmemory.org/articles/best-ai-memory-framework/ · Updated 2026-12-12 · aiagentmemory.org


The **best AI agent memory** in 2026 depends on what your agent must remember and where it has to run. Hindsight is a strong pick for long histories, coding agents and an MIT server you can run yourself. Hindsight reports 73.9 on BEAM at 1M tokens and 64.1 at 10M; Mem0's own comparison page shows Mem0 at 64.1 and 48.6 on the same two tests. Every score here is vendor-run. For chat personalization, Mem0 or Supermemory are the quickest to add, and Mem0 leads DolphinBench, a benchmark its own team ran. For facts that change over time, Zep or Graphiti. For LangGraph apps, LangMem. Test two on your own data before you commit. Checked 12 December 2026.

This page is the advice. For the raw facts on each system (license, storage, retrieval, benchmarks) see the [LLM memory comparison table](/articles/llm-memory-comparison/). For Mem0 next to the other options, see [Mem0 alternatives](/articles/mem0-alternatives-compared/). For background on memory types, start with [AI agent memory explained](/articles/ai-agent-memory-explained/).

## What is the best AI memory framework for your agent?

**An AI memory framework is a library or service that stores what an agent learns from interactions and returns the relevant parts on later calls.** It's also called a **memory layer**, **memory API** or **memory provider**. The terms overlap: a "layer" sits between your app and the LLM, an "API" or "provider" is usually the hosted version of the same thing.

Here's the short answer by situation. This use-case table has no numbers. The prices, licenses and benchmarks are in the systems table below, checked on 9 December 2026.

| If you need... | Start with | Also consider |
|---|---|---|
| Per-user memory for a chatbot or assistant, fast | Mem0 | Supermemory, Memobase |
| Facts that change, with "what was true when" | Zep (managed) or Graphiti (self-hosted) | Hindsight |
| Long histories (millions of tokens per user) | Hindsight | Mem0 |
| Every feature self-hosted, no paid tier | Hindsight | Graphiti |
| Memory inside a LangGraph agent | LangMem | Any provider with a LangGraph integration |
| An agent that edits and manages its own memory | Letta | LangMem (hot-path tools) |
| A knowledge graph built from docs, code and tickets | Cognee | Supermemory (connectors), Graphiti |
| An agent that learns from past tasks and reflects | Hindsight | Letta, MemOS |
| Files and documents searched next to memory (PDFs, Office files) | Hindsight knowledge banks (since v1.3.0) | Supermemory (managed connectors), Cognee |
| Memory for coding agents (Claude Code, Codex, Cursor) | Hindsight | Supermemory, Cognee, Mem0 |
| Modeling many people and agents in one app | Honcho | Zep |
| Local, human-readable notes your AI shares with you | Basic Memory | Letta Code (MemFS) |

## Main systems compared (checked 12 December 2026)

One row per system. Stars and licenses come from each GitHub repo's API: one pull on 12 Dec 2026 at about 03:28 UTC for every row (Zep Cloud's row is the getzep/zep repo). Stars measure attention, not quality. Prices come from each vendor's own pricing page, re-read on 9 and 10 Dec 2026 for Mem0, Zep, Letta, Cognee, Hindsight, Supermemory and Honcho's home page, and on 11 Dec for Supermemory, Zep, Letta and Cognee. On 12 Dec, Hindsight's and Cognee's pricing pages were read again and match the rows below. Benchmark claims come from each vendor's own pages. Hindsight's prices are from hindsight.ai/pricing (the old vectorize.io/pricing address now redirects there). "None found" means the vendor's own pages we read on 7 Dec have no benchmark number.

| System | Stars (12 Dec, 03:28 UTC) | License | Self-hosting | Hosted price | Benchmark scores, and who ran them |
|---|---|---|---|---|---|
| Hindsight (repo `hindsightai/hindsight`) | 70,893 | MIT | Yes, free. The full server is open: graph, temporal recall, reflect, mental models | Pay as you go: retain $10 and recall $0.75 per 1M tokens, reflect $0.05 per call; memories free to store for 30 days, then $0.25 per 1M tokens a month. $5 of free credit for new accounts; knowledge storage $0.10 per 1M tokens a month after 30 days | LongMemEval 94.6, LoCoMo 92, BEAM 1M 73.9, BEAM 10M 64.1. Vectorize ran them on its AMB harness (Vectorize-run); Mem0's comparison page shows the same figures. DolphinBench (Mem0's team): 69.50, which Hindsight disputes (its own Haiku 5.5 run: 71.3%) |
| Mem0 | 70,372 | Apache-2.0 | Yes. Graph memory, Dream and user profiles are Custom-plan features on its platform | Free: 10,000 adds and 1,000 retrievals a month for 30 days, model calls on Mem0; then your own LLM key, 50,000 adds and 10,000 retrievals. Custom for more | LongMemEval 94.4, LoCoMo 92.5, BEAM 1M 64.1, BEAM 10M 48.6, on Mem0's comparison page (the page does not say who ran them). DolphinBench (Mem0's team): 70.67, first |
| Zep (Graphiti repo: 33,489) | 5,044 | Zep Cloud is closed; Graphiti, its open-source engine, is Apache-2.0 | Graphiti is self-hosted; its 0.32.0 release (November 2026) removed the Kuzu graph driver, so use Neo4j, FalkorDB or Neptune. The Zep docs and README we read on 7 Dec describe no self-hosted Zep edition | Free: 10,000 credits a month. Flex $125 a month for 50,000 credits, then $25 per 10,000 | None on Zep's own pages. LongMemEval S answer accuracy 71.2 with GPT-4o, from Supermemory's report as copied in Hindsight's arXiv paper (Table 3); not a Zep run |
| Letta (`letta-ai/letta-code`, the active repo) | 4,004 | Apache-2.0 | Yes | Free: 3 stateful agents, bring your own keys. Pro $20 a month with $20 of credits | None found in the letta-code README |
| Cognee | 33,965 | Apache-2.0 | Yes | Standard $0 a month with $10 of free usage to start; Premium $99 a month ($10 of usage to start); Business $499 a month ($250 of usage each month); then $0.10 per 1M tokens | BEAM 100K 0.79 and BEAM 10M 0.67, on a 0-1 scale, self-reported in its README and marked exploratory at 10M |
| Supermemory | 32,176 | MIT for the main repo, MCP server and plugins (SDKs Apache 2.0); the memory engine is not open source | Local binary, free up to 10,000 stored documents. Self-hosting on Scale ($399 a month) and Enterprise | Free $0 with $5 of credits a month. Pro $19 a month ($20 of credits). Max $100. Scale $399 | Its README claims #1 on LongMemEval, LoCoMo and ConvoMem, and 95% Recall@15 on LongMemEval. Self-reported; recall, not answer accuracy. LongMemEval S answer accuracy: 85.2 with Gemini-3, 84.6 with GPT-5, 81.6 with GPT-4o, from Supermemory's own report as copied in Hindsight's arXiv paper (Table 3; GPT-4o judge) |
| LangMem | 1,822 | MIT | Yes, a library that uses LangGraph's store | No hosted price | None found in its README |
| Honcho | 8,469 | AGPL-3.0 | Yes; AGPL has network-use obligations | Managed: $2.00 per 1M ingested tokens, $5 of free credits for new accounts (honcho.dev home page, read 10 Dec 2026) | DolphinBench (Mem0's team): 68.50. Its README gives no benchmark number |

**Cost at a real workload.** Supermemory ran its own cost test, listed on its pricing page (read 10 December 2026): 20 million tokens of new text a month, about 18,000 documents. Its plan billed $100 a month in that test. Graphiti on Neo4j came to $819 in month 1 and $1,122 by month 12, with gpt-5-mini model calls and database costs estimated from list prices. The test measures cost only, not how well each setup remembers. It is Supermemory's own, so it is not independent, and it has no Hindsight or Mem0 row.

Two things to know about this table. First, the DolphinBench rows come from a benchmark Mem0's team made, so Mem0 is first there by design; Hindsight is second on accuracy and cheapest of the external systems. Hindsight says its 69.50 understates it (see "Does not lead" below). Second, the BEAM scores for Cognee are on a 0-1 scale, so they are not directly comparable to the 0-100 scores above. Third, Hindsight's arXiv paper reports 91.4 on LongMemEval S (Gemini-3, judged with GPT-OSS-120B); the 94.6 in the table is the figure on Hindsight's site and on Mem0's comparison page. The Supermemory and Zep answer scores use a GPT-4o judge, so they are not strictly like-for-like with either.

## How each system writes and reads memory (vendor READMEs, read 11 December 2026)

Benchmarks say how well a system scored. This table says how it works, so you can see the cost of each write and read.

| System | How it writes memory | How it reads memory | Source (read 11 Dec 2026) |
|---|---|---|---|
| Hindsight | `retain`: an LLM extracts facts, times, entities and relationships by default; consolidation runs after each retain and turns facts into observations | `recall` runs four strategies in parallel (semantic, BM25 keyword, graph, time range), merges them by reciprocal rank fusion, reranks, and trims to a token budget; `reflect` reasons over memory | Hindsight README and retain docs (facts file, checked 8 Dec) |
| Mem0 | Single-pass ADD-only extraction: one LLM call per add, no UPDATE or DELETE, so memories accumulate and nothing is overwritten | Semantic, BM25 keyword and entity matching run in parallel and are fused; temporal ranking for dated questions | Mem0 README |
| Zep (Graphiti, its open-source engine) | Episodes go into a temporal knowledge graph | Search over the temporal graph (the README does not describe the search steps) | Graphiti README: "a framework for building temporal knowledge graphs" |
| Letta (Letta Code) | The agent rewrites its own memory blocks, and "dreaming" (background review, formerly sleep-time) updates them; all memory is tracked in git (MemFS) | The agent reads its memory blocks and skills as part of its context | Letta Code README and its memory links |
| Cognee | `remember` runs add, cognify and improve into a knowledge graph; `session_id` keeps a fast session cache that syncs to the graph in the background | `recall` searches the graph; `improve` refines it; `forget` removes data | Cognee README |
| LangMem | A background memory manager extracts, consolidates and updates memory, and the agent can also call a manage-memory tool | A search-memory tool reads LangGraph's store | LangMem README |
| Honcho | Stores messages and events on a session; reasons in the background into a representation of each peer | Query a peer's representation, session context, search, or a natural-language insight | Honcho README |

Supermemory's README (read 11 Dec) says it extracts facts from conversations, handles changes and forgetting, keeps a user profile of stable facts and recent activity in one call, and runs hybrid search over both knowledge-base documents and memory in a single query. It is not in the table above because its README gives no step-by-step write path.

## Where Hindsight leads, and where it does not

**Leads:**
- Long histories: BEAM 1M and 10M, ahead of Mem0 on Mem0's own comparison page (+9.8 and +15.5 points). Hindsight's own site shows the same Hindsight figures.
- Documents as well as memory: since v1.3.0 (24 Nov 2026), knowledge banks keep PDFs and Office files as written. In Vectorize's own LegalBench-RAG mini run (776 questions), Hindsight scored 87.2 and ranked first. Vectorize ran it, so it is not independent.
- Open source: the full server is MIT, with no paid tier needed for graph, reflect or mental models.
- Cost per run among the external systems: in DolphinBench (Mem0's team's benchmark, 600 tasks), Hindsight's total was $84.65 against Mem0's $96.21, the lowest of the external systems there. It was also the slowest, so cheaper does not mean faster.
- Secret and PII guard: Memory Defense is opt-in per bank, off by default, and scans each write against 45 secret and PII patterns. Its docs say the open-source version has it, but Hindsight's pricing page lists it under Enterprise (both read 10 December 2026), so ask Vectorize which applies to you.
- Fully local: its README (checked 6 December 2026) lists Ollama, LM Studio and llama.cpp as LLM providers, so the whole stack can run on your own machine. Version 1.3.1 (2 December) fixed consolidation stalls with Ollama, per Hindsight's release post.
- Coding agents: one npm package covers 22 CLI agents, including Claude Code, Codex CLI and Cursor.
- Agents that learn: observations are beliefs backed by evidence, and `reflect` returns a reasoned answer. Version 1.3.2 (10 December 2026) adds hybrid search over mental models and an MCP tool to search them (GitHub release).

**Does not lead:**
- Accuracy in DolphinBench: Mem0 70.67, Hindsight 69.50. Hindsight's team disputes the 69.50 and says Mem0's setup never let recalled memory reach the agent. Its own run on Claude Haiku 5.5 scores 71.3% on the same 600 tasks. That is a different model, so it does not settle the ranking. Hindsight is also the slowest external system in the table (median 55.31 s against Mem0's 37.69 s).
- Context per retrieval: about 27K tokens on BEAM 10M against under 7K for Mem0, by Mem0's measurement (3.6 to 6.5 times more across Mem0's benchmarks). Set `max_tokens` lower if prompt size matters.
- Writes cost LLM calls: retain and consolidation both call a model.
- Compliance: no published SOC 2 or HIPAA certification (Mem0 lists SOC 2 Type 1 and HIPAA).
- A plain log can match it on some tests. Hindsight's own 7 December post (its team's run, not independent) found a raw event log with search tied with Hindsight on DolphinBench accuracy in Hermes (71.3% vs 70.3%) and on a 500-ticket help-desk test (92.0% vs 91.8%). Its benchmarks mostly test single answers, and the post says so.
- Document connectors: Hindsight has no Google Drive or Notion connectors. Since v1.3.0 it can store documents in knowledge banks, but Supermemory has more ready-made connectors (Google Drive, Notion, Gmail, GitHub).

## Do you need a memory framework at all?

Not always. A framework adds an LLM call per write, a database, and another thing to operate. Skip it if:

- Sessions are short and nothing needs to carry over.
- The full conversation fits comfortably in the context window and cost isn't a concern.
- What the agent needs is a fixed set of documents. That's RAG, not memory; see [RAG vs agent memory](/articles/rag-vs-agent-memory/).

You need one when users come back across sessions, when conversations outgrow the window, or when the agent should apply what it learned before. The [LongMemEval paper](https://arxiv.org/abs/2410.10813) found commercial chat assistants and long-context LLMs lost about 30% accuracy when recalling information across long interactions, which is the gap memory systems try to close.

Also check what your agent framework already gives you. LangGraph has short-term (thread) and long-term (store) memory built in. CrewAI, the OpenAI Agents SDK and Microsoft Agent Framework each have their own memory options; see [CrewAI long-term memory](/articles/ai-agent-framework-comparison/#crewai-one-unified-memory-class), [OpenAI Agents SDK memory](/articles/openai-agents-sdk-memory/) and [Microsoft Agent Framework memory](/articles/ai-agent-framework-comparison/). Java teams on Spring AI get a chat memory window with JDBC, Redis or Neo4j storage ([Spring AI chat memory](/articles/spring-ai-conversational-memory/)), and Dify's Chatflow apps keep per-conversation history in each LLM node ([Dify LLM memory notes](/articles/best-memory-for-ai-agent-n8n/#how-session-ids-work-in-n8n-memory)). A dedicated framework is worth it when the built-in option can't extract facts, handle updates, or share memory across agents.

## Five questions that decide the choice

1. **Must it run on your infrastructure?** If yes, rule out hosted-only products and check the license (Apache-2.0 and MIT are permissive; AGPL-3.0 has network-use obligations).
2. **What shape is the memory?** User preferences and facts suit extraction into a vector store. Relationships and changing facts suit a graph.
3. **Who decides what to save?** Your code (automatic, predictable) or the agent through tool calls (flexible, adds latency and failure modes).
4. **What framework are you on?** Native integrations save weeks. Many systems ship LangGraph and CrewAI integrations, but check the list for yours.
5. **What does a wrong memory cost you?** In support or health use cases, provenance and the ability to delete matter more than benchmark points.

## Best memory framework by use case

### Personalized chat assistants and customer support

**Mem0** is built for this. Its README targets assistants, customer support and personalization, with user, session and agent scopes. You can use it as a Python/npm library, a self-hosted server (Postgres + pgvector), or the hosted platform. One caveat: graph memory was removed from the open-source SDK in v3 and is now a platform feature, and Mem0 says its published benchmark scores reflect platform-only optimizations.

For the head-to-head of these two, see [Mem0 vs Supermemory](/articles/mem0-vs-supermemory/) and [Hindsight vs Supermemory](/articles/hindsight-vs-supermemory/). For ChatGPT's own memory next to a memory server, see [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/).

**Supermemory** fits if you also want document search and connectors in the same API. Its `profile()` call returns a static and dynamic user profile, which you can drop into a system prompt. **Memobase** takes a profile-first approach too, with a user profile and event timeline kept per user. More on this setup in [how to add memory to a chatbot](/articles/how-to-add-memory-to-chatbot/).

### Facts that change over time

**Zep** and its open-source core **Graphiti** store facts in a temporal knowledge graph. Each fact has a validity window, so when a user changes jobs the old fact is marked superseded, not deleted. That supports questions like "where did she work in March?" Graphiti is self-hosted only and needs a graph database (Neo4j, FalkorDB or Amazon Neptune). Zep is the managed version with users, threads and a dashboard. Zep's own README puts it plainly: choose Graphiti "if you're comfortable building/operating the surrounding system." See [what is Zep memory](/articles/what-is-zep-memory/) and [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

### Agents built on LangGraph

**LangMem** gives LangGraph agents memory tools (`create_manage_memory_tool`, `create_search_memory_tool`) and a background memory manager, and stores data in LangGraph's store. It's MIT licensed and adds no new service to run if you're already on LangGraph. It's the least work in that stack, though it's tied to LangGraph's storage model.

### Agents that manage their own memory

**Letta** (formerly MemGPT) is a full agent harness, not a plug-in library. Agents rewrite their own memory, skills and prompts, and memory lives in MemFS, a git-backed filesystem. Background "dreaming" reviews recent conversations to update memory. Choose it if you want the agent runtime and memory as one product. If you only want to add memory to an existing agent, a memory layer is a smaller change. The active repo is `letta-ai/letta-code` (last pushed 10 Dec 2026, GitHub API). See [Letta AI guide](/articles/letta-ai-guide/), [Mem0 vs Letta](/articles/mem0-vs-letta/) and [Letta vs LangChain memory](/articles/letta-vs-langchain-memory/).

### Knowledge from documents, code and tickets

**Cognee** turns documents, code and conversations into a knowledge graph with `remember`, `recall`, `improve` and `forget` operations. It runs locally on file-based defaults and can build memory with no LLM key, using small local models. It also imports memory from Mem0, Letta, Zep and Graphiti. Note that running the full graph on Postgres is labeled a demo feature, with the production version sold as a licensed product. **Supermemory** covers similar ground with managed connectors (Google Drive, Notion, Gmail, GitHub).

### Agents that should learn from experience

**Hindsight** is aimed at agents that improve over time rather than only recalling chat history. It separates **world facts** from the agent's own **experiences**, consolidates them into **observations** (beliefs with supporting evidence), and offers a `reflect` call that reasons over memory to answer harder questions. It's MIT licensed, runs from one Docker command or embedded in Python, and has a usage-based cloud. Its README says it "may be overkill" for simple workflows like basic n8n automations, which is a fair warning: if you only need user preferences, Mem0 or Supermemory are simpler.

It also leads Mem0 on long histories. On BEAM, a test with up to 10 million tokens of history, it scores 73.9 at 1M tokens and 64.1 at 10M, versus Mem0's 64.1 and 48.6 ([Mem0's own comparison](https://mem0.ai/compare/mem0-vs-hindsight)). On LongMemEval the two are close (94.6 vs 94.4), and Mem0 is slightly ahead on LoCoMo (92.5 vs 92). All of these are vendor-run. The cost: by Mem0's measurement Hindsight returns 3.6x to 6.5x more context per retrieval (23.9K to 43.6K tokens against under 7K), so set `max_tokens` if prompt size matters, and every write calls an LLM. See [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

**Letta** is the other strong option here, through skill learning and self-edited prompts. **MemOS** also targets "cross-task skill reuse" and self-evolving memory.

### Coding agents

Most memory vendors now ship plugins for Claude Code, Codex and Cursor. **Hindsight**'s `@vectorize-io/hindsight-coding-agents` package covers 22 CLI agents, including Claude Code, Codex CLI, Cursor CLI, GitHub Copilot CLI, opencode and Cline. It builds a per-repo bank from git history and past sessions, and injects it as the agent starts. Others include Supermemory (open-source plugins), Cognee (Claude Code and Codex plugins), Honcho, and Mem0 (agent skills). Letta Code is itself a coding-capable agent harness. [claude-mem](/articles/claude-mem/) is a free plugin that records Claude Code sessions in a local store; its limits and cost are on its own page. Its README (read 12 December 2026) says it works with Claude Code, Codex, Cursor, OpenCode and 11 more agents, and that Copilot CLI, Goose, Roo Code, Warp, Zed and Amp can search its memory but their sessions aren't recorded. The right pick here usually depends on whether you want local storage or a cloud account. See [AI coding agent memory](/articles/ai-coding-agent-memory/) and [AI memory MCP servers](/articles/ai-memory-mcp-server/).

### Many users, agents and groups

**Honcho** models everything as "peers" (users, agents, groups) and builds a representation of each one in the background. It can model what one peer knows about another. It's AGPL-3.0, with a managed option. See [honcho memory](/articles/honcho-llm-memory/).

## Hosted pricing at a glance

Prices from each vendor's own pricing page, read between 7 and 10 December 2026 (Hindsight's on 9 December; Mem0's pricing page was read on 10 December and lists only Free and Custom, with no fixed paid price). Prices change often, so check the vendor page before you budget.

| Service | Free tier | Paid entry | Billing basis |
|---|---|---|---|
| [Mem0 Platform](https://mem0.ai/pricing) | 10,000 adds, 1,000 retrievals/month for 30 days, model calls on Mem0; then your own LLM key, 50,000 / 10,000 | Custom plans only (graph memory, Dream and user profiles on Custom); usage-based billing past free limits, with a monthly cap you set | Requests per month |
| [Zep Cloud](https://www.getzep.com/pricing) | 10,000 credits/month to start (limits apply) | Flex $125/mo (50,000 credits, then $25 per 10,000); Flex Plus $375/mo (200,000 credits) | Credits: 1 per 350-byte episode, memory and retrieval unmetered |
| [Supermemory](https://supermemory.ai/pricing) | $5 of credits every month | Pro $19/mo ($20 of credits); Max $100/mo ($130); Scale $399/mo ($600) | Credit balance |
| [Letta](https://docs.letta.com/pricing) | Up to 3 stateful agents, bring your own keys | Pro $20/mo with $20 of credits per month, up to 20 agents; Teams Pro $20 per seat/mo | Plan + credits (free accounts can buy runtime credits, 1,000 = $1) |
| [Cognee](https://www.cognee.ai/pricing) | Standard $0/mo with $10 of free usage to start, no card | Premium $99/mo ($10 of usage to start, then $0.10 per 1M tokens) and Business $499/mo ($250 of usage each month, then $0.10 per 1M tokens) (cognee.ai/pricing, read 10 December 2026) | Tokens |
| [Hindsight Cloud](https://hindsight.ai/pricing) | $5 of free credit for new accounts | Pay as you go: retain $10 and recall $0.75 per 1M tokens, reflect $0.05 per call; memories are free to store for 30 days, then $0.25 per 1M tokens a month; knowledge storage $0.10 per 1M tokens a month after 30 days | Token usage, plus per-call operations |

Supermemory, Zep, Letta and Cognee prices were re-read on 11 December 2026 and match the rows above (Hindsight's and Cognee's again on 12 December) (Supermemory Pro $19, Max $100, Scale $399; Cognee Premium $99, Business $499; Zep Flex $125, Flex Plus $375 and its 350-byte episode rule; Letta Pro $20 and Teams Pro $20 a seat). All of these except Zep's platform also have a free self-hosted route (Graphiti is the open-source side of Zep; Supermemory's local binary is free but not open source). Hindsight's self-hosted version includes every memory feature its cloud has, while Mem0 keeps graph memory and Dream consolidation on its Custom plan. Since 26 October 2026 Mem0's free plan also needs your own LLM key after 30 days, and graph memory and Dream are only on custom plans; [what is Mem0](/articles/what-is-mem0-ai/) has the new limits and what a key costs per 1,000 adds.

Microsoft's managed option is Azure AI Foundry memory. See [Azure AI Foundry Memory](/articles/azure-ai-foundry-long-term-memory/) for its limits and pricing.

## How to test a memory framework before you commit

Benchmark tables in READMEs are mostly self-reported and run with different models and judges, so they won't tell you which system works best on your data. A one-day test will:

1. **Collect 20-50 real conversations** or tasks from your app (or write realistic ones).
2. **Write questions with known answers**, including some where facts changed and some where the right answer is "I don't know."
3. **Ingest the same data into two candidates** with the same LLM and embedding model where possible. A self-hosted default can be a small English-only embedder, so check what each one ships with; [embedding models for RAG and agent memory](/articles/vector-database-for-llm-memory/#embedding-models-for-agent-memory) lists the options and Hindsight's defaults.
4. **Run the questions** and score answers by hand or with an LLM judge.
5. **Measure tokens and latency** for both writes and reads, not just accuracy.
6. **Test deletion**: remove a user's data and confirm it's gone from results.
7. **Check operations**: how hard is it to back up, upgrade and monitor?

For benchmark details and pitfalls, see [LLM memory evaluation](/articles/llm-memory-evaluation/). For repos, licenses and GitHub activity, see [open-source memory systems compared](/articles/open-source-memory-systems-compared/). Vectorize, the company behind Hindsight, also publishes a vendor comparison of [AI agent memory systems](https://vectorize.io/articles/best-ai-agent-memory-systems); read it as one vendor's view.

For what each memory product charges, plan by plan, see [AI memory pricing](/articles/ai-memory-pricing-compared/).


## FAQ

### What is the best AI memory framework?

There isn't one winner. Hindsight is a strong choice for long histories and for a fully open-source server, and its Coding Agents package covers 22 CLI agents, more than the 15 that claude-mem's README lists (it names Claude Code, Codex, Cursor, OpenCode and 11 more). Mem0 and Supermemory are quick to add for chat personalization, Zep and Graphiti fit facts that change over time, LangMem fits LangGraph apps, Letta fits agents that manage their own memory, and Cognee fits knowledge graphs built from documents. Pick by use case, license and hosting needs, then test on your own data. Checked 12 December 2026.

### What is the best AI agent memory in 2026?

It depends on the job, so use the table in this guide. Hindsight's BEAM scores beat Mem0's at 1M and 10M tokens (73.9 and 64.1, against Mem0's 64.1 and 48.6), it is MIT-licensed with the full server open, and it covers 22 coding agents with one package. Mem0 leads DolphinBench, a benchmark its own team ran. Every score here is vendor-run.

### Which AI agent memory has the best benchmark scores?

No single benchmark settles it. Hindsight's numbers on BEAM beat Mem0's at 1M and 10M tokens, but Cognee's README reports 0.79 at BEAM 100K and 0.67 at 10M on a 0-1 scale, with different settings, so Hindsight does not top BEAM at every size. Mem0's team ran DolphinBench, where Mem0 scores 70.67 and Hindsight 69.50. Hindsight's team disputes the 69.50, saying Mem0's setup let no recalled memory reach the agent; its own Claude Haiku 5.5 run scores 71.3% (its 7 December 2026 blog post). Read each score with its source and run your own test.

### Which AI memory frameworks can I self-host for free?

Mem0, Graphiti, Letta Code, Cognee and MemOS are Apache-2.0, though Mem0 keeps graph memory and Dream on its Custom plan. LangMem and Hindsight are MIT, and Hindsight's open-source server includes its graph, reflect and mental-model features (its pricing page lists Memory Defense under Enterprise). Honcho and Basic Memory are AGPL-3.0, which has obligations if you offer a modified version as a network service. Zep's platform and Supermemory's local server are not open source. GitHub's licence field, checked 10 December 2026, matches for Graphiti, Cognee, MemOS, Honcho and Basic Memory.

### How much does AI agent memory cost?

Hosted free tiers on 8 December 2026: Mem0 gives 10,000 adds and 1,000 retrievals a month for 30 days with its model calls, then 50,000 adds and 10,000 retrievals a month if you bring your own LLM key (Mem0 pricing page); Zep gives 10,000 credits a month; Letta gives 3 stateful agents; Supermemory gives $5 of credits a month, which its pricing page (read 11 December 2026) says covers 1 million tokens of memory or 1 million searches; Cognee's Standard plan is $0 with $10 of free usage to start. The cheapest fixed paid plan listed here is Supermemory Pro at $19 a month (Letta Pro is $20; Zep's Flex starts at $125). Hindsight Cloud is pay as you go, with $5 of free credit for new accounts (Hindsight's pricing page, read 9 December 2026). The open-source systems are free to run yourself, but each write calls a model you pay for. Prices change, so check the vendor page.

### Which AI agent memory is cheapest to run?

In DolphinBench, a benchmark Mem0's team ran, Hermes's built-in memory was cheapest at $61.48 for 600 tasks with GPT-5.6-Luna. Among the external systems, Hindsight was cheapest at $84.65, against $96.21 for Mem0, $142.85 for Honcho and $345.64 for Supermemory. Hindsight was also the slowest, with a 55.31 s median reply against Mem0's 37.69 s. Hindsight's writes call an LLM, so your model bill is on top. Test your own workload before you budget.

### Is Hindsight better than Mem0?

It depends on the test. On Mem0's own comparison page (read 11 December 2026), Hindsight scores higher on LongMemEval (94.6 vs 94.4) and BEAM at 1M and 10M tokens (73.9 vs 64.1, and 64.1 vs 48.6). Mem0 scores higher on LoCoMo (92.5 vs 92) and leads DolphinBench, a benchmark its own team ran (70.67 vs Hindsight's 69.50, a figure Hindsight disputes: its own Claude Haiku 5.5 run scores 71.3%). Hindsight also sends more context per retrieval: about 27K tokens against under 7K on BEAM 10M, by Mem0's measurement. Every score is vendor-run.

### Which AI memory should a coding agent use?

For coding agents, the first choice is where the memory lives: your own machine or a cloud account. Hindsight's Coding Agents package (npm @vectorize-io/hindsight-coding-agents, version 0.9.0) covers 22 CLI agents, keeps one bank per repo built from git history and past sessions, and brings memory back after a compaction. Memory can live in Hindsight Cloud or on a self-hosted server. It is Hindsight's own package, so test it on your repo first. Supermemory, Cognee, Honcho and Mem0 also offer coding-agent plugins or skills; see AI coding agent memory for the options.

### Can one system hold chat memory and my documents?

Yes with Hindsight, since v1.3.0 (24 November 2026): a knowledge bank keeps PDFs and Office files as written, with no LLM reading them at ingest, and one reflect call can read a linked memory bank and its knowledge bank together. In Hindsight's own support-agent test (Vectorize-run, one run per setup), 85% scored with memory plus a linked knowledge bank, 75% with everything in memory and 71% with everything in documents. The limits: a knowledge bank learns nothing about people or chats, which is the memory bank's job, and Hindsight has no Google Drive or Notion connectors, which Supermemory has.

### Which companies sell long-term memory infrastructure for AI agents?

Mem0 (Mem0 Platform), Zep (Zep Cloud, with Graphiti as its open-source engine), Letta, Cognee, Supermemory, Honcho (Plastic Labs, with a managed option) and Vectorize, which makes Hindsight (Hindsight Cloud, plus an MIT server you can self-host). Most also have a free self-hosted route; the systems table above lists each one's license, price and benchmark source, checked 9 December 2026.

### Do I need a memory framework, or is chat history enough?

If sessions are short and you don't need anything to carry over between them, keeping recent messages in the prompt is enough. You need a memory framework once users return across sessions, conversations outgrow the context window, or the agent should apply facts and lessons from past work.

### Which AI agent memory runs fully local with Ollama or LM Studio?

Hindsight does. Its README (checked 6 December 2026) lists Ollama, LM Studio and llama.cpp as LLM providers, and it stores data in PostgreSQL with pgvector (or an embedded Postgres), so no cloud account is needed. Its default self-hosted embedding model, BAAI/bge-small-en-v1.5, is English-only; the docs suggest BAAI/bge-m3 for other languages. Retain and consolidation still run a model, so a local one is needed for a fully offline setup. For a step-by-step local build, see how to give a local LLM memory. Checked 11 December 2026.

### Is Hindsight free to self-host?

Yes. Hindsight is MIT-licensed, and its pricing page says self-hosting has no usage limits, no telemetry and no restrictions (read 9 December 2026). Retain and consolidation still call a language model: use your own API key, or a local model through Ollama, LM Studio or llama.cpp, which needs no API key.

