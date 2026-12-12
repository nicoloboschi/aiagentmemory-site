# Zep Alternatives: Open-Source and Hosted Options

> Zep alternatives compared, including open-source options after Zep Community Edition: Graphiti, Mem0, Letta, Cognee, Hindsight and Supermemory (Dec 2026).

Source: https://aiagentmemory.org/articles/zep-alternatives/ · Updated 2026-12-12 · aiagentmemory.org


**Zep alternatives** are other ways to give AI agents long-term memory: Graphiti (Zep's own open-source core), Hindsight, Mem0, Letta, Cognee and Supermemory. Most people searching for one want a **self-hosted, open-source** option, because Zep stopped maintaining its Community Edition in 2025 and is now a managed, credit-priced service. Graphiti is the closest match to Zep's model; Hindsight is a full open-source memory server, with graph and time-range recall, consolidation and `reflect` all in its MIT release. For the head-to-head with Mem0 specifically, see [Zep vs Mem0](/articles/zep-memory-vs-mem0/).

This page covers what Zep does today, a comparison table, a short section per alternative, and how to choose. Facts come from each project's README, docs and pricing page. The Zep, Cognee, Supermemory and Letta pricing pages were re-read on 10 December 2026 and match the table, and Graphiti's latest stable release is v0.32.1 (24 November 2026, GitHub API, read 10 December). Its first 1.0 release candidate, v1.0.0rc1, is a prerelease published 9 December. Zep's free tier (10,000 credits), Flex at $125 a month (50,000 credits) and Flex Plus at $375 (200,000) still match its pricing page, read 10 December 2026. For every product's plans side by side, see [ai memory pricing](/articles/ai-memory-pricing-compared/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What Zep does, and why people look for Zep alternatives

**Zep is a managed memory and context service for AI agents. It builds a temporal context graph for each user, customer or account, where facts carry dates and get updated as data changes, and returns the relevant facts to your agent in one call.** It offers SDKs for Python, TypeScript and Go.

Zep's README (read 7 December 2026) calls it "the enterprise context layer for reliable agents." We could not find the "under 200 milliseconds" latency claim on its homepage that day, so this page no longer repeats it. The design is described in the paper [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) (Rasmussen et al., 2025).

Three changes drive most searches for alternatives:

1. **Community Edition is gone.** Zep's [announcement](https://www.getzep.com/blog/announcing-a-new-direction-for-zeps-open-source-strategy/) says "we've decided to stop maintaining and releasing Zep Community Edition"; the announcement says Zep is focusing its open-source work on Graphiti (blog updated June 2026, read 7 December). The [getzep/zep README](https://github.com/getzep/zep) says the repo is "not Zep's product or service" and holds examples and integrations. Old guides to [running Zep with Docker](/articles/what-is-zep-memory/#can-you-self-host-zep) describe that deprecated edition.
2. **Self-hosting means Enterprise.** Zep's [pricing page](https://www.getzep.com/pricing) lists "Bring Your Own Cloud" (deployment in your VPC) as Enterprise only.
3. **Pricing is credit-based.** Free gives 10,000 credits a month. Flex costs $125/month for 50,000 credits; Flex Plus is $375/month for 200,000. Each data object you send costs 1 credit per 350 bytes. Retrieval, storage and users are unmetered, so cost tracks how much you ingest.

Zep's own plans, from its pricing page (getzep.com/pricing, read 12 December 2026):

| | Free | Flex | Flex Plus | Enterprise |
|---|---|---|---|---|
| Price | $0 | $125/month | $375/month | Custom |
| Credits per month | 10,000 | 50,000 | 200,000 | Negotiated |
| Then (overage) | Not listed; no auto top-up | $25 per 10,000 credits | $75 per 40,000 credits | Negotiated |
| Auto top-up when below 20% | No | Yes, 10,000 credits ($25) | Yes, 40,000 credits ($75) | Custom |
| Credits roll over | No | 30 days | 60 days | Custom |
| Requests per minute | Varies with service load | 600 | 1,000 | Guaranteed |
| Projects | 2 | 5 | 10 | Unlimited |
| API logs kept | Not listed | 1 day | 7 days | 1 year |
| Where it runs | Zep Cloud | Zep Cloud | Zep Cloud | Zep Cloud, Cloud with your own keys, or your VPC |

Every plan has unlimited memories, retrieval and users; you pay only for the Episodes you ingest. Agent Skills are free on every plan until 4 January 2027.

If you're happy with a managed service and those numbers, Zep is a strong temporal memory option. If not, read on.

## Zep alternatives at a glance

| Tool | What it is | License | Self-host | Temporal facts | Hosted pricing (checked 10 Dec 2026) |
|---|---|---|---|---|---|
| **Zep** (for reference) | Managed context service with a temporal context graph | No; Community Edition stopped | Enterprise only (your VPC) | Yes, temporal context graph (its pricing page) | Free 10,000 credits a month; Flex $125 (50,000 credits); Flex Plus $375 (200,000) (getzep.com/pricing, read 12 Dec 2026) |
| **Graphiti** | Open-source temporal graph framework (Zep's core) | Apache 2.0 | Yes, bring Neo4j, FalkorDB or Neptune, or embedded Relate | Yes, bi-temporal with validity windows | None (library) |
| **Hindsight** | Memory server with retain/recall/reflect | MIT, every feature included | Yes, Docker, pip, Helm or embedded | Yes, time data extracted; time-range recall | Hindsight Cloud: pay as you go, retain $10 and recall $0.75 per 1M tokens, reflect $0.05 per call, $5 free credit for new accounts (hindsight.ai/pricing, read 10 Dec 2026) |
| **Mem0** | Memory layer for user, session and agent facts | Apache 2.0 | Yes, library or Docker server | Time-aware ranking; facts appended, not invalidated | Free (10,000 adds and 1,000 retrievals a month for 30 days, then your own LLM key with 50,000 adds and 10,000 retrievals); Custom (mem0.ai/pricing, read 10 Dec 2026: plan cards show Free and Custom only; its comparison pages say "Starting from $19/month") |
| **Letta** | Stateful agent harness | Apache 2.0 | Yes, local or App Server | No explicit fact timeline | Free ($0, 3 stateful agents); Pro $20/mo with $20 of credits (docs.letta.com/pricing, read 10 Dec 2026) |
| **Cognee** | Knowledge graph memory engine | Apache 2.0 | Yes, pip or Docker | Not stated on its pricing page | Standard $0 with $10 of free usage to start, then $0.10 per 1M; Premium $99/mo |
| **Supermemory** | Memory, RAG and user-profile API | Repo and plugins MIT; SDKs Apache 2.0; memory engine not open source | Free local binary (up to 10,000 documents, not open source); own cloud or dedicated instance on Scale ($399/mo) and Enterprise | Handles temporal changes and expiry (its README) | Free: $5 of credits a month; Pro $19/mo; Max $100/mo; Scale $399/mo (supermemory.ai/pricing, read 10 Dec 2026; page dated 30 Sep 2026) |
| **[Honcho](/articles/honcho-llm-memory/)** | Memory service that models each user or agent as a peer (background reasoning) | AGPL-3.0 (repo README, read 9 Dec 2026) | Yes, `honcho start --setup` or Docker Compose; needs Postgres with pgvector and an LLM key | Conclusions cite their source messages (since 3.5.0); its docs describe no validity windows | Managed: $2 per 1M ingested tokens, context() reads free, $5 free credit, and $5 more a month once a card is added (honcho.dev home page, read 9 Dec 2026; honcho.dev/pricing returns 404) |

Prices are published list prices and change often. Check each vendor's page before deciding.

On benchmarks, Zep's paper (arXiv 2501.13956, read 7 December 2026) reports 94.8% on DMR against 93.4% for MemGPT (gpt-4-turbo; the MemGPT figure is quoted from MemGPT's paper), and accuracy gains of up to 18.5% on LongMemEval (with gpt-4o). Mem0's [comparison page](https://mem0.ai/compare/mem0-vs-hindsight) lists Hindsight at 94.6 and Mem0 at 94.4 on LongMemEval, and Hindsight ahead on the long-history BEAM test (73.9 vs 64.1 at 1M tokens, 64.1 vs 48.6 at 10M). All of these are vendor-run, with different setups. Zep's own page against Mem0 (read 8 December 2026) claims 94.7% on LoCoMo against 91.6% for mem0, in a run Zep did. Mem0's comparison page for Zep (mem0.ai/compare/mem0-vs-zep, read 11 December 2026) lists Zep at 80.32 on LoCoMo in its table and 83 on its benchmark card, and 71.2 on LongMemEval (GPT-4o) and says "Starting from $125/month" for Zep. Neither vendor page includes Hindsight, so the two sets of numbers are not comparable with Hindsight's. The side-by-side is in [Zep vs Mem0](/articles/zep-memory-vs-mem0/).

## Graphiti: the open-source core of Zep

**[Graphiti](https://github.com/getzep/graphiti)** is the framework Zep uses under its service, released under Apache 2.0. It's the most direct open-source answer to "self-hosted Zep." Its README lists Neo4j, FalkorDB, Amazon Neptune, or Relate (embedded, no server) as the graph store (read 7 December 2026). Its README (read 10 December 2026) lists no Kuzu driver, so a Kuzu setup has to move to one of these. The Kuzu driver was removed in 0.32.0 (breaking change #2151 in its release notes, checked 11 December 2026). The 1.0 release candidate (v1.0.0rc1, a prerelease from 9 December, pip does not install it by default) needs Python 3.11 or later, requires a group ID on every ingest, read, update, delete and search call, and moves 57 database methods onto `graphiti.nodes` and `graphiti.edges` (its release notes, read 11 December). Its 0.32.1 patch (24 November 2026) has no code changes; its release notes say it replaces the 0.32.0 GitHub release (read 12 December).

It builds a **context graph**: entities as nodes, facts as edges, and **episodes** (the raw ingested data) as provenance. Each fact has a validity window. When something changes, the old fact is invalidated, not deleted, so you can query what's true now or what was true last March. Retrieval is hybrid: embeddings, BM25 and graph traversal. You can define custom entity and edge types with Pydantic models.

The tradeoff is scope. Graphiti's own README compares it to Zep: with Graphiti you bring your own graph database (Neo4j, FalkorDB or Amazon Neptune), build your own user and conversation management, and tune retrieval performance yourself. Zep runs its own graph database service, Konig, so it needs none of that from you (Graphiti README, Zep vs Graphiti table, read 8 December 2026). It defaults to OpenAI for LLM extraction and embeddings, and works best with models that support structured output.

- **Pick Graphiti** if you liked Zep's temporal model and can operate a graph database.
- **Look elsewhere** if you wanted Zep's turnkey users, threads and dashboard without building them.

## Hindsight

For Hindsight against Zep alone, with the benchmark sources and prices, see [Zep vs Hindsight](/articles/zep-vs-hindsight/).

**[Hindsight](https://github.com/vectorize-io/hindsight)** is an MIT-licensed memory server, and a fit if you want a whole memory service rather than an engine. `retain` extracts facts, entities, relationships and time data with an LLM. `recall` runs semantic, BM25, graph and time-range searches in parallel and merges them with rank fusion and reranking, so a query like "what happened in June?" works. `reflect` reasons over the stored memories.

It also consolidates facts into **observations**, beliefs that keep their supporting evidence and get refined rather than overwritten when new facts arrive. That's a different answer to the problem Zep solves with fact invalidation. Storage is PostgreSQL with pgvector, so there's no separate graph database to run. It deploys with Docker, pip, Helm or embedded in Python, works with 25+ LLM providers including local ones like Ollama, and ships an MCP server plus plugins for Claude Code, Codex, Cursor and Copilot.

On Mem0's own comparison page it scores 94.6 on LongMemEval and leads Mem0 by 9.8 and 15.5 points on BEAM at 1M and 10M tokens, which matters if your users build up long histories. On LongMemEval's temporal-reasoning questions, Hindsight's own paper (Table 3) reports 85.7 with GPT-OSS-120B against Zep's 62.4 with GPT-4o. The judges differ and Zep's column is copied from Supermemory's report, so read it as a claim; the table is in [Zep vs Mem0](/articles/zep-memory-vs-mem0/#temporal-questions-in-longmemeval). Its README says research collaborators at Virginia Tech and The Washington Post reproduced its results. That is a reproduction by partners, not an independent audit.

- **Pick Hindsight** if you want self-hosted, time-aware memory with every feature open source and no graph DB, long user histories, or memory for coding agents.
- **Look elsewhere** if you need Zep's strict per-fact validity windows, or a document knowledge graph. Its default retain modes call an LLM on every write (the `chunks` mode does not), it returns more context per retrieval than Mem0 (3.6x to 6.5x by Mem0's measurement, tunable with `max_tokens`), and the README says it "may be overkill" for simple automation workflows.

## Mem0

**Mem0** extracts facts from conversations with an LLM and stores them for user, session and agent scopes. It runs as a library, a self-hosted Docker server with dashboard and API keys, or the managed Mem0 Platform.

Its April 2026 algorithm is ADD-only: new facts are stored next to old ones instead of overwriting them, and time-aware retrieval ranks the current one higher. Graph memory was removed from the open-source SDK in that release and is now a Platform feature on Custom plans only.

- **Pick Mem0** for a simple, widely integrated user-memory API you can self-host.
- **Look elsewhere** if you need explicit fact validity windows or graph memory in open source.

More in our [Mem0 alternatives comparison](/articles/mem0-alternatives-compared/).

## Letta

**Letta** (formerly MemGPT) is an agent harness, not a memory service. Its README calls the Letta Code product a harness-based one. Letta Code agents store memory as Markdown files in a git-backed store (MemFS), search their own conversation history, and consolidate lessons in the background ("dreaming"). It's Apache 2.0 and runs locally, on a self-hosted App Server, or on Letta Cloud.

- **Pick Letta** if you're building the agent itself and want it to own and edit its memory.
- **Look elsewhere** if you need memory for an agent built in another framework, or a Python SDK. Letta's own README describes its Agent SDK as one for TypeScript applications.

See the [letta ai guide](/articles/letta-ai-guide/) for how its memory works and what it costs, or [Zep vs Letta](/articles/zep-vs-letta/) for the head-to-head.

## Cognee

**Cognee** builds a knowledge graph and vector index from documents, code and conversations, with `remember`, `recall`, `improve` and `forget` operations. It's Apache 2.0, self-hostable with pip or Docker, and since v1.6 can run text memory on local models without an LLM key.

Its pricing page (re-read 9 December 2026) lists a free Standard plan, Premium at $99 a month and a Business plan at $499, plus Enterprise as a deployment in your own cloud. It does not list bi-temporal fact tracking, so check the docs before you rely on it for fact history.

- **Pick Cognee** if your memory is mostly company knowledge, documents and code.
- **Look elsewhere** if the main job is per-user facts that change over time.

Compare it further on our [Cognee alternatives page](/articles/cognee-alternatives/).

## Supermemory

**Supermemory** is a hosted memory and context API with fact extraction, auto-maintained user profiles, hybrid RAG plus memory search, and connectors for Google Drive, Gmail, Notion, OneDrive and GitHub. Its README says it handles temporal changes, contradictions and forgetting of expired information.

- **Pick Supermemory** if you want memory and RAG behind one API with little setup.
- **Look elsewhere** if open, self-run infrastructure is the whole point of leaving Zep. A free local binary exists (up to 10,000 stored documents, not open source). Running it in your own cloud or on a dedicated instance is on the $399/month Scale plan.

**Documents.** Since v1.3.0 (24 November 2026) Hindsight also keeps documents in knowledge banks: PDFs and other files stored as written, searched by meaning and keyword, with no LLM at ingest. In Vectorize's own runs it ranks first on LegalBench-RAG (87.2) and second on ViDoRe V3. Memory and document search are different jobs; see [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

## What each alternative does when a fact changes

Zep's main idea is that a fact can change without losing its history. Each alternative answers that question differently. Rows below come from each project's own README or docs, read 7 December 2026.

| Tool | What happens when a fact changes | Source |
|---|---|---|
| **Graphiti** (Zep's open-source core) | Each fact has a validity window. When a fact is superseded, its window closes; it is kept, so you can ask what was true at an earlier time | Graphiti README: "when (if ever) it was superseded" |
| **Mem0** (open-source v3) | Extraction is a single LLM pass that only adds facts (ADD-only, "no UPDATE/DELETE"). Old and new facts both stay in the store | Mem0 migration guide, "How the New Algorithm Works" |
| **Hindsight** | Observations are refined rather than overwritten, and each keeps the facts behind it | Hindsight README (see its observations section) |
| **Honcho** | Reasoning runs in the background and updates what it stores about each peer. Its docs say it "understands entities that change over time" and handles contradictions; they do not describe an overwrite or validity-window rule | Honcho docs, introduction |
| **Letta** | Memory is Markdown files the agent edits; each edit is a git commit, so the older text stays in history | Letta MemFS docs |

So if you need explicit validity windows, Graphiti is the only one in this list whose docs describe them. Mem0's ADD-only write keeps history but leaves the ranking to retrieval. Hindsight and Honcho keep evidence and conclusions, which answers a different question: "why does the agent believe this?" rather than "what was true on a date?"

## How to choose a Zep alternative

Start with the reason you're leaving.

| If you're leaving Zep because... | Look at |
|---|---|
| You need open source and self-hosting with the same temporal graph model | Graphiti |
| You need a self-hosted memory server without running a graph DB | Hindsight, Mem0 |
| You want graph, time-range recall and consolidation self-hosted, all free | Hindsight |
| Your users build up long histories | Hindsight |
| Your memories hold personal data or secrets and you want them scanned before storage | Hindsight (opt-in Memory Defense: 45 patterns, redacts or blocks matches; its pricing page lists it under Enterprise, so check your plan) |
| You need memory for coding agents (Claude Code, Codex, Cursor) | Hindsight, Mem0 |
| Memory that models each user as a person, and what one agent knows about another | [Honcho](/articles/honcho-llm-memory/) (AGPL-3.0) |
| You want a simple user-memory API | Mem0, Supermemory |
| Your data is mostly documents and code | Cognee |
| You want the agent itself to manage memory | Letta |
| Credit costs grow with ingestion volume | Any self-hosted option; you pay for LLM extraction instead |

Two checks before you migrate:

1. **Do you rely on fact history?** If your agent answers "what was true before?", you need explicit time handling. Graphiti does it with validity windows; Hindsight with time-aware recall and evidence-backed observations. Read more on [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).
2. **Who pays for extraction?** Self-hosting removes Zep's credits but not the LLM calls. Graphiti and Mem0 call an LLM on writes; Hindsight does by default, unless a bank uses its `chunks` retain mode. Estimate tokens per message before you compare bills.

**See also:** [best AI agent memory](/articles/best-ai-memory-framework/) for a verdict by use case, [ai memory pricing](/articles/ai-memory-pricing-compared/) for every product's plans side by side, and [migrate zep to hindsight](/articles/migrate-zep-to-hindsight/).

For how to test these systems yourself, and why a score moves with the harness, see [LLM memory evaluation](/articles/llm-memory-evaluation/).


## FAQ

### Is Zep still open source?

Zep's memory service is not. In April 2025 Zep announced it would stop maintaining and releasing Zep Community Edition; the code sits in a legacy folder, unsupported. Zep's open-source work now goes into Graphiti, its Apache 2.0 temporal knowledge graph framework.

### What is the best open-source alternative to Zep?

Graphiti is the closest, since it is the graph framework inside Zep, but you run the graph database and build user and thread management yourself. For a complete self-hosted memory server, Hindsight (MIT) includes graph and time-range recall on PostgreSQL with every feature open source, and Mem0 and Cognee (Apache 2.0) are other full options with different memory models.

### Do unused Zep credits roll over?

Only on paid plans. Flex credits roll over for 30 days and Flex Plus credits for 60 days. Free plan credits do not roll over. Both paid plans top up automatically when the balance drops below 20%. Zep's pricing page, read 10, 11 and 12 December 2026, says the same.

### Is there a free Zep alternative?

Yes. Graphiti (Apache 2.0) and Hindsight (MIT) are free to self-host; you pay only your own LLM and database. Hosted, Cognee's Standard plan is $0 with $10 of free usage to start, Supermemory's Free plan gives $5 of credits a month, Zep's own free tier gives 10,000 credits a month, and Hindsight Cloud gives new accounts $5 of free credit (hindsight.ai/pricing, read 6 December 2026). Pricing pages read 10 December 2026 (Cognee, Supermemory, Zep); Letta's pricing page (docs.letta.com/pricing, read 10 December) lists the same Free plan with 3 stateful agents.

### Is Honcho a Zep alternative?

For managed memory that models each user, yes; for fact history, not really. Honcho (Plastic Labs) stores messages and reasons about each peer in the background. Its managed service charges $2 per 1M ingested tokens, with free context reads (honcho.dev home page, read 12 December 2026). Its server is AGPL-3.0 and self-hosts on PostgreSQL with pgvector plus one LLM key. Its docs describe no validity windows, so if you must know what was true on a given date, pick Zep or Graphiti. Pick Honcho if you want a model of each person and can accept the AGPL.

### What is the cheapest hosted Zep alternative?

It depends on how much you write and read. Zep bills per ingested episode, with 10,000 free credits a month and Flex at $125 for 50,000 credits; retrieval is not metered. Cognee's Standard plan is $0 with $10 of free usage to start, then $0.10 per 1M. Supermemory's Free plan gives $5 of credits, and its Pro plan is $19 a month with $20 of credits. Mem0's Free plan runs for 30 days, then you bring your own LLM key. Check each pricing page before you commit; they change.

### How much does Zep cost?

As of 7 December 2026, Zep has a free tier with 10,000 credits a month, Flex at $125/month (50,000 credits, then $25 per 10,000) and Flex Plus at $375/month (200,000 credits, then $75 per 40,000), plus custom Enterprise. A credit covers ingesting up to 350 bytes; retrieval and storage are unmetered. Where available, a webhook invocation uses 1/8 of a credit. Zep's Agent Skills are free on every plan until 4 January 2027, which does not change the credit prices. Zep's pricing page, read 12 December 2026.

### Can I move from Zep users and threads to Hindsight banks?

Not one for one. Hindsight keeps memory in banks, and banks are isolated from each other, so you choose the bank for each user, agent or project. The Hermes plugin's bank_id_template can build one per profile, project or user. We found no separate user or thread object in Hindsight's API docs, so map each Zep user ID to a bank ID in your own code before you import anything.

### Is Graphiti the same as Zep?

No. Graphiti is an Apache 2.0 open-source framework for temporal graphs; Zep is a managed context service. The Graphiti README's Zep vs Graphiti table (read 8 December 2026) says Zep runs its own graph database service, Konig, while with Graphiti you bring Neo4j, FalkorDB, Amazon Neptune or Relate. Both give facts validity windows. The v1.0.0rc1 release (9 December 2026) is a prerelease with breaking API changes and needs Python 3.11 or later. Group IDs become required on every write and read, so pin the version and read its migration guide before you upgrade from 0.x.

### Which Zep alternative keeps the history of a changed fact?

Graphiti is the one whose docs describe validity windows: a superseded fact gets a closing date and is kept (Graphiti README). Mem0's April 2026 open-source algorithm only adds facts, so the old and new versions both stay, and retrieval ranks the current one (Mem0 migration guide). Hindsight refines observations and keeps the facts behind them. Letta keeps each memory edit as a git commit (MemFS docs).

