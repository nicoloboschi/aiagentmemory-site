# AI Agent Memory Statistics (December 2026)

> AI agent memory statistics for 23 projects: GitHub stars (top four pulled 11 Dec 2026 at 15:10 UTC), PyPI and npm downloads for nine memory libraries (12 Dec 2026), and benchmark scores with who ran each one.

Source: https://aiagentmemory.org/articles/agent-memory-statistics/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (12 December 2026, about 08:00 UTC pull):** claude-mem has the most GitHub stars of the 23 agent memory repositories we track (122,628). Hindsight is second (71,042), ahead of Mem0 (70,376). Mem0 led on every pull before 11 December. Mem0's `mem0ai` package has the most PyPI downloads of the nine memory libraries (2,285,053 last month), and Hindsight's `hindsight-client` is second (1,191,743). Its sourced wins are an MIT license with the full server open source, and a BEAM lead over Mem0 (Vectorize-run: 73.9 against 64.1 at 1M). Its limits: by default each write calls an LLM, and it returns more context per retrieval than Mem0. The benchmark scores are vendor-run, not ours, and Table 4 names who ran each one.

These AI agent memory statistics come from the GitHub, PyPI and npm APIs, collected by aiagentmemory.org. The latest stars for the top four are from 11 December 2026 at 15:10 UTC: claude-mem has the most (122,575), Hindsight is second (70,447), Mem0 is third (70,355), and MemPalace is fourth (60,906). The full 23-repository table is from 11 December 2026 at 15:16 UTC (Table 1h), and the 9 December table is kept below. The latest PyPI and npm pull for the nine memory libraries is from 12 December 2026 (09:18 UTC): Mem0's `mem0ai` has the most on PyPI (2,285,053 last month), and Hindsight's `hindsight-client` is second (1,191,743). The star history table below keeps each pull for the top four. In MemTensor's same-model OmniMemEval run, Maasv (65.09) and LCM-X (63.32) lead BEAM 10M in the full snapshot (re-read 2026-12-04). We don't quote Hindsight's score from that run, because MemTensor ran it with its own harness and Hindsight's figures on this page are the ones Vectorize publishes. The nine memory libraries are re-pulled with [memory library statistics](/articles/memory-library-statistics/), which uses the same 12 December 09:18 UTC pull.

Each GitHub and download number on this page is dated by its pull. The October 20 tables are kept for comparison; they were collected between about 18:45 and 18:56 UTC, by us, from public APIs. We're the primary source for these counts. Benchmark scores are not ours: they're copied from the vendors who ran them, with who ran each one. The exact calls are in the [Methodology](#methodology) section. For the coding agents themselves (Claude Code, Codex CLI, OpenClaw and others), see [AI coding agent statistics](/articles/ai-coding-agent-statistics/). For the memory tools built for coding agents (claude-mem, agentmemory, MemPalace and others), see [coding agent memory statistics](/articles/coding-agent-memory-statistics/).

For the same kind of numbers on other tools, see [MCP server statistics](/articles/mcp-server-statistics/) (MCP servers and SDKs), [AI coding agent statistics](/articles/ai-coding-agent-statistics/), [vector database statistics](/articles/vector-database-statistics/), [AI agent framework statistics](/articles/ai-agent-framework-statistics/), [local LLM statistics](/articles/local-llm-statistics/), [graph database statistics](/articles/graph-database-statistics/) and [memory library statistics](/articles/memory-library-statistics/) (the memory projects' own packages).

## Top numbers at a glance (11 December 2026)

Four repositories, GitHub REST API, pulled 11 December 2026 at 15:10 UTC. Forks are from the same pull. Hindsight passed Mem0 on this pull, so the order differs from the 9 December table.

| Project | GitHub stars, 11 Dec 15:10 UTC | Forks | Rank of the four |
|---|---|---|---|
| claude-mem | 122,575 | 10,717 | 1 |
| Hindsight | 70,447 | 8,625 | 2 |
| Mem0 | 70,355 | 8,411 | 3 |
| MemPalace | 60,906 | 7,684 | 4 |

**Star history for the top four (GitHub REST API, each pull).** Sorted by date.

| Pull (UTC) | claude-mem | Hindsight | Mem0 | MemPalace |
|---|---|---|---|---|
| 20 Oct 18:45 to 18:56 | 101,934 | 51,974 | 67,527 | 59,661 |
| 17 Nov | 117,705 | 61,416 | 69,080 | 60,578 |
| 1 Dec | 120,957 | 64,321 | 69,800 | 60,767 |
| 6 Dec 19:32 | 121,992 | 65,232 | 70,130 | 60,848 |
| 9 Dec 02:15 | 122,270 | 66,849 | 70,237 | 60,882 |
| 10 Dec 05:29 | 122,399 | 68,626 | 70,282 | 60,893 |
| 11 Dec 15:10 | 122,575 | 70,447 | 70,355 | 60,906 |
| 12 Dec about 08:00 | 122,628 | 71,042 | 70,376 | 60,918 |

Between the 10 December and 11 December pulls (about 34 hours), Hindsight gained 1,821 stars, Mem0 73 and claude-mem 176. The 11 December pull is the newest number on this page; the cause of Hindsight's rise is not known. Download counts are in the 11 December table below; the benchmark scores are in Table 4, with who ran each one.

## 11 December update (stars, collected 2026-12-11 at 15:16 UTC)

Stars for the same 23 repositories, pulled on 11 December 2026 at 15:16 UTC from the GitHub REST API, six minutes after the 15:10 UTC pull used for the top four. The two pulls differ only by growth: Hindsight reads 70,451 here and 70,447 in the top table. The change column is measured from the 9 December 02:15 UTC pull (Table 1g), so it covers about two and a half days. Hindsight gained 3,602 in that time, the most of the 23. Its rise is the largest in this table and we have not found the cause.

**Table 1h. GitHub stars for 23 agent memory repositories, 2026-12-11 15:16 UTC, from the GitHub REST API.** Sorted by stars. Change is since the 9 December 02:15 UTC pull.

| # | Project | Repository | Stars 2026-12-11 | Change since 12-09 | Forks 2026-12-11 |
|---|---|---|---|---|---|
| 1 | claude-mem | thedotmack/claude-mem | 122,576 | +306 | 10,717 |
| 2 | Hindsight | hindsightai/hindsight | 70,451 | +3,602 | 8,625 |
| 3 | Mem0 | mem0ai/mem0 | 70,355 | +118 | 8,411 |
| 4 | MemPalace | MemPalace/mempalace | 60,906 | +24 | 7,684 |
| 5 | Cognee | topoteretes/cognee | 33,955 | +57 | 3,622 |
| 6 | Graphiti | getzep/graphiti | 33,473 | +71 | 3,460 |
| 7 | Supermemory | supermemoryai/supermemory | 32,172 | +30 | 2,822 |
| 8 | agentmemory | rohitg00/agentmemory | 30,875 | +43 | 2,760 |
| 9 | Letta | letta-ai/letta | 25,716 | +29 | 2,704 |
| 10 | Memori | MemoriLabs/Memori | 18,416 | +147 | 4,457 |
| 11 | memvid | memvid/memvid | 17,456 | -5 | 1,464 |
| 12 | memU | NevaMind-AI/memU | 14,672 | +1 | 1,113 |
| 13 | EverOS | EverMind-AI/EverOS | 14,088 | +10 | 997 |
| 14 | MemOS | MemTensor/MemOS | 12,622 | +17 | 1,146 |
| 15 | Honcho | plastic-labs/honcho | 8,463 | +28 | 1,028 |
| 16 | Zep | getzep/zep | 5,043 | +1 | 657 |
| 17 | Basic Memory | basicmachines-co/basic-memory | 4,911 | +23 | 403 |
| 18 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,807 | +29 | 354 |
| 19 | MemMachine | MemMachine/MemMachine | 3,103 | +1 | 232 |
| 20 | Memary | kingjulio8238/Memary | 2,664 | +1 | 207 |
| 21 | LangMem | langchain-ai/langmem | 1,820 | +2 | 213 |
| 22 | MemoryOS | BAI-LAB/MemoryOS | 1,638 | +1 | 176 |
| 23 | A-MEM | agiresearch/A-mem | 1,242 | +2 | 126 |

Last pushes on this pull: Memary's is still 22 October 2024, Memori's 3 October 2026, Letta's 18 October 2026, memvid's 14 July 2026, MemoryOS's 7 July 2026, Zep's 4 December 2026 and A-MEM's 12 December 2025. Most of the others were pushed on 10 or 11 December 2026.

## 9 December update (stars, collected 2026-12-09)

Stars for the same 23 repositories, pulled on 9 December 2026 at about 02:15 UTC from the GitHub REST API, after the rate limit reset. The change column is measured from the 8 December 15:11 UTC pull, so it covers about 11 hours. Hindsight's row is the repo the table names (`hindsightai/hindsight`); its change is from the 65,469 that the 8 December 15:11 UTC pull recorded. Hindsight gained 1,380 in those 11 hours, far above its usual pace (159 in the 29 hours before). We have not found the cause.

**Table 1g. GitHub stars for 23 agent memory repositories, 2026-12-09, from the GitHub REST API.** Sorted by stars. Change is since the 8 December 15:11 UTC pull.

| # | Project | Repository | Stars 2026-12-09 | Change since 12-08 | Forks 2026-12-09 |
|---|---|---|---|---|---|
| 1 | claude-mem | thedotmack/claude-mem | 122,270 | +52 | 10,679 |
| 2 | Mem0 | mem0ai/mem0 | 70,237 | +17 | 8,390 |
| 3 | Hindsight | hindsightai/hindsight | 66,849 | +1,380 | 7,883 |
| 4 | MemPalace | MemPalace/mempalace | 60,882 | +5 | 7,690 |
| 5 | Cognee | topoteretes/cognee | 33,898 | +5 | 3,611 |
| 6 | Graphiti | getzep/graphiti | 33,402 | +8 | 3,454 |
| 7 | Supermemory | supermemoryai/supermemory | 32,142 | +8 | 2,816 |
| 8 | agentmemory | rohitg00/agentmemory | 30,832 | +9 | 2,757 |
| 9 | Letta | letta-ai/letta | 25,687 | +4 | 2,705 |
| 10 | Memori | MemoriLabs/Memori | 18,269 | +29 | 4,363 |
| 11 | memvid | memvid/memvid | 17,461 | +1 | 1,463 |
| 12 | memU | NevaMind-AI/memU | 14,671 | +1 | 1,113 |
| 13 | EverOS | EverMind-AI/EverOS | 14,078 | +5 | 996 |
| 14 | MemOS | MemTensor/MemOS | 12,605 | +4 | 1,143 |
| 15 | Honcho | plastic-labs/honcho | 8,435 | +7 | 1,026 |
| 16 | Zep | getzep/zep | 5,042 | -1 | 658 |
| 17 | Basic Memory | basicmachines-co/basic-memory | 4,888 | +3 | 400 |
| 18 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,778 | +2 | 351 |
| 19 | MemMachine | MemMachine/MemMachine | 3,102 | +0 | 232 |
| 20 | Memary | kingjulio8238/Memary | 2,663 | +0 | 207 |
| 21 | LangMem | langchain-ai/langmem | 1,818 | +0 | 213 |
| 22 | MemoryOS | BAI-LAB/MemoryOS | 1,637 | +0 | 176 |
| 23 | A-MEM | agiresearch/A-mem | 1,240 | +0 | 125 |

## 8 December update (stars, collected 2026-12-08)

Stars for the same 23 repositories, pulled on 8 December 2026 at 15:11 UTC from the GitHub REST API. The change column is measured from the 7 December pull (10:29 UTC), so it covers about 29 hours. Hindsight gained the most (+159) and stays third at 65,469. claude-mem gained +136, to 122,218. Mem0 gained +68, to 70,220.

**Table 1f. GitHub stars for 23 agent memory repositories, 2026-12-08, from the GitHub REST API.** Sorted by stars. Change is since the 7 December 10:29 UTC pull.

| # | Project | Repository | Stars 2026-12-08 | Change since 12-07 | Forks 2026-12-08 |
|---|---|---|---|---|---|
| 1 | claude-mem | thedotmack/claude-mem | 122,218 | +136 | 10,665 |
| 2 | Mem0 | mem0ai/mem0 | 70,220 | +68 | 8,389 |
| 3 | Hindsight | hindsightai/hindsight | 65,469 | +159 | 7,481 |
| 4 | MemPalace | MemPalace/mempalace | 60,877 | +19 | 7,691 |
| 5 | Cognee | topoteretes/cognee | 33,893 | +17 | 3,609 |
| 6 | Graphiti | getzep/graphiti | 33,394 | +27 | 3,455 |
| 7 | Supermemory | supermemoryai/supermemory | 32,134 | +13 | 2,815 |
| 8 | agentmemory | rohitg00/agentmemory | 30,823 | +20 | 2,754 |
| 9 | Letta | letta-ai/letta | 25,683 | +15 | 2,705 |
| 10 | Memori | MemoriLabs/Memori | 18,240 | +53 | 4,343 |
| 11 | memvid | memvid/memvid | 17,460 | +3 | 1,463 |
| 12 | memU | NevaMind-AI/memU | 14,670 | +3 | 1,111 |
| 13 | EverOS | EverMind-AI/EverOS | 14,073 | +12 | 996 |
| 14 | MemOS | MemTensor/MemOS | 12,601 | +13 | 1,143 |
| 15 | Honcho | plastic-labs/honcho | 8,428 | +18 | 1,024 |
| 16 | Zep | getzep/zep | 5,043 | +2 | 658 |
| 17 | Basic Memory | basicmachines-co/basic-memory | 4,885 | +17 | 398 |
| 18 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,776 | +5 | 349 |
| 19 | MemMachine | MemMachine/MemMachine | 3,102 | +1 | 232 |
| 20 | Memary | kingjulio8238/Memary | 2,663 | +0 | 207 |
| 21 | LangMem | langchain-ai/langmem | 1,818 | +1 | 213 |
| 22 | MemoryOS | BAI-LAB/MemoryOS | 1,637 | +2 | 176 |
| 23 | A-MEM | agiresearch/A-mem | 1,240 | +0 | 125 |

Memary's last push (22 October 2024) and A-MEM's (12 December 2025) have not changed since our October pull.

## 7 December update (stars, collected 2026-12-07)

Stars for the same 23 repositories, pulled on 7 December 2026 at 10:29 UTC from the GitHub REST API. The change column is measured from the 6 December pull (19:32 UTC), so it covers about 15 hours. claude-mem gained the most (+90). Hindsight gained 78 and stays third. Mem0 gained 22, to 70,152.

**Table 1e. GitHub stars for 23 agent memory repositories, 2026-12-07, from the GitHub REST API.** Sorted by stars. Change is since the 6 December pull.

| # | Project | Repository | Stars 2026-12-07 | Change since 12-06 | Forks 2026-12-07 |
|---|---|---|---|---|---|
| 1 | claude-mem | thedotmack/claude-mem | 122,082 | +90 | 10,657 |
| 2 | Mem0 | mem0ai/mem0 | 70,152 | +22 | 8,374 |
| 3 | Hindsight | hindsightai/hindsight | 65,310 | +78 | 7,481 |
| 4 | MemPalace | MemPalace/mempalace | 60,858 | +10 | 7,687 |
| 5 | Cognee | topoteretes/cognee | 33,876 | +9 | 3,603 |
| 6 | Graphiti | getzep/graphiti | 33,367 | +21 | 3,453 |
| 7 | Supermemory | supermemoryai/supermemory | 32,121 | +13 | 2,810 |
| 8 | agentmemory | rohitg00/agentmemory | 30,803 | +10 | 2,753 |
| 9 | Letta | letta-ai/letta | 25,668 | +1 | 2,705 |
| 10 | Memori | MemoriLabs/Memori | 18,187 | +25 | 4,307 |
| 11 | memvid | memvid/memvid | 17,457 | +2 | 1,463 |
| 12 | memU | NevaMind-AI/memU | 14,667 | +2 | 1,111 |
| 13 | EverOS | EverMind-AI/EverOS | 14,061 | +3 | 996 |
| 14 | MemOS | MemTensor/MemOS | 12,588 | +0 | 1,142 |
| 15 | Honcho | plastic-labs/honcho | 8,410 | +8 | 1,025 |
| 16 | Zep | getzep/zep | 5,041 | +2 | 658 |
| 17 | Basic Memory | basicmachines-co/basic-memory | 4,868 | +9 | 398 |
| 18 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,771 | +5 | 345 |
| 19 | MemMachine | MemMachine/MemMachine | 3,101 | +0 | 232 |
| 20 | Memary | kingjulio8238/Memary | 2,663 | +0 | 207 |
| 21 | LangMem | langchain-ai/langmem | 1,817 | +3 | 215 |
| 22 | MemoryOS | BAI-LAB/MemoryOS | 1,635 | +1 | 176 |
| 23 | A-MEM | agiresearch/A-mem | 1,240 | +0 | 125 |

## 6 December update (stars, collected 2026-12-06)

Stars for the same 23 repositories, pulled on 6 December 2026 at 19:32 UTC from the GitHub REST API. The change column is measured from the 1 December pull (Table 1c below), so it covers about five days. claude-mem gained the most (+1,035). Hindsight gained 911, the second-biggest gain on the list, and stays third. Mem0 gained 330, to 70,130.

**Table 1d. GitHub stars for 23 agent memory repositories, 2026-12-06, from the GitHub REST API.** Sorted by stars. Change is since 2026-12-01.

| # | Project | Repository | Stars 2026-12-06 | Change since 12-01 | Forks 2026-12-06 |
|---|---|---|---|---|---|
| 1 | claude-mem | thedotmack/claude-mem | 121,992 | +1,035 | 10,642 |
| 2 | Mem0 | mem0ai/mem0 | 70,130 | +330 | 8,369 |
| 3 | Hindsight | hindsightai/hindsight | 65,232 | +911 | 7,478 |
| 4 | MemPalace | MemPalace/mempalace | 60,848 | +81 | 7,685 |
| 5 | Cognee | topoteretes/cognee | 33,867 | +107 | 3,605 |
| 6 | Graphiti | getzep/graphiti | 33,346 | +139 | 3,447 |
| 7 | Supermemory | supermemoryai/supermemory | 32,108 | +194 | 2,811 |
| 8 | agentmemory | rohitg00/agentmemory | 30,793 | +93 | 2,754 |
| 9 | Letta | letta-ai/letta | 25,667 | +64 | 2,705 |
| 10 | Memori | MemoriLabs/Memori | 18,162 | +332 | 4,294 |
| 11 | memvid | memvid/memvid | 17,455 | +14 | 1,461 |
| 12 | memU | NevaMind-AI/memU | 14,665 | +18 | 1,108 |
| 13 | EverOS | EverMind-AI/EverOS | 14,058 | +25 | 993 |
| 14 | MemOS | MemTensor/MemOS | 12,588 | +41 | 1,142 |
| 15 | Honcho | plastic-labs/honcho | 8,402 | +50 | 1,025 |
| 16 | Zep | getzep/zep | 5,039 | +10 | 658 |
| 17 | Basic Memory | basicmachines-co/basic-memory | 4,859 | +70 | 397 |
| 18 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,766 | +34 | 345 |
| 19 | MemMachine | MemMachine/MemMachine | 3,101 | +4 | 232 |
| 20 | Memary | kingjulio8238/Memary | 2,663 | -2 | 207 |
| 21 | LangMem | langchain-ai/langmem | 1,814 | +20 | 214 |
| 22 | MemoryOS | BAI-LAB/MemoryOS | 1,634 | +6 | 176 |
| 23 | A-MEM | agiresearch/A-mem | 1,240 | +21 | 124 |

## December 2026 update (collected 2026-12-01)

Stars only, for 14 days (2026-11-17 to 2026-12-01). claude-mem gained the most again (+3,252, to 120,957). Hindsight gained 2,905, to 64,321, and stays third. Mem0 gained 720, to 69,800. The 14-day gains are not comparable with the 28-day gains in the November table, so read the change column as the latest two weeks only.

Newer pull, 2026-12-04 (GitHub REST API, same 23 repositories): claude-mem 121,717, Mem0 70,051, Hindsight 64,942 (the repository is now hindsightai/hindsight), MemPalace 60,810. The table below is the 1 December pull and is kept so the change can be checked.

- **GitHub stars.** Hindsight is still third; MemPalace is fourth at 60,767. Hindsight's 4.7% rise was the largest percentage gain in the table, and Basic Memory gained 185 (about 4%).
- **Downloads.** Not refreshed in this update. The PyPI and npm tables below are still the 2026-10-20 and 2026-11-17 pulls, and the next pull is planned for 2026-12-15.

**Table 1c. GitHub stars for 23 agent memory repositories, 2026-11-17 and 2026-12-01, from the GitHub REST API.** Sorted by stars on 2026-12-01. Change is over 14 days.

| # | Repository | Stars 2026-11-17 | Stars 2026-12-01 | Change (14 days) | Forks 2026-12-01 |
|---|---|---|---|---|---|
| 1 | thedotmack/claude-mem | 117,705 | 120,957 | +3,252 | 10,532 |
| 2 | mem0ai/mem0 | 69,080 | 69,800 | +720 | 8,319 |
| 3 | vectorize-io/hindsight | 61,416 | 64,321 | +2,905 | 7,432 |
| 4 | MemPalace/mempalace | 60,578 | 60,767 | +189 | 7,681 |
| 5 | topoteretes/cognee | 33,354 | 33,760 | +406 | 3,579 |
| 6 | getzep/graphiti | 32,860 | 33,207 | +347 | 3,429 |
| 7 | supermemoryai/supermemory | 31,639 | 31,914 | +275 | 2,791 |
| 8 | rohitg00/agentmemory | 30,410 | 30,700 | +290 | 2,741 |
| 9 | letta-ai/letta | 25,466 | 25,603 | +137 | 2,698 |
| 10 | MemoriLabs/Memori | 17,591 | 17,830 | +239 | 4,144 |
| 11 | memvid/memvid | 17,421 | 17,441 | +20 | 1,463 |
| 12 | NevaMind-AI/memU | 14,623 | 14,647 | +24 | 1,106 |
| 13 | EverMind-AI/EverOS | 13,923 | 14,033 | +110 | 988 |
| 14 | MemTensor/MemOS | 12,417 | 12,547 | +130 | 1,138 |
| 15 | plastic-labs/honcho | 8,151 | 8,352 | +201 | 1,012 |
| 16 | getzep/zep | 5,007 | 5,029 | +22 | 660 |
| 17 | basicmachines-co/basic-memory | 4,604 | 4,789 | +185 | 388 |
| 18 | mnemosyne-oss/mnemosyne | 3,663 | 3,732 | +69 | 336 |
| 19 | MemMachine/MemMachine | 3,090 | 3,097 | +7 | 227 |
| 20 | kingjulio8238/Memary | 2,663 | 2,665 | +2 | 207 |
| 21 | langchain-ai/langmem | 1,773 | 1,794 | +21 | 212 |
| 22 | BAI-LAB/MemoryOS | 1,622 | 1,628 | +6 | 175 |
| 23 | agiresearch/A-mem | 1,216 | 1,219 | +3 | 124 |

## November 2026 update (collected 2026-11-17)

Hindsight moved from fourth to third on GitHub stars, passing MemPalace. It gained 9,442 stars in 28 days, the second-biggest gain of the 23 repositories. claude-mem gained the most (15,771). Mem0 gained 1,553.

- **GitHub stars.** claude-mem went from 101,934 to 117,705. Hindsight went from 51,974 to 61,416. Mem0 went from 67,527 to 69,080. The full 23-repository table is below.
- **PyPI.** Mem0's `mem0ai` rose 22%, to 2,459,534 last month. Hindsight's `hindsight-client` rose 13%, to 1,010,809, and is second. Its server package `hindsight-api` rose 63%, to 46,656.
- **npm.** `@vectorize-io/hindsight-client` had 219,663 downloads, up 5%. claude-mem jumped from 68,155 to 212,298, and `mem0ai` had 957,927. The npm windows differ (2026-09-19 to 2026-10-18 against 2026-10-17 to 2026-11-15), so read npm changes as rough.
- **Biggest PyPI drop.** `honcho-ai` fell 47%, from 542,206 to 289,994. We did not check why.

Monthly download counts swing a lot, because CI and automated installs count. Treat one month's change as a signal, not a trend.

**Table 1b. GitHub stars for 23 agent memory repositories, 2026-10-20 and 2026-11-17, from the GitHub REST API.** Sorted by stars on 2026-11-17. Change is over 28 days.

| # | Repository | Stars 2026-10-20 | Stars 2026-11-17 | Change | Forks 2026-11-17 |
|---|---|---|---|---|---|
| 1 | thedotmack/claude-mem | 101,934 | 117,705 | +15,771 | 10,224 |
| 2 | mem0ai/mem0 | 67,527 | 69,080 | +1,553 | 8,222 |
| 3 | **vectorize-io/hindsight** | 51,974 | 61,416 | +9,442 | 7,373 |
| 4 | MemPalace/mempalace | 59,661 | 60,578 | +917 | 7,673 |
| 5 | topoteretes/cognee | 32,594 | 33,354 | +760 | 3,522 |
| 6 | getzep/graphiti | 32,084 | 32,860 | +776 | 3,378 |
| 7 | supermemoryai/supermemory | 31,333 | 31,639 | +306 | 2,778 |
| 8 | rohitg00/agentmemory | 29,704 | 30,410 | +706 | 2,705 |
| 9 | letta-ai/letta | 25,206 | 25,466 | +260 | 2,675 |
| 10 | MemoriLabs/Memori | 17,150 | 17,591 | +441 | 3,998 |
| 11 | memvid/memvid | 16,603 | 17,421 | +818 | 1,466 |
| 12 | NevaMind-AI/memU | 14,551 | 14,623 | +72 | 1,102 |
| 13 | EverMind-AI/EverOS | 13,536 | 13,923 | +387 | 978 |
| 14 | MemTensor/MemOS | 11,975 | 12,417 | +442 | 1,125 |
| 15 | plastic-labs/honcho | 7,702 | 8,151 | +449 | 995 |
| 16 | getzep/zep | 4,966 | 5,007 | +41 | 658 |
| 17 | basicmachines-co/basic-memory | 4,291 | 4,604 | +313 | 361 |
| 18 | mnemosyne-oss/mnemosyne | 3,462 | 3,663 | +201 | 330 |
| 19 | MemMachine/MemMachine | 3,075 | 3,090 | +15 | 227 |
| 20 | kingjulio8238/Memary | 2,661 | 2,663 | +2 | 207 |
| 21 | langchain-ai/langmem | 1,715 | 1,773 | +58 | 207 |
| 22 | BAI-LAB/MemoryOS | 1,608 | 1,622 | +14 | 169 |
| 23 | agiresearch/A-mem | 1,204 | 1,216 | +12 | 124 |

**Table 2b. PyPI downloads in the last month for the packages with the biggest counts or changes, 2026-10-20 and 2026-11-17, from pypistats.org.** Each package is listed separately, as in Table 2.

| Package | Project | 2026-10-20 | 2026-11-17 | Change |
|---|---|---|---|---|
| `mem0ai` | Mem0 | 2,020,516 | 2,459,534 | +22% |
| `hindsight-client` | **Hindsight** (client) | 896,092 | 1,010,809 | +13% |
| `graphiti-core` | Graphiti (Zep) | 619,128 | 857,452 | +38% |
| `langmem` | LangMem | 773,504 | 760,454 | -2% |
| `honcho-ai` | Honcho | 542,206 | 289,994 | -47% |
| `cognee` | Cognee | 86,048 | 147,467 | +71% |
| `basic-memory` | Basic Memory | 27,770 | 60,340 | +117% |
| `hindsight-api` | **Hindsight** (server) | 28,563 | 46,656 | +63% |
| `hindsight-all` | **Hindsight** (all-in-one) | 12,413 | 7,758 | -38% |

The November raw data is in [agent-memory-stats-2026-11-17.json](/data/agent-memory-stats-2026-11-17.json). The tables below are the October 20 snapshot, kept so the change above can be checked.

## What is an agent memory project?

**An agent memory project is software that stores what an AI agent learns across sessions (facts, preferences, past events) and returns the relevant parts to the model later.** We counted libraries, servers and agent plugins whose main job is that. We left out vector databases, general agent frameworks and chat apps that only have a memory feature.

The list has 23 GitHub repositories. It covers every system on our [agent memory leaderboard](/articles/agent-memory-leaderboard/), the projects compared in [open source agent memory on GitHub](/articles/open-source-memory-systems-compared/), and newer projects with more than 1,000 stars, such as [claude-mem](/articles/claude-mem/), MemPalace and agentmemory.

## Agent memory GitHub statistics

The main GitHub numbers, each from the GitHub REST API on 2026-10-20:

- claude-mem (thedotmack/claude-mem) had 101,934 GitHub stars on 2026-10-20, the most of any agent memory repository we checked.
- Mem0 (mem0ai/mem0) had 67,527 GitHub stars and 7,967 forks on 2026-10-20, the most of any general-purpose memory layer.
- MemPalace (MemPalace/mempalace) had 59,661 GitHub stars on 2026-10-20, six and a half months after its repository was created.
- Hindsight (vectorize-io/hindsight) had 51,974 GitHub stars and 6,183 forks on 2026-10-20, fourth of the 23 repositories.
- Hindsight averaged about 4,469 stars per month since its repository was created on 2025-10-30, against about 1,689 per month for Mem0 since 2023-06-20 (GitHub API, 2026-10-20).
- MemPalace averaged about 9,219 stars per month and claude-mem about 7,495, both faster than Hindsight (GitHub API, 2026-10-20).
- 19 of the 23 repositories received a push in the 30 days before 2026-10-20; the four without one are Memvid, MemoryOS, A-MEM and Memary, whose last push was on 2024-10-22.

**Table 1. GitHub statistics for 23 agent memory repositories, collected 2026-10-20 from the GitHub REST API.** Sorted by stars. "Stars/month" is total stars divided by months since the repository was created; it's a lifetime average, not recent growth.

| # | Project | Repository | Stars | Forks | Created | Last push | License | Stars/month |
|---|---|---|---|---|---|---|---|---|
| 1 | claude-mem | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 101,934 | 8,974 | 2025-08-31 | 2026-10-20 | Apache-2.0 | 7,495 |
| 2 | Mem0 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | 67,527 | 7,967 | 2023-06-20 | 2026-10-20 | Apache-2.0 | 1,689 |
| 3 | MemPalace | [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | 59,661 | 7,568 | 2026-04-05 | 2026-10-20 | MIT | 9,219 |
| 4 | **Hindsight** | [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight) | 51,974 | 6,183 | 2025-10-30 | 2026-10-20 | MIT | 4,469 |
| 5 | Cognee | [topoteretes/cognee](https://github.com/topoteretes/cognee) | 32,594 | 3,414 | 2023-08-16 | 2026-10-20 | Apache-2.0 | 855 |
| 6 | Graphiti (Zep) | [getzep/graphiti](https://github.com/getzep/graphiti) | 32,084 | 3,296 | 2024-08-08 | 2026-10-20 | Apache-2.0 | 1,218 |
| 7 | Supermemory | [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) | 31,333 | 2,750 | 2024-02-27 | 2026-10-20 | MIT | 988 |
| 8 | agentmemory | [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | 29,704 | 2,623 | 2026-02-25 | 2026-10-20 | Apache-2.0 | 3,831 |
| 9 | Letta | [letta-ai/letta](https://github.com/letta-ai/letta) | 25,206 | 2,650 | 2023-10-11 | 2026-10-18 | Apache-2.0 | 695 |
| 10 | Memori | [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | 17,150 | 3,801 | 2025-07-24 | 2026-10-03 | not detected | 1,155 |
| 11 | Memvid | [memvid/memvid](https://github.com/memvid/memvid) | 16,603 | 1,512 | 2025-05-27 | 2026-07-14 | Apache-2.0 | 991 |
| 12 | memU | [NevaMind-AI/memU](https://github.com/NevaMind-AI/memU) | 14,551 | 1,088 | 2025-07-29 | 2026-10-20 | not detected | 991 |
| 13 | EverOS (was EverMemOS) | [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | 13,536 | 1,020 | 2025-10-28 | 2026-10-20 | Apache-2.0 | 1,157 |
| 14 | MemOS | [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | 11,975 | 1,209 | 2025-07-06 | 2026-10-20 | Apache-2.0 | 776 |
| 15 | Honcho | [plastic-labs/honcho](https://github.com/plastic-labs/honcho) | 7,702 | 963 | 2023-09-10 | 2026-10-20 | AGPL-3.0 | 207 |
| 16 | Zep (examples repo) | [getzep/zep](https://github.com/getzep/zep) | 4,966 | 656 | 2023-04-29 | 2026-10-20 | Apache-2.0 | 119 |
| 17 | Basic Memory | [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | 4,291 | 329 | 2024-12-02 | 2026-10-20 | AGPL-3.0 | 190 |
| 18 | Mnemosyne | [mnemosyne-oss/mnemosyne](https://github.com/mnemosyne-oss/mnemosyne) | 3,462 | 302 | 2026-04-05 | 2026-10-20 | MIT | 535 |
| 19 | MemMachine | [MemMachine/MemMachine](https://github.com/MemMachine/MemMachine) | 3,075 | 222 | 2025-08-15 | 2026-10-20 | Apache-2.0 | 218 |
| 20 | Memary | [kingjulio8238/Memary](https://github.com/kingjulio8238/Memary) | 2,661 | 206 | 2024-04-10 | 2024-10-22 | MIT | 88 |
| 21 | LangMem | [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | 1,715 | 201 | 2025-01-21 | 2026-10-02 | MIT | 82 |
| 22 | MemoryOS | [BAI-LAB/MemoryOS](https://github.com/BAI-LAB/MemoryOS) | 1,608 | 166 | 2025-05-30 | 2026-07-07 | Apache-2.0 | 97 |
| 23 | A-MEM | [agiresearch/A-mem](https://github.com/agiresearch/A-mem) | 1,204 | 122 | 2025-02-25 | 2025-12-12 | MIT | 61 |

"Not detected" means GitHub's license API returned `NOASSERTION` for Memori and memU: the repositories have a license file GitHub couldn't match to a standard license. Read the file before you rely on it.

How to read the stars:

- **Mem0 leads Hindsight on total stars** by 15,553 (67,527 vs 51,974 on 2026-10-20). Mem0's repository is 28 months older.
- **Hindsight gains stars faster than Mem0 on average**, about 2.6 times Mem0's lifetime monthly rate. Lifetime averages favour young projects, so this doesn't prove Hindsight is growing faster this month.
- **claude-mem, MemPalace and agentmemory** were all created in 2025 or 2026, and they gather stars faster than the older memory layers.
- **Stars measure attention, not use.** LangMem has 1,715 stars but 773,504 PyPI downloads last month, because it ships inside the LangChain ecosystem.

## Agent memory download statistics, 12 December 2026

**Table 2a. PyPI and npm downloads in the last month for the nine memory libraries, pulled 12 December 2026 (09:18 UTC).** The same numbers as the pull in [memory library statistics](/articles/memory-library-statistics/), Table 1, which this table copies. Each project is one kind of package, a client or SDK library, so the columns compare like with like. "-" means our list has no npm package for it.

| Project | Packages counted | PyPI, last month | npm, last month |
|---|---|---|---|
| Mem0 | `mem0ai` | 2,285,053 | 968,375 |
| Hindsight | `hindsight-client` (PyPI), `@vectorize-io/hindsight-client` (npm) | 1,191,743 | 293,401 |
| Graphiti (Zep) | `graphiti-core` | 990,683 | - |
| LangMem | `langmem` | 953,317 | - |
| Zep | `zep-cloud`, `@getzep/zep-cloud` | 404,152 | 713,109 |
| Honcho | `honcho-ai`, `@honcho-ai/sdk` | 267,076 | 129,112 |
| Supermemory | `supermemory` | 222,244 | 1,056,392 |
| Cognee | `cognee` | 244,755 | - |
| Letta | `letta-client`, `@letta-ai/letta-client` | 102,177 | 364,145 |

The 11 December table (Mem0 2,272,526 and 968,375; Hindsight 1,165,700 and 293,401) is replaced by this one.

Monthly counts include CI and automated installs, so read a gap of a few percent as noise. The October and November tables below are kept for comparison.

## Agent memory download statistics, 20 October 2026 snapshot

The main download numbers, from pypistats.org and the npm registry on 2026-10-20:

- Mem0's `mem0ai` package had 2,020,516 PyPI downloads in the last month (pypistats.org, collected 2026-10-20), the most of any agent memory package we checked.
- Hindsight's `hindsight-client` package had 896,092 PyPI downloads in the last month (pypistats.org, collected 2026-10-20), second after Mem0.
- LangMem's `langmem` package had 773,504 PyPI downloads in the last month (pypistats.org, collected 2026-10-20).
- Zep's Graphiti library, `graphiti-core`, had 619,128 PyPI downloads in the last month (pypistats.org, collected 2026-10-20).
- On npm, `mem0ai` had 629,538 downloads and `@vectorize-io/hindsight-client` had 209,050 in the 30 days from 2026-09-19 to 2026-10-18 (npm downloads API, collected 2026-10-20).

**Table 2. PyPI downloads in the last month for agent memory Python packages, collected 2026-10-20 from the pypistats.org "recent" API.** Sorted by monthly downloads. Packages from the same project are listed separately and not summed, since one often installs the other.

| # | Package | Project | Last month | Last week | Last day |
|---|---|---|---|---|---|
| 1 | `mem0ai` | Mem0 | 2,020,516 | 608,342 | 93,405 |
| 2 | `hindsight-client` | **Hindsight** (client) | 896,092 | 230,727 | 38,436 |
| 3 | `langmem` | LangMem | 773,504 | 186,623 | 27,580 |
| 4 | `graphiti-core` | Graphiti (Zep) | 619,128 | 201,671 | 32,535 |
| 5 | `honcho-ai` | Honcho | 542,206 | 80,726 | 11,449 |
| 6 | `zep-cloud` | Zep Cloud SDK | 292,185 | 60,617 | 6,749 |
| 7 | `letta-client` | Letta SDK | 161,915 | 34,304 | 3,831 |
| 8 | `supermemory` | Supermemory SDK | 141,658 | 29,998 | 5,960 |
| 9 | `cognee` | Cognee | 86,048 | 25,446 | 4,002 |
| 10 | `mempalace` | MemPalace | 53,048 | 13,648 | 1,779 |
| 11 | `mnemosyne-memory` | Mnemosyne | 33,765 | 11,146 | 1,685 |
| 12 | `hindsight-api` | **Hindsight** (server) | 28,563 | 10,956 | 1,298 |
| 13 | `basic-memory` | Basic Memory | 27,770 | 7,981 | 1,288 |
| 14 | `memori` | Memori | 16,441 | 3,936 | 774 |
| 15 | `letta` | Letta (PyPI page now describes Letta Code) | 15,031 | 2,727 | 331 |
| 16 | `hindsight-all` | **Hindsight** (all-in-one) | 12,413 | 2,055 | 304 |
| 17 | `memu-py` | memU | 1,921 | 506 | 65 |
| 18 | `memoryos` | MemOS (MemTensor) | 1,646 | 569 | 96 |
| 19 | `memvid-sdk` | Memvid | 859 | 164 | 25 |
| 20 | `memorisdk` | Memori (old name) | 735 | 102 | 6 |
| 21 | `memmachine-client` | MemMachine | 572 | 402 | 14 |
| 22 | `memmachine-server` | MemMachine | 263 | 42 | 11 |
| 23 | `evermemos` | EverMemOS API client | 63 | 10 | 3 |

**Table 3. npm downloads from 2026-09-19 to 2026-10-18 for agent memory JavaScript packages, collected 2026-10-20 from api.npmjs.org.** Each package's repository field was checked against the project's GitHub organization.

| # | Package | Project | Downloads (30 days) |
|---|---|---|---|
| 1 | `@letta-ai/letta-code` | Letta Code (coding agent CLI) | 637,450 |
| 2 | `mem0ai` | Mem0 | 629,538 |
| 3 | `@getzep/zep-cloud` | Zep Cloud SDK | 591,398 |
| 4 | `@letta-ai/letta-client` | Letta SDK | 506,388 |
| 5 | `supermemory` | Supermemory SDK | 462,355 |
| 6 | `@vectorize-io/hindsight-client` | **Hindsight** | 209,050 |
| 7 | `@honcho-ai/sdk` | Honcho | 99,422 |
| 8 | `@supermemory/tools` | Supermemory | 76,418 |
| 9 | `claude-mem` | claude-mem | 68,155 |
| 10 | `@agentmemory/agentmemory` | agentmemory | 36,978 |
| 11 | `@vectorize-io/hindsight-openclaw` | Hindsight OpenClaw plugin | 3,115 |

What the downloads show:

- **Python is Hindsight's strong channel.** `hindsight-client` is second on PyPI, ahead of LangMem, Graphiti and Honcho. In the October pull it was about 44% of Mem0's monthly count; in the 12 December pull it is about 52% (1,191,743 against 2,285,053, Table 2a).
- **npm is weaker for Hindsight.** Mem0, Zep, Letta and Supermemory all have more npm downloads than Hindsight's client in the same 30 days.
- **Download counts aren't users.** They include CI pipelines, container builds and packages pulled in as dependencies. Hindsight's integration packages (for example `hindsight-langgraph`) depend on `hindsight-client`, and hosted-service SDKs (Zep Cloud, Supermemory) are installed by users of a paid service, not by people self-hosting.

## Agent memory benchmark statistics

These scores are not data we collected. Each one was published by the party named in the sentence, and we checked them on the source pages on 2026-10-12. On 9 December 2026 Mem0's compare page still shows 94.4 on LongMemEval and 64.1 / 48.6 and 73.9 / 64.1 on BEAM (re-read that day). Mem0's research page still states 92.5 on LoCoMo and 94.4 on LongMemEval (6 December). The Hindsight benchmarks site and Zep's research page load their numbers with scripts, so a plain fetch on 6 December showed no figures for them; their rows below keep the October check. Almost every score is vendor-run or competitor-run; none of the main ones comes from a neutral third party. Full tables, models and settings are on the [agent memory leaderboard](/articles/agent-memory-leaderboard/). Stars, last pushes and licences of the eight benchmark repositories are on [memory benchmark statistics](/articles/memory-benchmark-statistics/).

- Hindsight scored 94.6 on LongMemEval S and 92 on LoCoMo on Vectorize's own Hindsight benchmarks site (Vectorize-run, re-read 2026-12-10; the page labels its rows "Run on AMB" and names Gemini 2.5 Flash-Lite as grader).
- Hindsight scored 73.9 on BEAM 1M and 64.1 on BEAM 10M on Vectorize's benchmarks site (Vectorize-run, re-read 2026-12-10), and Mem0's own comparison page lists the same Hindsight figures (re-read 2026-12-10).
- Mem0 Platform scored 94.4 on LongMemEval, 92.5 on LoCoMo, 64.1 on BEAM 1M and 48.6 on BEAM 10M on Mem0's research page (Mem0-run, checked 2026-10-12).
- Zep scored 94.7 on LoCoMo and 90.2 on LongMemEval on Zep's research page, with GPT-5.4 as reader and judge (Zep-run, checked 2026-10-12).
- In MemTensor's OmniMemEval, where one answer model and one judge were used for every system, Maasv (65.09) and LCM-X (63.32) lead BEAM 10M in the full snapshot (MemTensor-run, re-read 2026-12-04). This page does not quote Hindsight's OmniMemEval scores, for the same reason.
- In the same OmniMemEval run, MemOS scored 88.83 on LoCoMo and 89.20 on LongMemEval S; MemTensor makes MemOS. Four contributor-run rows score higher on one of those two (snapshot re-read 2026-12-09).
- past.dev reported 90.65 on BEAM 1M and 85.03 on BEAM 10M (and 92.08 on BEAM 100K) from a run where one model both answered and judged (past.dev-run, checked 2026-12-09); no other source has reproduced those scores.
- Hindsight's own paper, "Hindsight is 20/20" (arXiv 2512.12818, December 2025), reports 83.6% with an open 20B model, up from 39% for a full-context baseline on the same model. Scaled up, it reports 91.4% on LongMemEval and up to 89.61% on LoCoMo, against 75.78% for the strongest earlier open system on LoCoMo. These are Vectorize-run numbers from the authors, older than the table below.

**Table 4. Headline self-reported benchmark scores, as published by each vendor. Hindsight and Mem0 rows re-read 2026-12-10; the other rows checked 2026-10-12 unless the cell gives a date; the past.dev row re-read 2026-12-09; Graphon and Exabase M-1 rows checked 2026-12-08.** Not collected by us; "Ran it" names who produced the number.

| System | LongMemEval S | LoCoMo | BEAM 1M | BEAM 10M | Ran it |
|---|---|---|---|---|---|
| Hindsight | **94.6** | 92 | 73.9 | 64.1 | Vectorize (maker of Hindsight) |
| Mem0 Platform | 94.4 | 92.5 | 64.1 | 48.6 | Mem0 |
| Zep | 90.2 | **94.7** | not listed | not listed | Zep |
| Honcho | 90.4 | 89.9 | 61.8 | 40.9 | Plastic Labs (maker of Honcho; its evals page, read 9 Dec, gives BEAM as 0.618 and 0.409 on a 0 to 1 scale) |
| MemOS | 89.2 | 88.8 | not listed | 56.8 | MemTensor (maker of MemOS) |
| Supermemory | 85.2 | not listed | not listed | not listed | Supermemory |
| past.dev | not listed | not listed | **90.65** | **85.03** | past.dev (BEAM page, checked 9 Dec 2026) |
| Cognee (self-reported; 0-1 scale) | not listed | not listed | not listed | 0.67 (exploratory); 0.79 on BEAM 100K | Cognee, own report |
| Graphon | not listed | not listed | 80.7 (per past.dev) | 73.0 | Graphon, graphonlabs.ai (checked 8 Dec 2026) |
| Exabase M-1 | not listed | not listed | 75.0 | 68.0 | Exabase, its blog (checked 8 Dec 2026) |

Three facts that change how to read the table:

- **LongMemEval and LoCoMo barely separate the top systems.** The top four sit within about five points, less than the effect of switching the answer model.
- **BEAM 10M separates them more.** Hindsight reports 15.5 points over Mem0 there, and the gap holds on Mem0's own comparison page. Graphon (73.0, on its own benchmarks page read 11 December 2026) and Exabase M-1 (68.0) report more than Hindsight's 64.1 at 10M, so Hindsight is not the top BEAM 10M score.
- **The costs differ too.** Mem0's comparison page measured Hindsight at 23.9K to 43.6K tokens per retrieval against under 7K for Mem0, so Hindsight's accuracy lead comes with more context per call by default (the `max_tokens` setting lowers it).

Hindsight's README says its results were "independently reproduced by research collaborators" at Virginia Tech and The Washington Post. That's a reproduction by collaborators, not an independent audit, and the README is the only source for it. The Agent Memory Benchmark at agentmemorybenchmark.ai is also run by Vectorize. For a head-to-head with Mem0, see [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## Where Hindsight stands in these numbers

- **Stars:** second of the top four on the 11 December pull (70,447, against 70,355 for Mem0), and second of the 23 repositories on that pull. The 9 December table had it third (66,849). The license is MIT, and the full server is open source.
- **Python:** `hindsight-client` is second on PyPI (1,191,743 last month in the 12 December pull), about half of `mem0ai` (2,285,053 in the same pull).
- **npm:** weaker. In the 11 December pull, Supermemory (1,056,392), Mem0 (968,375), Zep (713,109) and Letta (364,145) each had more npm downloads than Hindsight's client (293,401), Table 2a. The October window said the same (Table 3).
- **Benchmarks:** 73.9 on BEAM 1M and 64.1 on BEAM 10M, both Vectorize-run. Mem0's comparison page shows Mem0 at 64.1 and 48.6, so Hindsight is 9.8 and 15.5 points ahead there. Other vendors self-report higher BEAM scores under their own settings (Cognee, past.dev, Graphon, Exabase M-1), so Hindsight does not lead every BEAM figure. Its strongest BEAM case is still the head-to-head with Mem0: 73.9 against 64.1 at 1M and 64.1 against 48.6 at 10M.
- **Limits:** Mem0's measurement puts Hindsight at 23.9K to 43.6K tokens per retrieval, against under 7K for Mem0. By default every write calls an LLM (the `chunks` retain mode makes no LLM call). No compliance certifications are published; Mem0 lists SOC 2 Type 1 and HIPAA.

## Research projects

Nine memory projects that come from papers or research labs, with stars, license and last push, are in the [agent memory research statistics](/articles/agent-memory-research-statistics/) page (collected 2026-11-28). The libraries that turn memories into vectors, such as sentence-transformers and FastEmbed, are in the [embedding library statistics](/articles/embedding-library-statistics/) page (collected 2026-11-30).

## Methodology

**When.** All GitHub, PyPI and npm numbers were collected on 2026-10-20 between about 18:45 and 18:56 UTC by aiagentmemory.org. The November update was collected on 2026-11-17 with the same endpoints, through a script without a GitHub login. Four PyPI calls hit rate limits and were retried after a pause. Benchmark scores were copied from vendor pages on 2026-10-12 and not re-run. The December star pulls (1, 4, 6, 7, 8, 9, 10, 11 and 12 December, the last at about 08:00 UTC for the top four and 11 December at 15:10 and 15:16 UTC for the others) read the same field, `stargazers_count`, from `GET https://api.github.com/repos/{owner}/{repo}`; the 9 December pull ran after the rate limit reset. Benchmark rows for past.dev and Graphon and Exabase M-1 were re-read on 8 and 9 December. The 11 December pull (15:10 UTC) used the same packages and endpoints as the memory library table, and the two tables share one run. The 11 December 04:36 UTC check had read Mem0 and claude-mem but hit the rate limit for Hindsight and MemPalace, so it is not used here.

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}` (through the `gh` CLI, authenticated). Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`. Renamed repositories were followed to their current name (GibsonAI/memori to MemoriLabs/Memori, EverMind-AI/EverMemOS to EverMind-AI/EverOS).
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, which returns last-day, last-week and last-month download totals.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, which covered 2026-09-19 to 2026-10-18.
4. **Package ownership:** each PyPI package's project URLs or author, and each npm package's repository field, were checked against the project's GitHub organization before we counted it.
5. **Stars per month:** total stars divided by days since `created_at`, divided by 30.44.

**What's excluded, and why.**

- **Stars gained in the last 30 days.** We tried the GitHub stargazers API (REST with the `star+json` header and GraphQL ordered by `STARRED_AT`). REST returned 404 and GraphQL returned an empty list with our token, so we have no reliable 30-day figure and didn't estimate one. We stored today's totals so the next run can compute growth directly.
- **Packages whose names point elsewhere.** `memu`, `agentmemory`, `claude-mem` and `agentic-memory` on PyPI, and `agentmemory` and `cognee` on npm, belong to other projects or don't exist, so they aren't counted. BAI-LAB's MemoryOS has no package with verified metadata; the PyPI `memoryos` package belongs to MemTensor's MemOS.
- **A-MEM** has two repositories (agiresearch/A-mem, 1,204 stars, and WujiangXu/A-mem, 999 stars); we list only the agiresearch one.
- **Hosted products' usage.** Mem0 Platform, Zep Cloud, Supermemory and Hindsight Cloud don't publish user counts, so there are none here.
- **Vector databases and agent frameworks** (pgvector, LangGraph, CrewAI) even when they have memory features.
- **Benchmark re-runs.** We report published scores; we didn't run any benchmark ourselves.

The raw API responses are published as [agent-memory-stats-2026-10-20.json](/data/agent-memory-stats-2026-10-20.json) and [agent-memory-stats-2026-11-17.json](/data/agent-memory-stats-2026-11-17.json) (free to reuse with a link to this page), so anyone can check them and the next update can report change since today. For what each system does and how its storage works, see the [LLM memory comparison](/articles/llm-memory-comparison/).


## FAQ

### Which GitHub repositories are persistent memory projects for AI agents?

This page tracks 23 agent memory repositories, picked by us and listed in Table 1: claude-mem, Mem0, MemPalace, Hindsight, Cognee, Graphiti (Zep), Supermemory, agentmemory, Letta, Memori, Memvid, memU, EverOS, MemOS, Honcho, Zep's examples repo, Basic Memory, Mnemosyne, MemMachine, Memary, LangMem, MemoryOS and A-MEM. It is not every memory repository on GitHub. Each row links to its repository, and the counts are from the GitHub REST API on 20 October 2026, with the top four re-pulled on 11 December 2026 (15:10 UTC).

### Which AI agent memory project has the most GitHub stars?

On 12 December 2026 (pull at about 08:00 UTC), claude-mem had the most stars of the 23 agent memory repositories we checked (122,628), followed by Hindsight (71,042), Mem0 (70,376) and MemPalace (60,918). On the 11 December pull (15:10 UTC) the order was claude-mem (122,575), Hindsight (70,447), Mem0 (70,355) and MemPalace (60,906). On the 9 December pull (about 02:15 UTC) the order was claude-mem (122,270), Mem0 (70,237), Hindsight (66,849) and MemPalace (60,882). Hindsight passed Mem0 between those two pulls. Counts come from the GitHub REST API, collected by aiagentmemory.org.

### Which agent memory project gained the most GitHub stars in the 11 hours to 9 December 2026?

Hindsight gained the most, +1,380 stars, to 66,849. claude-mem was next with +52 (to 122,270), then Mem0 with +17 (to 70,237). The change is measured from the 8 December pull (15:11 UTC) to the 9 December pull (about 02:15 UTC). Hindsight's gain is far above its usual pace (+159 in the 29 hours before), and we have not found the cause. The rise went on: Hindsight read 68,194 at 18:17 UTC on 9 December, about 1,300 more. Stars measure attention, not use, and the 9 December pull is the latest star count on this page.

### Which agent memory Python package is downloaded the most?

Mem0's mem0ai package had 2,285,053 PyPI downloads in the last month in the 12 December 2026 pull (09:18 UTC), the most of the nine memory libraries we checked via pypistats.org. Hindsight's hindsight-client was second with 1,191,743, then Graphiti's graphiti-core with 990,683, then LangMem's langmem with 953,317. On 11 December the same two packages had 2,272,526 and 1,165,700, and on 17 November 2,459,534 and 1,010,809. Download counts include CI and automated installs.

### How many GitHub stars does Hindsight have?

Hindsight had 70,447 stars on 11 December 2026 at 15:10 UTC, second of the 23 agent memory repositories we track, just ahead of Mem0 (70,355); claude-mem had 122,575. On the 9 December pull (about 02:15 UTC) Hindsight had 66,849 and was third, behind claude-mem (122,270) and Mem0 (70,237). It gained 1,380 stars in the 11 hours from the 8 December pull, the most of the 23 on that window. The repository moved from vectorize-io/hindsight to hindsightai/hindsight; the old link redirects.

### Are agent memory benchmark scores independent?

Mostly no. Nearly every published LongMemEval, LoCoMo and BEAM score for a memory system was run by the vendor itself or by a competitor. Hindsight's scores are Vectorize-run, Mem0's are Mem0-run, and the largest same-harness table, OmniMemEval, is run by MemTensor, the maker of MemOS.

### How fast are the agent memory projects growing on GitHub?

Between our 17 November pull and our 10 December pull (23 days), Hindsight gained the most stars of the three we compare: 61,416 to 68,626, +7,210, about 313 a day. claude-mem went from 117,705 to 122,399, +4,694, about 204 a day, and Mem0 from 69,080 to 70,282, +1,202, about 52 a day. Both pulls are in the GitHub tables on this page. These are daily averages over one window, not a trend, and star counts measure attention, not use.

### How often are these agent memory statistics updated?

Stars were pulled on 1, 4, 6, 7, 8, 9, 10, 11 and 12 December 2026, and PyPI and npm downloads for the nine memory libraries on 12 December 2026 (the wider download pull, covering more packages, was 17 November 2026). The next full download pull is planned for 15 December 2026. Each pull uses the same GitHub, PyPI and npm endpoints listed in the methodology, so the numbers can be compared from one pull to the next.

### Did the agent memory benchmark scores change in December 2026?

One source changed. On 9 December 2026 past.dev's BEAM page (checked that day) listed Graphon (80.7 at 1M, 73.0 at 10M) and Exabase M-1 (75.0 at 1M, 68.0 at 10M) as published results, and it also lists Hindsight. We don't quote that Hindsight row: it is a Vectorize-run harness figure, and this page keeps Hindsight's own published 73.9 and 64.1. The other benchmark rows keep the 12 October check; Mem0's research page showed the benchmark names but not the scores on 6 December, because they load by script.

### What were the star counts on 10 December 2026?

A pull on 10 December at 00:14 UTC gave claude-mem 122,377 GitHub stars, Mem0 70,277, Hindsight 68,336 and MemPalace 60,889. Hindsight rose 1,487 from the 9 December pull at 02:15 UTC (66,849 in the table below), the largest gain of the top four. The stars in the tables are still from the 9 December pull; this answer is the later check. These are GitHub stars, which measure interest, not use.

### Which agent memory npm package is downloaded the most?

In the 12 December 2026 pull (npm downloads for the last month, one package per project, Table 2a), Supermemory's supermemory package had 1,056,392, the most, then Mem0's mem0ai with 968,375 and Zep's @getzep/zep-cloud with 713,109. Hindsight's @vectorize-io/hindsight-client had 293,401, fifth of the six memory libraries with an npm package (Letta's client had 364,145), so on npm Hindsight trails the others. The Supermemory and Zep packages are SDKs for hosted services, and npm counts include CI and automated installs. On PyPI, Hindsight's hindsight-client is second of the nine libraries (1,191,743), behind Mem0's mem0ai.

### When was each agent memory project last released?

Read on 12 December 2026 (UTC). Hindsight's server had its latest GitHub release, v1.3.2, on 10 December 2026. Cognee's latest was v1.6.12 on 4 December, Graphiti's Python library graphiti-core 0.32.1 on 24 November, Letta's server 0.16.8 on 14 May 2026, and Mem0's Python library mem0ai 2.2.1 on 25 September 2026. The table, with the source of each version, is in memory-library-statistics. Star counts do not show this, so check the release date before you rely on a project.

