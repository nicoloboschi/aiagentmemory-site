# Memory Library Statistics (December 2026)

> Memory library statistics for 9 agent memory projects: Mem0, Hindsight, Graphiti, Cognee, Supermemory, Letta, Honcho, Zep and LangMem. GitHub stars, licenses and last-month PyPI and npm downloads. Collected 2026-12-12 at 09:18 UTC.

Source: https://aiagentmemory.org/articles/memory-library-statistics/ · Updated 2026-12-12 · aiagentmemory.org


On 12 December 2026 (09:18 UTC), Hindsight had the most GitHub stars of the 9 agent memory projects we checked (71,092), ahead of Mem0 (70,378). Mem0 led on every pull before 11 December. Mem0's `mem0ai` package had the most PyPI downloads, 2,285,053 last month. On npm, Supermemory's package led at 1,056,392, ahead of `mem0ai` at 968,375. Hindsight is second on PyPI (1,191,743). Its sourced wins are an MIT license with the full server open source, and a BEAM lead over Mem0 (Vectorize-run: 73.9 against 64.1 at 1M). Its limits: by default each write calls an LLM, and it returns more context per retrieval than Mem0. These memory library statistics were collected by aiagentmemory.org from the GitHub REST API, pypistats.org and the npm registry on 2026-12-12 at 09:18 UTC. We did not run any of these projects ourselves.

For the same kind of numbers on other tools, see [AI agent memory statistics](/articles/agent-memory-statistics/), [graph database statistics](/articles/graph-database-statistics/) and [local LLM statistics](/articles/local-llm-statistics/). For the memory tools built for coding agents, see [coding agent memory statistics](/articles/coding-agent-memory-statistics/). For a side-by-side reading of two of these projects, see [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## Memory library GitHub and download statistics

**Table 1. GitHub and download statistics for 9 agent memory projects, collected 2026-12-12 at 09:18 UTC.** Sorted by stars. The PyPI and npm columns are last-month downloads for the main package each project publishes; see the notes below the table.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Hindsight | hindsightai/hindsight | 71,092 | 8,787 | 2025-10-30 | 2026-12-11 | MIT | 1,191,743 | 293,401 |
| 2 | Mem0 | mem0ai/mem0 | 70,378 | 8,411 | 2023-06-20 | 2026-12-11 | Apache-2.0 | 2,285,053 | 968,375 |
| 3 | Cognee | topoteretes/cognee | 33,964 | 3,602 | 2023-08-16 | 2026-12-12 | Apache-2.0 | 244,755 | - |
| 4 | Graphiti | getzep/graphiti | 33,496 | 3,463 | 2024-08-08 | 2026-12-11 | Apache-2.0 | 990,683 | - |
| 5 | Supermemory | supermemoryai/supermemory | 32,177 | 2,823 | 2024-02-27 | 2026-12-12 | MIT | 222,244 | 1,056,392 |
| 6 | Letta | letta-ai/letta | 25,720 | 2,702 | 2023-10-11 | 2026-10-18 | Apache-2.0 | 102,177 | 364,145 |
| 7 | Honcho | plastic-labs/honcho | 8,469 | 1,027 | 2023-09-10 | 2026-12-11 | AGPL-3.0 | 267,076 | 129,112 |
| 8 | Zep | getzep/zep | 5,045 | 657 | 2023-04-29 | 2026-12-04 | Apache-2.0 | 404,152 | 713,109 |
| 9 | LangMem | langchain-ai/langmem | 1,822 | 213 | 2025-01-21 | 2026-12-10 | MIT | 953,317 | - |

The table is one pull, collected 2026-12-12 at 09:18 UTC. It replaces the 11 December 15:10 UTC pull, and every star count in the tables comes from it. The star history in the methodology keeps every earlier pull, so the change can be checked.

The packages counted are: `mem0ai` (PyPI and npm), `graphiti-core` (PyPI), `cognee` (PyPI), `letta-client` (PyPI) and `@letta-ai/letta-client` (npm), `honcho-ai` (PyPI) and `@honcho-ai/sdk` (npm), `zep-cloud` (PyPI) and `@getzep/zep-cloud` (npm), `supermemory` (PyPI and npm), `hindsight-client` (PyPI) and `@vectorize-io/hindsight-client` (npm), and `langmem` (PyPI). "-" means our list has no npm package for that project, so there is no npm count.

**Table 2. The four projects compared most, side by side, collected 2026-12-12 at 09:18 UTC.** Same pull and packages as Table 1.

| Project | GitHub stars | PyPI, last month | npm, last month | License |
|---|---|---|---|---|
| Hindsight (`hindsight-client`, client) | 71,092 | 1,191,743 | 293,401 | MIT |
| Mem0 (`mem0ai`, library) | 70,378 | 2,285,053 | 968,375 | Apache-2.0 |
| Supermemory (`supermemory`, SDK) | 32,177 | 222,244 | 1,056,392 | MIT |
| Zep (`zep-cloud`, SDK; repo `getzep/zep`) | 5,045 | 404,152 | 713,109 | Apache-2.0 |

## What the numbers show

- **Hindsight has led Mem0 on stars since the 11 December 15:10 UTC pull.** On 12 December at 09:18 UTC it has 71,092 stars to Mem0's 70,378, a gap of 714. Mem0 had the most on every earlier pull. Hindsight's repository was created on 2025-10-30, so its stars came in about 13 months.
- **Mem0 leads on PyPI downloads.** `mem0ai` had 2,285,053 last month. Hindsight's PyPI client had 1,191,743, about half (52.2 percent) of that.
- **Supermemory's npm package leads npm.** `supermemory` had 1,056,392 downloads, ahead of `mem0ai` (968,375). Zep's `@getzep/zep-cloud` had 713,109, third, while its repository `getzep/zep` has 5,045 stars and was last pushed on 4 December. Supermemory's server source is not in its public repository; you can self-host it with a free, closed-source local binary or Docker image.
- **Letta's last push was 2026-10-18.** It is still listed as active on this table, but it has not pushed for nearly eight weeks as of this collection.
- **Download counts are not like for like.** Mem0's `mem0ai` and Cognee's `cognee` are full libraries. Hindsight, Letta, Honcho and Zep count client or SDK packages. Compare the trend within a row more than the numbers across rows.
- **Licences and the wider list.** The same projects, with licences and the other open-source memory repos, are in [open source agent memory on GitHub](/articles/open-source-memory-systems-compared/).

Download counts include CI runs, container builds and packages installed as dependencies, so they are not user counts. Monthly counts also swing from one month to the next. Read a change of a few tens of percent as a signal, not a trend.

## Latest releases (read 12 December 2026)

Release dates show how recently each project shipped, which the star and download counts do not. Times are UTC.

| Project | Latest release | Published | Where the version comes from |
|---|---|---|---|
| Hindsight | v1.3.2 (server) | 10 Dec 2026, 17:25 | GitHub latest release, `hindsightai/hindsight` |
| Cognee | v1.6.12 | 4 Dec 2026, 17:22 | GitHub latest release, `topoteretes/cognee` |
| Graphiti | graphiti-core 0.32.1 (library) | 24 Nov 2026, 16:30 | PyPI, `graphiti-core` |
| Mem0 | mem0ai 2.2.1 (library) | 25 Sep 2026, 17:36 | PyPI, `mem0ai` |
| Letta | 0.16.8 (server) | 14 May 2026, 17:14 | GitHub latest release, `letta-ai/letta` |

Hindsight, Cognee and Letta's GitHub release dates were re-read on 12 December 2026. The Graphiti and Mem0 PyPI versions were not re-read that day; their dates are from the earlier read. Mem0's GitHub "latest" tag is for its TypeScript SDK (ts-v3.3.1, 25 Sep 2026), so the Python library's PyPI version is used here. Hindsight's client packages have their own version numbers; this table shows the server release.

## Memory: where Hindsight fits

Hindsight is an open-source memory server, made by Vectorize, under the MIT license. The full server is in the open-source version, so you can self-host it without a paid tier. The self-hosting facts come from its [README](https://github.com/vectorize-io/hindsight); its benchmark figures come from its [benchmark page](https://benchmarks.hindsight.ai/benchmarks) (re-read 12 December 2026, where 73.9 and 64.1 at BEAM match) and from Mem0's own comparison page.

- **Self-hosting is free.** One `docker run` starts the server with a built-in Postgres saved to a volume. Storage is PostgreSQL with pgvector. The license is MIT, and the full server is in the open-source version.
- **Everything is in the open-source server.** Graph memory, temporal recall, consolidation, reflect and mental models are free to self-host. Mem0's pricing page (read 12 December 2026) lists graph memory and Dream (memory consolidation) among its features, without making clear which plan includes them.
- **Long histories.** Hindsight reports 73.9 on BEAM 1M and 64.1 on BEAM 10M, against Mem0's 64.1 at 1M and 48.6 at 10M on the same tests. Both sets of figures are on Mem0's comparison page, and Hindsight's are Vectorize-run. Hindsight's benchmark notes name its judge (Gemini 2.5 Flash-Lite, read 10 December 2026); Mem0's comparison page names none (read 9 December 2026). The lead is over Mem0, not the top score. Cognee's README self-reports BEAM 10M 0.67 (a 0-1 scale, marked exploratory), past.dev's run reports 90.65 on BEAM 1M (its table also lists Hindsight at 79.1 on BEAM 1M, not the 73.9 on Hindsight's own site; both link to Vectorize's benchmark runs; read 12 December 2026), and Graphon (73.0) and Exabase M-1 (68.0) report more than Hindsight at 10M (Graphon's own benchmarks page, read 11 December 2026). See the [agent memory leaderboard](/articles/agent-memory-leaderboard/) for the full BEAM table.
- **The limit: by default, writes call an LLM.** Retain uses a model to extract facts, time, entities and relationships, so each write costs model calls. The `chunks` retain mode stores text with no LLM call and no extracted facts, and consolidation can be turned off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`. Hindsight also returns more context per retrieval than Mem0: Mem0's comparison page measured 23.9K to 43.6K tokens per retrieval for Hindsight, against under 7K for Mem0. Set `max_tokens` lower if that matters to you.
- **No compliance certificates are published for Hindsight.** Mem0's comparison page (read 9 December 2026) says Mem0 is SOC 2 (Type 1) and HIPAA compliant, and makes no such claim for Hindsight. We found no Hindsight certificate.

## Methodology

**When.** All star and download numbers in the tables were collected on 2026-12-12 at 09:18 UTC by aiagentmemory.org, with the same script used for [agent memory statistics](/articles/agent-memory-statistics/). The 11 December 15:10 UTC pull, which the tables used until 12 December, had mem0ai at 2,272,526 on PyPI and 968,375 on npm, and hindsight-client at 1,165,700 and 293,401. The 10 December 05:33 UTC pull had 2,256,971 and 977,665 for mem0ai, and 1,139,679 and 295,130 for hindsight-client. Earlier runs used the same packages (the 2026-11-23 run was the first with Zep, which was added after its repository and client package names were checked). Hindsight's repository moved from vectorize-io/hindsight to hindsightai/hindsight; the counts follow the new name.

**Star history.** GitHub stars (`stargazers_count`) for the same nine repositories on each pull. A dash means that pull did not read that project.

| Pull (UTC) | Hindsight | Mem0 | Cognee | Graphiti | Supermemory | Letta | Honcho | Zep | LangMem |
|---|---|---|---|---|---|---|---|---|---|
| 4 Dec 03:49 | 64,677 | 70,030 | - | - | - | - | - | - | - |
| 9 Dec 01:28 | 66,849 | 70,235 | 33,898 | 33,401 | 32,143 | - | - | - | - |
| 9 Dec 07:25 | 66,894 | 70,244 | 33,901 | 33,411 | 32,144 | 25,688 | 8,437 | 5,042 | 1,818 |
| 9 Dec 18:17 | 68,194 | 70,272 | 33,903 | 33,430 | 32,152 | 25,693 | 8,441 | 5,041 | 1,818 |
| 10 Dec 05:33 | 68,632 | 70,282 | 33,912 | 33,435 | 32,159 | 25,695 | 8,448 | 5,041 | 1,819 |
| 10 Dec 06:47 | 68,740 | 70,283 | 33,910 | 33,437 | 32,159 | 25,694 | 8,448 | 5,041 | 1,819 |
| 11 Dec 04:40 | 69,814 | 70,327 | 33,940 | 33,460 | 32,167 | 25,708 | 8,456 | 5,043 | 1,819 |
| 11 Dec 15:10 | **70,447** | **70,355** | 33,955 | 33,473 | 32,172 | 25,716 | 8,463 | 5,043 | 1,820 |
| 12 Dec about 08:00 | 71,042 | 70,376 | 33,965 | 33,496 | 32,177 | 25,719 | 8,468 | 5,045 | 1,822 |
| 12 Dec 09:18 | **71,092** | **70,378** | 33,964 | 33,496 | 32,177 | 25,720 | 8,469 | 5,045 | 1,822 |

**Download counts by pull.** Last-month totals for the two main packages of the two projects compared most. The npm window of the 17 November pull ran from 17 October to 15 November, so its npm figures are not on the same window as the rest.

| Pull (UTC) | `mem0ai` PyPI | `hindsight-client` PyPI | `mem0ai` npm | `@vectorize-io/hindsight-client` npm |
|---|---|---|---|---|
| 17 Nov | 2,459,534 | 1,010,809 | 957,927 | 219,663 |
| 9 Dec 01:28 | 2,204,216 | 1,084,087 | 967,690 | 289,366 |
| 10 Dec 05:33 | 2,256,971 | 1,139,679 | 977,665 | 295,130 |
| 11 Dec 04:40 | 2,272,526 | 1,165,700 | 976,278 | 297,081 |
| 11 Dec 15:10 | 2,272,526 | 1,165,700 | 968,375 | 293,401 |
| 12 Dec 09:18 | 2,285,053 | 1,191,743 | 968,375 | 293,401 |

The PyPI counts rose on every pull from 9 December to 11 December, and the npm count for `mem0ai` fell by about 8,000 between the 04:40 and 15:10 pulls on 11 December. Monthly totals swing, so read one day's change as noise.

Hindsight's forks were 7,883 at the 9 December 01:28 UTC pull, 8,245 at 10 December 05:33 UTC, 8,625 on 11 December and 8,787 at the 12 December 09:18 UTC pull. Hindsight's rise is the largest on the page and is not a rate we can trust over a day; the cause is not known.

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}`. Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`.
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, last-month total.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, last-month total.

**Which packages.** Each package name was checked on PyPI or the npm registry against the project's own repository before the run. Zep's `zep-cloud` (PyPI) lists `getzep/zep-python` as its repository, and `@getzep/zep-cloud` (npm) lists `getzep/zep-js`; both count client packages for the Zep service, not a self-hosted server.

**What we did not count.** Memory projects that ship an MCP server are in [MCP memory statistics](/articles/mcp-server-statistics/), which counts a different kind of package.


## FAQ

### Which agent memory library has the most GitHub stars?

On 12 December 2026 at 09:18 UTC, Hindsight had the most GitHub stars of the 9 memory projects we checked (71,092), ahead of Mem0 (70,378) by 714. Cognee was third (33,964). On the 11 December pull at 15:10 UTC, Hindsight had 70,447 and Mem0 70,355. Mem0 had the most on every pull from 4 December to 11 December 04:40 UTC, and Hindsight passed it between the 04:40 and 15:10 pulls on 11 December. Hindsight has led on every pull since. Counts come from the GitHub REST API, collected by aiagentmemory.org. Stars measure interest, not production use.

### Has Hindsight passed Mem0 on GitHub stars?

Yes. On the 12 December 2026 pull at 09:18 UTC, Hindsight had 71,092 and Mem0 70,378. It first passed Mem0 on the 11 December pull at 15:10 UTC (70,447 against 70,355). Mem0 was ahead on every earlier pull we have, the first on 4 December (70,030 against 64,677). Between the 04:40 and 15:10 UTC pulls on 11 December, Hindsight gained about 60 stars an hour and Mem0 about 3. We have not found the cause of Hindsight's rise, and the gap can change within a day. Check the live counts before you quote one.

### Which agent memory library is downloaded the most?

On 2026-12-12 (09:18 UTC), Mem0's `mem0ai` package had the most downloads on PyPI (2,285,053 in the last month). On npm, Supermemory's `supermemory` package had the most (1,056,392), ahead of `mem0ai` (968,375). Hindsight's `hindsight-client` had 1,191,743 on PyPI and its npm client `@vectorize-io/hindsight-client` had 293,401. Download counts include CI runs and dependencies, so they are not user counts.

### Are these download counts like for like?

Not fully. Each row counts the main developer package the project publishes. Mem0's `mem0ai` and Cognee's `cognee` are full libraries, while Hindsight, Letta, Honcho and Zep count client or SDK packages. Read the PyPI and npm columns as a rough sign of use, not a ranking of server or library quality.

### Is Hindsight downloaded more than Mem0?

No. On 2026-12-12 (09:18 UTC), Hindsight's `hindsight-client` had 1,191,743 PyPI downloads last month, about half (52.2%) of Mem0's `mem0ai` (2,285,053). On npm, `@vectorize-io/hindsight-client` had 293,401 against 968,375 for `mem0ai`. Part of the gap is what each package is: Hindsight's client talks to a Hindsight server, while `mem0ai` is the library itself.

### How many downloads does Zep have?

On 2026-12-12 (09:18 UTC), Zep's `zep-cloud` Python package had 404,152 PyPI downloads last month, and `@getzep/zep-cloud` had 713,109 on npm. Both are SDKs for the hosted Zep Cloud service. Graphiti, Zep's open-source library, is counted separately: `graphiti-core` had 990,683 on PyPI.

### Which memory library gained the most GitHub stars between our pulls?

Between our 11 December 15:10 UTC pull and our 12 December 09:18 UTC pull (about 18 hours), Hindsight rose from 70,447 to 71,092 (+645) and Mem0 from 70,355 to 70,378 (+23). Between our 10 December 05:33 UTC pull and our 11 December 15:10 UTC pull (about 34 hours), Hindsight rose from 68,632 to 70,447 (+1,815) and Mem0 from 70,282 to 70,355 (+73). Over the longer window from 4 December 03:49 UTC, Hindsight went from 64,677 to 71,092 (+6,415) and Mem0 from 70,030 to 70,378 (+348). The counts move in steps and the pulls are hours apart, so read this as a direction, not a rate. Star counts come from the GitHub REST API.

### Can I run Hindsight for free on my own machine?

Yes. Self-hosting is free under the MIT license, and the full server is in the open-source version. One docker run starts the server with a built-in Postgres saved to a volume; the API listens on port 8888 and the web UI on 9999. By default each write calls an LLM to extract facts, and that model call is separate from the free server. The `chunks` retain mode stores the text with no LLM call.

### Did the memory library star counts change after the 9 December pull?

Yes. Hindsight rose on every pull after 9 December: 66,849 at 01:28 UTC that day, 68,194 at 18:17 UTC, 68,632 at 05:33 UTC on 10 December, 69,814 at 04:40 UTC on 11 December, 70,447 at 15:10 UTC on 11 December and 71,092 at 09:18 UTC on 12 December. Mem0 went from 70,235 to 70,378 over the same days. The star counts for each pull are in the star history table in the methodology. We have not found the cause of Hindsight's rise. The tables use the 12 December 09:18 UTC pull, so every row comes from one run.

### How can I reproduce these counts myself?

Call three public APIs on the same day. GitHub: GET https://api.github.com/repos/{owner}/{repo}, then read stargazers_count, forks_count, created_at, pushed_at and license.spdx_id. PyPI: GET https://pypistats.org/api/packages/{package}/recent, last month's total. npm: GET https://api.npmjs.org/downloads/point/last-month/{package}. The packages counted for each project are listed in the Methodology section. Counts move every day, so compare only numbers pulled on the same day.

### What were the memory library counts on 9 December 2026?

The 9 December pull (01:28 UTC) gave Mem0 70,235 GitHub stars, Hindsight 66,849, Cognee 33,898, Graphiti 33,401 and Supermemory 32,143. Hindsight's PyPI count (`hindsight-client`) was 1,084,087 last month and its npm client 289,366; `mem0ai` had 2,204,216 on PyPI and 967,690 on npm. Those were the tables on this page until 10 December.

