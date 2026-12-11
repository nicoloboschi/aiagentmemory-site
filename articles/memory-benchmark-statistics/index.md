# Memory Benchmark Statistics (December 2026)

> GitHub stars, forks, last push and license for eight agent memory benchmarks (LongMemEval, LoCoMo, BEAM, MemoryAgentBench, PersonaMem, MemBench, LifeBench, DolphinBench), with Hindsight's own reported scores and Mem0's. Collected 2026-12-07.

Source: https://aiagentmemory.org/articles/memory-benchmark-statistics/ · Updated 2026-12-07 · aiagentmemory.org


On 2026-12-07 we counted the GitHub stars and activity of eight agent memory benchmarks. LoCoMo had the most stars (1,306) and MemoryAgentBench had the latest push among the repositories created before 2026. Stars show interest, not quality. The scores that matter come from each benchmark's own paper, and vendors run them under their own settings.

These numbers were pulled by aiagentmemory.org on 2026-12-07 from the GitHub REST API. The table is the script's output, pasted without edits. The exact calls are in [Methodology](#methodology). For who scored what, read the [agent memory leaderboard](/articles/agent-memory-leaderboard/).

## Benchmark activity table

Collected 2026-12-07 10:32 UTC from the GitHub REST API. Benchmarks have no package, so the download columns are empty on purpose.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | LoCoMo | snap-research/locomo | 1,306 | 122 | 2024-02-23 | 2024-08-13 | NOASSERTION | - | - |
| 2 | LongMemEval | xiaowu0162/LongMemEval | 1,263 | 96 | 2024-10-10 | 2026-05-11 | MIT | - | - |
| 3 | MemoryAgentBench | HUST-AI-HYZ/MemoryAgentBench | 495 | 64 | 2025-06-28 | 2026-09-25 | MIT | - | - |
| 4 | PersonaMem (Know Me, Respond to Me) | bowen-upenn/PersonaMem | 211 | 10 | 2024-08-29 | 2026-09-06 | MIT | - | - |
| 5 | BEAM | mohammadtavakoli78/BEAM | 181 | 18 | 2025-10-28 | 2026-08-31 | MIT | - | - |
| 6 | MemBench | import-myself/Membench | 62 | 4 | 2024-10-20 | 2025-11-27 | none | - | - |
| 7 | DolphinBench | mem0ai/dolphinbench | 59 | 13 | 2026-09-22 | 2026-09-23 | Apache-2.0 | - | - |
| 8 | LifeBench | 1754955896/LifeBench | 23 | 1 | 2025-10-11 | 2026-10-26 | Apache-2.0 | - | - |

NOASSERTION means GitHub found no license it could name. "none" means the repository has no license file. Check the repository before you reuse the data.

## What each benchmark tests

- **LongMemEval** (arXiv 2410.10813, "Benchmarking Chat Assistants on Long-Term Interactive Memory"): long chat histories with questions about earlier sessions.
- **LoCoMo** (arXiv 2402.17753, "Evaluating Very Long-Term Conversational Memory of LLM Agents"): very long multi-session conversations.
- **BEAM** (arXiv 2510.27246, "Beyond a Million Tokens"): memory tests at 100K, 500K, 1M and 10M tokens.
- **MemoryAgentBench** (arXiv 2507.05257, "Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions"): memory over several turns of incremental input.
- **PersonaMem** (arXiv 2504.14225, "Know Me, Respond to Me"): what a user prefers, tested over long contexts.
- **MemBench** (arXiv 2506.21605, "Towards More Comprehensive Evaluation on the Memory of LLM-based Agents").
- **LifeBench** (arXiv 2603.03781, "A Benchmark for Long-Horizon Multi-Source Memory").
- **DolphinBench** (arXiv 2609.24971, "Mapping the Pareto Frontier of Agent Memory"): task completion, accuracy, cost and latency together. Made by Mem0's team.

## Vendor-reported scores

Only numbers from the sources below. Hindsight's are from its own site. Mem0's are from Mem0's comparison page. Nobody here re-ran them.

| Benchmark | Hindsight (own site) | Mem0 (Mem0's comparison page) | Other |
|---|---|---|---|
| LongMemEval S | 94.6 | 94.4 | Supermemory 85.2 (Supermemory's own report, Gemini 3 Pro answers) |
| LoCoMo | 92 | 92.5 | |
| BEAM 1M | 73.9 | 64.1 | Past.dev's own run: 90.65 |
| BEAM 10M | 64.1 | 48.6 | Cognee's README: 0.67 (0-1 scale, its own settings) |
| PersonaMem 32K | 86.6 | no figure in our sources | |
| LifeBench EN | 71.5 | no figure in our sources | |
| DolphinBench, Hermes + GPT-5.6-Luna (accuracy %) | 69.50 | 70.67 | Honcho 68.50; built-in memory 65.67; Supermemory 59.17 |

We found no Hindsight score on MemoryAgentBench or MemBench in the sources we read.

The BEAM rows use a different scale from Cognee's. Cognee's 0.79 (100K) and 0.67 (10M) are on a 0-1 scale, so they are not in the same column. Cognee says its settings were "exploratory".

## What the numbers do not show

- **Stars are not scores.** A benchmark can be starred and still be hard to run, or stale.
- **One benchmark, one setting.** Answer model, judge and retrieval budget change the score. Mem0's page and Hindsight's site use different settings for the same benchmark name.
- **Vendor-run is not independent.** Mem0 made DolphinBench and Mem0 leads it. Hindsight's numbers are its own. Read each result with its source.

## Hindsight and memory benchmarks

Hindsight's reported BEAM 1M and BEAM 10M scores are higher than Mem0's on Mem0's comparison page. It is close to Mem0 on LongMemEval and LoCoMo, and the other vendors' own BEAM runs (see the table) report scores that are higher still. On DolphinBench, Mem0's own run ranks Hindsight second on accuracy, 1.2 points behind Mem0. Hindsight's team disputes that 69.50% figure, because Mem0's setup let no recalled memory reach the agent; its own run with Claude Haiku 5.5 scored 71.3% (a different model, vendor-run). Hindsight is the cheapest of the external memory systems in that run, and the slowest on median latency.

Its limits: by default it returns more context per retrieval than Mem0 does (lower `max_tokens` to cut it), and every number above comes from a run that Hindsight or Mem0 set up. Its code is MIT licensed and it runs as a full server you host. See [Hindsight and Mem0 compared](/articles/mem0-vs-hindsight/).

## Methodology

- Repositories: each name is taken from the benchmark's arXiv paper (titles checked on arxiv.org, 2026-12-01). The DolphinBench repository was found by GitHub search; its owner is Mem0.
- Stars, forks, creation date, last push and license: GitHub REST API (`/repos/<owner>/<repo>`), read by a small script that prints this table.
- Hindsight numbers: [Hindsight's site](https://hindsight.vectorize.io/) and the sources in the table. Mem0 numbers: [Mem0's comparison page](https://mem0.ai/compare/mem0-vs-hindsight).
- Not counted: downloads (benchmarks are not packages), paper citations, and any score we did not read in its source.

For how to test these systems yourself, and why a score moves with the harness, see [LLM memory evaluation](/articles/llm-memory-evaluation/).


## FAQ

### Which agent memory benchmark is the most starred on GitHub?

On 2026-12-07, LoCoMo had the most stars of the eight repositories on this page: 1,306. LongMemEval had 1,263. The gap is small, and stars show attention, not how good a benchmark is.

### Which memory benchmark has the most recent activity?

MemoryAgentBench had the latest push among the repositories created before 2026, on 2026-09-25 (495 stars). DolphinBench, from Mem0's team, was created in September 2026 and was last pushed on 2026-09-23.

### Is Hindsight the best on these benchmarks?

No single answer. Hindsight reports 94.6 on LongMemEval S and 73.9 on BEAM 1M, and Mem0's comparison page reports 94.4 and 64.1 for Mem0. Mem0's own DolphinBench run puts Mem0 first, with Hindsight second on accuracy. These are vendor-run numbers, so read them as claims to check, not independent results.

### Why do scores for the same benchmark differ between vendors?

Each vendor picks its own answer model, judge, retrieval budget and question subset. Mem0 and Hindsight both use the same benchmark names but not always the same settings. The leaderboard page explains each source.

### Which benchmark should I run to test my agent's memory?

Pick by the job your agent does. LongMemEval tests long chat histories and questions about earlier sessions. LoCoMo tests very long multi-session conversations. BEAM tests memory at 100K to 10M tokens. MemoryAgentBench tests memory across many incremental turns. PersonaMem tests what a user prefers. Hindsight publishes scores on LongMemEval, LoCoMo, BEAM and PersonaMem (table above). Run the same benchmark with the same answer model and judge for every system you compare, because vendors' settings differ.

