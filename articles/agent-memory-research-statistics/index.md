# Agent Memory Research Statistics (November 2026)

> GitHub stars, forks, license and last push for nine agent memory projects from research papers and labs (A-MEM, MemoryOS, MemOS, MIRIX, Memori and more), collected 28 Nov 2026, with each paper link.

Source: https://aiagentmemory.org/articles/agent-memory-research-statistics/ · Updated 2026-11-28 · aiagentmemory.org


**Short answer:** as of 28 November 2026, **Hindsight** has the most GitHub stars of nine agent memory projects we checked, at 63,997. Among the research-born projects, **Memori** leads with 17,631 stars, then **MemOS** with 12,528. Five of the nine are under Apache 2.0 and three under MIT. Memori's README says Apache 2.0, but GitHub detects no license file. Stars measure attention, not accuracy.

This page tracks the memory projects that come from research papers or research labs, plus one memory server for comparison. It is a dated snapshot. We re-run the same list every two weeks, and the update notes will sit below the table. For the wider market, see [agent memory statistics](/articles/agent-memory-statistics/).

## Projects, with stars and license

Collected 2026-11-28 20:18 UTC from the GitHub REST API. Stars and forks are for the whole repository. Downloads are not counted here, because most of these projects do not publish one clear package name for their memory code.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Hindsight | vectorize-io/hindsight | 63,997 | 7,416 | 2025-10-30 | 2026-11-28 | MIT | - | - |
| 2 | Memori | MemoriLabs/Memori | 17,631 | 4,021 | 2025-07-24 | 2026-10-03 | NOASSERTION | - | - |
| 3 | MemOS | MemTensor/MemOS | 12,528 | 1,135 | 2025-07-06 | 2026-11-27 | Apache-2.0 | - | - |
| 4 | Letta Code | letta-ai/letta-code | 3,930 | 485 | 2025-10-25 | 2026-11-28 | Apache-2.0 | - | - |
| 5 | MIRIX | Mirix-AI/MIRIX | 3,521 | 274 | 2025-04-11 | 2026-11-11 | Apache-2.0 | - | - |
| 6 | Memobase | memodb-io/memobase | 2,968 | 237 | 2024-09-03 | 2026-01-11 | Apache-2.0 | - | - |
| 7 | LangMem | langchain-ai/langmem | 1,794 | 209 | 2025-01-21 | 2026-11-16 | MIT | - | - |
| 8 | MemoryOS | BAI-LAB/MemoryOS | 1,631 | 175 | 2025-05-30 | 2026-07-07 | Apache-2.0 | - | - |
| 9 | A-MEM | agiresearch/A-mem | 1,220 | 125 | 2025-02-25 | 2025-12-12 | MIT | - | - |

Notes on the table:

- **Memori** shows NOASSERTION because GitHub did not detect a license file. Its README says "Apache 2.0 License", linking to its LICENSE file.
- **Letta Code** is the active source of Letta, per the Letta README. The older `letta-ai/letta` repository holds a retired V1 server on its archive branch.
- **Hindsight** is a memory server rather than a research project. It is in the table for comparison.

## Papers named in each README

| Project | Paper | arXiv ID | Where the README names it |
|---|---|---|---|
| A-MEM | arXiv paper | 2502.12110 | README, "For more details, please refer to our paper" |
| MemoryOS | arXiv paper | 2506.06326 | README, paper link |
| MemOS | arXiv paper | 2507.03724 | README badge and citation |
| MIRIX | arXiv paper | 2507.07957 | README |
| Memori | arXiv paper | 2603.19935 | README |
| Hindsight | "Hindsight is 20/20" | 2512.12818 | arxiv.org/abs/2512.12818 (Vectorize's paper) |
| LangMem, Memobase, Letta Code | none | - | no paper link in the README read for this page |

Checked on the README of each repository, read 28 November 2026. Titles are left out on purpose: we did not open each paper for this list.

## Hindsight, next to the research projects

Hindsight is an MIT memory server made by Vectorize, not a research code release. Its paper is arXiv 2512.12818, and its README says collaborators at Virginia Tech and The Washington Post reproduced its results. Its published scores are LongMemEval S 94.6, LoCoMo 92 and BEAM 1M 73.9, all run by Vectorize. They are vendor numbers, and a reproduction by collaborators is not an independent audit.

Its limits: you run a server or pay for Hindsight Cloud, every `retain` calls an LLM, and recall returns more context by default. Set `max_tokens` lower if your prompt must stay small.

## Methodology

- **Stars, forks, created, last push, license:** GitHub REST API, `GET /repos/{owner}/{repo}`, collected 2026-11-28 20:18 UTC.
- **Papers:** read from each project's README on the same date, not from the paper site.
- **Downloads:** not counted. PyPI and npm packages for these projects are either not published under one clear name or are not the memory code (for example, a different author's package with the same name). We left those cells empty rather than guess.
- **Not measured:** accuracy, latency or cost. Use each project's own benchmark and read how it was run.

## Update history

- **2026-11-28:** first version. Nine projects, collected 20:18 UTC.
- **Next update:** 2026-12-12, same list, with a dated "update" section.

## Frequently asked questions

**Which agent memory projects come from research papers?**
A-MEM (arXiv 2502.12110), MemoryOS (arXiv 2506.06326), MemOS (arXiv 2507.03724), MIRIX (arXiv 2507.07957) and Memori (arXiv 2603.19935) each link their paper in the README. LangMem, Memobase and Letta Code do not link a paper from their README.

**Which one has the most stars?**
Hindsight, at 63,997 on 28 November 2026. Memori is next among the research projects, at 17,631.

**Are these projects still maintained?**
Most had a push in the last few weeks. A-MEM's last push was 12 December 2025, so treat it as a reference implementation. MIRIX last pushed on 11 November 2026, and Memobase on 11 January 2026.

**Do stars show which memory system is best?**
No. Stars show attention. For accuracy, read each project's benchmark and check who ran it. Our [agent memory leaderboard](/articles/agent-memory-leaderboard/) lists those numbers with the party that ran each one. To run such a test yourself, see [LLM memory evaluation](/articles/llm-memory-evaluation/).

**See also:** [agent memory leaderboard](/articles/agent-memory-leaderboard/), [agent memory statistics](/articles/agent-memory-statistics/) and [memory library statistics](/articles/memory-library-statistics/).


## FAQ

### Which agent memory projects come from research papers?

A-MEM (arXiv 2502.12110), MemoryOS (arXiv 2506.06326), MemOS (arXiv 2507.03724), MIRIX (arXiv 2507.07957) and Memori (arXiv 2603.19935) each link their paper in the README. LangMem, Memobase, Letta Code and Hindsight do not link a research paper from their README. Hindsight's paper is arXiv 2512.12818.

### Which agent memory project has the most GitHub stars?

As of 28 November 2026, Hindsight has the most stars in this list, at 63,997, followed by Memori at 17,631 and MemOS at 12,528. Stars count the whole repository, and they measure interest, not accuracy.

### Are these agent memory projects still maintained?

Most had a push within the last month. A-MEM's last push was 12 December 2025, so treat it as a reference implementation. MIRIX last pushed on 11 November 2026 and Memobase on 11 January 2026.

### Do stars show which memory system is best?

No. Stars show attention. For accuracy, read each project's own benchmark and its paper, and check how the benchmark was run. Our leaderboard lists those numbers with the party that ran them.

