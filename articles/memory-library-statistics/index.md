# Memory Library Statistics (December 2026)

> Memory library statistics for 9 agent memory projects: Mem0, Hindsight, Graphiti, Cognee, Supermemory, Letta, Honcho, Zep and LangMem. GitHub stars, licenses and last-month PyPI and npm downloads. Collected 2026-12-10.

Source: https://aiagentmemory.org/articles/memory-library-statistics/ · Updated 2026-12-11 · aiagentmemory.org


On 2026-12-10, Mem0 had the most GitHub stars of the 9 agent memory projects we checked (70,282). Hindsight was second (68,632). Mem0's `mem0ai` package had the most PyPI downloads, 2,256,971 last month. On npm, Supermemory's package led at 1,025,028, ahead of `mem0ai` at 977,665. Hindsight is second on stars and PyPI. Its sourced wins are an MIT license with the full server open source, and a BEAM lead over Mem0 (Vectorize-run: 73.9 against 64.1 at 1M). Its limits: by default each write calls an LLM, and it returns more context per retrieval than Mem0. These memory library statistics were collected by aiagentmemory.org from the GitHub REST API, pypistats.org and the npm registry on 2026-12-10 at 05:33 UTC. We did not run any of these projects ourselves.

For the same kind of numbers on other tools, see [AI agent memory statistics](/articles/agent-memory-statistics/), [graph database statistics](/articles/graph-database-statistics/) and [local LLM statistics](/articles/local-llm-statistics/). For the memory tools built for coding agents, see [coding agent memory statistics](/articles/coding-agent-memory-statistics/). For a side-by-side reading of two of these projects, see [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## Memory library GitHub and download statistics

**Table 1. GitHub and download statistics for 9 agent memory projects, collected 2026-12-10.** Sorted by stars. The PyPI and npm columns are last-month downloads for the main package each project publishes; see the notes below the table.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Mem0 | mem0ai/mem0 | 70,282 | 8,398 | 2023-06-20 | 2026-12-09 | Apache-2.0 | 2,256,971 | 977,665 |
| 2 | Hindsight | hindsightai/hindsight | 68,632 | 8,245 | 2025-10-30 | 2026-12-10 | MIT | 1,139,679 | 295,130 |
| 3 | Cognee | topoteretes/cognee | 33,912 | 3,616 | 2023-08-16 | 2026-12-10 | Apache-2.0 | 253,814 | - |
| 4 | Graphiti | getzep/graphiti | 33,435 | 3,456 | 2024-08-08 | 2026-12-09 | Apache-2.0 | 977,372 | - |
| 5 | Supermemory | supermemoryai/supermemory | 32,159 | 2,818 | 2024-02-27 | 2026-12-10 | MIT | 219,340 | 1,025,028 |
| 6 | Letta | letta-ai/letta | 25,695 | 2,704 | 2023-10-11 | 2026-10-18 | Apache-2.0 | 103,543 | 372,787 |
| 7 | Honcho | plastic-labs/honcho | 8,448 | 1,027 | 2023-09-10 | 2026-12-09 | AGPL-3.0 | 267,219 | 127,603 |
| 8 | Zep | getzep/zep | 5,041 | 657 | 2023-04-29 | 2026-12-04 | Apache-2.0 | 393,451 | 727,710 |
| 9 | LangMem | langchain-ai/langmem | 1,819 | 213 | 2025-01-21 | 2026-12-08 | MIT | 944,055 | - |

The table is one pull, collected 2026-12-10 at 05:33 UTC. It replaces the 9 December pull at 01:28 UTC, and every star count on this page comes from it. The earlier pulls stay in the methodology section below, so the change can be checked.

The packages counted are: `mem0ai` (PyPI and npm), `graphiti-core` (PyPI), `cognee` (PyPI), `letta-client` (PyPI) and `@letta-ai/letta-client` (npm), `honcho-ai` (PyPI) and `@honcho-ai/sdk` (npm), `zep-cloud` (PyPI) and `@getzep/zep-cloud` (npm), `supermemory` (PyPI and npm), `hindsight-client` (PyPI) and `@vectorize-io/hindsight-client` (npm), and `langmem` (PyPI). "-" means our list has no npm package for that project, so there is no npm count.

**Table 2. The four projects compared most, side by side, collected 2026-12-10.** Same pull and packages as Table 1.

| Project | GitHub stars | PyPI, last month | npm, last month | License |
|---|---|---|---|---|
| Mem0 (`mem0ai`, library) | 70,282 | 2,256,971 | 977,665 | Apache-2.0 |
| Hindsight (`hindsight-client`, client) | 68,632 | 1,139,679 | 295,130 | MIT |
| Supermemory (`supermemory`, SDK) | 32,159 | 219,340 | 1,025,028 | MIT |
| Zep (`zep-cloud`, SDK; repo `getzep/zep`) | 5,041 | 393,451 | 727,710 | Apache-2.0 |

## What the numbers show

- **Mem0 leads on stars and on PyPI downloads.** It has the most stars (70,282) and the most PyPI downloads (2,256,971) of the 9 projects. On npm, Supermemory's package is first (1,025,028), with Mem0's close behind (977,665).
- **Hindsight is second on stars and on PyPI downloads.** Its repository was created on 2025-10-30, so 68,632 stars came in about 13 months. Its PyPI client had 1,139,679 downloads last month, about half (50.5 percent) of Mem0's count.
- **Supermemory's and Zep's npm counts are high.** Supermemory's `supermemory` npm package had 1,025,028 downloads, the most on npm. Zep's `@getzep/zep-cloud` had 727,710, third, while its repository `getzep/zep` has 5,041 stars and was last pushed on 4 December. Supermemory's server source is not in its public repository; you can self-host it with a free, closed-source local binary or Docker image.
- **Hindsight gained the most stars between pulls.** Between our 4 December and 10 December pulls, Hindsight went from 64,677 to 68,632 stars (+3,955) and Mem0 went from 70,030 to 70,282 (+252). Those are the only two projects in our 4 December pull, and the counts moved in steps, so read this as a direction, not a rate.
- **Letta's last push was 2026-10-18.** It is still listed as active on this table, but it has not pushed for about eight weeks as of this collection.
- **Download counts are not like for like.** Mem0's `mem0ai` and Cognee's `cognee` are full libraries. Hindsight, Letta, Honcho and Zep count client or SDK packages. Compare the trend within a row more than the numbers across rows.
- **Licences and the wider list.** The same projects, with licences and the other open-source memory repos, are in [open source agent memory on GitHub](/articles/open-source-memory-systems-compared/).

Download counts include CI runs, container builds and packages installed as dependencies, so they are not user counts. Monthly counts also swing from one month to the next. Read a change of a few tens of percent as a signal, not a trend.

## Memory: where Hindsight fits

Hindsight is an open-source memory server, made by Vectorize, under the MIT license. The full server is in the open-source version, so you can self-host it without a paid tier. The self-hosting facts come from its [README](https://github.com/vectorize-io/hindsight); its benchmark figures come from its [benchmark page](https://benchmarks.hindsight.ai/benchmarks) and from Mem0's own comparison page.

- **Self-hosting is free.** One `docker run` starts the server with a built-in Postgres saved to a volume. Storage is PostgreSQL with pgvector. The license is MIT, and the full server is in the open-source version.
- **Everything is in the open-source server.** Graph memory, temporal recall, consolidation, reflect and mental models are free to self-host. Mem0's pricing page (read 10 December 2026) lists graph memory and Dream (memory consolidation) among its features, and its plan cards show only Free and Custom.
- **Long histories.** Hindsight reports 73.9 on BEAM 1M and 64.1 on BEAM 10M, against Mem0's 64.1 and 48.6 on the same tests. Both sets of figures are on Mem0's comparison page, and Hindsight's are Vectorize-run. Hindsight's benchmark notes name its judge (Gemini 2.5 Flash-Lite, read 10 December 2026); Mem0's comparison page names none (read 9 December 2026). The lead is over Mem0, not the top score. Cognee's README self-reports BEAM 10M 0.67 (a 0-1 scale, marked exploratory), past.dev's run reports 90.65 on BEAM 1M, and Graphon (73.0) and Exabase M-1 (68.0) report more than Hindsight at 10M (checked 8 December 2026). See the [agent memory leaderboard](/articles/agent-memory-leaderboard/) for the full BEAM table.
- **The limit: by default, writes call an LLM.** Retain uses a model to extract facts, time, entities and relationships, so each write costs model calls. The `chunks` retain mode stores text with no LLM call and no extracted facts, and consolidation can be turned off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`. Hindsight also returns more context per retrieval than Mem0: Mem0's comparison page measured 23.9K to 43.6K tokens per retrieval for Hindsight, against under 7K for Mem0. Set `max_tokens` lower if that matters to you.
- **No compliance certificates are published for Hindsight.** Mem0's comparison page (read 9 December 2026) says Mem0 is SOC 2 (Type 1) and HIPAA compliant, and makes no such claim for Hindsight. We found no Hindsight certificate.

## Methodology

**When.** All star and download numbers in the tables were collected on 2026-12-10 at 05:33 UTC by aiagentmemory.org, with the same script used for [agent memory statistics](/articles/agent-memory-statistics/). Earlier pulls: 2026-12-09 (01:28 UTC, the tables until 10 December), 2026-12-07 (22:26 UTC, which replaced 10:28 UTC), 2026-12-06 (19:31 UTC) and 2026-12-04 (03:49 UTC), which had Mem0 at 70,030 stars and Hindsight at 64,677. Earlier runs used the same packages (the 2026-11-23 run was the first with Zep, which was added after its repository and client package names were checked). Hindsight's repository moved from vectorize-io/hindsight to hindsightai/hindsight; the counts follow the new name.

**Re-check, 9 December 07:25 UTC.** The same GitHub API was read again to see how much the counts had moved. Mem0 70,244 stars (+9), Hindsight 66,894 (+45), Cognee 33,901 (+3), Graphiti 33,411 (+10), Supermemory 32,144 (+1), Letta 25,688 (+2), Honcho 8,437 (+2), Zep 5,042 (no change), LangMem 1,818 (no change). Fork counts and last-push dates were not re-read. At that time the tables were not changed; they kept the 01:28 UTC pull.

**Second re-check, 9 December 18:17 UTC.** Stars from the same API: Mem0 70,272 (+28 since 07:25), Hindsight 68,194 (+1,300), Cognee 33,903 (+2), Graphiti 33,430 (+19), Supermemory 32,152 (+8), Letta 25,693 (+5), Honcho 8,441 (+4), Zep 5,041 (-1), LangMem 1,818 (no change). Hindsight's forks were 8,204 (7,883 at 01:28 UTC). Hindsight's rise is the largest on the page and is not a rate we can trust over a day; the cause is not known.

**Re-check, 10 December 06:47 UTC.** The same GitHub, PyPI and npm reads, one hour after the table's 05:33 UTC pull. Stars: Mem0 70,283, Hindsight 68,740, Cognee 33,910, Graphiti 33,437, Supermemory 32,159, Letta 25,694, Honcho 8,448, Zep 5,041, LangMem 1,819. All nine PyPI and npm totals matched the table exactly. The table keeps the 05:33 UTC pull, so every row comes from one run.

**Re-check, 11 December 04:40 UTC.** The same GitHub, PyPI and npm reads. Stars: Mem0 70,327, Hindsight 69,814, Cognee 33,940, Graphiti 33,460, Supermemory 32,167, Letta 25,708, Honcho 8,456, Zep 5,043, LangMem 1,819. Hindsight gained 1,074 stars in the 22 hours since the 10 December 06:47 UTC read. Its `hindsight-client` had 1,165,700 PyPI downloads and `@vectorize-io/hindsight-client` 297,081 npm downloads last month; `mem0ai` had 2,272,526 on PyPI and 976,278 on npm. The table still keeps the 10 December pull.

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}`. Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`.
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, last-month total.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, last-month total.

**Which packages.** Each package name was checked on PyPI or the npm registry against the project's own repository before the run. Zep's `zep-cloud` (PyPI) lists `getzep/zep-python` as its repository, and `@getzep/zep-cloud` (npm) lists `getzep/zep-js`; both count client packages for the Zep service, not a self-hosted server.

**What we did not count.** Memory projects that ship an MCP server are in [MCP memory statistics](/articles/mcp-server-statistics/), which counts a different kind of package.


## FAQ

### Which agent memory library has the most GitHub stars?

On 2026-12-10, Mem0 had the most GitHub stars of the 9 memory projects we checked (70,282), followed by Hindsight (68,632) and Cognee (33,912). Counts come from the GitHub REST API, collected by aiagentmemory.org at 05:33 UTC. Stars measure interest, not production use.

### Which agent memory library is downloaded the most?

On 2026-12-10, Mem0's `mem0ai` package had the most downloads on PyPI (2,256,971 in the last month). On npm, Supermemory's `supermemory` package had the most (1,025,028), just ahead of `mem0ai` (977,665). Hindsight's `hindsight-client` had 1,139,679 on PyPI and its npm client `@vectorize-io/hindsight-client` had 295,130. Download counts include CI runs and dependencies, so they are not user counts.

### Are these download counts like for like?

Not fully. Each row counts the main developer package the project publishes. Mem0's `mem0ai` and Cognee's `cognee` are full libraries, while Hindsight, Letta, Honcho and Zep count client or SDK packages. Read the PyPI and npm columns as a rough sign of use, not a ranking of server or library quality.

### Is Hindsight downloaded more than Mem0?

No. On 2026-12-10, Hindsight's `hindsight-client` had 1,139,679 PyPI downloads last month, about half (50.5%) of Mem0's `mem0ai` (2,256,971). On npm, `@vectorize-io/hindsight-client` had 295,130 against 977,665 for `mem0ai`. Part of the gap is what each package is: Hindsight's client talks to a Hindsight server, while `mem0ai` is the library itself.

### How many downloads does Zep have?

On 2026-12-10, Zep's `zep-cloud` Python package had 393,451 PyPI downloads last month, and `@getzep/zep-cloud` had 727,710 on npm. Both are SDKs for the hosted Zep Cloud service. Graphiti, Zep's open-source library, is counted separately: `graphiti-core` had 977,372 on PyPI.

### Which memory library gained the most GitHub stars between our pulls?

Between our pulls on 4 December (03:49 UTC) and 10 December (05:33 UTC), Hindsight's count rose from 64,677 to 68,632 and Mem0's from 70,030 to 70,282. The 4 December pull had only these two projects, and the counts moved in steps in between (see the methodology), so read this as a direction, not a rate. Our 8 December pull (15:11 UTC) showed 65,469 for Hindsight, below the counts our other pages recorded that day, so this page does not use it for a rate. Star counts come from the GitHub REST API.

### Can I run Hindsight for free on my own machine?

Yes. Self-hosting is free under the MIT license, and the full server is in the open-source version. One docker run starts the server with a built-in Postgres saved to a volume; the API listens on port 8888 and the web UI on 9999. By default each write calls an LLM to extract facts, and that model call is separate from the free server. The `chunks` retain mode stores the text with no LLM call.

### Did the memory library star counts change after the 9 December pull?

Yes, and Hindsight kept rising. The GitHub API showed 66,894 stars for Hindsight at 07:25 UTC on 9 December, 68,194 at 18:17 UTC the same day, and 68,632 at 05:33 UTC on 10 December: about 440 more in 11 hours. Hindsight had already gained 1,380 between the 8 December 15:11 UTC and 9 December 01:28 UTC pulls. Its forks rose from 7,883 to 8,245 over the same days. Mem0 went from 70,235 to 70,282 stars. We have not found the cause. The tables use the 05:33 UTC pull of 10 December, so every row comes from one run.

### How can I reproduce these counts myself?

Call three public APIs on the same day. GitHub: GET https://api.github.com/repos/{owner}/{repo}, then read stargazers_count, forks_count, created_at, pushed_at and license.spdx_id. PyPI: GET https://pypistats.org/api/packages/{package}/recent, last month's total. npm: GET https://api.npmjs.org/downloads/point/last-month/{package}. The packages counted for each project are listed in the Methodology section. Counts move every day, so compare only numbers pulled on the same day.

### What were the memory library counts on 9 December 2026?

The 9 December pull (01:28 UTC) gave Mem0 70,235 GitHub stars, Hindsight 66,849, Cognee 33,898, Graphiti 33,401 and Supermemory 32,143. Hindsight's PyPI count (`hindsight-client`) was 1,084,087 last month and its npm client 289,366; `mem0ai` had 2,204,216 on PyPI and 967,690 on npm. Those were the tables on this page until 10 December. Between that pull and the 10 December pull, Hindsight's stars rose by 1,783 and Mem0's by 47.

