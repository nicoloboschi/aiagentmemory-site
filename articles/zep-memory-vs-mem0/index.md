# Zep vs Mem0: Temporal Graph vs Fact Memory

> Zep vs Mem0 compared (Dec 2026): temporal context graph vs extracted facts, open source, self-hosting, APIs, pricing, the benchmark dispute, how to pick.

Source: https://aiagentmemory.org/articles/zep-memory-vs-mem0/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (checked 10 December 2026):** pick Mem0 for simple per-user preference memory that you want to run yourself, with the smallest API. Pick Zep when facts change and you need to know what was true on a given date, or Graphiti if you want that graph open source and can run a graph database. Every LoCoMo score here is the vendor's own. The one outside test, MemoryTax (one conversation), had Mem0 OSS ahead of Graphiti with all three models.

**Zep vs Mem0** is a choice between two ways of storing what an agent learns. **Zep** keeps a temporal knowledge graph where every fact has a validity window, so old facts are invalidated rather than lost. **Mem0** extracts short facts into a vector store with entity linking, and ranks them by semantic, keyword and entity match. Mem0 is open source; Zep is a managed service with Graphiti as its open-source core.

Many teams weighing the two also look at **[Hindsight](https://github.com/vectorize-io/hindsight)**, an MIT-licensed memory server that does time-aware graph recall like Zep but runs fully self-hosted like Mem0. On Mem0's own comparison page it leads Mem0 by 9.8 and 15.5 points on the long-history BEAM 1M and 10M tests. Since 1.3.1 (2 December 2026) its default date reader, text2date, reads dates in questions such as "last Tuesday" in 16 languages, in about a millisecond; its model is hs-date-1. This page compares all three on memory model, open-source status, APIs, pricing and benchmarks, based on their docs, READMEs and pricing pages. Zep's and Mem0's pricing pages were re-read on 10 December 2026: Zep's prices match, and Mem0's plan cards still show only Free and Custom (its FAQ text mentions a paid Pro plan; see Pricing). If you are moving a Zep graph rather than comparing, see [migrate Zep to Hindsight](/articles/migrate-zep-to-hindsight/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What are Zep and Mem0?

**Zep calls itself an enterprise context layer. Its core is a managed service that builds a temporal context graph per user or account from messages and business data, and returns a prompt-ready block of relevant facts. Mem0 is an Apache 2.0 memory layer that uses an LLM to extract facts from conversations, stores them per user, agent or session, and returns them on search.** Zep's README (read 7 December 2026) says agents connect to Zep through MCP or its SDKs.

Zep's design is described in the paper [Zep: A Temporal Knowledge Graph Architecture for Agent Memory](https://arxiv.org/abs/2501.13956) (Rasmussen et al., 2025). Its engine is **[Graphiti](https://github.com/getzep/graphiti)**, released separately under Apache 2.0. See [what is Zep memory](/articles/what-is-zep-memory/) for the full picture.

Mem0's design is described in [arXiv 2504.19413](https://arxiv.org/abs/2504.19413), and its algorithm was rewritten in April 2026. See [what is Mem0](/articles/what-is-mem0-ai/).

## Zep vs Mem0 at a glance

| | Zep | Mem0 | Hindsight |
|---|---|---|---|
| Product form | Managed service (Zep Cloud) | Library, self-hosted server, or Mem0 Platform | Self-hosted server, embedded Python, or Hindsight Cloud |
| Open source | Graphiti (Apache 2.0); Zep stopped maintaining Community Edition (April 2025) | Library and server (Apache 2.0) | Full server (MIT), every feature included |
| Memory model | Temporal graph: entities, facts as edges, episodes as provenance | Extracted facts with embeddings plus an entity collection | Facts, experiences, consolidated observations, mental models |
| Changed facts | Old fact gets an invalid date; history kept | New fact stored next to old one (ADD-only); retrieval ranks the current one | Observations are refined with new evidence, not overwritten |
| Retrieval | Context Block, or graph search with RRF, MMR or cross-encoder reranking | Semantic + BM25 + entity, fused | Semantic + BM25 + graph + time range, fused, cross-encoder rerank |
| Reasoning over memory | No | No | `reflect` returns a reasoned answer |
| Graph in open source | Yes, via Graphiti (bring Neo4j, FalkorDB or Neptune; or embedded Relate) | No; removed in April 2026, now Platform-only | Yes, on PostgreSQL + pgvector; no graph DB to run |
| SDKs | Python, TypeScript, Go | Python, TypeScript, REST, CLI | Python, TypeScript, Go, REST, CLI |
| Self-host the full product | Enterprise BYOC only | Yes, Docker server | Yes: Docker, pip, Helm or embedded |
| Hosted pricing | Free 10,000 credits/mo; Flex $125/mo | Free (30 days, then your own LLM key); Custom | Usage-based, free credits, no seat fee |

Sources: the [Graphiti README](https://github.com/getzep/graphiti), the [Mem0 README](https://github.com/mem0ai/mem0), the [Hindsight README](https://github.com/vectorize-io/hindsight) and each vendor's pricing page.

## How Zep handles memory

Zep organizes data into **users**, **threads** and **episodes**. Every message added to a user's threads becomes an episode in that user's graph. Zep extracts **entities** (nodes) and **facts** (edges) from each episode.

When new data contradicts a fact, Zep doesn't delete it. It sets the time the old fact became invalid. That's the core difference from most memory layers: you can ask what's true now, or what was true last month. Graphiti calls these graphs **bi-temporal**.

Retrieval has two paths. `thread.get_user_context()` returns a **Context Block**, a prompt-ready string assembled from the user's graph. `graph.search()` is the low-level path with scopes (edges, nodes, episodes) and a choice of reranker. With the `zep-cloud` v3 SDK:

```python
import os
from zep_cloud.client import Zep
from zep_cloud.types import Message

zep = Zep(api_key=os.environ["ZEP_API_KEY"])
zep.user.add(user_id="dana")
zep.thread.create(thread_id="dana-1", user_id="dana")

zep.thread.add_messages(
    "dana-1",
    messages=[Message(role="user", name="Dana", content="I switched from Python to Go at work.")],
)

context = zep.thread.get_user_context(thread_id="dana-1")
print(context.context)  # prompt-ready block, built in the background
```

Ingestion is asynchronous, so new facts can take a moment to appear.

## How Mem0 handles memory

Mem0 is simpler. Your code calls `add` with messages and a `user_id`. One LLM call extracts facts like "Dana uses Go at work." Mem0 embeds them, links their entities, and stores them.

Since the April 2026 algorithm, Mem0 doesn't update or delete during extraction. "Dana switched from Python to Go" is stored as a new fact next to any older "Dana uses Python" memory, and time-aware retrieval is meant to rank the current one first. You correct memories explicitly with `update` and `delete`.

```python
from mem0 import Memory

memory = Memory()  # OpenAI + local Qdrant defaults
memory.add("I switched from Python to Go at work.", user_id="dana")

hits = memory.search("what language does Dana use?", filters={"user_id": "dana"}, top_k=5)
for h in hits["results"]:
    print(h["memory"], h["score"])
```

The graph difference matters. Mem0's [migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3) says graph memory "is removed from the open-source SDK." The Platform has a built-in entity graph that boosts ranking, but it doesn't track validity windows the way Zep does.

## Open source and self-hosting

This is where the two diverge most.

**Mem0** you can run yourself completely: the library, or the Docker server with Postgres and pgvector, a dashboard and API keys. You supply the LLM and embedder.

**Zep** you can't, unless you buy Enterprise. Zep stopped maintaining and releasing **Community Edition** in April 2025, [per its announcement](https://www.getzep.com/blog/announcing-a-new-direction-for-zeps-open-source-strategy/) (updated June 2026, read 7 December). The repository stays open under Apache 2.0, with no updates or active support. The getzep/zep README, re-read the same day, says the repo is "not Zep's product or service" and points to Graphiti as the open-source framework. The [Zep pricing page](https://www.getzep.com/pricing) lists Bring Your Own Cloud (deploy in your VPC) under Enterprise, with contact sales. The open-source path is **Graphiti**: the same temporal graph engine, but you run Neo4j, FalkorDB, Neptune or embedded Relate and build users, threads and context assembly yourself. The Graphiti README (read 8 December 2026) draws the same line: Zep runs its own graph database service, Konig, while with Graphiti you bring one of those four stores. Graphiti's latest stable release is 0.32.1 (24 November 2026, GitHub API, read 11 December). It removed the Kuzu graph driver in 0.32.0 (breaking change #2151). Its first 1.0 release candidate, v1.0.0rc1, is a prerelease from 9 December: pip does not install it by default, it needs Python 3.11 or later, and it requires a group ID on every ingest, read and search call (its release notes, read 11 December). Our [Zep Docker guide](/articles/zep-memory-docker/) covers what self-hosting looks like now.

## Pricing

Zep's prices below were re-read on getzep.com/pricing on 9 and 10 December 2026 (rollover, auto top-up at 20% and the per-episode billing rule checked too; on 10 December the Flex and Flex Plus lines were read again in the page text) and still match (Free 10,000 credits, Flex $125 a month, Flex Plus $375 a month, Enterprise custom). Zep's page also lists Agent Skills as free on every plan until 4 January 2027; that does not change the credit prices in the table. Zep's pricing page was read again on 12 December 2026: a Flex top-up adds 10,000 credits for $25 and a Flex Plus top-up adds 40,000 for $75, and Free plan credits do not roll over. Each episode uses 1 credit per 350 bytes, so a 640-byte episode uses 2. Mem0's pricing page, read on 12 December 2026, lists a Free plan and Custom plans. Its comparison pages say 'Starting from $19/month'. This article does not use a Mem0 paid price.

| | Zep Cloud | Mem0 Platform | Hindsight |
|---|---|---|---|
| Free | 10,000 credits/month | Free: 10,000 adds and 1,000 retrievals a month for 30 days | Open source free to self-host; Cloud starts with $5 of free credit for new accounts |
| First paid plan | Flex: $125/month, 50,000 credits (30-day rollover), then $25 per 10,000 | Custom (sales-led) | Cloud: usage-based, no seat fee |
| Next tier | Flex Plus: $375/month, 200,000 credits (60-day rollover), then $75 per 40,000 | Custom plans (sales-led): graph memory, Dream, user profiles, SSO | No feature tiers; graph and temporal recall are in the MIT release |
| Billing unit | 1 credit per episode up to 350 bytes, +1 per extra 350 bytes; retrieval unmetered | Requests: adds and retrievals counted separately | Usage-based (Cloud); self-hosted costs your LLM calls |
| Enterprise | Custom; BYOC, BYOK, SLA | Custom; on-prem, SSO, SLA | Self-host anywhere (Docker, Helm) |
| Rate and project limits | Flex: 600 requests a minute, 5 projects; Flex Plus: 1,000 a minute, 10 projects (Zep pricing page, read 12 December 2026) | None listed on its pricing page (read 12 December 2026) | Not checked for this table |

Zep bills on **ingestion**; searches are free. Mem0 bills on **requests**, and retrievals are the tighter limit on the lower tiers. Which is cheaper depends on whether your app writes a lot and reads a little, or the reverse. Self-hosting Mem0 or Hindsight swaps those bills for your own LLM calls; Hindsight's writes cost more than Mem0's, because its default retain modes and consolidation call an LLM (its `chunks` mode does not). If you are moving a Zep graph to Hindsight, the [migrate zep to hindsight](/articles/migrate-zep-to-hindsight/) steps list the export calls and the fields that do not carry over.

## Benchmarks and the LoCoMo dispute

The two companies have argued publicly over numbers.

- Mem0's 2025 paper scored **Zep at 65.99%** on LoCoMo (LLM-as-judge), below **Mem0 at 66.88%** and **Mem0g at 68.44%**. It also says Zep's memory graph "consumes in excess of 600k tokens" (Section 4.5).
- Zep replied in May 2025 that Mem0 had set Zep up wrong. It named three problems: the user role was given to both participants, timestamps were appended to messages instead of using `created_at`, and searches ran sequentially. Zep reported **75.14% ± 0.17** for itself in [its rebuttal](https://www.getzep.com/blog/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/), read 7 December 2026.
- Zep's own paper (arXiv 2501.13956) reports **94.8% on DMR** against 93.4% for MemGPT. That run used gpt-4-turbo, and the MemGPT figure is quoted from MemGPT's paper. Its abstract also claims accuracy gains of **up to 18.5% on LongMemEval**, which is the gpt-4o result (gpt-4o-mini gave 15.2%).
- Mem0 now reports **92.5 on LoCoMo** and **94.4 on LongMemEval** for its April 2026 algorithm, measured on its managed platform (its README; its migration guide gives 91.6 and 93.4).
- Mem0's own [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight) lists **Hindsight at 94.6 on LongMemEval** and 92 on LoCoMo, and ahead of Mem0 on BEAM: **73.9 vs 64.1 at 1M tokens** and **64.1 vs 48.6 at 10M**. The same page measures Hindsight returning 24K-44K tokens per retrieval against Mem0's under 7K. Hindsight's [benchmark site](https://benchmarks.hindsight.vectorize.io/) reports the same scores.

Who ran each LoCoMo figure, as checked on 7 December 2026:

| Figure | System | Who ran it | Source |
|---|---|---|---|
| 65.99% | Zep | Mem0's team, 2025 paper (LLM judge) | arXiv 2504.19413, Table 2 |
| 75.14% ± 0.17 | Zep | Zep, after the dispute (May 2025, revised June 2026) | Zep blog post |
| 68.44% | Mem0g | Mem0's team, 2025 paper | arXiv 2504.19413, Table 2 |
| 92.5 | Mem0 | Mem0, on its managed platform, April 2026 algorithm | Mem0 README |
| 92 | Hindsight | Stated on Mem0's comparison page, which does not say who ran it | mem0.ai/compare/mem0-vs-hindsight |
| 74.0% | Letta (plain file tools) | Letta, GPT-4o-mini, 12 August 2025 | Letta blog |

Every figure here is vendor-run, with different models, judges and settings. The [Mem0 paper breakdown](/articles/mem0-building-production-ready-ai-agents/) and LLM memory evaluation explain why these numbers don't line up.

## Each vendor's own Zep vs Mem0 page

Both companies publish a head-to-head page that picks the other as the rival. They disagree on Zep's numbers, so read both tables as claims, not as a test.

| | Zep's page (getzep.com/mem0-alternative, read 8 December 2026) | Mem0's page (mem0.ai/compare/mem0-vs-zep, published 8 July 2026) |
|---|---|---|
| LoCoMo | Zep **94.7%** vs mem0 91.6% (1,540 questions) | Zep **80.32** in its table and **83** on its benchmark card; Mem0 92.5 |
| LongMemEval | Zep 90.2% vs mem0 90.4% (top-50 retrieval) | Zep 71.2 (GPT-4o); Mem0 94.4 |
| Retrieval speed | LoCoMo 87 ms vs 3,060 ms; LongMemEval 104 ms vs 2,470 ms (p50) | Not published |
| Tokens per retrieval | LoCoMo 5,760 vs 6,956; LongMemEval 4,408 vs 6,787 | Mem0 under 7,000 on average |
| BEAM 1M / 10M | Not published | Mem0 64.1 / 48.6; Zep "not published" |
| Price shown | None in the benchmark | Zep "starting from $125/month"; Mem0's comparison page shows a starting price that its pricing page (Free and Custom only, read 9 December 2026) does not list |

Zep says both systems ran with the same reader prompts and the same judge, and that Mem0's baseline numbers come from Mem0's own [memory-benchmarks repository](https://github.com/mem0ai/memory-benchmarks). Mem0's page says Zep Community Edition was deprecated in April 2025. Its starting price does not appear in the plan cards of Mem0's own [pricing page](https://mem0.ai/pricing), which list only Free and Custom (read 10 December 2026). That page's FAQ text still names a $19 plan, so the price is unresolved; this article follows the plan cards.

Neither page mentions Hindsight. The Hindsight figures in this article come from Mem0's [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight), and Hindsight's own benchmark site.

## The one outside test: MemoryTax (October 2026)

[MemoryTax](https://arxiv.org/abs/2610.29823) (Shanghai Jiao Tong University, not a memory vendor) ran Mem0 OSS 2.1.0 and Zep's open-source engine, Graphiti OSS 0.30.2, with default settings on one LoCoMo conversation: 419 turns and 152 questions, one run per cell. Each model wrote its own memories and answered. Re-read in the paper on 7 December 2026: every figure in the table below matches its text.

| Model | Full context | Mem0 OSS 2.1.0 | Zep (Graphiti OSS 0.30.2) |
|---|---|---|---|
| GPT-4o-mini | 74% | 78% | 43% |
| GPT-6 Luna | 92% | 80% | 51% |
| Claude Opus 5.5 | 95% | 95% | 87% |

Zep was tested as Graphiti on the Kuzu database, not as Zep Cloud. Graphiti marked Kuzu deprecated in v0.29.2 (8 June 2026) and removed the driver in 0.32.0 (breaking change #2151 in its release notes; its 0.32.1 release notes (24 November 2026) say that patch replaces the 0.32.0 GitHub release; checked 12 December 2026), so that exact setup is no longer one Graphiti ships. The paper's own summary: Mem0 beats full context only with GPT-4o-mini, and its build alone costs more than a whole full-context rollout. Mem0's managed Platform and Hindsight were not tested. The authors name their limits: one conversation, one run per cell and a GPT-4o-mini judge. Mem0's side of the same study is in [the Mem0 paper breakdown](/articles/mem0-building-production-ready-ai-agents/#how-todays-mem0-did-in-an-outside-test).

## Temporal questions in LongMemEval

Zep's selling point is answering "what was true then?", so the question-type split matters more than the overall score. The table below is from Hindsight's paper, "Hindsight is 20/20" (arXiv 2512.12818, Table 3, LongMemEval S, 500 questions; read 9 December 2026). Its authors ran the Hindsight columns; the paper says its Zep and full-context GPT-4o numbers are "taken directly from the Supermemory technical report" and are "reported reference points rather than our independently reproduced baselines."

| LongMemEval S (score, %) | Full context GPT-4o | Zep (GPT-4o) | Hindsight (GPT-OSS-20B) | Hindsight (GPT-OSS-120B) | Hindsight (Gemini-3) |
|---|---|---|---|---|---|
| Temporal reasoning | 45.1 | 62.4 | 79.7 | 85.7 | 91.0 |
| Knowledge update | 78.2 | 83.3 | 84.6 | 92.3 | 94.9 |
| Multi-session | 44.3 | 57.9 | 79.7 | 81.2 | 87.2 |
| Overall | 60.2 | 71.2 | 83.6 | 89.0 | 91.4 |

Two cautions. The judges differ: Zep's column uses a GPT-4o judge, and the Hindsight columns use GPT-OSS-120B. And the paper's overall 91.4 is lower than the 94.6 on Hindsight's benchmark site, which is a newer run with another setup. Mem0 is not in this table because we did not find its scores by question type. The same paper's own limit applies: its Zep column is not Zep's run.

## Where Hindsight fits

Hindsight sits between the two designs. Like Zep, it extracts entities, relationships and time data and can search by time range, so "what changed in June?" works. Like Mem0, you can run all of it yourself. Like Graphiti, its open-source release keeps a graph. Unlike Mem0's open-source SDK, which dropped graph memory in April 2026, it also includes temporal recall, consolidation and `reflect` with no paid tier.

It's the strongest pick when:

- **Histories are long.** Its BEAM 1M and 10M leads over Mem0 (+9.8 and +15.5 points, from Mem0's own page) are its clearest measured lead over Mem0, and they come from Mem0's own comparison page.
- **You left Zep for self-hosting.** Zep stopped maintaining Community Edition in April 2025 (see above); Hindsight is a full memory server on PostgreSQL, so you don't operate Neo4j or build users and context assembly the way you would with Graphiti.
- **Your memories hold personal data or secrets.** An opt-in Memory Defense setting scans each retain against 45 secret and PII patterns, then redacts the match or blocks the item before storage. It is off unless a bank turns it on, and it only catches what those patterns match. Hindsight's pricing page lists Memory Defense under Enterprise (read 10 December 2026), so ask Vectorize which plan includes it.
- **The agent should learn, not just recall.** **Observations** merge related facts into evidence-backed beliefs that get refined as facts change, and **mental models** keep standing answers up to date in the background.
- **You build coding agents or use a framework.** One Coding Agents package covers 22 CLI agents, including Claude Code, Codex, Cursor and Copilot. There is also an MCP server, and integrations for LangGraph, CrewAI and the OpenAI Agents SDK.

The limits: it returns 3.6x to 6.5x more context per retrieval than Mem0 by Mem0's measurement (24K to 44K tokens against under 7K), so set `max_tokens` lower if prompt size matters. Writes also cost more by default, since retain and consolidation call an LLM; the `chunks` retain mode stores text with no LLM call. Its README describes time-range filtering and temporal links, but not Zep-style validity windows on each fact (read 7 December 2026), so check that point for your own data. In DolphinBench, a task benchmark made by Mem0's team, Mem0 scores 70.67% against Hindsight's 69.50%, and Hindsight's median latency is slower. Hindsight's [7 December post](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson) disputes that 69.50: it says Mem0 published it with a setup where no recall reached the agent. Its own run with Claude Haiku 5.5 on all 600 tests scored 71.3%, against 70.3% for a raw log. The post is Hindsight's own, so read these as its claims, not a test. And its README says it "may be overkill" for simple n8n-style flows. More in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). If you already run Mem0 and want to move, see [migrate mem0 to hindsight](/articles/migrate-mem0-to-hindsight/).

**Documents.** Since v1.3.0 (24 November 2026) Hindsight also keeps PDFs and other files in knowledge banks, searched by meaning and keyword with no LLM at ingest. Vectorize's own runs (not independent) rank it first on LegalBench-RAG (87.2). Memory and document search are different jobs; see [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

For GitHub stars and package downloads of Zep, Mem0 and seven other memory libraries, collected on the same day, see [Memory Library Statistics](/articles/memory-library-statistics/).

## Zep, Mem0 or Hindsight: how to choose

| If you need... | Pick |
|---|---|
| To know which version of a fact is current, with history | Zep (or Graphiti) |
| Customer or account context built from business data plus chat | Zep |
| A fully self-hosted, open-source memory server | Mem0 |
| Open-source temporal graph and you can run a graph DB | Graphiti |
| Simple per-user preference memory with a small API | Mem0 |
| Low entry price for a hosted service | Mem0 |
| A bill that stays low when you read far more than you write | Zep (searches are not metered) |
| Long histories (hundreds of thousands to millions of tokens per user) | Hindsight |
| Graph and time-aware recall, fully self-hosted, no graph DB | Hindsight |
| An agent that reasons over its memories, not only retrieves them | Hindsight (`reflect`) |
| The fewest tokens per retrieval | Mem0 |

If facts in your domain change often (addresses, plans, account status), Zep's validity windows are the stronger model; see [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/). If you mostly store stable preferences and want to own the stack, Mem0 is the easier fit. If histories run long or you want every feature self-hosted, start with Hindsight. Other options, including Letta and Cognee, are compared in [Zep alternatives](/articles/zep-alternatives/) and [Mem0 alternatives](/articles/mem0-alternatives-compared/). Vectorize also publishes a [Mem0 vs Zep comparison](https://vectorize.io/articles/mem0-vs-zep).

Already on Zep and deciding whether to move? See [migrate zep to hindsight](/articles/migrate-zep-to-hindsight/): the episode export, the field map and what does not carry over.


## FAQ

### What is the difference between Zep and Mem0?

Zep stores memory in a temporal knowledge graph where each fact has a validity window, so it can tell what is true now from what used to be true. Mem0 extracts facts into a vector store with entity linking and hybrid search, and since April 2026 appends new facts instead of overwriting old ones.

### Is Zep or Mem0 open source?

Mem0's library and self-hosted server are Apache 2.0. Zep's managed service is not open source. Zep stopped maintaining Community Edition in April 2025, per its announcement (updated June 2026, read 7 December 2026). The repository stays Apache 2.0 with no updates or support. Zep's open-source project is Graphiti, an Apache 2.0 temporal graph framework that you run with your own Neo4j, FalkorDB or Neptune database.

### Which scores higher on LoCoMo, Zep or Mem0?

It depends on who ran the test. Mem0's 2025 paper scored Zep at 65.99% and Mem0's graph variant at 68.44%. Zep said the setup was wrong and reported 75.14% for itself. Both are vendor-run numbers with different setups, so test on your own data.

### Is there a free, open-source version of Zep's graph?

Yes, Graphiti. It is Zep's open-source graph framework under Apache 2.0, and its facts carry validity windows. You run it yourself on Neo4j, FalkorDB or Neptune. Zep's hosted service is proprietary, and self-hosting it is an Enterprise option. Graphiti is getzep/graphiti, with 33,453 stars on 10 December 2026 (GitHub API, about 22:27 UTC). Its newest stable release is v0.32.1 (24 November 2026). On 9 December 2026 the release v1.0.0rc1 was published on GitHub as a prerelease with breaking API changes (group IDs are now required; GitHub release notes, read 10 December). pip skips release candidates unless you pin the version, so read Graphiti's migration guide before you move from 0.x.

### Which is better, Zep or Mem0?

Neither wins on every test. Pick Mem0 for simple per-user preference memory that you can self-host with a small API. Pick Zep, or Graphiti if you run it yourself, when facts change over time and you need to know what was true on a given date. In the one outside test, MemoryTax (October 2026, one LoCoMo conversation), Mem0 OSS beat Zep's open-source engine, Graphiti, with all three models: 78% against 43% with GPT-4o-mini, 80% against 51% with GPT-6 Luna, and 95% against 87% with Claude Opus 5.5. Hindsight was not in that test.

### Is Zep cheaper than Mem0?

It depends on how many writes and reads your app makes. Zep bills on ingestion and does not charge for searches: Free gives 10,000 credits a month, and Flex is $125 a month for 50,000 credits, then $25 per 10,000. Mem0 bills every add and every retrieval. Its pricing page, read on 9 December 2026, lists a Free plan (10,000 adds and 1,000 retrievals a month for 30 days, then your own LLM key with 50,000 adds and 10,000 retrievals) and Custom plans. You pay your LLM provider for extraction. Zep's prices were read on 9 December 2026.

### Does Mem0 still have graph memory in its open-source version?

No. Mem0's migration guide says graph memory 'is removed from the open-source SDK' in its April 2026 algorithm. Graph memory (entity linking), Dream and user profiles are on Mem0's Custom plan, read on its pricing page on 7 December 2026. Graphiti (Apache 2.0) and Hindsight's MIT server both keep a graph in their open-source releases.

### Why do Zep and Mem0 report different LoCoMo scores for Zep?

Each company ran its own setup. Mem0's comparison page shows Zep at 80.32 on LoCoMo in its table and 83 on its benchmark card (both read 11 December 2026), and Zep's own page, read 8 December 2026, reports 94.7% against 91.6% for mem0 on 1,540 questions. Mem0's 2025 paper had Zep at 65.99%, and Zep's May 2025 rebuttal gave 75.14%. Pick the setup that matches your own app before you trust any of these.

### Which is faster, Zep or Mem0?

Each vendor's own numbers favour itself. Zep's page, read 8 December 2026, reports 87 ms against 3,060 ms on LoCoMo, and 104 ms against 2,470 ms at p50 on LongMemEval. Mem0's 2025 paper measured total p95 response time at 1.44 s for Mem0 and 2.93 s for Zep, on a different setup. Time both on your own data and database.

### What does Mem0 cost?

Mem0's pricing page, read on 10 December 2026, shows a Free plan (10,000 adds and 1,000 retrievals a month for 30 days, then 50,000 adds and 10,000 retrievals with your own LLM key) and Custom plans in its plan cards. Its comparison pages say 'Starting from $19/month'. We list only Free and Custom in our tables. Custom plans are sales-led, so check the live page before you budget.

### Is there a third option besides Zep and Mem0?

Yes, Hindsight, an agent memory server made by Vectorize. Its server is MIT-licensed and open source in full, including the graph, temporal recall and mental models, so self-hosting it is free. Its hosted option, Hindsight Cloud, is usage-based and gives new accounts $5 of free credit (Hindsight pricing page, read 6 December 2026). On its own site Hindsight reports 94.6 on LongMemEval S and 92 on LoCoMo. Vectorize ran those, so they are not independent tests. Test it next to Zep and Mem0 on your own facts before you choose.

### Which does better on temporal questions, Zep or Hindsight?

In Hindsight's own LongMemEval run (arXiv 2512.12818, Table 3, read 9 December 2026), temporal-reasoning questions scored 62.4 for Zep with GPT-4o and 85.7 for Hindsight with GPT-OSS-120B (91.0 with Gemini-3). Knowledge-update questions scored 83.3 for Zep and 92.3 for Hindsight with GPT-OSS-120B. Zep's column is copied from Supermemory's report, and the two sides used different judges, so it is not a like-for-like test. The paper does not test Zep's validity windows, and we did not find Mem0's scores by question type.

