# Coding Agent Memory Statistics (December 2026)

> Statistics for 10 memory tools for coding agents: claude-mem, agentmemory, MemPalace, OpenViking, TencentDB Agent Memory, Mnemosyne, Basic Memory, Everything Claude Code, Mem0 and Hindsight. GitHub stars, licenses and last-month PyPI and npm downloads. Collected 2026-12-07, re-pulled up to 2026-12-12 08:04 UTC.

Source: https://aiagentmemory.org/articles/coding-agent-memory-statistics/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer: among the memory tools for coding agents, claude-mem has the most GitHub stars (122,630 on 2026-12-12).** Everything Claude Code has more (321,484), but it is a whole agent setup, so its stars are not only for memory. Then come Hindsight (71,045) and Mem0 (70,376): on this pull Hindsight is third of these ten, 669 stars ahead of Mem0. Hindsight's PyPI client is second on downloads (1,191,743 last month, after Mem0's 2,285,053). These numbers come from the newest pull, on 2026-12-12 at 08:04 UTC. Table 1 keeps the pull of 2026-12-07 at 05:49 UTC. aiagentmemory.org collected both from the GitHub REST API, pypistats.org and the npm registry. We did not run any of these tools ourselves.

For the same kind of numbers on other groups, see [agent memory statistics](/articles/agent-memory-statistics/), [memory library statistics](/articles/memory-library-statistics/) and [AI coding agent statistics](/articles/ai-coding-agent-statistics/). For the guide to memory in coding agents, see [AI coding agent memory](/articles/ai-coding-agent-memory/).

## Coding agent memory GitHub and download statistics

**Table 1. GitHub and download statistics for 10 memory tools for coding agents, collected 2026-12-07 at 05:49 UTC.** Sorted by stars. The PyPI and npm columns are last-month downloads for the package named in the notes below the table.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Everything Claude Code | affaan-m/ECC | 317,824 | 46,539 | 2026-01-18 | 2026-12-07 | MIT | - | 68,549 |
| 2 | claude-mem | thedotmack/claude-mem | 122,048 | 10,653 | 2025-08-31 | 2026-12-06 | Apache-2.0 | - | 650,160 |
| 3 | Mem0 | mem0ai/mem0 | 70,145 | 8,370 | 2023-06-20 | 2026-12-04 | Apache-2.0 | 2,173,253 | 987,747 |
| 4 | Hindsight | hindsightai/hindsight | 65,282 | 7,479 | 2025-10-30 | 2026-12-06 | MIT | 1,046,754 | 288,511 |
| 5 | MemPalace | MemPalace/mempalace | 60,856 | 7,687 | 2026-04-05 | 2026-12-06 | MIT | 74,332 | - |
| 6 | OpenViking | volcengine/OpenViking | 43,282 | 3,636 | 2026-01-05 | 2026-12-07 | AGPL-3.0 | 422,157 | - |
| 7 | TencentDB Agent Memory | TencentCloud/TencentDB-Agent-Memory | 31,375 | 3,085 | 2026-04-07 | 2026-12-07 | NOASSERTION | - | 7,700 |
| 8 | agentmemory | rohitg00/agentmemory | 30,797 | 2,753 | 2026-02-25 | 2026-12-07 | Apache-2.0 | - | 78,515 |
| 9 | Basic Memory | basicmachines-co/basic-memory | 4,863 | 398 | 2024-12-02 | 2026-12-07 | AGPL-3.0 | 49,833 | - |
| 10 | Mnemosyne | mnemosyne-oss/mnemosyne | 3,771 | 345 | 2026-04-05 | 2026-12-07 | MIT | 51,418 | - |

The Hindsight repository was renamed from vectorize-io/hindsight to hindsightai/hindsight; the count follows the new name. The packages counted are: `mempalace` (PyPI), `openviking` (PyPI), `@tencentdb-agent-memory/memory-tencentdb` (npm), `@agentmemory/agentmemory` (npm), `mnemosyne-memory` (PyPI), `basic-memory` (PyPI), `ecc-universal` (npm), `claude-mem` (npm), `mem0ai` (PyPI and npm), `hindsight-client` (PyPI) and `@vectorize-io/hindsight-client` (npm). "-" means the project's README names no package on that registry, so there is no count. Hindsight's PyPI count is its client, `hindsight-client`, not its server package `hindsight-api`.

## Re-check at 01:33 UTC on 9 December

The same script, about 27 hours after Table 1 and one pull, run with the same list of ten projects. Table 1 stays as collected at 05:49 UTC on 7 December.

- **Stars:** Everything Claude Code 319,562; claude-mem 122,268; Mem0 70,236; Hindsight 66,849; MemPalace 60,882; OpenViking 43,393; TencentDB Agent Memory 31,407; agentmemory 30,832; Basic Memory 4,887; Mnemosyne 3,778.
- **Last month, npm:** Everything Claude Code 68,630; claude-mem 669,954; Mem0 967,690; Hindsight (`@vectorize-io/hindsight-client`) 289,366; agentmemory 86,059; TencentDB Agent Memory 7,683.
- **Last month, PyPI:** Mem0 2,244,065; Hindsight (`hindsight-client`) 1,116,576; OpenViking 422,306; MemPalace 78,278; Basic Memory 57,907; Mnemosyne 50,230.

## Re-check at 11:43 UTC on 7 December

We pulled the same GitHub, PyPI and npm numbers again about six hours after Table 1. Stars and forks moved by a few dozen to a few hundred. PyPI counts did not change. npm counts are rolling 30-day totals, so they move from hour to hour. Table 1 is kept as collected.

| Project | Stars 05:49 UTC | Stars 11:43 UTC | npm/month 05:49 UTC | npm/month 11:43 UTC |
|---|---|---|---|---|
| Everything Claude Code | 317,824 | 317,960 | 68,549 | 68,458 |
| claude-mem | 122,048 | 122,087 | 650,160 | 655,878 |
| Mem0 | 70,145 | 70,153 | 987,747 | 958,934 |
| Hindsight | 65,282 | 65,318 | 288,511 | 285,235 |
| MemPalace | 60,856 | 60,860 | - | - |
| OpenViking | 43,282 | 43,305 | - | - |
| TencentDB Agent Memory | 31,375 | 31,384 | 7,700 | 7,529 |
| agentmemory | 30,797 | 30,803 | 78,515 | 77,871 |
| Basic Memory | 4,863 | 4,870 | - | - |
| Mnemosyne | 3,771 | 3,771 | - | - |

The PyPI counts for `mem0ai`, `hindsight-client`, `mempalace`, `openviking`, `basic-memory` and `mnemosyne-memory` were the same at both times (2,173,253; 1,046,754; 74,332; 422,157; 49,833; 51,418). Hindsight's npm count is `@vectorize-io/hindsight-client`.

## Re-check at 15:23 UTC on 8 December

A third pull, about four hours after the 11:43 UTC one, with the same script. Stars and npm counts move from hour to hour, so read the change as a snapshot.

| Project | Stars 7 Dec 11:43 UTC | Stars 8 Dec 15:23 UTC | PyPI/month 8 Dec | npm/month 7 Dec 11:43 UTC | npm/month 8 Dec 15:23 UTC |
|---|---|---|---|---|---|
| Everything Claude Code | 317,960 | 319,175 | - | 68,458 | 68,630 |
| claude-mem | 122,087 | 122,217 | - | 655,878 | 669,954 |
| Mem0 | 70,153 | 70,220 | 2,204,216 | 958,934 | 967,690 |
| Hindsight | 65,318 | 65,473 | 1,084,087 | 285,235 | 289,366 |
| MemPalace | 60,860 | 60,877 | 76,162 | - | - |
| OpenViking | 43,305 | 43,379 | 422,883 | - | - |
| TencentDB Agent Memory | 31,384 | 31,405 | - | 7,529 | 7,683 |
| agentmemory | 30,803 | 30,823 | - | 77,871 | 86,059 |
| Basic Memory | 4,870 | 4,885 | 55,479 | - | - |
| Mnemosyne | 3,771 | 3,776 | 51,072 | - | - |

Table 1 stays as collected at 05:49 UTC on 7 December, and the 11:43 UTC table is kept as it was.

## Re-check at 18:21 UTC on 9 December

The same script, with the same list of ten projects, run on 9 December at 18:21 UTC (`repo_stats.py`). Table 1 is still the 7 December collection. Stars and npm counts move hour to hour, so read this as one more snapshot.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 320,091 | 46,875 | - | 68,935 |
| claude-mem | 122,332 | 10,680 | - | 699,659 |
| Mem0 | 70,272 | 8,395 | 2,244,065 | 977,665 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 68,199 | 8,204 | 1,116,576 | 295,130 |
| MemPalace | 60,888 | 7,683 | 78,278 | - |
| OpenViking | 43,434 | 3,661 | 422,306 | - |
| TencentDB Agent Memory | 31,424 | 3,087 | - | 7,716 |
| agentmemory | 30,843 | 2,758 | - | 87,762 |
| Basic Memory | 4,892 | 400 | 57,907 | - |
| Mnemosyne | 3,779 | 351 | 50,230 | - |

Hindsight is still fourth on stars and second on PyPI (after Mem0's `mem0ai`). On npm it is third, after Mem0 and claude-mem. Its star count rose from 65,282 on 7 December to 68,199 on 9 December. The order of the top four has not changed.

## Re-check at 05:39 UTC on 10 December

The same script, with the same list of ten projects, run on 10 December 2026 at 05:39 UTC (`repo_stats.py`). Table 1 is still the 7 December collection. Read this as the newest snapshot, not a trend.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 320,389 | 46,935 | - | 68,935 |
| claude-mem | 122,399 | 10,691 | - | 699,659 |
| Mem0 | 70,281 | 8,398 | 2,256,971 | 977,665 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 68,641 | 8,246 | 1,139,679 | 295,130 |
| MemPalace | 60,892 | 7,683 | 78,749 | - |
| OpenViking | 43,450 | 3,663 | 420,783 | - |
| TencentDB Agent Memory | 31,431 | 3,089 | - | 7,716 |
| agentmemory | 30,852 | 2,759 | - | 87,762 |
| Basic Memory | 4,897 | 400 | 58,981 | - |
| Mnemosyne | 3,782 | 351 | 49,970 | - |

The order of the top four has not changed. Hindsight's repository moved to `hindsightai/hindsight`, and the script follows the new name.

## Re-check at 06:58 UTC on 10 December

The same script, with the same list of ten projects, run on 10 December 2026 at 06:58 UTC (`repo_stats.py`), about one hour after the 05:39 UTC table. Table 1 stays as collected.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 320,423 | 46,936 | - | 68,935 |
| claude-mem | 122,407 | 10,693 | - | 699,659 |
| Mem0 | 70,284 | 8,401 | 2,256,971 | 977,665 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 68,754 | 8,255 | 1,139,679 | 295,130 |
| MemPalace | 60,893 | 7,683 | 78,749 | - |
| OpenViking | 43,456 | 3,664 | 420,783 | - |
| TencentDB Agent Memory | 31,434 | 3,089 | - | 7,716 |
| agentmemory | 30,852 | 2,759 | - | 87,762 |
| Basic Memory | 4,898 | 400 | 58,981 | - |
| Mnemosyne | 3,782 | 351 | 49,970 | - |

Hindsight's npm count is `@vectorize-io/hindsight-client`, and it is 295,130 in this pull, the same as the 9 December pull. The top four are in the same order as before.

## Re-check at 12:14 UTC on 10 December

The same script, with the same list of ten projects, run on 10 December 2026 at 12:14 UTC (`repo_stats.py`). This is the newest snapshot; Table 1 stays as collected on 7 December.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 320,576 | 46,955 | - | 69,253 |
| claude-mem | 122,447 | 10,701 | - | 728,746 |
| Mem0 | 70,293 | 8,405 | 2,256,971 | 976,278 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 69,051 | 8,303 | 1,139,679 | 297,081 |
| MemPalace | 60,897 | 7,681 | 78,749 | - |
| OpenViking | 43,477 | 3,664 | 420,783 | - |
| TencentDB Agent Memory | 31,437 | 3,090 | - | 7,697 |
| agentmemory | 30,859 | 2,759 | - | 81,487 |
| Basic Memory | 4,900 | 401 | 58,981 | - |
| Mnemosyne | 3,784 | 351 | 49,970 | - |

The order of the top four has not changed. Hindsight's star count is 69,051, up from 65,282 in Table 1.

## Re-check at 04:43 UTC on 11 December

The same script, with the same list of ten projects, run on 11 December 2026 at 04:43 UTC (`repo_stats.py`). This is the newest snapshot; Table 1 stays as collected on 7 December.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 320,955 | 47,012 | - | 69,253 |
| claude-mem | 122,525 | 10,709 | - | 728,746 |
| Mem0 | 70,327 | 8,412 | 2,272,526 | 976,278 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 69,818 | 8,476 | 1,165,700 | 297,081 |
| MemPalace | 60,904 | 7,682 | 78,937 | - |
| OpenViking | 43,511 | 3,669 | 420,393 | - |
| TencentDB Agent Memory | 31,451 | 3,091 | - | 7,697 |
| agentmemory | 30,868 | 2,759 | - | 81,487 |
| Basic Memory | 4,908 | 402 | 59,536 | - |
| Mnemosyne | 3,800 | 353 | 50,236 | - |

The order of the top four has not changed. Hindsight's stars rose from 65,282 (7 December) to 69,818.

## Re-check at 16:33 UTC on 11 December

The same script (`repo_stats.py`), with the same list of ten projects, run on 11 December 2026 at 16:33 UTC. This is the newest snapshot; Table 1 stays as collected on 7 December.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 321,216 | 47,036 | - | 69,306 |
| claude-mem | 122,584 | 10,717 | - | 756,561 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 70,561 | 8,649 | 1,165,700 | 293,401 |
| Mem0 | 70,359 | 8,412 | 2,272,526 | 968,375 |
| MemPalace | 60,907 | 7,684 | 78,937 | - |
| OpenViking | 43,549 | 3,671 | 420,393 | - |
| TencentDB Agent Memory | 31,457 | 3,092 | - | 7,847 |
| agentmemory | 30,875 | 2,760 | - | 77,224 |
| Basic Memory | 4,911 | 403 | 59,536 | - |
| Mnemosyne | 3,809 | 354 | 50,236 | - |

Hindsight is third on stars in this pull, ahead of Mem0 by 202 stars. Its npm count (293,401) is third after Mem0 and claude-mem. The Hindsight npm count is `@vectorize-io/hindsight-client`, and its PyPI count is `hindsight-client`, as in the earlier sections.

## Re-check at 08:04 UTC on 12 December

The same script (`repo_stats.py`), with the same list of ten projects, run on 12 December 2026 at 08:04 UTC. This is the newest snapshot; Table 1 stays as collected on 7 December.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| Everything Claude Code | 321,484 | 47,050 | - | 69,306 |
| claude-mem | 122,630 | 10,720 | - | 756,561 |
| Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | 71,045 | 8,781 | 1,191,743 | 293,401 |
| Mem0 | 70,376 | 8,411 | 2,285,053 | 968,375 |
| MemPalace | 60,918 | 7,681 | 79,932 | - |
| OpenViking | 43,568 | 3,676 | 419,339 | - |
| TencentDB Agent Memory | 31,465 | 3,096 | - | 7,847 |
| agentmemory | 30,887 | 2,762 | - | 77,224 |
| Basic Memory | 4,914 | 404 | 59,854 | - |
| Mnemosyne | 3,814 | 354 | 49,609 | - |

## What the numbers show

- **Stars are spread across very different projects.** Everything Claude Code has 321,484 stars, but it is a whole agent setup, not only a memory tool. Among the memory tools, claude-mem leads with 122,630 (12 December, 08:04 UTC).
- **Hindsight is third on stars and second on PyPI downloads.** Its repository was created on 2025-10-30, so its 71,045 stars (12 December) came in about 13 months. It has been ahead of Mem0 on stars since the 16:33 UTC pull on 11 December. Its `hindsight-client` had 1,191,743 PyPI downloads last month, about half of Mem0's `mem0ai` (2,285,053).
- **MemPalace is new and growing fast.** Its repository was created on 2026-04-05. It has 60,918 stars (12 December pull) in about eight months, the fifth-highest count in this table.
- **claude-mem's npm count is not a plugin count.** Its README says that `npm install -g claude-mem` installs the SDK and library only. The plugin is installed with `npx claude-mem install` or the `/plugin` commands, and those are not in this count.
- **Check the licenses before you build on them.** OpenViking and Basic Memory are AGPL-3.0. That license requires you to share your changes if you run a modified version as a network service. GitHub detects no license for TencentDB Agent Memory. Read each repository before you use it in a product.
- **Download counts are not like for like.** Mem0's `mem0ai` and Basic Memory's `basic-memory` are full packages. Hindsight's count is its client package. Compare the trend within a row more than the numbers across rows.

Download counts include CI runs and packages installed as dependencies, so they are not user counts. Monthly counts also swing from one month to the next. Read a change of a few tens of percent as a signal, not a trend.

## How the memory tools capture and store memory

The table below comes from each project's README or docs page. The first six rows were read on 8 December 2026; the last four (Everything Claude Code, Mnemosyne, Mem0 and TencentDB Agent Memory) were read on 9 December 2026 from their GitHub READMEs.

| Tool | How memory is captured | Where it is kept | Install (from its README) | License |
|---|---|---|---|---|
| claude-mem | Claude Code lifecycle hooks (session start, prompts, tool use, stop, session end) send activity to a local worker | `~/.claude-mem/claude-mem.db` (SQLite), with Chroma for semantic search | `npx claude-mem install` or `/plugin install claude-mem` | Apache-2.0 |
| agentmemory | 12 automatic hooks in its Claude Code plugin, plus MCP; other agents connect by MCP or REST | A data folder on your machine (macOS: `~/Library/Application Support/agentmemory`) | `npx -y @agentmemory/agentmemory@latest` | Apache-2.0 |
| MemPalace | Auto-save hooks for Claude Code, Codex CLI and Cursor; `mempalace mine` imports old transcripts | A local palace; ChromaDB by default, SQLite or pgvector as options | `uv tool install mempalace` or `pip install mempalace` | MIT |
| OpenViking | Its plugin installer hooks Claude Code, Codex and Cursor (with MCP): each one recalls context before a prompt and captures every turn. Memory is a virtual filesystem (`viking://`) you can browse | A server you run (`openviking-server`), settings in `~/.openviking/ov.conf`; or hosted by Volcengine or BytePlus | `uv tool install openviking --upgrade`, then `openviking-server init` | AGPLv3 server; SDKs and CLI Apache 2.0 |
| Basic Memory | Markdown notes the agent reads and writes over MCP; its Claude Code plugin adds hooks and skills | Plain Markdown files on your disk; cloud sync is optional | `uv tool install basic-memory`, then `bm install claude-code` | AGPL-3.0 |
| Hindsight Coding Agents | Hooks for Claude Code, plus MCP support | Hindsight Cloud (the default), a Hindsight server you run, or a local daemon on 127.0.0.1:9077 | `npx @vectorize-io/hindsight-coding-agents install claude-code` (22 agent targets) | MIT |
| Everything Claude Code | Memory persistence hooks save session summaries, learned skills and instincts when a session ends | Under `~/.claude` by default (a separate root for Cursor, per its README) | `npx ecc-universal@2.2.3 setup`, then check `ecc@ecc` in `/plugin list` | MIT |
| Mnemosyne | In Claude Code it is an MCP server the agent calls; in Hermes it has lifecycle hooks that inject context automatically | One SQLite database (sqlite-vec and FTS5) | `pip install mnemosyne-memory`, then `claude.json` for MCP | MIT |
| Mem0 | No coding-agent hooks in its README. Your own code calls `add` and `search` on a library | A vector store (its README's migration note names Qdrant) and an LLM for extraction | `pip install mem0ai` or `npm install mem0ai` | Apache-2.0 |
| TencentDB Agent Memory | A proxy in front of the agent: point the agent's base URL at it. The README says most clients need no plugin, hook or MCP server | Three services (`memory-core`, `memory-hub`, `proxy`) started with one script, `deploy/global-images/start-all.sh`; web panel on port 8125 | `git clone` the repo, copy `.env.example`, run the script | MIT per its README; GitHub shows no license |

Notes from the READMEs:

- **Seven of the ten tools capture without a command** through hooks: claude-mem, agentmemory, MemPalace, OpenViking (for Claude Code, Codex and Cursor), Basic Memory, Hindsight's Coding Agents package (hooks for Claude Code) and Everything Claude Code. Mnemosyne in Claude Code needs the agent to call it. Mem0 is a library with no coding-agent hooks. For TencentDB Agent Memory we did not work out how capture happens.
- **MemPalace's README warns** that Claude Code sessions expire after 30 days without its auto-save hooks.
- **claude-mem** keeps anonymous usage analytics on by default. Its README says `npx claude-mem telemetry disable` turns them off. Cloud sync is opt-in.
- **MemPalace's own number:** its README reports 96.6% R@5 on LongMemEval in raw mode, with no LLM at any stage. That is MemPalace's run, not an independent test.
- **Hindsight's coding benchmark and its limits** are in the sections below.

## Memory: where Hindsight fits

Hindsight is an open-source memory server, made by Vectorize, under the MIT license. The full server is in the open-source version, so you can self-host it without a paid tier. Its numbers below come from its [coding agents page](https://hindsight.ai/oss/sdks/integrations/coding-agents), its [GitHub repository](https://github.com/vectorize-io/hindsight), and Mem0's comparison page for the BEAM figures.

- **Coding agents are covered.** One npm package, `@vectorize-io/hindsight-coding-agents`, works with 22 CLI coding agents, including Claude Code, Codex and Cursor. It also has MCP support. Its 0.9.0 release (November 2026) brings memory back after a context compaction in ten agents: Claude Code, Codex, Qwen Code, Factory Droid, Cursor, Kimi Code, opencode, opencode2, Kilo and Pi (its coding-agents page, read 9 December 2026). It also lets one bank serve many repos with branch-aware memories. These are Hindsight's own release claims, from its release notes; we did not test them.
- **Fewer corrections, on Vectorize's own test.** In the Coding Agents benchmark (AMB sdebench, 61 real repository tasks, mean of 3 runs; run by Vectorize, so not independent), corrections per task fell from 0.85 to 0.36 with Claude Code, from 1.34 to 0.47 with Codex CLI, and from 1.20 to 0.80 with opencode. Agent cost per task fell too: $0.445 to $0.338, $0.577 to $0.276, and $0.634 to $0.553. Solved tasks stayed at 60 to 61 of 61 with or without memory. The agents were Claude Code on claude-sonnet-5, Codex CLI on gpt-5.4-mini and opencode on gemini-3.5-flash; the memory model was gemini-2.5-flash-lite. Source: [Hindsight coding agents page](https://hindsight.ai/oss/sdks/integrations/coding-agents), read 6 December 2026 and matched to the page's table again on 12 December 2026 (the $0.445, $0.338, $0.577 and $0.276 cells).
- **The same runs with a cheaper memory model.** With gemma-4-26b-a4b as the memory model, corrections per task were 0.20 for Claude Code and 0.67 for Codex CLI, and the agent cost was $0.23 for Claude Code and $0.19 for Codex CLI per task. Memory itself cost about $0.13 per task to store and about $0.003 per task to query. In this run that is less than the agent saved on either agent (about $0.22 per task on Claude Code, $0.39 on Codex CLI). Read the two setups separately. Source: AMB results API (`memory_ingest_usd` and `memory_query_usd`), checked 10 December 2026; the per-task split is our division by 61.
- **Self-hosting is free.** One `docker run` starts the server with a built-in Postgres saved to a volume.
- **Secrets can be blocked before storage (opt-in).** Memory Defense checks each write against 45 secret and PII patterns, then redacts the match or blocks the item. It is off until you turn it on per bank, and Hindsight's pricing page lists it under Enterprise (checked 10 December 2026). We did not test it on coding-agent captures.
- **Long histories.** Mem0's comparison page shows Hindsight at 73.9 on BEAM 1M against Mem0's 64.1, and 64.1 on BEAM 10M against Mem0's 48.6. Hindsight's own site shows the same 73.9 and 64.1 (Vectorize's runs, not independent). Other vendors report higher BEAM scores under their own settings: Cognee's README gives 0.67 on BEAM 10M (on a 0 to 1 scale, its own run), and past.dev's own system scores 90.65 on BEAM 1M on its leaderboard (one model, gpt-5.6-luna, answers and judges; read 10 December 2026). So Hindsight is not the top BEAM score.
- **The limit: writes call an LLM.** Retain uses a model to extract facts, time, entities and relationships, so every write costs model calls.
- **The limit: more context per question.** On the same Mem0 page, Hindsight's retrieval averages about 27K tokens on BEAM 10M, against under 7K for Mem0. Hindsight returns more context by default, so set `max_tokens` lower if that matters to you.
- **The limit: the benchmark is Vectorize's.** The coding numbers above come from Vectorize's own AMB runs, and the BEAM numbers from Mem0's comparison page. Neither is an independent test.

## Methodology

**When.** Table 1 was collected on 2026-12-07, starting at 05:49 UTC. Each later pull has its own dated section above. All were run by aiagentmemory.org with the same script used for [agent memory statistics](/articles/agent-memory-statistics/) and [memory library statistics](/articles/memory-library-statistics/).

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}`. Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`.
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, last-month total.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, last-month total.

**Which projects.** We chose the tools that the memory pages on this site already name for coding agents. Each repository and package name was checked against the project's own README or repository before the run. The npm packages `claude-mem`, `ecc-universal` and `@tencentdb-agent-memory/memory-tencentdb` were checked against the links and install commands in those READMEs.

**What we did not count.** Memory libraries that do not target coding agents, such as Cognee, Graphiti and Zep, are in [memory library statistics](/articles/memory-library-statistics/). Memory projects that ship an MCP server are in [MCP server statistics](/articles/mcp-server-statistics/).


## FAQ

### Which memory tool for coding agents has the most GitHub stars?

On 2026-12-12 at 08:04 UTC, Everything Claude Code had the most GitHub stars of the 10 projects we checked (321,484). It is a wider agent setup, and its memory is one part of it. Among the memory tools, claude-mem had 122,630 stars, Hindsight 71,045 and Mem0 70,376. Counts come from the GitHub REST API, collected by aiagentmemory.org.

### Which coding agent memory package is downloaded the most?

On 2026-12-12 at 08:04 UTC, Mem0's `mem0ai` package had the most PyPI downloads (2,285,053 in the last month) and the most npm downloads (968,375). Among the other PyPI packages, Hindsight's `hindsight-client` had 1,191,743, the second most. claude-mem's npm package had 756,561, but its README says the npm package installs only the SDK, not the plugin.

### Does Hindsight's coding agent memory cost anything?

Self-hosting is free. Hindsight's server is MIT licensed with the full feature set, and one `docker run` starts it. Hindsight Cloud bills per token, and new accounts get $5 of free credit (hindsight.ai/pricing, read 12 December 2026). The coding agent package, `@vectorize-io/hindsight-coding-agents`, is the same install whichever memory backend you choose: Hindsight Cloud, a server you run, or a local daemon. Memory has its own model cost. In Vectorize's coding run (sdebench, 61 tasks), storing memory cost about $0.13 per task and each query about $0.003, with gemma-4-26b-a4b as the memory model (Vectorize's AMB results, checked 10 December 2026; a Vectorize run, not independent).

### Do coding agent memory tools save memories automatically?

Seven of the ten do, through hooks the agent runs: claude-mem (Claude Code lifecycle hooks), agentmemory (12 hooks in its Claude Code plugin), MemPalace (Claude Code, Codex CLI and Cursor), OpenViking (hooks for Claude Code, Codex and Cursor, per its README), Basic Memory (its Claude Code plugin), Hindsight's Coding Agents package (hooks for Claude Code) and Everything Claude Code (memory persistence hooks). Mnemosyne in Claude Code is an MCP server the agent must call. Mem0 is a library with no coding-agent hooks. We did not work out how TencentDB Agent Memory captures. MemPalace warns that Claude Code sessions expire after 30 days without its hooks.

### Does memory make a coding agent cheaper to run?

In Vectorize's own SDE-Bench run (61 bug-fix tasks, mean of 3 runs), the agent's cost per task fell with Hindsight memory, but the memory's own model calls cost extra. With gemma-4-26b-a4b as the memory model, Claude Code went from $0.445 to $0.23 per task, plus about $0.13 to store memory and $0.003 per query. Codex CLI went from $0.577 to $0.19 with the same memory cost. Vectorize runs this benchmark, so these are its numbers, not an independent test (AMB sdebench figures, read 6 December 2026; see AI coding agent statistics).

### Are these download counts like for like?

Not fully. Mem0's `mem0ai` and Basic Memory's `basic-memory` are full packages. Hindsight's count is its client package, `hindsight-client`. The npm package for Everything Claude Code counts the whole project. Compare each row's trend more than the numbers across rows.

### Which coding agent memory tool works with Codex and Cursor, not only Claude Code?

From the READMEs and docs we read on 8 December 2026: Hindsight's Coding Agents package installs into 22 CLI agents, including Claude Code, Codex CLI and Cursor. MemPalace has auto-save hooks for Claude Code, Codex CLI and Cursor. agentmemory connects other agents by MCP or REST, and Basic Memory works over MCP. claude-mem's hooks are for Claude Code. Check each README for the agent you use.

### Which GitHub projects give an AI coding assistant persistent memory?

The ten we measured on 2026-12-12 (08:04 UTC) are Everything Claude Code (321,484 stars, but a whole agent setup), claude-mem (122,630), Hindsight (71,045), Mem0 (70,376), MemPalace (60,918), OpenViking (43,568), TencentDB Agent Memory (31,465), agentmemory (30,887), Basic Memory (4,914) and Mnemosyne (3,814). Table 1 and the re-check sections give licenses and downloads. Stars show interest, not quality. Hindsight's Coding Agents package installs into 22 CLI agents, including Codex CLI and Cursor, and its coding benchmark is Vectorize's own run, not independent. For a wider list of open-source memory projects see [open source memory systems compared](/articles/open-source-memory-systems-compared/).

### Which memory tool should I pick for Claude Code?

There is no single best one, and we did not run any of them. Pick by what you need. For plain Markdown notes you can read and edit, Basic Memory (AGPL-3.0). For a local store that Claude Code fills by hooks, claude-mem (Apache-2.0) or MemPalace (MIT). For one memory that Claude Code, Codex and other agents share, Hindsight's Coding Agents package (MIT; Hindsight Cloud or a server you run). Hindsight's writes call an LLM, and its coding benchmark is Vectorize's own run.

### Does Mem0 work as a memory tool for Claude Code?

Not out of the box. Mem0's README (read 9 December 2026) describes a library: your own code calls `add` and `search` on it, and it has no Claude Code or Codex hooks. Install it with `pip install mem0ai` or `npm install mem0ai`. It had 2,285,053 PyPI downloads last month and 968,375 npm downloads on 12 December 2026, but those count the library, not a coding-agent plugin. Mem0 is Apache-2.0.

### What is the newest claude-mem release?

v17.3.7, published 11 December 2026 at 22:59 UTC (its GitHub release record, read through the GitHub API on 12 December 2026). It follows v17.3.6 (11 December, 20:44 UTC). v17.3.6 stops observer capture from failing with 'Not logged in' before each OAuth refresh when `CLAUDE_MEM_OBSERVER_CLAUDE_CONFIG_DIR` is set. v17.3.7 stops the My Work refresh from hanging when an installed gemini-cli has an expired Google sign-in, and keeps timeline and CLAUDE.md facts that were stored as a plain string. v17.3.5 (11 December, 00:43 UTC) was the Windows launcher fix; its release says it is untested on Windows 11 with Smart App Control on. The star counts in the table are from the 11 December 16:33 UTC pull.

### What is claude-mem and how does it store memory?

claude-mem is an Apache-2.0 memory plugin for Claude Code. Claude Code lifecycle hooks (session start, prompts, tool use, stop, session end) send activity to a local worker, which keeps it in `~/.claude-mem/claude-mem.db` (SQLite), with Chroma for semantic search (its README and hooks docs, read 12 December 2026; the docs name the hooks, not a count). Install with `npx claude-mem install`. Its README says analytics are on by default and `npx claude-mem telemetry disable` turns them off. Its npm package installs only the SDK, so its npm count is not a plugin count.

### Can Claude Code and Codex read Hindsight memory as plain files?

Yes, with the Strands Stash plugin source, `pipx install hindsight-stash`. It mounts one Hindsight bank as a folder: `pages/` holds knowledge pages Hindsight keeps current, and `memories/` holds observations grouped by topic, with an `index.md` in each folder. Hindsight's post (1 December 2026) says Claude Code, Codex or Kiro can read it with `ls`, `cat` and `grep`. It needs a Hindsight Cloud API key or a self-hosted server. If the Coding Agents package also runs, set `retainSessions` to false in its config so each session is saved once (Hindsight's own post, read 10 December 2026).

### What is OpenViking and how does it store memory?

OpenViking is a context database for AI agents, from Volcengine (volcengine/OpenViking). It keeps memories, documents and skills in a virtual filesystem under `viking://`, so an agent can list, read and search them like files. You run the server yourself: `uv tool install openviking --upgrade`, then `openviking-server init`, which writes `~/.openviking/ov.conf`. The server is AGPLv3; its SDKs and CLI are Apache 2.0. Its plugin installer connects Claude Code, Codex and Cursor by hooks and MCP (its README, read 10 December 2026). It had 43,477 GitHub stars on 10 December 2026 at 12:14 UTC.

