# MCP Server Statistics (December 2026)

> GitHub stars, forks and monthly npm and PyPI downloads for 9 MCP servers and SDKs, plus 4 memory projects that ship an MCP server (mem0, Hindsight, Graphiti, Basic Memory). Collected 2026-12-01.

Source: https://aiagentmemory.org/articles/mcp-server-statistics/ · Updated 2026-12-01 · aiagentmemory.org


On 2026-12-01, the MCP reference servers repository had the most GitHub stars of the 9 servers and SDKs we checked: 92,403. The MCP TypeScript SDK had the most npm downloads of that group: 371,591,728 in the last month. The MCP Python SDK had the most PyPI downloads: 342,898,453. The SDK numbers are high because many other tools depend on them, so they count installs, not people running a server.

We also checked 4 memory projects that ship an MCP server. They are in a second table, because a memory library and an MCP server are different kinds of project, and their download counts measure different things.

These numbers were pulled by aiagentmemory.org on 2026-12-01 from the GitHub, PyPI and npm APIs. The tables are the script's output, pasted without edits. The exact calls are in the [Methodology](#methodology) section. For how these servers store memory, read [AI memory MCP servers](/articles/ai-memory-mcp-server/).

## What is an MCP server?

An MCP server is a small program that gives an AI agent new tools, such as a browser, a database or a notes store. MCP stands for Model Context Protocol. The agent connects to the server and decides when to call its tools. A memory MCP server gives the agent tools to save and search facts between sessions.

## MCP servers and SDKs: GitHub and package statistics

Collected 2026-12-01 04:26 UTC. Sorted by stars. "Last push" is the last commit date on the default branch. The SDK rows are libraries that servers are built with, not servers.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | MCP reference servers repo (npm: server-memory only) | modelcontextprotocol/servers | 92,403 | 12,010 | 2024-11-19 | 2026-11-30 | NOASSERTION | - | 1,257,392 |
| 2 | Context7 | upstash/context7 | 65,713 | 3,289 | 2025-03-26 | 2026-12-01 | MIT | - | 4,726,286 |
| 3 | Chrome DevTools MCP | ChromeDevTools/chrome-devtools-mcp | 59,994 | 4,839 | 2025-09-11 | 2026-11-30 | Apache-2.0 | - | 9,773,501 |
| 4 | Playwright MCP | microsoft/playwright-mcp | 40,365 | 3,517 | 2025-03-21 | 2026-11-30 | Apache-2.0 | - | 43,168,490 |
| 5 | GitHub MCP Server | github/github-mcp-server | 34,880 | 5,459 | 2025-03-04 | 2026-11-30 | MIT | - | - |
| 6 | MCP Python SDK (SDK) | modelcontextprotocol/python-sdk | 25,021 | 4,190 | 2024-09-24 | 2026-11-17 | MIT | 342,898,453 | - |
| 7 | MCP TypeScript SDK (SDK) | modelcontextprotocol/typescript-sdk | 13,853 | 2,457 | 2024-09-24 | 2026-11-30 | NOASSERTION | - | 371,591,728 |
| 8 | Notion MCP | makenotion/notion-mcp-server | 4,735 | 655 | 2025-03-10 | 2026-10-29 | MIT | - | 1,189,749 |
| 9 | Supabase MCP | supabase/mcp | 3,031 | 447 | 2024-12-20 | 2026-11-30 | Apache-2.0 | - | 949,097 |

"NOASSERTION" means GitHub did not detect a license. The reference servers repository holds many packages, each with its own license, so check the package you install. Its npm number is the `server-memory` package only, not the whole repository.

## Memory projects that ship an MCP server: GitHub and package statistics

Collected 2026-12-01 04:26 UTC, same method. Each package column says which package its count is for. Every project is counted with its client library, the package an app installs to use it: mem0 (`mem0ai`), Hindsight (`hindsight-client` on PyPI, `@vectorize-io/hindsight-client` on npm), Graphiti (`graphiti-core`) and Basic Memory (`basic-memory`). mem0, Graphiti and Hindsight are memory libraries: their counts include every use of the library, not only its MCP server.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | mem0 (`mem0ai`) | mem0ai/mem0 | 69,798 | 8,318 | 2023-06-20 | 2026-11-27 | Apache-2.0 | 2,255,805 | 973,708 |
| 2 | Hindsight (`hindsight-client`, `@vectorize-io/hindsight-client`) | vectorize-io/hindsight | 64,314 | 7,431 | 2025-10-30 | 2026-11-30 | MIT | 1,001,432 | 283,537 |
| 3 | Graphiti (`graphiti-core`) | getzep/graphiti | 33,207 | 3,429 | 2024-08-08 | 2026-12-01 | Apache-2.0 | 902,513 | - |
| 4 | Basic Memory (`basic-memory`) | basicmachines-co/basic-memory | 4,789 | 388 | 2024-12-02 | 2026-12-01 | AGPL-3.0 | 50,608 | - |

## What the numbers show

- **Stars:** the official reference servers repository leads the server table, then Context7 and Chrome DevTools MCP. Among the memory projects, mem0 had the most stars on the 1 December pull (69,798), then Hindsight (64,314). On the 11 December 15:10 UTC pull, Hindsight had 70,447 and mem0 70,355, so the order has flipped; the table above is still the 1 December pull. Stars show interest, not quality.
- **Memory packages:** mem0 has the most downloads of the memory projects: 2,514,292 on PyPI and 1,074,430 on npm. Hindsight is second on PyPI with 1,060,474 and has 263,052 on npm. Graphiti has 911,364 on PyPI. Basic Memory has 63,384 on PyPI.
- **Browser and dev tools:** Playwright MCP had 44,347,699 npm downloads, the most of any server package in the first table apart from the SDKs.
- **Quiet repositories:** Notion MCP's last commit is 2026-10-29, the oldest in the first table.

## Where Hindsight fits

Hindsight (https://github.com/vectorize-io/hindsight) is a memory project with an MCP server. Its MCP tools are `retain`, `recall` and `reflect`. The Claude Agent SDK integration gives them to the agent as in-process tools (page read 2026-11-15). The Grok Bot integration connects to a hosted MCP endpoint with OAuth (page read 2026-10-24). The server is MIT-licensed and can be self-hosted. For Grok Bot, a self-hosted Hindsight needs a public HTTPS MCP endpoint with OAuth 2.1.

Limits to know:

- Hindsight's lead over Mem0 on long histories is from vendor-run tests. On the BEAM 10M test it scores 64.1 against 48.6 for Mem0. Both figures are from Mem0's comparison page, so they are not independent.
- In [grok bot memory](/articles/grok-bot-memory/) setups, the OAuth grant reaches every bank in the organization, so check who has access before you connect it.
- The download counts above measure installs of each package. They do not show how many Hindsight or MCP servers run in production.

## Frequently asked questions

**What are the best MCP servers?** No single ranking exists. The list here is chosen by hand, so treat it as a starting point. On 2026-12-01 the reference servers repository had 92,403 stars, Context7 had 65,713 and Chrome DevTools MCP had 59,994.

**Which MCP memory server is the most popular?** Among the memory projects, mem0 had 2,514,292 PyPI and 1,074,430 npm downloads in the last month. Graphiti had 911,364 PyPI downloads. The official memory server package had 1,349,428 npm downloads.

**Does Hindsight have an MCP server?** Yes. It exposes retain, recall and reflect as MCP tools, with the limits above.

## Methodology

**When.** Collected on 2026-12-01 at 04:26 UTC by aiagentmemory.org. Both tables are the output of `repo_stats.py`, a script in the site's repository that calls the APIs below and prints a Markdown table. No number was typed by hand.

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}`. Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`.
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, the last-month total.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, the last-month total.

**Which projects.** Chosen by hand: the official MCP reference servers and SDKs, vendor servers that are widely known, and the memory projects that ship an MCP server. This is not a ranking of MCP usage, and no source ranks MCP servers by use.

**Package names.** Each npm and PyPI name was checked against its registry entry, which names the source repository:

- `@modelcontextprotocol/server-memory` and `@modelcontextprotocol/sdk`, `@playwright/mcp`, `@upstash/context7-mcp`, `chrome-devtools-mcp`, `@supabase/mcp-server-supabase` and `@notionhq/notion-mcp-server` point to the repositories in the first table.
- `mem0ai` on npm points to `mem0ai/mem0`. `mem0ai` on PyPI has the summary "Long-term memory for AI Agents". We did not open its README.
- `mcp`, `basic-memory` and `graphiti-core` on PyPI link to the repositories in the tables.
- `hindsight-client` on PyPI (summary: "Python client for Hindsight") and `@vectorize-io/hindsight-client` on npm (repository: `vectorize-io/hindsight`, directory `hindsight-clients/typescript`) are the Hindsight client packages, checked 2026-11-21 and still the right packages on 2026-12-01. The server package `hindsight-api` (PyPI, 49,865 downloads in the month before the 2026-11-21 pull) is not counted, because the other projects are counted by their client library.
- GitHub MCP Server has no npm or PyPI package in this list, so its download cells are dashes.

**Not counted.** Stars gained in the last 30 days. Downloads from other tools that depend on a package, which are most of the SDK numbers.

**Next refresh.** 2026-12-15, with the same script and tables.

## December 2026 update

Compared with the 2026-11-21 collection: the reference servers repository gained about 260 stars, Context7 about 490 and Chrome DevTools MCP about 1,370. Among the memory projects, mem0 gained about 490 stars, Hindsight about 1,870 and Graphiti about 220. The Python SDK's PyPI count rose from 330.8 million to 342.9 million. The TypeScript SDK's npm count fell from 385.7 million to 371.6 million (about 4%). Download counts move with CI and with other packages that depend on the SDK, so treat these changes as a rough trend, not a measured one. The 2026-11-21 numbers are in the git history of this page.


## FAQ

### What are the best MCP servers?

No single ranking exists. The list here is chosen by hand, so treat it as a starting point, not a verdict. On 2026-12-01 the MCP reference servers repository had 92,403 GitHub stars (the whole repo, many servers), Context7 had 65,713 and Chrome DevTools MCP had 59,994. Each project's own docs say what it does.

### Which MCP memory server is the most popular?

Among the memory projects, mem0 had the most downloads: 2,514,292 on PyPI and 1,074,430 on npm in the last month. Graphiti had 911,364 on PyPI. Those packages are memory libraries, so their counts include users who never run an MCP server. Hindsight is second on PyPI: its client library (hindsight-client) had 1,060,474 downloads in the last month, and its npm client had 263,052. The official memory server package (@modelcontextprotocol/server-memory) had 1,349,428 npm downloads.

### Does Hindsight have an MCP server?

Yes. Hindsight exposes retain, recall and reflect as MCP tools. Its Claude Agent SDK integration makes them in-process tools, and its Grok Bot integration uses a hosted MCP endpoint with OAuth. Its numbers are in the second table above, with the limits below.

