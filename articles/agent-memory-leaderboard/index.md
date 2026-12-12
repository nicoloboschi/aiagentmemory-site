# Agent Memory Leaderboard: LongMemEval, LoCoMo, BEAM Scores

> Agent memory leaderboard guide: where to find LongMemEval, LoCoMo and BEAM results, who runs each leaderboard, a score table with sources, and why scores differ.

Source: https://aiagentmemory.org/articles/agent-memory-leaderboard/ · Updated 2026-12-12 · aiagentmemory.org


There is no official **agent memory leaderboard**, as of 12 December 2026. The benchmark authors (LongMemEval, LoCoMo, BEAM) publish datasets, not rankings. The leaderboards you can find are run by memory vendors: **agentmemorybenchmark.ai** by Vectorize, the company that makes Hindsight; **OmniMemEval** by MemTensor, the company that makes MemOS; and score pages from Mem0, Zep, Honcho and past.dev.

## Short answer (12 December 2026)

- **No system leads every leaderboard.** On LongMemEval S and LoCoMo the top self-reported scores sit within about five points: Hindsight 94.6 and 92.0 (Vectorize-run), Mem0 94.4 and 92.5 (Mem0-run), Zep 90.2 and 94.7, Honcho 90.4 and 89.9.
- **BEAM spreads the systems more.** Hindsight reports 73.9 at 1M and 64.1 at 10M. Mem0's comparison page shows 64.1 and 48.6 for Mem0. past.dev reports 90.65 and 85.03 from its own run, where one model both answers and judges.
- **Where Hindsight leads:** long histories (its BEAM lead is over Mem0 and Honcho), and open source: graph, temporal recall, consolidation and reflect are in its MIT-licensed server. It does not hold the top published BEAM score at any size, and it returns more tokens per retrieval than Mem0 by default.
- **Same harness, competitor-run:** in MemTensor's OmniMemEval snapshot (answer model gpt-4.1-mini, judge gpt-4o-mini), Hindsight scores 72.20 on LongMemEval S and 59.75 on BEAM 10M, and Mem0 cloud scores 56.00 and 43.33.
- **To decide:** pick the benchmark that matches your data, check who ran the number, and run your shortlist yourself with one answer model and one judge. The table and FAQ below give the details.

So every ranking has an owner, and every score depends on the answer model, judge and token budget that owner chose. This page lists where the leaderboards are, what each benchmark measures, the published scores with who reported each one, and how to read them. Each source below was read on the date shown, and the numbers on this page match those reads. Competitor pages are written by the competitor, so they are its own figures, not a neutral source. For GitHub stars and PyPI and npm download counts for 23 memory projects, see [AI agent memory statistics](/articles/agent-memory-statistics/).

**Source check dates** (one line per source; the numbers each one gives are in the tables below)

| Source | Gives on this page | Read on |
|---|---|---|
| Hindsight AMB result files (agentmemorybenchmark.ai) | Hindsight's LongMemEval S, LoCoMo, BEAM 100K, 1M and 10M | 6 Dec 2026; BEAM 100K re-read 11 Dec through the results API (73.4) |
| OmniMemEval results snapshot (MemTensor) | Nine rows of the same-harness table, the full 19-backend snapshot, Hindsight's PersonaMem v2 and HaluMem ranks | 8 Dec; full snapshot 11 Dec |
| Mem0 research and compare pages | LongMemEval 94.4 (only in the research page's description; its body shows LoCoMo 92.5 and a mean of 6,956 tokens), BEAM 64.1 / 48.6 (1M / 10M), tokens per retrieval | Research page re-read 12 Dec (its metadata says published 8 Dec 2026); compare page 11 Dec, all match |
| Zep memory benchmarks page | LoCoMo 94.7 (5,760 tokens), LongMemEval 90.2 (4,408 tokens), auto mode 2,680 tokens | 9 Dec; re-read 11 and 12 Dec, all match (reader and judge gpt-5.4) |
| Honcho evals page | LongMemEval S 90.4, LoCoMo 89.9, BEAM 1M 0.618 and 10M 0.409 (shown here as 61.8 and 40.9) | 11 and 12 Dec; all match |
| past.dev BEAM page | Its BEAM rows, including its own run and the Hindsight row it lists (86.2 at 100K, 79.1 at 1M, 64.1 at 10M) | 8 Dec and 9 Dec; re-read 11 Dec, all match |
| Graphon and Exabase M-1 | BEAM 1M and 10M rows (Exabase's blog: 75.0 at 1M, 68.0 at 10M, Gemini 3 Flash) | 8 Dec; re-read 11 Dec, all match |
| Hindsight benchmarks site and Hindsight's notes | Hindsight's headline scores and the judge named in the notes | 10 Dec (the site loads scores by script; the notes are plain text) |
| Hindsight blog, 7 Dec post | Raw log against Hindsight on DolphinBench | Post dated 7 Dec; checked again 8 Dec |
| DolphinBench paper (arXiv 2609.24971) | Table 2, all three setups | 26 Nov |
| Mastra BEAM post (mastra.ai/research/observational-memory-beam) | Observational Memory: 83.3 at 100K, 80.6 at 1M, 66.4 at 10M (average of two runs) | 11 Dec |
| Cognee BEAM report (GitHub) | 0.79 on BEAM 100K and 0.67 on BEAM 10M (exploratory), both 0 to 1 | 27 Nov; re-read 11 Dec, both match |
| AMB sdebench results API | Coding-agent corrections and cost per task | 6 Dec |

Mem0's research page and compare page were re-read on 9 December and match this page. past.dev's BEAM page and all nine rows of OmniMemEval's table were re-read this week and match. Honcho's evals page was re-read on 12 December and matches: 90.4 LongMemEval S, 89.9 LoCoMo, 0.618 BEAM 1M, 0.409 BEAM 10M, and 92.6 LongMemEval S with Gemini 3 Pro. Its BEAM 100K (0.630) and 500K (0.646) are not in the table above.

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What is an agent memory leaderboard?

**An agent memory leaderboard is a table that ranks memory systems (Mem0, Zep, Hindsight, MemOS and others) by their scores on long-conversation benchmarks such as LongMemEval, LoCoMo and BEAM. It either runs every system through one test harness with fixed settings, or collects scores that each vendor or paper published.**

The difference matters. A **same-harness leaderboard** runs every system with the same answer model, judge and prompts, so rows can be compared, but the harness owner chose how to configure each competitor. A **collected leaderboard** copies published numbers, so each row was run under different settings and rows can't be compared directly. Most pages mix both. For how the benchmarks work and how to run one yourself, see the [LLM memory evaluation guide](/articles/llm-memory-evaluation/). For the open-source projects behind these rows, with licences and stars, see [open source memory systems](/articles/open-source-memory-systems-compared/).

For how popular each benchmark's repository is (stars, last push, license), see [memory benchmark statistics](/articles/memory-benchmark-statistics/).

## Where to find agent memory leaderboards

| Leaderboard | Run by | How the numbers are made | What it covers |
|---|---|---|---|
| [agentmemorybenchmark.ai](https://agentmemorybenchmark.ai/) (AMB) | Vectorize, maker of Hindsight | Own runs with its open harness ([repo](https://github.com/vectorize-io/agent-memory-benchmark)), plus an "external results" section copied from papers and vendor blogs, each with a note on its settings | BEAM, LoCoMo, LongMemEval, PersonaMem, LifeBench, PrecisionMemBench, a coding-agent test |
| [OmniMemEval results](https://github.com/MemTensor/OmniMemEval/blob/main/docs/user_memory/results.md) | MemTensor, maker of MemOS | Runs of 19 backends with one setup: GPT-4.1-mini answers, GPT-4o-mini judge; five rows run by contributors; plus published reference scores | LoCoMo, LongMemEval, BEAM 100K and 10M, PersonaMem v2, HaluMem |
| [Mem0 research](https://mem0.ai/research) and [compare pages](https://mem0.ai/compare/mem0-vs-hindsight) | Mem0 | Mem0's own runs on its managed Platform, plus competitor numbers on the compare pages | LoCoMo, LongMemEval, BEAM, tokens per retrieval |
| [Zep memory benchmarks](https://www.getzep.com/research/memory-benchmarks/) | Zep | Zep's own runs, GPT-5.4 as reader and judge | LoCoMo, LongMemEval |
| [Honcho evals](https://honcho.dev/evals/) | Plastic Labs, maker of Honcho | Honcho's own runs, with Claude Haiku 4.5 and Gemini 2.5 Flash-Lite as its models | LongMemEval S, LoCoMo, BEAM |
| [past.dev BEAM leaderboard](https://past.dev/benchmarks/beam) | past.dev | Collected vendor results plus its own run (GPT-5.6 Luna answers and judges) | BEAM, all four tiers |
| [Hindsight benchmarks](https://benchmarks.hindsight.vectorize.io/) | Vectorize | Hindsight's scores only; raw run files hosted on AMB | 8 datasets |
| [DolphinBench](https://dolphinbench.ai) (arXiv 2609.24971) | Mem0's team | Own runs, 600 agent tasks, each run with and without the history; accuracy, cost and latency | Three simulated personas, Hermes and Claude Code harnesses |

Some facts about these leaderboards that change how you read them:

- **AMB is not independent.** Vectorize built it. Its harness supports other providers, including Mem0, Mastra and Cognee, but the results it publishes from its own runs cover Hindsight, a plain hybrid-search baseline and Cognee on parts of LoCoMo and PersonaMem. Competitor scores on AMB come from the external section.
- **OmniMemEval is not independent either.** It's run by the maker of MemOS, and MemOS is near the top of its LoCoMo and LongMemEval tables (contributor rows beat it on some). Its results page says competitor adapters "are not a claim that every adapter has reached a globally optimal product-specific configuration."
- **MemoryBench** ([repo](https://github.com/supermemoryai/memorybench)), from Supermemory, is a harness for running Supermemory, Mem0 and Zep on LoCoMo, LongMemEval and ConvoMem yourself. It doesn't publish a leaderboard.
- **The LongMemEval repo** has no leaderboard. Its latest news (May 2026) is LongMemEval-V2 for agentic contexts.

## What the main memory benchmarks measure

| Benchmark | What it tests | Size | Scoring |
|---|---|---|---|
| **[LongMemEval](https://arxiv.org/abs/2410.10813)** (ICLR 2025) | Extraction, multi-session reasoning, temporal reasoning, knowledge updates, abstention in chat history | 500 questions; S variant about 115K tokens per question | LLM-judged accuracy |
| **[LoCoMo](https://arxiv.org/abs/2402.17753)** (ACL 2024) | Single-hop, multi-hop, temporal and open-domain questions over long conversations | Released set: 10 conversations (LoCoMo10), about 1,540 scored questions once adversarial ones are dropped | F1 in the paper; most vendors use an LLM judge instead |
| **[BEAM](https://arxiv.org/abs/2510.27246)** (ICLR 2026) | Ten abilities, incl. contradiction resolution, event ordering, preference following, at 100K, 500K, 1M and 10M tokens | 100 conversations, 2,000 questions | LLM-judged "nugget" score per answer |
| **[PersonaMem](https://arxiv.org/abs/2504.14225)** (COLM 2025) | Tracking a user's traits and changing preferences, then picking the most fitting reply | 180+ simulated histories, up to 60 sessions each | Multiple-choice accuracy |
| **[LifeBench](https://arxiv.org/abs/2603.03781)** (2026) | Long-horizon memory from many sources, including habits and procedures, not only stated facts | 10 simulated users (per AMB) | LLM-judged accuracy |

LongMemEval and LoCoMo are the most reported, and top self-reported scores on both now sit between 89% and 95%. That leaves little room to tell systems apart. **BEAM spreads systems out more**, because at 1M and 10M tokens no context window holds the whole history. PersonaMem and LifeBench are harder still: the PersonaMem paper found frontier models near 50% accuracy, and the LifeBench abstract says top memory systems "reach just 55.2% accuracy." More detail on each is in the [memory evaluation guide](/articles/llm-memory-evaluation/), and on the time questions in [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

## Agent memory benchmark results: who reported what

These are the scores each vendor publishes for itself, with the source and the models where the source names them.

| System | LongMemEval S | LoCoMo | BEAM 1M | BEAM 10M | Reported by | Models used |
|---|---|---|---|---|---|---|
| Hindsight | **94.6** | 92 | 73.9 | 64.1 | Vectorize ([benchmarks site](https://benchmarks.hindsight.vectorize.io/), AMB); Mem0's compare page lists the same four | Gemini 3.1 Pro answers, Gemini 2.5 Flash-Lite grades (Vectorize's benchmark notes, read 10 Dec 2026) |
| Mem0 Platform | 94.4 | 92.5 | 64.1 | 48.6 | Mem0 ([research](https://mem0.ai/research) for LongMemEval and LoCoMo; BEAM on its [compare page](https://mem0.ai/compare/mem0-vs-hindsight), read 6 Dec 2026) | Not stated |
| Zep | 90.2 | **94.7** | not listed | not listed | Zep ([memory benchmarks](https://www.getzep.com/research/memory-benchmarks/)) | GPT-5.4 reader and judge |
| Honcho | 90.4 | 89.9 | 61.8 | 40.9 | Plastic Labs ([evals](https://honcho.dev/evals/)) | claude-haiku-4.5 (dream) and gemini-2.5-flash-lite (deriver), per Honcho's evals page, which also gives 92.6 on LongMemEval S with Gemini 3 Pro as the model |
| MemOS | 89.2 | 88.8 | not listed | 56.8 | MemTensor (README, via OmniMemEval) | GPT-4.1-mini answers, GPT-4o-mini judge |
| Supermemory | 85.2 | not listed | not listed | not listed | Supermemory ([report](https://supermemory.ai/research/longmembench), published May 2026; read 11 Dec 2026) | Gemini 3 Pro answers (85.2) and GPT-5 answers (84.6); the page names GPT-4o as judge for both. The same page also shows **97 with GPT-4o**: its results text calls that "overall Recall@20 with aggregation", its section 4.1 lists it as an LLM-judged score, and the page does not explain the difference. Hindsight's paper (Table 3) copies 81.6 for the GPT-4o setup from Supermemory's earlier report. We could not reconcile these three figures |
| past.dev | not listed | not listed | **90.65** | **85.03** | past.dev ([BEAM page](https://past.dev/benchmarks/beam), read 8 Dec 2026) | GPT-5.6 Luna answers and judges |
| Graphon | not listed | not listed | 80.7 (as past.dev lists it; not seen on Graphon's page) | 73.0 | Graphon ([benchmarks](https://www.graphonlabs.ai/#benchmarks), 10M read 8 Dec 2026) | Gemini 3 Flash grades with BEAM's rubric prompts, per Graphon's page |
| Exabase M-1 | not listed | not listed | 75.0 | 68.0 | Exabase ([blog](https://exabase.io/blog/exabase-m1-achieves-state-of-the-art-on-beam-benchmark), read 8 Dec 2026) | Gemini 3 Flash; its blog says the others were run on Gemini 3 Pro; harness not published |
| Mastra (Observational Memory) | not listed | not listed | 80.6 | 66.4 | Mastra ([BEAM post](https://mastra.ai/research/observational-memory-beam), read 11 Dec 2026) | Mastra's own runs with default settings; the score is the average of two runs; ±5.8 error bar at 10M; 83.3 at 100K |
| Cognee (self-reported, 0-1 scale shown as 0-100) | not listed | not listed | not listed | 67 (exploratory); 79 on BEAM 100K | Cognee ([BEAM report](https://github.com/topoteretes/cognee/blob/main/cognee/eval_framework/beam/REPORT.md)) | gpt-5 answers and judge; gpt-5-mini ingestion at 10M |

Every row is vendor-run. Hindsight's README adds that research collaborators at Virginia Tech and The Washington Post reproduced its results; that is a reproduction by collaborators, not an independent audit. Hindsight's site also reports PersonaMem 32K at 86.6 and LifeBench EN at 71.5. Vectorize's benchmark notes (read 10 December 2026) say its rows are Agent Memory Benchmark runs by Vectorize, not numbers the site copies from elsewhere, and that the striped rows on its page are other systems' self-published numbers. BEAM scores above are nugget scores shown out of 100.

**Note on Hindsight's BEAM figures (9 December 2026).** past.dev's BEAM page credits Hindsight with 86.2 at 100K, 80.1 at 500K, 79.1 at 1M and 64.1 at 10M, and cites agentmemorybenchmark.ai for them. The same page lists its own 92.08 at 100K and 89.63 at 500K, and Graphon 83.3 and Exabase M-1 76.9 at 100K (all as past.dev lists them; the 100K column is not in our table). The Agent Memory Benchmark result file we read on 6 December gives 73.4, 71.1, 73.9 and 64.1 for the same sizes. Exabase's blog also uses 73.4, 73.9 and 64.1 as Hindsight's previous best. We could not tell which run past.dev used, so the table keeps Hindsight's own 73.9 and 64.1 and does not show the past.dev figures for Hindsight.

Two things stand out. On LongMemEval and LoCoMo, the top four systems are within about five points of each other, which is less than the effect of changing the answer model. On BEAM 10M, the gap to Mem0 is larger: Hindsight reports 64.1 against 48.6 for Mem0 and 40.9 for Honcho, and Mem0's [comparison page](https://mem0.ai/compare/mem0-vs-hindsight) shows the same Hindsight and Mem0 figures. Three other vendors report more than Hindsight at 10M: Graphon 73.0, Exabase M-1 68.0 and Mastra 66.4 (Mastra's own post puts that inside its ±5.8 error bar). past.dev reports far higher BEAM scores than the other vendors, from a run where one model both answers and judges; no other source has reproduced them. Cognee's own report gives 0.79 on BEAM 100K and 0.67 on an exploratory 10M run. Both are above Hindsight's 73.4 and 64.1 on paper, but Cognee's 10M run chose its settings on the same questions it scored, and the report says the two scales are not a controlled comparison.

### Hindsight's own result files (Agent Memory Benchmark, read 6 December 2026)

The Agent Memory Benchmark (AMB) publishes the raw run files behind its results. We read them on 6 December 2026. Hindsight's memory rows match its published figures, and BEAM 100K now matches too: the file gives 73.4, and the benchmark's results API, read 11 December 2026, also gives 73.4 (our earlier copy of the site showed 75). Vectorize ran all of these, so the table is not independent. The file also has runs of a plain hybrid search and of Cognee. This page does not quote those rows or the context sizes, because we have not checked them against a Hindsight source yet.

| Benchmark (AMB file) | Questions | Hindsight |
|---|---|---|
| LongMemEval S | 500 | 94.6 |
| LoCoMo (10 conversations) | 1,540 | 92.0 |
| PersonaMem 32K | 589 | 86.6 |
| LifeBench EN | 2,003 | 71.5 |
| BEAM 100K (single query) | 400 | 73.4 |
| BEAM 500K (single query) | 700 | 71.1 |
| BEAM 1M (single query) | 700 | 73.9 |
| BEAM 10M (single query) | 200 | 64.1 |

The 92.0 is one setup. Vectorize's own runs show the score moves with the setup, so one number does not hold for every setting.

### LongMemEval by question type

A single LongMemEval number hides where systems differ. The Hindsight paper ([arXiv 2512.12818](https://arxiv.org/abs/2512.12818), Table 3, December 2025) is the one source we found that breaks LongMemEval S down by question type for several memory systems side by side.

| Question type | Full context, GPT-4o | Zep, GPT-4o | Supermemory, GPT-5 | Supermemory, Gemini 3 | Hindsight, OSS-20B | Hindsight, Gemini 3 |
|---|---|---|---|---|---|---|
| Single-session, user said it | 81.4 | 92.9 | 97.1 | **98.6** | 95.7 | 97.1 |
| Single-session, assistant said it | 94.6 | 80.4 | **100.0** | 98.2 | 94.6 | 96.4 |
| Preference (single-session) | 20.0 | 56.7 | 76.7 | 70.0 | 66.7 | **80.0** |
| Knowledge update | 78.2 | 83.3 | 87.2 | 89.7 | 84.6 | **94.9** |
| Temporal reasoning | 45.1 | 62.4 | 81.2 | 82.0 | 79.7 | **91.0** |
| Multi-session | 44.3 | 57.9 | 75.2 | 76.7 | 79.7 | **87.2** |
| Overall | 60.2 | 71.2 | 84.6 | 85.2 | 83.6 | **91.4** |

Read it with care. It's vendor-run (Vectorize wrote the paper), and the Zep, Supermemory and full-context scores are copied from Supermemory's report, judged by GPT-4o, while Hindsight's rows are judged by GPT-OSS-120B. Different judges, so it's not a strict like-for-like. With the same answer model (Gemini 3), the gap is largest on **temporal reasoning (+9.0)** and **multi-session questions (+10.5)**, the two types that need facts tied together across sessions and time. On single-session questions every memory system is near the ceiling and Supermemory is slightly ahead. The paper's numbers are older than the 94.6 on Hindsight's benchmarks site.

## Same-harness results: OmniMemEval

OmniMemEval is the largest published run where every system used the same answer model (GPT-4.1-mini) and judge (GPT-4o-mini). Remember it's run by the maker of MemOS.

| Backend | LoCoMo | LongMemEval S | BEAM 100K | BEAM 10M | LoCoMo context tokens |
|---|---|---|---|---|---|
| MemOS | **88.83** | **89.20** | 66.87 | 56.75 | 5,400 |
| Cognee | 83.48 | 51.80 | 59.30 | 56.02 | 32,532 |
| EverOS | 82.75 | 80.40 | 58.64 | 47.73 | 8,559 |
| Hindsight | 81.99 | 72.20 | 70.22 | **59.75** | not yet sourced |
| Mem0 (cloud) | 77.68 | 56.00 | 70.41 | 43.33 | 17,395 |
| Letta | 77.12 | 77.67 | 69.22 | 52.30 | 14,188 |
| Supermemory | 73.53 | 66.07 | 65.98 | 52.49 | 15,238 |
| Viking | 69.33 | 61.07 | **70.76** | 58.14 | 5,964 |
| Zep / Graphiti | 63.83 | 79.80 | 68.70 | 56.11 | 1,862 |

Source: [OmniMemEval results snapshot](https://github.com/MemTensor/OmniMemEval/blob/main/docs/user_memory/results.md), re-read 8 December 2026: all nine score rows match the snapshot. Its summary page has no context-token column, so those figures keep the 7 December check against the LoCoMo results page. Selected rows: bold marks the best of these nine, not of the whole snapshot.

The full snapshot (19 backends) has higher BEAM 10M scores for Maasv (65.09) and LCM-X (63.32), both contributor-run. It also reports PersonaMem v2 and HaluMem. Hindsight scores 37.98 on PersonaMem v2, fourth of the 15 backends with a score there (behind MemOS 40.58, Maasv 39.86 and Supermemory 39.64), and 83.99 on HaluMem, third of 15 (behind EverOS 88.66 and Letta 85.43).

What this table shows:

- **Scores drop a lot under someone else's harness.** Mem0 reports 94.4 on LongMemEval; here Mem0 cloud scores 56.0. Zep reports 94.7 on LoCoMo; here it scores 63.8. Hindsight reports 92 on LoCoMo; here it scores 82.0. Only MemOS matches its own README, because its README numbers come from this harness.
- **Hindsight is highest of these nine on BEAM 10M** (59.75), but not in the full snapshot: Maasv (65.09) and LCM-X (63.32) score higher there. At 100K it is within a point of the best of these nine (Viking, 70.76), and below Maasv (76.38) in the full snapshot, under a competitor's settings. Its vendor-reported BEAM 10M figure (64.1) is also below Graphon (73.0) and Exabase M-1 (68.0), so its lead is over Mem0 and Honcho, not at the top.
- **Hindsight is middle of the pack on LongMemEval here** (72.20), fifth of the nine. Mem0 cloud scores 56.00 on the same run. We have no per-question-type breakdown for Hindsight in that run, so this page does not say where its lower LongMemEval score comes from.

## Same-harness results with cost and latency: DolphinBench

DolphinBench (arXiv [2609.24971](https://arxiv.org/abs/2609.24971), September 2026, [dolphinbench.ai](https://dolphinbench.ai)) is a benchmark from Mem0's team, and Mem0 leads its main table. It tests whether an agent can finish a task that needs remembered facts: 600 tasks over three simulated personas, each run with and without the history. It is the only leaderboard on this page that reports **accuracy, total cost and median latency together**. The authors require every result to report all three.

Table 2 of the paper, Hermes harness with GPT-5.6-Luna as the agent model (all five systems the paper ran with this setup):

| Memory system | Accuracy (%) | Total cost ($) | Median latency (s) |
|---|---|---|---|
| Built-in memory (no external system) | 65.67 | 61.48 | 44.35 |
| Mem0 | **70.67** | 96.21 | **37.69** |
| Honcho | 68.50 | 142.85 | 44.66 |
| Hindsight | 69.50 | **84.65** | 55.31 |
| Supermemory | 59.17 | 345.64 | 52.68 |

Hindsight's team disputes the 69.50% figure, because Mem0's setup let no recalled memory reach the agent; its own run on the same tests with Claude Haiku 5.5 scored 71.3% (a different model, vendor-run). Its 7 December post, also Hindsight's own and not independent, runs the same test against a raw event log (a plain log searched with SQL and full-text search): 71.3% for Hindsight against 70.3% for the raw log, a tie, with median replies of 15.2 s for Hindsight and 22.9 s for the raw log. The post's own summary is that the raw log "was as accurate as Hindsight but slower" on questions about a user's past ([Hindsight blog, 7 Dec 2026](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson)).

Total cost is ingestion, testing and memory processing together. Latency includes tool use. Read the table this way:

- **Mem0 is first on accuracy and speed** in this setup.
- **Hindsight is second on accuracy**, 1.17 points behind Mem0 and one point ahead of Honcho. It costs the least of the four memory systems here ($84.65, against $96.21 for Mem0 and $142.85 for Honcho).
- **Hindsight is the slowest of the five** at 55.31 seconds median. That is the trade-off to weigh against its lower cost.

The paper also runs Hermes with MiniMax M3 and Claude Code with Claude Sonnet 5. With MiniMax, Mem0 scores 47.83%, Honcho 47.33%, Hindsight 41.00% and Supermemory 20.00%. With Claude Code, Honcho scores 35.83%, Mem0 32.33% and the built-in memory 26.33%; Hindsight was not run in the Claude Code setup. The paper's Table 2 does not describe each system's settings, so the numbers do not show what budget each system got.

## Coding agents with memory: AMB sdebench (Vectorize-run)

Vectorize's coding-agent test runs in its own Agent Memory Benchmark harness. It is a Hindsight-team result, not independent. Each agent ran 61 real repository tasks, three runs each, with and without Hindsight memory. The figures below are the means of the three runs, re-computed from agentmemorybenchmark.ai's results API on 6 December 2026. The memory model was gemini-2.5-flash-lite. Source: [Hindsight coding agents](https://hindsight.ai/oss/sdks/integrations/coding-agents).

| Coding agent (model) | Tasks solved out of 61, with and without memory | Corrections per task, no memory → with Hindsight | Agent cost per task, no memory → with Hindsight |
|---|---|---|---|
| Claude Code (claude-sonnet-5) | 60 to 61, either way | 0.85 → 0.36 | $0.445 → $0.338 |
| Codex CLI (gpt-5.4-mini) | 60 to 61, either way | 1.34 → 0.47 | $0.577 → $0.276 |
| opencode (google/gemini-3.5-flash) | 60 to 61, either way | 1.20 → 0.80 | $0.634 → $0.553 |

The read: memory did not change how many tasks the agents solved. What it changed is the corrections a person had to make and the cost per task, most clearly for Codex CLI. The test was built by the team that sells the memory, so treat it as one vendor's measurement.

## Why leaderboard numbers aren't directly comparable

Two scores for the same benchmark can differ by 30 points without either being false. Before you compare, check:

1. **Answer model.** A stronger model reading the same retrieved memory scores higher. Supermemory's own report shows 85.2 with Gemini 3 Pro and 84.6 with GPT-5 for the same memory.
2. **Judge model and prompt.** LongMemEval's script uses GPT-4o. Zep uses GPT-5.4 and OmniMemEval uses GPT-4o-mini.
3. **Metric.** LoCoMo's paper uses F1; vendors use LLM-judged accuracy. Supermemory's 95% Recall@15 on LongMemEval measures retrieval, not answers.
4. **Dataset variant.** LoCoMo10 with or without adversarial questions; LongMemEval S, M or oracle, original or the September 2025 cleaned release; BEAM tier.
5. **Retrieval mode.** One search call per question, or an agent that searches several times. AMB publishes Hindsight results in more than one mode, and the scores differ.
6. **Token budget.** A system that hands the answer model 40K tokens of context has an easier job than one that hands it 2K.

### Tokens per retrieval: the cost axis

Accuracy without token counts hides the cost. Every retrieved token is paid again on every LLM call.

| System | Tokens per retrieval | Source |
|---|---|---|
| Mem0 Platform | about 6.7K-7K (6,956 mean on LoCoMo) | Mem0 research and compare page |
| Zep | 5,760 median on LoCoMo, 4,408 on LongMemEval; its auto search mode (LoCoMo only, 86.5% accuracy) uses 2,680 median | Zep memory benchmarks page (read 9 Dec 2026) |
| Hindsight | 23.9K-43.6K depending on benchmark, about 27K on BEAM 10M | Mem0's compare page |

By default Hindsight returns 3.6 to 6.5 times the tokens per retrieval that Mem0 does (Mem0's own figures: 6.7K to 7K, against 23.9K to 43.6K for Hindsight). The budget is a setting (`max_tokens` on recall), so you can trade some accuracy for fewer tokens, but the published scores were run at the larger budget. Compare accuracy and tokens together, not one alone.

### What no leaderboard here measures

Every score on this page is a judged **answer**. None of them reads the memory store to see whether the
right facts are in it. [Beyond Downstream QA](https://arxiv.org/abs/2610.22209) (Toma et al., Amazon Web
Services and the Technical University of Cluj-Napoca, October 2026) measured both on one system and found
they **diverge by an average of 16 percentage points**, and that the system labeled its own memory
operations (create, update, reinforce, supersede) correctly only **20%** of the time, which no QA score
revealed. Its FEB-30 benchmark scores the store directly, with claim coverage, update detection recall and
a false update rate.

The paper doesn't name the system it tested, and no leaderboard publishes these metrics yet, so there's
nothing to rank. The practical reading: a one-point gap on LongMemEval tells you little about whether a
system handles a fact that changed. Test that yourself. The same applies to deletion, which the
[Bemula benchmark](https://arxiv.org/abs/2610.18052) found no system passes more than 1.5% of the time.
Both are covered in [LLM memory evaluation](/articles/llm-memory-evaluation/).

## Where Hindsight fits on these leaderboards

**[Hindsight](https://github.com/vectorize-io/hindsight)** is an MIT-licensed agent memory server from Vectorize. On the published data it's a strong choice when:

- **Histories are long.** It reports 73.9 on BEAM 1M and 64.1 on BEAM 10M, 9.8 and 15.5 points over Mem0 by Mem0's own page, and in MemTensor's OmniMemEval run it scores 59.75 on BEAM 10M, behind Maasv (65.09) and LCM-X (63.32), where a competitor set up every system. Other vendors' BEAM figures are higher at these sizes (see the BEAM table), so "long histories" is a fair reason to pick it, not a claim that it tops BEAM.
- **You want every feature open source.** Graph and temporal recall, consolidation into observations, mental models and `reflect` are all in the MIT release. Mem0's pricing page lists graph memory and Dream as features (read 12 December 2026); it does not make clear which plan includes them.
- **The agent should reason over memory.** `reflect` answers questions that need thinking across many memories, not only lookup.

Its limits on the same data: it returns more tokens per retrieval than Mem0 or Zep, by default writes cost more, because retain and consolidation call an LLM (the `chunks` retain mode makes no LLM call, and consolidation can be turned off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`), and its README says it "may be overkill" for simple workflows. It also has no published compliance certifications, where Mem0 lists SOC 2 Type 1 and HIPAA. On LongMemEval and LoCoMo the self-reported gaps are small: Hindsight is 0.2 points ahead of Mem0 on LongMemEval and 0.5 behind on LoCoMo, and 2.7 behind Zep's self-reported LoCoMo (94.7). More in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/) and the [Hindsight explainer](/articles/ai-memory-hindsight/); for every system's license and storage model, see the [LLM memory comparison](/articles/llm-memory-comparison/).

## Document search: Hindsight knowledge banks (Vectorize-run)

This is not a memory leaderboard. Vectorize reports these document-search results for its knowledge banks (v1.3.0, 24 November 2026), run in its own Agent Memory Benchmark harness. Other systems' scores are the ones they published.

- LegalBench-RAG mini (776 questions over 714 contracts): Hindsight **87.2**, a recall@5 score (the right passage is in the top five), which Vectorize says ranked first.
- ATM-Bench (one person's photos, videos and emails): **93.1%** of the evidence in the top 10 results, which Vectorize says is above every entry on that leaderboard. Hindsight has not submitted there, so there is no official rank.
- ViDoRe V3 (enterprise PDFs): Hindsight **second**, 1.5 points behind Mixedbread with its reranker.

Full numbers and limits: [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

## How to use a memory leaderboard to choose

1. **Pick the benchmark that looks like your data.** Chat assistants: LongMemEval. Very long histories: BEAM 1M or 10M. Personalization: PersonaMem.
2. **Find out who ran each score.** Vendor-run, competitor-run and paper-run numbers carry different weight.
3. **Match the settings.** Compare only rows with the same answer model, judge and dataset variant, or use a same-harness table.
4. **Read tokens per retrieval next to accuracy.** A small accuracy gain at 5x the context may cost more than it's worth.
5. **Shortlist two or three systems**, then run them on your own data with one fixed answer model and judge. AMB, OmniMemEval and MemoryBench are all open harnesses you can fork for this.
6. **Dump the store when you do.** Feed each system a fact that changes, then read what it kept. That check
   is the one the leaderboards skip, and it is where systems differ most.


## FAQ

### What is the Agent Memory Benchmark (AMB) and what does it cover?

The Agent Memory Benchmark, at agentmemorybenchmark.ai, is run by Vectorize, the company behind Hindsight. It has an open harness on GitHub and covers BEAM, LoCoMo, LongMemEval, PersonaMem, LifeBench, PrecisionMemBench and a coding-agent test. Its own runs cover Hindsight, a plain hybrid-search baseline and Cognee on parts of LoCoMo and PersonaMem. Competitor scores on the site come from a section of numbers copied from papers and vendor blogs. It is not independent, because Vectorize built it. Raw result files were read on 6 December 2026.

### Is there an official leaderboard for agent memory?

No. The LongMemEval, LoCoMo and BEAM authors don't run official leaderboards. The LongMemEval README (read 8 December 2026) has no leaderboard; its scripts print the metrics of one run. The leaderboards that exist are run by memory vendors: agentmemorybenchmark.ai by Vectorize (the company behind Hindsight), OmniMemEval by MemTensor (MemOS), and pages by Mem0, Zep, Honcho and past.dev. Each one runs or collects scores under its own settings.

### Is there an independent agent memory benchmark or comparison?

We found none. Every leaderboard in the table above is run by a memory vendor or by the company that makes one: agentmemorybenchmark.ai by Vectorize (the maker of Hindsight), OmniMemEval by MemTensor (the maker of MemOS), and the Mem0, Zep, Honcho and past.dev pages by those companies. DolphinBench comes from Mem0's team. The LongMemEval, LoCoMo and BEAM papers publish datasets, not rankings. So when a score matters to you, run the harness yourself with one answer model and one judge for every system, as the last section of this page explains.

### Which memory system tops the agent memory leaderboards?

It depends on who ran the test. On self-reported scores, Hindsight, Mem0, Zep and others all sit near 90-95% on LongMemEval and LoCoMo. Supermemory's page also shows 97 with GPT-4o, which it labels inconsistently (see the who-reported table). On the longer BEAM test the spread is wider: Hindsight reports 73.9 at 1M tokens and 64.1 at 10M, against 64.1 and 48.6 for Mem0, and Mem0's own comparison page lists the same figures. Other vendors report higher BEAM figures: past.dev 90.65 at 1M and 85.03 at 10M, Graphon 73.0 at 10M, Exabase M-1 68.0 at 10M and Mastra's Observational Memory 80.6 at 1M and 66.4 at 10M (vendor-run, checked 9 to 11 December 2026). So Hindsight does not hold the top published BEAM score at any size.

### Is Hindsight's 94.6 on LongMemEval independent?

No. The 94.6 on LongMemEval S is Hindsight's own figure, from its [benchmarks site](https://benchmarks.hindsight.vectorize.io/). The site's notes (read 10 December 2026) say Gemini 3.1 Pro wrote the answers and Gemini 2.5 Flash-Lite graded them, so a different model answering or judging gives a different score. Its README says research collaborators at Virginia Tech (Sanghani Center) and The Washington Post reproduced its results. That is a reproduction by collaborators, not an independent audit. The Agent Memory Benchmark at agentmemorybenchmark.ai is also run by Vectorize, so it is not independent either. Source: the [Hindsight README](https://github.com/vectorize-io/hindsight).

### Does Hindsight's own result file match its published scores?

Mostly. Read on 6 December 2026, the Agent Memory Benchmark result files give LongMemEval S 94.6, LoCoMo 92.0, BEAM 1M 73.9 and BEAM 10M 64.1, the same as Hindsight's published figures. BEAM 100K matched after all: the file gives 73.4, and the benchmark's results API gives 73.4 too, read 11 December 2026. Hindsight's benchmarks site showed 75 in our earlier copy. Vectorize ran all of these, so none is independent.

### Which memory system is best at temporal reasoning and multi-session questions on LongMemEval?

The only per-type comparison we found is Table 3 of the Hindsight paper (arXiv 2512.12818, vendor-run). With Gemini 3 answering, Hindsight scored 91.0 on temporal reasoning and 87.2 on multi-session questions, against 82.0 and 76.7 for Supermemory and 62.4 and 57.9 for Zep with GPT-4o. The competitor scores come from Supermemory's report with a GPT-4o judge, while Hindsight's used a GPT-OSS-120B judge, so it is not a strict like-for-like.

### Does any memory system lead the leaderboards by a wide margin?

No, not on LongMemEval or LoCoMo: apart from Supermemory's 97 with GPT-4o (a figure its own page labels two ways), the top self-reported scores sit within about five points of each other. The widest published gap is on BEAM 1M. past.dev reports 90.65 for its own run, about 17 points above Hindsight's Vectorize-run 73.9, but that run has one model both answer and judge, and no other source has reproduced it. In the nine-row same-harness table on this page, MemOS is first on LoCoMo (88.83) and LongMemEval S (89.20), in a harness its maker runs. Checked 8 December 2026.

### Is there a LoCoMo leaderboard?

No official one. The LoCoMo authors publish the dataset, not a ranking. The LoCoMo scores on this page are either self-reported by each vendor or come from one harness run by the company that owns it. The section on who reported what, further down this page, names who reported each number.

### Why do memory benchmark scores differ so much between sources?

Each run picks its own answer model, judge model, prompts, dataset version and retrieval budget. A stronger answer model or a larger context budget raises the score. Mem0 reports 94.4 on LongMemEval for its platform, while MemTensor's OmniMemEval measured Mem0 cloud at 56.0 under fixed GPT-4.1-mini settings.

### What is OmniMemEval and how is it set up?

OmniMemEval is an open harness from MemTensor, the company behind MemOS. Its results snapshot, read on 8 December 2026, runs 19 memory backends with one setup: answers from gpt-4.1-mini-2025-04-14 and a gpt-4o-mini-2024-07-18 judge. It scores LoCoMo, LongMemEval S, BEAM at 100K and 10M, PersonaMem v2 and HaluMem, and it reports answer-stage context tokens. MemOS is near the top of its tables, but five rows are contributor-run (Maasv, LCM-X, cachly, ThreadAtlas, CPersona), and four of them beat MemOS on LoCoMo or LongMemEval, so the harness is not independent of MemOS.

### How many questions are in each OmniMemEval benchmark?

Per OmniMemEval's own benchmark pages (read 8 December 2026): LongMemEval S has 500 questions, LoCoMo 1,540 (the non-adversarial questions, categories 1 to 4; category 5 is left out), BEAM 100K 400 and BEAM 10M 200. The snapshot's summary sets one answer model (gpt-4.1-mini-2025-04-14) and one judge (gpt-4o-mini-2024-07-18) for the LLM-judged benchmarks. PersonaMem v2 is scored by rule matching, and BEAM by a nugget score. Contributor runs can change the setup for their own rows.

### Are HippoRAG and A-MEM on any agent memory leaderboard?

Neither appears in the OmniMemEval snapshot or the Mem0 research page, both read on 6 December 2026. DolphinBench's table has five systems and neither is one of them. The Agent Memory Benchmark and Hindsight benchmark sites load their results with scripts, so a plain fetch could not check them. Until a published run exists, this page has no score for either. A-MEM's repository has 1,240 GitHub stars (9 December 2026), listed on the agent memory statistics page.

### What does LCM-X score on OmniMemEval, and how does it compare with Hindsight?

In OmniMemEval's full snapshot of 19 backends (read 10 December 2026), LCM-X scores 78.83 on LoCoMo, 87.00 on LongMemEval, 71.84 on BEAM 100K, 63.32 on BEAM 10M, 33.96 on PersonaMem v2 and 81.68 on HaluMem. Hindsight's row in the same snapshot is 81.99, 72.20, 70.22, 59.75, 37.98 and 83.99. LCM-X is ahead on LongMemEval and BEAM 10M in that snapshot. LCM-X is a contributor run, not MemTensor's own: OpenRouter receipts do not confirm the exact dated answer model.

### Which memory systems report LongMemEval and LoCoMo scores, and how do Mem0, Zep and Hindsight compare?

Each vendor's own published figures, from the table above, checked 11 December 2026. LongMemEval S / LoCoMo: Hindsight 94.6 / 92 (Vectorize-run); Mem0 94.4 / 92.5 (Mem0-run); Zep 90.2 / 94.7 (Zep's memory benchmarks page, which shows both figures); Honcho 90.4 / 89.9; MemOS 89.2 / 88.8 (MemTensor). Supermemory reports 85.2 on LongMemEval with Gemini 3 Pro, and its page also shows 97 with GPT-4o. The answer and judge models differ by vendor, so the gaps are not controlled. HippoRAG and A-MEM publish no score on any leaderboard we checked.

