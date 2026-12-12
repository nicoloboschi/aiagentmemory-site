# Hindsight vs Mem0: Which Agent Memory to Pick (2026)

> Mem0 vs Hindsight, or Hindsight vs Mem0, compared (Dec 2026): how each stores and retrieves memory, open-source vs hosted features, benchmarks and token cost, pricing, and which fits.

Source: https://aiagentmemory.org/articles/mem0-vs-hindsight/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (12 December 2026): pick Hindsight for long histories and for a full feature set you can self-host for free. Pick Mem0 for the smallest prompt per call, the cheapest writes and hosted SOC 2 / HIPAA.** Mem0's own comparison page shows Hindsight ahead on the two BEAM long-history tests, and Mem0 returning 3.6 to 6.5 times fewer tokens per retrieval. Every score is vendor-run.

**Mem0 vs Hindsight** is a choice between two memory layers that sit beside your agent, not inside it. Hindsight does more work per memory: it links entities and time, merges facts into observations in the background, and can reason over them with `reflect`. Mem0 keeps memory lean: one LLM pass extracts facts, and search returns a small set of them cheaply.

The data splits along that line. On Mem0's own comparison page, Hindsight leads by 9.8 points on BEAM 1M and 15.5 points on BEAM 10M, the long-history tests, and ships graph, temporal recall and consolidation in its MIT release, where Mem0 keeps them on its paid Platform. Mem0 returns 3.6 to 6.5 times fewer tokens per retrieval and lists SOC 2 and HIPAA for its Platform. This page compares them on memory model, retrieval, what's free versus paid, benchmarks and cost, using each project's README, docs and pricing pages. Checked 12 October 2026; on 8 December 2026 Mem0's comparison, pricing and platform pages, its README, Hindsight's pricing page and both GitHub star counts were re-read. On 12 December 2026 Mem0's comparison page was read again: every figure below matches it, including the "nearly 4x" line and the compliance answer. For Supermemory, the third option most teams compare, see [Hindsight vs Supermemory](/articles/hindsight-vs-supermemory/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What are Mem0 and Hindsight?

**Mem0 is an Apache 2.0 memory layer that uses an LLM to pull durable facts from conversations, stores them per user, agent or session, and returns the relevant ones on search. Hindsight is an MIT-licensed memory server from Vectorize that extracts facts, entities and time data into memory banks, searches them four ways in parallel, and reasons over them with a reflect operation.**

**[Mem0](https://github.com/mem0ai/mem0)** runs as a Python or TypeScript library, a self-hosted Docker server, or the hosted Mem0 Platform. It had 70,376 GitHub stars in the 08:27 UTC pull on 12 December 2026 (GitHub API). Our page on [what Mem0 is](/articles/what-is-mem0-ai/) covers it in depth.

**[Hindsight](https://github.com/vectorize-io/hindsight)** runs as a Docker container, a pip-installed server, a Helm chart, an embedded Python server, or the managed Hindsight Cloud. It had 71,054 stars in the same 08:27 UTC pull (GitHub API; the repo moved to `hindsightai/hindsight`). The two are close, and Hindsight is slightly ahead on that date (+678). The [Hindsight overview](/articles/ai-memory-hindsight/) covers its design and limits.

Neither runs your agent. Your code (or a framework integration) calls them before and after model turns.

## Mem0 vs Hindsight at a glance

| | Mem0 | Hindsight |
|---|---|---|
| License | Apache 2.0 | MIT |
| Core calls | `add`, `search`, `update`, `delete` | `retain`, `recall`, `reflect` |
| What gets stored | Short extracted facts with embeddings and entities | World facts, experiences, observations, mental models |
| Write path | One LLM pass, ADD-only | LLM extraction of facts, entities, time and causal links, then background consolidation |
| Store text with no LLM call | `infer=False` stores your messages exactly as given (Mem0's add docs, read 8 December 2026) | `chunks` retain mode stores chunks as-is, with no extracted facts or metadata |
| Retrieval | Semantic + BM25 + entity matching, fused (BM25 and entities need the `nlp` extra; Qdrant also needs `fastembed`) | Semantic + BM25 + graph + temporal, fused and reranked |
| Reasoning over memory | No; your prompt does it | `reflect` returns a reasoned answer over memories |
| Graph in open source | Removed in April 2026 (Platform only) | Included |
| Temporal recall, consolidation in open source | Platform only (temporal reasoning, decay, Dream) | Included (temporal recall, observations, mental models) |
| SDKs | Python, TypeScript, CLI; self-hosted REST server | Python, Node/TypeScript, Go, CLI |
| MCP | Hosted Mem0 MCP server for the Platform (mcp.mem0.ai, Mem0 MCP docs read 11 Dec 2026); the open-source README lists none | MCP endpoint per bank, self-hosted or cloud |
| Storage | Vector store of your choice; server uses Postgres + pgvector | PostgreSQL + pgvector, Oracle 23ai, or embedded pg0 |
| Hosted pricing | Free for the first 30 days: 10,000 adds and 1,000 retrievals a month, Mem0 pays the model calls; then 50,000 adds and 10,000 retrievals a month with your own LLM key (pricing FAQ, read 11 December 2026); Custom plans. No paid plan price on Mem0's pricing pages, see below | Usage-based; new accounts start with $5 of free credit |
| Compliance (hosted) | SOC 2 Type 1, HIPAA; Mem0's comparison page (12 Dec 2026) also says GDPR compliant | None listed by Hindsight (Mem0's page says "self-hosting only"; see below) |

Sources: the two READMEs, Mem0's [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight) (compliance row), [Platform vs Open Source](https://docs.mem0.ai/platform/platform-vs-oss) page and [pricing page](https://mem0.ai/pricing).

## How Mem0 stores and retrieves memory

For the paper's design and its LoCoMo numbers, read the [Mem0 paper: building production-ready AI agents](/articles/mem0-building-production-ready-ai-agents/), which lists who ran each score. Mem0 is built to be cheap per call. After an exchange, your code sends the messages to `add`. Since the April 2026 algorithm, an LLM extracts facts in a **single pass** and Mem0 only adds: "Memories accumulate; nothing is overwritten," in the README's words. A changed fact sits next to the old one, and you call `update` or `delete` for corrections.

On `search`, Mem0 scores semantic similarity, BM25 keyword match and entity overlap and fuses them, in a single retrieval call with no agentic loop. Two installs decide whether all three run: the Python `nlp` extra (spaCy, for entities and keyword lemmas; without it search is semantic-only) and, for Qdrant, `fastembed` (without it BM25 is silently off). Its migration guide states both. You put the top results in your prompt.

The open-source SDK and the hosted Platform share these calls, but several features are now **Platform-only**: graph memory, temporal reasoning, memory decay and the **Dream** background consolidation process. The README's benchmark scores also "reflect Mem0's managed platform, which includes proprietary optimizations not available in the open-source SDK."

## How Hindsight stores and retrieves memory

Hindsight does more work at write time. `retain` sends content to an LLM that extracts facts, dates, entities and relationships into an isolated **memory bank** (often one per user or agent). Entities attach to the memories they appear in, and memories link through shared entities, semantic neighbors and causal links.

A background step merges related facts into **observations**: deduplicated beliefs with supporting evidence that get refined as new facts arrive. **Mental models** are standing answers you define, refreshed in the background and read without an LLM call. Since 1.3.1 (2 December 2026), recall also returns a `proof_count` for each observation: how many facts back it.

`recall` runs **four strategies in parallel**: semantic, BM25 keyword, graph and temporal. Results are merged with reciprocal rank fusion, reranked with a cross-encoder and cut to a token budget. `reflect` is an agent loop that reads mental models, observations and facts and returns a reasoned answer.
All of this ships in the open-source build; Hindsight Cloud is the managed option.

## Code: the same task in each

Store a fact about a user, then fetch it before the next turn. Mem0, with the open-source library (defaults to OpenAI, needs `OPENAI_API_KEY`):

```python
from mem0 import Memory

memory = Memory()
memory.add("Alice moved to Berlin in March and works at a robotics startup.", user_id="alice")

hits = memory.search("Where does Alice live?", filters={"user_id": "alice"}, top_k=5)
context = "\n".join(h["memory"] for h in hits["results"])
```

Hindsight, with `hindsight-client` against a local server on port 8888:

```python
from hindsight_client import Hindsight

client = Hindsight(base_url="http://localhost:8888")
client.retain(
    bank_id="alice",
    content="Alice moved to Berlin in March and works at a robotics startup.",
    document_id="chat-2026-10-08",
)

results = client.recall(bank_id="alice", query="Where does Alice live?", max_tokens=2048)
context = "\n".join(r.text for r in results.results)

# Optional: let Hindsight reason over the bank and answer directly
answer = client.reflect(bank_id="alice", query="What should I know before calling Alice?")
```

The shape is the same: write after a turn, read before the next. The difference is what happens on the server between the two calls.

## Benchmarks and token cost

Both vendors publish scores, and both are self-run. Mem0's own [Mem0 vs Hindsight page](https://mem0.ai/compare/mem0-vs-hindsight) lists them side by side:

| Benchmark | Mem0 | Hindsight |
|---|---|---|
| LongMemEval | 94.4 | 94.6 |
| LoCoMo | 92.5 | 92 |
| BEAM 1M | 64.1 | 73.9 |
| BEAM 10M | 48.6 | 64.1 |
| Tokens per retrieval, LongMemEval | 6.7K | 23.9K |
| Tokens per retrieval, LoCoMo | 6.9K | 36.2K |
| Tokens per retrieval, BEAM 1M | 6.7K | 43.6K |
| Tokens per retrieval, BEAM 10M | under 7K | about 27K |

Mem0's [comparison page](https://mem0.ai/compare/mem0-vs-hindsight), checked 8 December 2026 and again on 10 and 11 December 2026 (every figure in the two tables below matches the page), shows the top table with BEAM 10M tokens only. Its headline says Mem0's algorithm "leads across three major memory evaluations," but the same page's cards show Hindsight ahead on LongMemEval (94.6 vs 94.4) and BEAM 1M (73.9 vs 64.1). The cards are the numbers to quote. Its benchmark cards further down the same page show all four token counts, and the table above uses those.

Hindsight's [benchmark site](https://benchmarks.hindsight.vectorize.io/) reports the same Hindsight scores (94.6 LongMemEval, 92 LoCoMo, 73.9 BEAM 1M, 64.1 BEAM 10M) but no token counts. It also lists two rows Mem0's page leaves out: PersonaMem 32K (86.6) and LifeBench EN (71.5), so no Mem0 figure sits beside them. All of these are Vectorize-run: answers by Gemini 3.1 Pro, graded by Gemini 2.5 Flash-Lite, per the site's own notes (checked 10 December 2026). The token columns are Mem0's measurements. Hindsight's README says research collaborators at Virginia Tech and The Washington Post reproduced its results. That is a reproduction by collaborators, not an independent audit.

Read it this way: Hindsight's clearest win is on the very long BEAM sets, where the gap grows with history size (+9.8 at 1M tokens, +15.5 at 10M). That lead is against Mem0. Accuracy is close on the short benchmarks. Mem0 returns far fewer tokens per retrieval. Mem0's page says Hindsight spends "nearly 4x" the tokens for its edge. Per test, from the table above, Hindsight's count is 3.6x Mem0's on LongMemEval, 5.2x on LoCoMo, 6.5x on BEAM 1M and at least 3.9x on BEAM 10M (about 27K against under 7K). Token count per retrieval also depends on settings: Hindsight's `max_tokens` budget is yours to set. Mem0's scores come from its managed Platform, not the open-source SDK.

**Other runs, and where Mem0 leads.** DolphinBench (arXiv 2609.24971, Table 2) was made and run by Mem0's team, over 600 tasks with Hermes and GPT-5.6-Luna, checked 7 December 2026:

| | Accuracy | Total cost | Median latency |
|---|---|---|---|
| Mem0 | **70.67%** | $96.21 | **37.69 s** |
| Hindsight | 69.50% | **$84.65** | 55.31 s |

Mem0 leads on accuracy by 1.2 points. Hindsight is the cheaper of the two and the slower one.

Hindsight's team disputes the 69.50% figure (its post of 7 December 2026, read 9 December). It says Mem0's setup never let recalled memory reach the agent, so the score measured no recall. Its own run, on Claude Haiku 5.5 with the default 4,096-token recall, scores 71.3% on the same 600 tasks. That is a different model from the table, so the two runs are not comparable. The table stays as Mem0's team published it. Other vendors also self-report BEAM scores under their own settings: past.dev reports 90.65 on BEAM 1M (GPT-5.6 Luna answers and judges), and Cognee's README reports 0.79 at BEAM 100K and 0.67 at 10M on a 0-1 scale that it calls exploratory. So the BEAM lead on this page is over Mem0 only.

Older comparisons quote much lower Mem0 numbers, from before its April 2026 algorithm. The [LLM memory evaluation guide](/articles/llm-memory-evaluation/) explains what these benchmarks test and why a small test on your own data matters more than vendor tables.

## Self-hosting, hosting and cost

**Mem0 open source** costs only your LLM, embedder and vector store. Every `add` makes one extraction call. The self-hosted server adds Postgres with pgvector, a dashboard and API keys. Since 26 October 2026 the Platform has a Free plan (10,000 adds and 1,000 retrievals a month for 30 days, then 50,000 and 10,000 once you connect your own LLM key, which pays for extraction) and sales-led Custom plans, the only ones with graph memory and Dream ([pricing FAQ](https://docs.mem0.ai/platform/pricing)). Mem0 lists SOC 2 and HIPAA for its Platform.

**Mem0's paid price is not settled (read 11 December 2026).** Mem0's pricing page and its pricing FAQ show Free and Custom only, with no paid price (live read, 11 December). Its comparison page still says "Starting from $19/month". So this page gives no Mem0 paid price.

**Hindsight open source** costs your LLM calls plus a PostgreSQL database. Retain and consolidation use an LLM by default, so writes cost more than Mem0's single pass. Two ways to cut that: the `chunks` retain mode makes no LLM call, and async retains on OpenAI, Groq or Gemini can use their Batch APIs at 50% less on fact extraction, with results within 24 hours (Hindsight's retain docs, read 8 December 2026). **Hindsight Cloud** is pay as you go, and new accounts start with $5 of free credit. Retain costs $10 and recall $0.75 per 1M tokens, reflect $0.05 per call, and memories are free to store for their first 30 days ([pricing](https://hindsight.ai/pricing); the retain, recall and reflect prices were read on 11 December 2026).

## Where each one wins

**Hindsight is the stronger pick when:**

- **Histories are long.** Its lead over Mem0 on BEAM grows with size: 73.9 vs 64.1 at 1M tokens, 64.1 vs 48.6 at 10M, on Mem0's own page. Other vendors' BEAM self-reports are in the benchmarks section above.
- **You want every feature self-hosted for free.** Graph links, temporal recall, observations, mental models and `reflect` are all in the MIT release. Mem0 keeps graph memory, temporal reasoning, decay and Dream on its hosted Platform (graph memory and Dream only on custom paid plans).
- **The agent should learn, not just look things up.** Observations merge facts into evidence-backed beliefs that get refined over time, and `reflect` answers questions that need reasoning across many memories.
- **Questions name dates.** Since 1.3.1 (2 December 2026) recall reads the dates in a question with its own small model, hs-date-1 (MIT, about 1 ms on CPU, 16 languages, no LLM call). It scored 98.7% on 834 date tests Vectorize wrote for dateparser, which scored 91.0%. Those are Vectorize's own tests. Its post lists limits: whole days only, and personal events such as "my birthday" give no date.
- **You run coding agents or a framework.** It has one Coding Agents package for 22 CLI agents, including Claude Code, Codex, Cursor and Copilot, an MCP server, and integrations for LangGraph, CrewAI, the OpenAI Agents SDK and others.
- **You want a safety check before storage.** Its Memory Defense is opt-in: each retain is scanned against 45 secret and PII patterns, and a match is redacted or blocked before it is stored. Banks are isolated from each other. Hindsight's pricing page lists Memory Defense under Enterprise, so do not count on it on the free or Cloud plans. It catches leaked secrets and personal data, not a malicious instruction written in plain words (see [AI memory injection](/articles/ai-memory-injection/)).
- **You use a model from any provider.** Hindsight works with 25+ LLM providers, local ones included (Ollama, LM Studio and others), so the memory layer does not tie you to one vendor's model.

**Mem0 is the stronger pick when:**

- **Prompt size matters.** It returns under 7K tokens per retrieval against Hindsight's about 27K at BEAM 10M, on Mem0's page. Hindsight's `max_tokens` budget is yours to set lower, but the benchmark scores above come with the larger count.
- **Writes must be cheap.** One LLM pass per `add`; Hindsight's default retain and consolidation call an LLM (its `chunks` mode does not, but then it stores text without extracted facts).
- **You need compliance on a hosted service.** Mem0 lists SOC 2 Type 1 and HIPAA for its Platform.
- **You need a compliance certificate today.** Mem0 lists SOC 2 Type 1 and HIPAA. We found no compliance certification published for Hindsight. Mem0's comparison page lists Hindsight's compliance as "Not publicly disclosed" (checked 8 December 2026). Its FAQ on the same page (read 12 December 2026) answers "Does Hindsight have enterprise compliance like SOC 2 or HIPAA?" with "Not on its managed cloud — compliance is available via self-hosting only." Mem0 gives no source for that line, and we found no Hindsight certificate to check it against.

**Documents.** Since v1.3.0 (24 November 2026) Hindsight also keeps documents in knowledge banks: PDFs and other files stored as written, searched by meaning and keyword, with no LLM at ingest. In Vectorize's own runs it ranks first on LegalBench-RAG (87.2) and second on ViDoRe V3. Memory and document search are different jobs; see [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

**Which is free to run at home?** Both are free to self-host. Hindsight's MIT release has the full feature set (graph links, temporal recall, observations, `reflect`), so you pay only for your LLM calls and PostgreSQL. Mem0's open-source SDK dropped graph memory in April 2026, and temporal reasoning, decay and Dream are on its paid Platform. Both need an LLM key for writes.

## Mem0 or Hindsight: how to choose

| If you... | Pick |
|---|---|
| Have very long histories (hundreds of thousands to millions of tokens per user) | Hindsight, on BEAM results |
| Want graph links, time queries and consolidation in open source, free | Hindsight |
| Want the memory layer to return a reasoned answer over its memories | Hindsight (`reflect`) |
| Build coding agents (Claude Code, Codex, Cursor) | Hindsight, for its Coding Agents package |
| Want the smallest token cost per retrieval | Mem0 |
| Need per-user preference memory in a chat or support app with tight prompt budgets | Mem0 |
| Want SOC 2 / HIPAA on a hosted service today | Mem0 Platform |
| Run simple n8n-style flows | Mem0, or plain files; Hindsight's README calls itself possibly "overkill" there |

Already on Mem0 and thinking about switching? Read the [migrate mem0 to hindsight](/articles/migrate-mem0-to-hindsight/) steps: the export code, the field map and what does not carry over.

Other tools take other positions: Zep and Graphiti track fact validity over time, Letta lets the agent edit its own memory, and Cognee builds graphs from documents. See [Mem0 alternatives](/articles/mem0-alternatives-compared/), [Mem0 vs Letta](/articles/mem0-vs-letta/) and the [LLM memory comparison](/articles/llm-memory-comparison/). For the concepts, start with [AI agent memory explained](/articles/ai-agent-memory-explained/).

For what each memory product charges, plan by plan, see [AI memory pricing](/articles/ai-memory-pricing-compared/).


## FAQ

### What is the difference between Mem0 and Hindsight?

Both are memory layers your agent calls to store and fetch memories. Mem0 extracts short facts in one LLM pass and returns them with a lean, token-efficient search. Hindsight extracts facts, entities and time data, consolidates them into observations in the background, searches four ways at once, and adds a reflect call that reasons over memories.

### Is Hindsight more accurate than Mem0?

On long histories, yes, by Mem0's own comparison page: Hindsight leads on BEAM 1M (73.9 vs 64.1) and BEAM 10M (64.1 vs 48.6). On the shorter tests they're close: Hindsight 94.6 vs 94.4 on LongMemEval, Mem0 92.5 vs 92 on LoCoMo. Mem0 returns 3.6 to 6.5 times fewer tokens per retrieval. In DolphinBench, a benchmark made by Mem0's team, Mem0 is 1.2 points ahead on accuracy, but Hindsight's team disputes that 69.50: it says the setup never let recalled memory reach the agent (its 7 December 2026 post, read 9 December). All scores are vendor-run.

### What is memt-01, and is it a Hindsight alternative?

Not quite. MemT-1.0 (people type it as memt-01) is a family of memory models from MemTensor, the team behind MemOS. Its memory sits inside the model: its README says it keeps history without re-reading the original context at inference. You run it as a model, not as a memory server next to your agent, which is how Mem0 and Hindsight work. Its README lists three sizes: Nano (Qwen3.6 backbone), Flash (DeepSeek-V4-Flash) and Pro (NVIDIA Nemotron). We found no published comparison with Hindsight, so this page makes none. Do not confuse it with Mem-T (arXiv 2601.23014), a different memory agent. Source: the MemT-1.0 README on GitHub, read 9 December 2026.

### Does Mem0 say it beats Hindsight on every benchmark?

No, and its own page does not say so either. Mem0's comparison page (read 10 December 2026) says its algorithm 'leads across three major memory evaluations: LongMemEval, LoCoMo, and BEAM.' Its table shows Hindsight ahead on LongMemEval (94.6 vs 94.4) and on BEAM 1M (73.9 vs 64.1), and Mem0 ahead on LoCoMo (92.5 vs 92). Read the table, not the headline.

### Which is free to run at home, Mem0 or Hindsight?

Both are free to self-host, and you pay only for your LLM calls and database. Hindsight's MIT release includes graph links, temporal recall, observations and reflect. Mem0's open-source SDK dropped graph memory in April 2026; temporal reasoning, decay and Dream are on its paid Platform (checked 4 December 2026).

### Which is better for self-hosting, Mem0 or Hindsight?

Both can run on PostgreSQL with pgvector. Mem0's self-hosted server and Hindsight both use it, but Mem0's library defaults to a local Qdrant store. Hindsight's open-source build includes all its retrieval strategies, graph links and background consolidation. Mem0's open-source SDK dropped graph memory in April 2026, and temporal reasoning, decay and the Dream consolidation process are Mem0 Platform features.

### How does each one handle a fact that changes or contradicts an old one?

Mem0 never overwrites. Since April 2026 a new fact is stored next to the old one, retrieval should rank the newer one higher, and you call update or delete to fix a wrong memory. Its history call returns the change log for one memory. Hindsight keeps observations: beliefs built from quoted facts with a proof count, which are refined when new facts arrive rather than overwritten. A newer same-day amendment beats an older fact (fixed in v1.2.0). Both need you to decide what counts as wrong; neither is a fact checker.

### Can you trace where a memory came from in Mem0 and Hindsight?

Both keep the source you give them. Mem0 stores the metadata you send with each add and lets you filter on it, and its per-memory history call returns the change log for one memory (Mem0's platform-vs-open-source doc, read 8 December 2026). Hindsight stores each retain with the document_id, timestamp and tags you send. Its observations keep quotes from the facts behind them and a proof count, so you can see what backs a belief (Hindsight README and retain docs).

### Where does Cognee fit next to Mem0 and Hindsight?

Cognee is a different shape. Its repo, read 5 December 2026, is Apache 2.0 and calls itself 'the open-source AI memory platform for agents'; it builds a knowledge graph and vector index from documents, code and conversations. Mem0 is a per-user fact store and Hindsight a memory server with recall and reflect. Cognee's pricing page starts at $0 with $10 of free usage, then $0.10 per 1M tokens. See Mem0 vs Cognee and Cognee vs Hindsight for head-to-heads.

### Where does Honcho fit next to Mem0 and Hindsight?

Honcho is AGPL-3.0 with 8,402 GitHub stars (6 December 2026, 18:28 UTC). It is built to model users, agents and groups, which it calls peers, over time. The Honcho vs Hindsight page compares the two on license, self-hosting, prices and the limits of each.

### Where does claude-mem fit next to Mem0 and Hindsight?

claude-mem is a memory plugin for coding agents, mainly Claude Code, not a general memory server. It records each session through lifecycle hooks, compresses it with an LLM and stores it in local SQLite with a Chroma index. Mem0 is a per-user fact store. Hindsight is a memory server with recall and reflect, and it covers Claude Code too, through its Coding Agents package. Our [claude-mem install and cost](/articles/claude-mem/) guide has its install steps and costs.

### Is there a benchmark that compares claude-mem, Mem0 and Hindsight together?

No. The claude-mem README (read 11 December 2026) publishes no benchmark, so there is no three-way score to quote. This page compares Mem0 and Hindsight only, with the scores in the benchmarks section, each one run by its own vendor. Mem0's figures come from its comparison page and README; Hindsight's from its benchmark site.

### Mem0和Hindsight有什么区别？哪个更好？

简短回答：长历史场景下 Hindsight 更强（BEAM 1M：73.9 对 64.1；BEAM 10M：64.1 对 48.6，均来自 Mem0 自己的对比页面）。Mem0 每次检索返回的 token 更少（BEAM 10M 下低于 7K，Hindsight 约 27K），写入路径也更便宜。两者都可以免费自托管：Mem0 为 Apache 2.0，Hindsight 为 MIT。如果你想免费自托管图谱记忆、时间检索和 reflect，选 Hindsight；如果你要更轻量的方案，选 Mem0。所有分数都由各家自己测得。

### Which works better in Chinese or other languages, Mem0 or Hindsight?

We did not test Mem0's language support, so this page cannot say which is better in Chinese. What we can check is Hindsight's side: its self-hosted defaults are English-only (embedding model BAAI/bge-small-en-v1.5, English reranker). Its docs recommend BAAI/bge-m3 and BAAI/bge-reranker-v2-m3 for other languages. Its full-text search handles Chinese on Hindsight Memlake, the Enterprise storage engine (Hindsight's own docs, checked 7 December 2026).

### Which works better as a Hermes Agent memory provider, Mem0 or Hindsight?

Hermes runs one external memory provider at a time, and both are in its plugin catalog. Mem0: hermes plugins install mem0, with Platform, a self-hosted Mem0 server or open source in-process modes, and four tools (mem0_search, mem0_add, mem0_update, mem0_delete). Hindsight: hermes plugins install hindsight, with cloud, local_embedded and local_external modes, and tools hindsight_retain, hindsight_recall and hindsight_reflect. Its local_embedded mode needs an LLM key and stops after 5 minutes idle. Pick Mem0 for a lean per-user store and Hindsight for reflect and long histories. Sources: Hermes memory providers docs (read 8 December 2026) and Hindsight's Hermes plugin doc.

### Can Hindsight cut what a write costs, and does it work for every write?

Partly. Hindsight's retain docs (read 8 December 2026) describe a batch mode: with async retain and OpenAI, Groq or Gemini as the model provider, setting HINDSIGHT_API_RETAIN_BATCH_ENABLED=true sends the fact-extraction calls to the provider's Batch API. Those calls cost 50% less and can take up to 24 hours. The API calls you make do not change. Sync retain is not covered, so a write you wait on still pays the normal price. The docs do not limit it to self-hosted setups. Hindsight's default write still calls an LLM; if you want no extraction call at all, use chunks mode.

