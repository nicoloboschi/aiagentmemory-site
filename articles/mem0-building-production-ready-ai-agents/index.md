# Mem0: Building Production-Ready AI Agents (2025 Paper)

> Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory, the arXiv 2504.19413 paper. Authors' LoCoMo scores: Mem0 66.88%, full context 72.90%.

Source: https://aiagentmemory.org/articles/mem0-building-production-ready-ai-agents/ · Updated 2026-12-11 · aiagentmemory.org


**Short answer:** "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory" is the Mem0 team's preprint on arXiv (2504.19413), submitted 28 April 2025. It describes how Mem0 extracts, updates and retrieves memories, and it introduces a graph variant, **Mem0g**. Both beat the memory baselines on the LoCoMo benchmark with far fewer tokens than full-context prompting. Full context still scored highest on accuracy (72.90% against 66.88%).

The paper is [arXiv 2504.19413](https://arxiv.org/abs/2504.19413), by Prateek Chhikara, Dev Khant, Saket Aryan, Taranjeet Singh and Deshraj Yadav, submitted on 28 April 2025. Everything below comes from that paper unless another source is linked. All results in it are the authors' own. On 10 December 2026 the arXiv abstract page was re-read too: title "Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory", submitted 28 April 2025, no journal listed. On 11 December 2026 it still showed one submission (28 April 2025). Re-read on 7 December 2026 against the paper's Table 2 (arXiv HTML; 66.88, 68.44, 72.90, 60.97, 52.90 and 65.99 all matched that day). On 8 December 2026 the Mem0 README (92.5, 94.4, 71.4, 67.8 and about 7.0K tokens matched) and its migration guide were re-read. On 9 December 2026 the README, the migration guide (91.6, 93.4) and the pricing page were re-read again: all matched, and the pricing page lists only Free and Custom. On 9 December 2026 Zep's rebuttal (75.14% ± 0.17) and Letta's benchmark post (74.0% on LoCoMo with GPT-4o-mini) were re-read too; both match the rows below. On 10 December 2026 the arXiv HTML was re-read again: the question-type table (Table 1, J scores) and the overall Table 2 values match the tables below, and section 4.5 gives Zep's memory graph as "in excess of 600k tokens".

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What does the Mem0 paper propose?

**The Mem0 paper proposes a memory pipeline for LLM agents with two phases: an extraction phase that turns each new message pair into candidate facts, and an update phase where an LLM compares each fact with similar stored memories and decides whether to add, update, delete or ignore it.** Mem0g adds a knowledge graph of entities and relationships on top.

The motivation is the usual one. Context windows are finite, and long ones don't fix the problem. The authors give the example of a user who says they're vegetarian, then spends hours on unrelated coding questions. A full-context approach has to find that preference buried under thousands of tokens. A memory layer can store it once and pull it up when food comes up again. For why large windows still degrade, see [context window limits in LLMs](/articles/context-window-of-an-llm/).

## How Mem0 works in the paper

### Extraction phase

Processing starts when a new message pair arrives: typically the user's message and the assistant's reply. The extractor builds a prompt from three parts:

1. A **conversation summary** stored in the database, refreshed by an asynchronous job so it doesn't slow the main path.
2. The **last m messages** of the conversation (m = 10 in the experiments).
3. The **new message pair** itself.

An LLM reads that prompt and outputs a set of candidate facts, the "salient" information worth remembering.

### Update phase

For each candidate fact, the system retrieves the **top s most similar memories** by embedding (s = 10). It then hands the fact and those memories to the LLM through a function call, and the LLM picks one of four operations:

| Operation | When the LLM picks it |
|---|---|
| **ADD** | No equivalent memory exists |
| **UPDATE** | An existing memory can be extended with the new detail |
| **DELETE** | New information contradicts an existing memory |
| **NOOP** | Nothing needs to change |

There's no separate classifier; the LLM's own judgment drives the choice. All LLM calls in the experiments used **GPT-4o-mini**, and the store was a vector database with dense embeddings.

### Mem0g: the graph variant

Mem0g stores memory as a **directed labeled graph**. Nodes are entities with a type (Person, Location, Event), an embedding and a creation timestamp. Edges are relationship triplets such as `(Alice, lives_in, San_Francisco)`.

Writing works in two LLM stages: an entity extractor, then a relationship generator. When a new triplet conflicts with an existing one, an LLM-based resolver marks the old relationship **invalid instead of deleting it**, so temporal questions can still see it. Retrieval combines an entity-centric search (find matching nodes, expand their edges) with a semantic search over triplet text. The implementation used **Neo4j**.

## Mem0 paper results on LoCoMo

The evaluation used [LoCoMo](https://arxiv.org/abs/2402.17753): 10 long conversations of about 600 dialogue turns and 26,000 tokens each, with roughly 200 questions per conversation. The authors dropped LoCoMo's adversarial category because it has no ground-truth answers.

The main metric is **LLM-as-a-Judge (J)**, averaged over 10 runs, because F1 and BLEU reward word overlap even when the key fact is wrong. Baselines included LoCoMo, ReadAgent, MemoryBank, MemGPT, A-Mem, LangMem, Zep, OpenAI's ChatGPT memory, RAG at many chunk sizes, and full context.

### Overall accuracy, latency and tokens

| Method | Overall J score | Total latency p95 | Memory tokens per query |
|---|---|---|---|
| Full context | 72.90% | 17.12 s | ~26,000 |
| **Mem0g** | **68.44%** | 2.59 s | ~3,600 |
| **Mem0** | **66.88%** | 1.44 s | ~1,800 |
| Zep | 65.99% | 2.93 s | ~3,900 |
| Best RAG (k=2, 256-token chunks) | 60.97% | 1.91 s | n/a |
| LangMem | 58.10% | 60.40 s | ~130 |
| OpenAI memory | 52.90% | 0.89 s | ~4,400 |
| A-Mem | 48.38% | 4.37 s | ~2,500 |

Source: Table 2 of the paper. Two points stand out. **Full context still had the highest accuracy.** The paper's argument is cost, not quality: Mem0 got within about 6 points at a 91% lower p95 latency and over 90% fewer tokens. And the graph variant cost more latency for about 1.5 points of accuracy.

### Results by question type

| Question type (J, %) | Mem0g | Mem0 | Zep | OpenAI memory |
|---|---|---|---|---|
| Single-hop | 65.71 | **67.13** | 61.70 | 63.79 |
| Multi-hop | 47.19 | **51.15** | 41.35 | 42.92 |
| Open-domain | 75.71 | 72.93 | **76.60** | 62.29 |
| Temporal | **58.13** | 55.51 | 49.31 | 21.71 |

Source: Table 1 of arXiv 2504.19413 (the J column, with its ± values left out), read 10 December 2026 from the arXiv HTML. Bold is the best of these four. Full context is not in this table; the paper gives it only overall. These are the authors' own numbers.

- **Single-hop:** Mem0 led with J = 67.13. Adding the graph slightly lowered the score.
- **Multi-hop:** Mem0 led with J = 51.15. The authors note the graph "does not provide performance gains here."
- **Temporal:** Mem0g led with J = 58.13, the clearest case for the graph. OpenAI's memory scored 21.71, which the authors trace to missing timestamps in its stored memories.
- **Open-domain:** Zep scored highest (J = 76.60), ahead of Mem0g (75.71) and Mem0 (72.93).

The abstract's headline "26% relative improvement over OpenAI" compares Mem0's 66.88 with OpenAI's 52.90.

### Memory footprint

Mem0 stored about 7,000 tokens of memory per conversation and Mem0g about 14,000. The authors measured Zep's memory graph at in excess of 600k tokens, and reported that Zep's answers improved when searches were re-run hours after ingestion, which they attribute to background graph processing.

## The Zep dispute over the paper's numbers

Zep publicly rejected the paper's evaluation of its product. In a May 2025 post, ["Lies, Damn Lies, & Statistics: Is Mem0 Really SOTA in Agent Memory?"](https://www.getzep.com/blog/lies-damn-lies-statistics-is-mem0-really-sota-in-agent-memory/), Zep argued that the Mem0 team:

- gave the user role to both participants, in a graph built for one user and one assistant (its words: "assigned the user role to *both* participants");
- appended timestamps to message text instead of using Zep's `created_at` field;
- ran searches one after another instead of in parallel, which Zep says inflated its reported latency.

Zep reported its own corrected score as 75.14% ± 0.17, above Mem0g's 68.44%. That post was itself revised after Zep found a miscalculation in an earlier figure. Zep's post also criticizes LoCoMo: conversations are short enough to fit in modern context windows, there are no knowledge-update questions, and some questions have wrong speaker labels or more than one defensible answer.

Letta added another angle in August 2025. Its [filesystem benchmark](https://www.letta.com/blog/benchmarking-ai-agent-memory) gave a Letta agent plain file tools (grep, search, open, close) over the conversation and reported 74.0% on LoCoMo with GPT-4o-mini, above Mem0's best reported 68.5%. Letta read this as a sign that LoCoMo says more about how an agent manages context than about the memory store.

The fair reading: every number in this debate comes from a vendor running its own or a rival's system. For how memory benchmarks work and where they break, see [LLM memory evaluation](/articles/llm-memory-evaluation/).

## How Mem0 has changed since the paper

The open-source Mem0 SDK, as of 7 December 2026, differs from the paper in the ways below. Sources: the [Mem0 README](https://github.com/mem0ai/mem0) and its [v2-to-v3 migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3).

| | 2025 paper | Open-source SDK (April 2026 algorithm) |
|---|---|---|
| Extraction | An LLM picks ADD, UPDATE, DELETE or NOOP for each fact | Single pass, ADD only: "nothing is overwritten"; corrections are explicit API calls |
| Graph | Mem0g: Neo4j graph; a conflicting relationship is marked invalid | Removed from the SDK; the migration guide says graph memory "is now a Mem0 Platform feature" |
| Retrieval | Top 10 similar memories by embedding (s = 10) | Semantic + BM25 + entity, fused; BM25 only boosts semantic hits |
| LoCoMo | 66.88% (Mem0), 68.44% (Mem0g), judged by an LLM | 92.5 in the README, 91.6 in the migration guide |
| LongMemEval | Not in the paper | 94.4 in the README, 93.4 in the migration guide |
| Who ran it | The Mem0 team, with GPT-4o-mini for every LLM call | Mem0, on its managed platform |

The two Mem0 sources disagree by about a point on the new algorithm's scores. The README's "old" algorithm scored 71.4 on LoCoMo, which is a different measure from the paper's 66.88. Treat every row above as Mem0's own figures.

The README also says where its numbers come from: they "reflect Mem0's managed platform, which includes proprietary optimizations not available in the open-source SDK," and open-source users "should expect directionally similar gains but not identical numbers." So no README score is a score for the open-source SDK alone.

Mem0 now reports 92.5 on LoCoMo and 94.4 on LongMemEval for the new algorithm, measured on its managed platform. Re-read on 11 December 2026: the README still shows those two scores and 71.4 for the old algorithm, and the migration guide still shows 91.6 and 93.4. Those figures aren't comparable with the paper's 66.88, since the judge setup, retrieval budget and models differ. On the same comparison pages, Mem0 lists [Hindsight](https://github.com/vectorize-io/hindsight), an MIT-licensed memory server, level on LongMemEval and LoCoMo but ahead on the long-history BEAM test (73.9 vs 64.1 at 1M tokens), while returning several times more tokens per retrieval. Our [what is Mem0 guide](/articles/what-is-mem0-ai/) covers the current system.

## Mem0's LoCoMo scores, by who ran them

Mem0 has published several LoCoMo numbers. They use different algorithms, judges and models, so compare a score with the one next to it in the same row group. Checked 9 December 2026. The Mem0 comparison page still shows the same benchmark rows and a starting price that its pricing page does not list (the pricing page lists only Free and Custom):

| Score | System | Who ran it | Source |
|---|---|---|---|
| 66.88% | Mem0, 2025 paper (LLM judge) | Mem0's team, GPT-4o-mini for every call | arXiv 2504.19413, Table 2 |
| 68.44% | Mem0g, 2025 paper | Mem0's team | arXiv 2504.19413, Table 2 |
| 71.4 | Mem0, algorithm before April 2026 | Mem0 | README comparison table |
| 91.6 | Mem0, April 2026 algorithm | Mem0 | v2-to-v3 migration guide |
| 92.5 | Mem0 Platform, April 2026 algorithm | Mem0, on its managed platform | README |
| 92 | Hindsight | Vectorize-run (AMB), shown on Hindsight's benchmark site too | mem0.ai/compare/mem0-vs-hindsight; benchmarks.hindsight.ai |
| 78%, 80%, 95% | Mem0 OSS 2.1.0, with GPT-4o-mini, GPT-6 Luna and Claude Opus 5.5 | MemoryTax study (Shanghai Jiao Tong, not a memory vendor) | arXiv 2610.29823 |
| 75.14% ± 0.17 | Zep, its own corrected run | Zep (May 2025 post, revised later) | Zep blog, read 9 Dec 2026 |

The 91.6 and 92.5 rows are the same April 2026 algorithm in two Mem0 documents, 0.9 point apart. The MemoryTax row tested one of the ten LoCoMo conversations, with one run per model. Every other row is the vendor's own run.

## How today's Mem0 did in an outside test

The paper's cost argument got an independent check in October 2026. [MemoryTax](https://arxiv.org/abs/2610.29823) (Zedong Peng, Shanghai Jiao Tong University, not a memory vendor) ran **Mem0 OSS 2.1.0** with default extraction and retrieval (top 200 facts, no reranking) on one LoCoMo conversation: 419 turns, 152 questions. The same model wrote the memories and answered. Re-read on 9 December 2026 from the arXiv HTML: every accuracy and cost figure below matches.

| Model | Full context | Mem0 OSS 2.1.0 | Mem0 build cost | Full-context cost, whole run |
|---|---|---|---|---|
| GPT-4o-mini | 74% | 78% | $0.56 | $0.43 |
| GPT-6 Luna | 92% | 80% | $0.45 | $0.29 |
| Claude Opus 5.5 | 95% | 95% | $25.88 | $17.84 |

Three results bear on the paper's claims:

- **Accuracy is close to full context, as the paper found.** Mem0 beat full context with GPT-4o-mini (78% vs 74%), tied with Claude Opus 5.5 (95%) and trailed with GPT-6 Luna (80% vs 92%), in MemoryTax's Table 2.
- **Answers are cheaper, but building memory costs more than it saves on a short history.** Each Mem0 answer cost less than a full-context answer ($0.074 vs $0.117 per question with Opus 5.5), but in MemoryTax, building the memory alone cost more than the whole full-context run with every model. The paper's 90% token saving is real at answer time; on one conversation that fits in the window, the write cost eats it.
- **The writer model sets the ceiling.** Memories GPT-4o-mini wrote capped even Claude Opus 5.5 at 84%; memories Opus wrote let GPT-4o-mini reach 89%. The paper used GPT-4o-mini for every call, so its scores reflect a cheap writer.

Limits, as the author states them: one conversation, one run per setup, a lenient GPT-4o-mini judge, defaults only, and a history short enough to fit every model's context window, which is the case where full context is strongest. The study's own conclusion is blunt: memory is "a costly patch for a weak model". Mem0's managed Platform wasn't tested, and neither was [Hindsight](https://github.com/vectorize-io/hindsight). Zep's open-source engine was, and did worse; see [what Zep memory is](/articles/what-is-zep-memory/#how-zeps-open-source-engine-did-in-an-outside-test).

## Mem0 as a baseline in Stanford's Memorilla paper

A second outside run of the paper-era Mem0 came from [Memorilla: Latent Semantic Memory for LLMs](https://arxiv.org/abs/2610.21375) (Fallahpour, Idehpour, Kothapalli, Mounier, Wu, Pardis and Leskovec; Stanford, Penn, Toronto, MIT; arXiv 15 October 2026, revised 3 November). Memorilla is a research system that compresses a document collection into 16 learned "memory tokens" for a frozen LLM. Mem0 is one of its baselines, so the numbers say something about Mem0 even though the paper isn't about it.

The setup, from the paper's Table 6: **`mem0ai` 0.1.118** with its stock prompts and the ADD/UPDATE/DELETE/NONE loop this page describes, unmodified; a frozen **Qwen3-4B-Instruct-2507** as the fact extractor; one `add()` per document, each fact reconciled against its 5 nearest memories; one Qdrant collection per user, story or question; retrieval depth swept over 10, 30 and 50 memories and the best reported. Every method answered with the same frozen **Qwen3-8B** and the same Qwen3-Embedding-4B retriever, so the only difference is what reached the decoder.

| Benchmark (metric) | RAG top-50 | Full context | Mem0 0.1.118 | Memorilla (16 tokens) |
|---|---|---|---|---|
| PMv2 personalization (acc) | 26.72 | 27.92 | 27.48 | 44.60 |
| PV4 personalization (acc) | 65.78 | 59.12 | 65.07 | 66.65 |
| PubMedQA (acc) | 67.00 | 67.00 | 24.00 | 59.00 |
| NarrativeQA (ROUGE-L) | 17.23 | 17.99 | 13.80 | 19.31 |
| TriviaQA (EM) | 55.60 | 52.60 | 44.60 | 57.00 |
| FactKG (acc) | 78.39 | 80.43 | 72.79 | 84.33 |
| LaMP-4 news headlines (ROUGE-L) | 15.09 | 14.21 | 12.70 | 18.15 |
| LaMP-7 tweet paraphrase (ROUGE-L) | 43.77 | 43.71 | 43.68 | 48.37 |

Source: Table 11 of the paper (v3); the averages and the PubMedQA row were checked again on 9 December 2026, and the version string is from the paper's Table 6 (read 8 December). Across all benchmarks the paper reports averages of 38.02 for Mem0, 41.92 for xRAG, 40.75 for LLMLingua-2 and 49.68 for Memorilla. The point for Mem0 readers: **with a small writer model, extracted facts lost to plain top-50 chunk retrieval on seven of eight benchmarks**, and collapsed on PubMedQA (24 vs 67), where the answer sits in a few short abstracts that RAG hands over whole and fact extraction strips.

Read it with three caveats. The version is **0.1.118**, the paper's original algorithm, not the April 2026 single-pass extractor or the managed Platform. The benchmarks are document QA and personalization over text collections, not multi-session chat like LoCoMo, which is what Mem0 was built for. And the memory writer was a 4B model; MemoryTax above found the writer sets Mem0's ceiling. Memorilla itself needs training per benchmark and isn't something you can install today. Still, it is the second academic group in a month to find that Mem0's extraction step, run on a cheap model, does not beat straightforward retrieval. It echoes the paper's own finding that full context beat Mem0 on accuracy: the case for fact extraction is tokens and latency, and only holds if the extractor is good enough. Memory servers that keep more than one layer, like [Hindsight](https://github.com/vectorize-io/hindsight), which stores world facts and experiences alongside the consolidated observations built from them and lets recall return either, hedge against a single extraction pass losing the detail an answer needs.

## Where Hindsight fits

[Hindsight](https://github.com/vectorize-io/hindsight) is an MIT-licensed memory server. Its clearest lead over Mem0 is long history: on Mem0's own comparison page it scores 73.9 on BEAM at 1M tokens against Mem0's 64.1, and 64.1 against 48.6 at 10M. Mem0's README (read 10 December 2026) gives the same 64.1 for Mem0 on BEAM at 1M, at 6.7K tokens per query, so that Mem0 figure appears on two Mem0 pages. Hindsight's 73.9 appears only on Mem0's page and on Hindsight's benchmark site. Its open-source release keeps the graph, temporal recall and consolidation that Mem0's SDK no longer has.

The limits are real. On Mem0's measurement, Hindsight returns 23.9K to 43.6K tokens per retrieval, against under 7K for Mem0. Its default retain modes call an LLM on every write; the `chunks` mode stores text with no LLM call (Hindsight retain docs, read 8 December 2026). In DolphinBench, a task benchmark made by Mem0's team, Mem0 leads with 70.67% accuracy against Hindsight's 69.50%, and Hindsight's median latency is slower. Hindsight's team disputes the 69.50, because it says that setup never let recalled memory reach the agent; its own run on Claude Haiku 5.5 scores 71.3%, a different model (its 7 December 2026 post, read 9 December). Neither the MemoryTax nor the Memorilla study tested Hindsight. See [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## What the paper still teaches

Three ideas from the paper hold up regardless of the benchmark fight:

- **Store facts, not transcripts.** Retrieving 1,800 tokens of distilled facts beat every RAG configuration over raw chunks in the paper's own tests.
- **Graphs help with time, not with everything.** Mem0g's gains were concentrated in temporal and open-domain questions; for single- and multi-hop lookups, plain extracted facts did as well or better. That matches what temporal-graph systems like Zep and Graphiti optimize for; see temporal reasoning in AI memory.
- **Measure latency and tokens, not only accuracy.** The paper reports p50 and p95 for search and total response time, which is how production teams actually choose.

For how this approach compares with other memory designs, see the [LLM memory comparison](/articles/llm-memory-comparison/) and [AI agent memory explained](/articles/ai-agent-memory-explained/).


## FAQ

### What is the Mem0 paper?

It is 'Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory' by Chhikara, Khant, Aryan, Singh and Yadav, posted to arXiv (2504.19413) on 28 April 2025. It describes Mem0's extract-then-update memory pipeline and a graph variant, Mem0g, and evaluates both on the LoCoMo benchmark.

### How do I cite the Mem0 paper?

Cite it as: Chhikara, P., Khant, D., Aryan, S., Singh, T. and Yadav, D. (2025). Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory. arXiv:2504.19413. Its arXiv page lists one version (v1, 28 April 2025) and no journal, so cite it as a preprint, and say the results are the authors' own.

### Was the Mem0 paper peer reviewed?

Not as far as arXiv shows. The arXiv page for 2504.19413, read on 7 December 2026, lists one version (v1, submitted 28 April 2025) and no journal reference. We found no journal or conference listing for it, so treat it as a preprint whose results are the authors' own.

### What did the Mem0 paper find?

On LoCoMo, Mem0 scored 66.88% and Mem0g 68.44% on an LLM-as-a-judge metric, versus 52.90% for OpenAI's ChatGPT memory and 72.90% for passing the full conversation. Mem0 cut p95 latency by about 91% and used about 1,800 tokens per query versus 26,000 for full context. These are the authors' own results.

### Did the Mem0 paper beat Zep?

Only just, and only on LoCoMo. In the paper's Table 2 (Mem0's team, GPT-4o-mini for every call), Mem0 scored 66.88% and Zep 65.99%; Mem0g scored 68.44%. Zep's May 2025 rebuttal reports 75.14% for Zep under its own setup. The gap is small and the setup is disputed, so read both numbers as the vendors' own.

### Does Mem0 still work the way the paper describes?

Not exactly. The paper's update phase let an LLM choose ADD, UPDATE, DELETE or NOOP for each fact, and Mem0g used Neo4j. Mem0's April 2026 release switched to single-pass ADD-only extraction and removed graph memory from the open-source SDK; graph memory is now a Mem0 Platform feature.

### What LoCoMo score does Mem0 have?

Mem0 reports 92.5 on LoCoMo for its April 2026 algorithm, run on its own managed platform (README; the migration guide says 91.6). The 2025 paper reported 66.88% for Mem0 and 68.44% for Mem0g, on an older setup. The only outside run, MemoryTax, tested one of the ten LoCoMo conversations and got 78%, 80% and 95% with three models. Every other score is vendor-run. The table in the 'Mem0's LoCoMo scores' section gives the source of each.

### Has anyone tested Mem0 independently?

Yes, twice in October 2026. MemoryTax (Shanghai Jiao Tong University) ran Mem0 OSS 2.1.0 on one LoCoMo conversation: 78%, 80% and 95% with GPT-4o-mini, GPT-6 Luna and Claude Opus 5.5, against 74%, 92% and 95% for full context, but building the memory cost more than the whole full-context run. Stanford's Memorilla paper used Mem0 0.1.118 (the paper-era ADD/UPDATE/DELETE loop) as a baseline on eight document and personalization QA benchmarks with Qwen3 models: it averaged 38.02 against 49.68 for Memorilla and scored below plain top-50 RAG on seven of the eight.

### How does Mem0 decide which memories to add, update or delete?

In the 2025 paper's update phase, the system first retrieves the 10 most similar existing memories for each new candidate fact, using embeddings. It then gives the fact and those memories to the LLM, which picks one of four operations: ADD, UPDATE, DELETE or NOOP. Mem0's April 2026 release changed this flow, so check the FAQ above before you rely on the paper's version.

### What is Mem0g?

Mem0g is the graph variant in the 2025 Mem0 paper. It stores entities and relationships in a Neo4j graph and, when a new fact conflicts with an old one, marks the old relationship invalid instead of deleting it. On LoCoMo it scored 68.44% against 66.88% for plain Mem0, at about 3,600 memory tokens per query against 1,800.

### What is the LoCoMo benchmark?

LoCoMo is a set of 10 long conversations, each about 600 dialogue turns and 26,000 tokens, with about 200 questions per conversation (arXiv 2402.17753). The Mem0 paper dropped its adversarial category and judged answers with an LLM. In the paper's own run, passing the full conversation scored 72.90%, the highest of any method.

### How does Mem0 retrieve key memories as users interact?

In the 2025 paper, the update step retrieves the 10 most similar stored memories for each new fact, by embedding search. The April 2026 SDK fuses semantic search, BM25 keyword and entity matching, but its migration guide says BM25 only boosts results that semantic search already found.

### Is Mem0 a dense vector memory or a graph memory?

The 2025 paper had both: facts stored as dense embeddings in a vector database, and Mem0g, which adds a Neo4j entity graph. The open-source SDK today is vector-based (semantic search, BM25 and entity matching, fused) and has no graph. Graph memory is a Mem0 Platform feature on Custom plans (Mem0 README and v2-to-v3 migration guide, read 7 December 2026).

