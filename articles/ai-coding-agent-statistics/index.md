# AI Coding Agent Statistics (December 2026)

> GitHub stars, forks, licenses and monthly npm and PyPI downloads for 12 AI coding agents, including Claude Code, Codex CLI and OpenClaw. Collected 12 December 2026, 08:08 UTC.

Source: https://aiagentmemory.org/articles/ai-coding-agent-statistics/ · Updated 2026-12-12 · aiagentmemory.org


OpenClaw has the most GitHub stars of 12 AI coding agents we checked: 396,029 on 2026-12-12 (08:08 UTC pull). Codex CLI has the most npm downloads: 120,881,010 in the last month. Stars show interest, not how well an agent works, and downloads count installs, not active users.

These numbers were pulled by aiagentmemory.org on 2026-12-12 at 08:08 UTC from the GitHub, PyPI and npm APIs. The table is the script's output, pasted without edits. The exact calls are in the [Methodology](#methodology) section. How each agent keeps its instruction files and memory is in the [AI coding agent memory](/articles/ai-coding-agent-memory/) table. Memory data for Claude Code and Codex is on [Claude Code memory](/articles/claude-code-memory/) and [Codex memory](/articles/codex-memory/). For the memory tools that run alongside these agents, see [coding agent memory statistics](/articles/coding-agent-memory-statistics/).

## What is an AI coding agent?

An AI coding agent is a tool that reads and edits code in your project, and runs commands for you. Most run in a terminal or inside an editor. Each one can also keep notes between sessions: a file like `CLAUDE.md` or `AGENTS.md`, or a separate memory store. Those notes are what a memory layer changes. The 12 agents below are the ones on our list.

## AI coding agent GitHub statistics

Collected 2026-12-12 08:08 UTC. Sorted by stars. "Last push" is the last commit date on the default branch. Aider and Roo Code were last pushed in May 2026, so they have been quiet since then.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | OpenClaw | openclaw/openclaw | 396,029 | 83,158 | 2025-11-24 | 2026-12-12 | MIT | - | 13,254,816 |
| 2 | Hermes Agent | NousResearch/hermes-agent | 270,782 | 61,880 | 2025-07-22 | 2026-12-12 | NOASSERTION | - | - |
| 3 | OpenCode | anomalyco/opencode | 232,539 | 31,878 | 2025-04-30 | 2026-12-12 | MIT | - | 4,442,575 |
| 4 | Claude Code | anthropics/claude-code | 159,027 | 25,128 | 2025-02-22 | 2026-12-12 | none | - | 66,733,735 |
| 5 | Codex CLI | openai/codex | 138,012 | 21,848 | 2025-04-13 | 2026-12-12 | Apache-2.0 | - | 120,881,010 |
| 6 | Gemini CLI | google-gemini/gemini-cli | 109,907 | 15,136 | 2025-04-17 | 2026-12-12 | Apache-2.0 | - | 2,375,683 |
| 7 | OpenHands | OpenHands/OpenHands | 95,394 | 12,816 | 2024-03-13 | 2026-12-12 | MIT | 292,933 | - |
| 8 | Cline | cline/cline | 72,194 | 8,098 | 2024-07-06 | 2026-12-11 | Apache-2.0 | - | 324,412 |
| 9 | Goose | aaif-goose/goose | 57,557 | 6,774 | 2024-08-23 | 2026-12-11 | Apache-2.0 | - | - |
| 10 | Aider | Aider-AI/aider | 50,440 | 5,177 | 2023-05-09 | 2026-05-22 | Apache-2.0 | 285,697 | - |
| 11 | Continue | continuedev/continue | 36,660 | 5,630 | 2023-05-24 | 2026-12-09 | Apache-2.0 | - | 25,762 |
| 12 | Roo Code | RooCodeInc/Roo-Code | 24,227 | 3,444 | 2024-10-31 | 2026-05-15 | Apache-2.0 | - | - |

"none" means GitHub's API reports no license for that repository.

## Coding agent download statistics

Downloads are for the last month before collection, from pypistats.org and api.npmjs.org. A dash means we did not find an official package on that registry for the project.

- **npm leaders:** Codex CLI (120,881,010), Claude Code (66,733,735), OpenClaw (13,254,816) and OpenCode (4,442,575).
- **PyPI leaders:** OpenHands (`openhands-ai`, 292,933) and Aider (`aider-chat`, 285,697).
- **Gemini CLI** has 109,908 stars but 2,375,683 npm downloads a month, a much lower ratio than Codex CLI's.

Downloads can rise from CI runs, not only from people using the tool. Treat a gap of a few percent as noise.

## Where Hindsight fits

Hindsight (https://github.com/vectorize-io/hindsight) is an open-source memory server under the MIT license. The full server is included, so you can self-host it for free. Its Coding Agents package, `@vectorize-io/hindsight-coding-agents`, lists 22 install targets for CLI agents, including Claude Code, Codex CLI, Cline and opencode, according to its coding-agents page, checked on 10 December 2026 (the page's install commands name 22 agents; opencode and opencode2 are two of them). Its docs describe one memory bank per repo, shared by every agent that runs in it. Its 0.9.0 release (November 2026) lets one bank serve many repos, with branch-aware memories, and brings memory back after a context compaction in ten agents, Claude Code, Codex and Cursor among them. These are Hindsight's own release claims.

**Coding benchmark (SDE-Bench, Vectorize-run).** Hindsight's docs cite one coding benchmark: [SDE-Bench on Agent Memory Benchmark](https://agentmemorybenchmark.ai/dataset/sdebench), read 2026-12-06. It gives a coding agent 61 bug-fix tasks, where the obvious fix fails a hidden test, three runs each, with and without Hindsight. Vectorize runs Agent Memory Benchmark, so these numbers are Vectorize's, not independent ones. Every row solved 99% or 100% of the tasks, with or without memory. What moved is how often the agent had to be corrected, and what each task cost. Its clearest win is corrections: they fell in all six rows. Its limit is that solved tasks barely moved (opencode with flash-lite went from 100% to 99%), and every saved memory costs a model call.

| Agent (model) | Hindsight setup | Solved, no memory → with | Corrections per task, no memory → with | Agent cost per task, no memory → with |
|---|---|---|---|---|
| Claude Code (claude-sonnet-5) | gemini-2.5-flash-lite | 99% → 100% | 0.85 → 0.36 (−58%) | $0.44 → $0.34 |
| Claude Code (claude-sonnet-5) | gemma-4-26b-a4b | 99% → 100% | 0.85 → 0.20 (−76%) | $0.44 → $0.23, plus memory: ~$0.13 ingest + ~$0.003 queries |
| Codex CLI (gpt-5.4-mini) | gemini-2.5-flash-lite | 99% → 100% | 1.34 → 0.47 (−65%) | $0.58 → $0.28 |
| Codex CLI (gpt-5.4-mini) | gemma-4-26b-a4b | 99% → 100% | 1.34 → 0.67 (−50%) | $0.58 → $0.19, plus memory: ~$0.13 ingest + ~$0.003 queries |
| opencode (gemini-3.5-flash) | gemini-2.5-flash-lite | 100% → 99% | 1.20 → 0.80 (−33%) | $0.63 → $0.55 |
| opencode (gemini-3.5-flash) | gemma-4-26b-a4b | 100% → 100% | 1.20 → 0.07 (−94%) | $0.63 → $0.30, plus memory: ~$0.13 ingest + ~$0.003 queries |

Mean of 3 runs per task, from the table on the SDE-Bench page. A correction is a time you had to stop the agent and explain a project decision it got wrong. Agent Memory Benchmark shows no memory cost for the flash-lite rows, so those cost cells are the agent's own cost. The solved rates in the table were re-computed from the AMB results API on 9 December 2026 (mean of three runs per row); all six match. That API summary has no correction or cost field, so those cells are as shown on the SDE-Bench page, read 6 December 2026.

Limits to know:

- Gemini CLI is not on the 22-agent list. Do not assume Hindsight installs there.
- Hindsight is a memory layer, not a coding agent, so it is not in this table, which covers coding agents only.
- Writes cost model calls. Hindsight's retain step uses an LLM to extract facts, so every saved memory has a model cost on top of the agent's own.
- The coding benchmark is small: 61 bug-fix tasks, one model per agent, three runs. Without memory, the agents solved 60 or 61 of the 61 tasks in every run, so the gain shows in corrections and cost, not in tasks solved.
- Its other benchmark numbers are on [agent memory statistics](/articles/agent-memory-statistics/), and they are Vectorize-run too.

## Frequently asked questions

**Which AI coding agent has the most GitHub stars?** OpenClaw, with 396,029 on 2026-12-12 (08:08 UTC). Hermes Agent had 270,782 and OpenCode had 232,539.

**Which AI coding agent has the most npm downloads?** Codex CLI, with 120,881,010 in the last month (to 12 December 2026). Claude Code had 66,733,735.

**Does Hindsight work with these coding agents?** Its Coding Agents package lists 22 install targets for CLI agents, including Claude Code, Codex CLI, Cline and opencode. Gemini CLI is not on that list.

**Does Hindsight cut how often a coding agent needs correcting?** In Vectorize's own SDE-Bench run, corrections per task fell in every row above. Vectorize runs the benchmark, so treat the numbers as its claim, not an independent test.

**Does Hermes Agent have an npm package?** An npm package named `hermes-agent` exists, but its repository is a third-party wrapper, so we did not count it. See the methodology below.

**What is the newest release of the big three?** On 12 December 2026 at 02:54 UTC, from each project's GitHub releases API (latest stable): Claude Code v2.1.346 (11 December 2026, 19:54 UTC), Codex CLI rust-v0.177.3 (11 December 2026, 23:26 UTC) and Gemini CLI v0.73.0 (8 December 2026, 22:45 UTC). OpenClaw's latest stable is v2026.12.10 (12 December 2026, 03:48 UTC). Checked again at 08:12 UTC: Claude Code, Codex CLI and Gemini CLI had no newer release than the ones above. Release dates are in UTC. Each project ships updates often, so check the releases page before you rely on a version number.

## Methodology

**When.** Collected on 2026-12-12 at 08:08 UTC by aiagentmemory.org. The table is the output of `repo_stats.py`, a script in the site's repository that calls the APIs below and prints a Markdown table. No number was typed by hand.

**Which APIs.**

1. **GitHub:** `GET https://api.github.com/repos/{owner}/{repo}`, through the `gh` CLI. Fields used: `stargazers_count`, `forks_count`, `created_at`, `pushed_at`, `license.spdx_id`.
2. **PyPI:** `GET https://pypistats.org/api/packages/{package}/recent`, the last-month total.
3. **npm:** `GET https://api.npmjs.org/downloads/point/last-month/{package}`, the last-month total.

**Package names.** Each name was checked before counting:

- `@anthropic-ai/claude-code`, `@openai/codex`, `@google/gemini-cli` and `openclaw` are the install commands in each project's README (checked 7 December 2026).
- `@opencode/cli` is the npm install command in OpenCode's README (checked 7 December). We count it. The older npm package `opencode-ai` (latest 1.19.6, no repository link, one listed maintainer) had 15,153,627 downloads in the month to 6 December 2026 (npm API, checked 7 December); we do not count it, because it is not the name the project's README uses now.
- `aider-chat` (PyPI) is named in Aider's README, and `openhands-ai` (PyPI) links to the OpenHands repository on its PyPI page. The OpenHands README has no pip install line, so that name is the one from PyPI, not the README.
- `cline` (npm) is checked: the npm entry points to the Cline CLI in the `cline/cline` repository.
- `@continuedev/cli` (npm) is checked: it is the package named in Continue's README.
- Hermes Agent has no package we could confirm. Its README installs with a curl script (hermes-agent.nousresearch.com). Two registry names exist, and we did not count either. A PyPI package named `hermes-agent` has latest version 0.19.0. An npm package named `hermes-agent` has latest version 0.23.6 and 12,657 downloads in the last month to 2026-12-05, but its repository is `wyrtensi/hermes-agent-npm`, a third-party wrapper, not NousResearch's.
- Goose, Roo Code and Hermes Agent have no package counted, so their download cells are dashes. On 2026-12-06 we checked the registry names that look like theirs (`goose` and `goose-ai`, `roo-cline`): none is published by the project, so none is counted. Goose installs from a release script (`download_cli.sh`) in its README.

**Not counted.** Stars gained in the last 30 days (the GitHub API did not give us a reliable figure). Enterprise or paid usage, which none of these publish.

**Next refresh.** 2026-12-15, with the same script and table.

## December 2026 update

**Table replaced: 12 December, 08:08 UTC.** The same script (`repo_stats.py`), about 15 hours after the 16:42 UTC table on 11 December, which stays in the git history. Stars rose for five of the six large projects: OpenClaw +20, Hermes Agent +158, OpenCode +68, Claude Code +42, Codex CLI +51. Gemini CLI fell by one (109,908 to 109,907). No last-month npm count in the table changed. PyPI: OpenHands rose to 292,933 (258,574 on 11 December) and Aider fell to 285,697 (298,386), so OpenHands is now the top PyPI package in the table. The monthly figures are a rolling 30-day window.

**Table replaced: 11 December, 16:42 UTC.** The same script (`repo_stats.py`), about 6.5 hours after the 10:02 UTC table. Stars rose for all six large projects: OpenClaw +9, Hermes Agent +97, OpenCode +67, Claude Code +37, Codex CLI +21, Gemini CLI +12. Last-month npm downloads: Codex CLI 120,881,010 (10:02 UTC: 120,057,138), Claude Code 66,733,735 (67,950,463), OpenClaw 13,254,816 (13,426,498), OpenCode 4,442,575 (4,407,549), Gemini CLI 2,375,683 (2,347,276), Cline 324,412 (325,650). PyPI: Aider 298,386 and OpenHands 258,574, unchanged from the 10:02 UTC table. The monthly figures are a rolling 30-day window. The 10:02 UTC table stays in the git history of this page. The earlier text in this section named 307,611 for Aider, a number from an older pull; it now matches the table.

**Table replaced: 11 December, 10:02 UTC.** The same script (`repo_stats.py`), about 22 hours after the 12:23 UTC table on 10 December, which stays in the git history. Stars rose for all six large projects: OpenClaw +47, Hermes Agent +641, OpenCode +202, Claude Code +180, Codex CLI +96, Gemini CLI +38. Claude Code's last-month npm count fell to 67,950,463 (68,988,487 on 10 December); Codex CLI's, OpenClaw's, OpenCode's, Gemini CLI's and Cline's did not change, and OpenHands (258,574) and Aider (298,386) changed on PyPI. Hermes Agent's latest release (v1.0.2) is covered in the FAQ above.

**Table replaced: 10 December, 12:23 UTC.** The same script, about six hours after the 06:58 UTC re-check below. Stars rose for all six large projects against the 06:58 UTC pull: OpenClaw +8, Hermes Agent +114, OpenCode +66, Claude Code +39, Codex CLI +27, Gemini CLI +12. Codex CLI's last-month npm count rose to 120,057,138 (06:58 UTC: 118,911,511), and Gemini CLI's to 2,347,276. Claude Code's npm count did not change. OpenClaw's npm count fell to 13,426,498 (13,499,376 on 9 December). The monthly figures are a rolling 30-day window. The 9 December table is in the git history of this page.

**Re-check: 10 December, 06:58 UTC.** The same script (`repo_stats.py`), one hour after the 05:39 UTC table. Stars: OpenClaw 395,946; Hermes Agent 269,770; OpenCode 232,135; Claude Code 158,728; Codex CLI 137,817; Gemini CLI 109,846. npm and PyPI last-month counts match the 05:39 UTC table (Codex CLI 118,911,511; Claude Code 68,988,487; OpenClaw 13,499,376; Gemini CLI 2,295,916; OpenHands 258,292 on PyPI; Aider 307,611 on PyPI). Read it as a snapshot.

**Re-check: 10 December, 05:39 UTC.** The same script (`repo_stats.py`), about eleven hours after the 9 December table, which stays as collected. Stars rose for all six large projects against that table: OpenClaw +23, Hermes Agent +143, OpenCode +84, Claude Code +73, Codex CLI +40, Gemini CLI +14. Several npm totals match the 9 December pull to the digit.

| Project | Stars | Forks | PyPI/month | npm/month |
|---|---|---|---|---|
| OpenClaw | 395,946 | 83,134 | - | 13,499,376 |
| Hermes Agent | 269,749 | 61,599 | - | - |
| OpenCode | 232,114 | 31,795 | - | 4,337,470 |
| Claude Code | 158,718 | 25,257 | - | 68,988,487 |
| Codex CLI | 137,805 | 21,821 | - | 118,911,511 |
| Gemini CLI | 109,844 | 15,126 | - | 2,295,916 |
| OpenHands | 95,259 | 12,791 | 258,292 | - |
| Cline | 72,157 | 8,077 | - | 327,732 |
| Goose | 57,492 | 6,780 | - | - |
| Aider | 50,410 | 5,171 | 307,611 | - |
| Continue | 36,646 | 5,623 | - | 25,705 |
| Roo Code | 24,227 | 3,443 | - | - |

**Table replaced: 9 December, 18:27 UTC.** The same script, about two days after the 7 December table. Stars rose for all six large projects: OpenClaw +116, Hermes Agent +604, OpenCode +401, Claude Code +217, Codex CLI +219, Gemini CLI +85. Last-month npm downloads: Codex CLI 118,911,511 (7 December: 115,771,003), Claude Code 68,988,487 (68,031,453), OpenClaw 13,499,376 (13,755,301, down), OpenCode 4,337,470 (4,152,515), Gemini CLI 2,295,916 (2,170,517), Cline 327,732 (330,750, down). PyPI: OpenHands 249,513 (232,190) and Aider 314,075 (322,153, down). The monthly figures are a rolling 30-day window, so a fall is normal. The 7 December table is in the git history of this page.

Compared with the 11:54 UTC pull earlier on 7 December, the order by stars did not change. In about ten hours OpenClaw gained 46 stars, Hermes Agent 113, OpenCode 96, Claude Code 34, Codex CLI 28 and Gemini CLI 21. The npm and PyPI counts were the same in both pulls. The monthly count is a rolling 30-day window, so old days drop out. Read these as the latest pull, not as a trend. The 5:50 UTC, 6 December, 1 December, 4 December and 20 November numbers are in the git history of this page.

**Re-check at 15:24 UTC on 8 December.** The same script, four hours after the pull in the table. Stars: OpenClaw 395,859, Hermes Agent 269,206, OpenCode 231,796, Claude Code 158,500, Codex CLI 137,632, Gemini CLI 109,770. Last-month npm downloads: Codex CLI 117,007,173, Claude Code 68,451,134, OpenClaw 13,594,788, Gemini CLI 2,231,081. PyPI: OpenHands 237,337 and Aider 317,788. The 7 December table is in the git history of this page.

**Re-check at 01:32 UTC on 9 December.** The same script, about 27 hours after the table. Stars: OpenClaw 395,878, Hermes Agent 269,375, OpenCode 231,869, Claude Code 158,541, Codex CLI 137,672, Gemini CLI 109,790. Last-month npm downloads: Codex CLI 117,007,173, Claude Code 68,451,134, OpenClaw 13,594,788, Gemini CLI 2,231,081, OpenCode 4,197,155, Cline 328,096. PyPI: OpenHands 249,513 and Aider 314,075. The 7 December table is in the git history of this page.

**Hermes Agent's license changed in GitHub's data.** The table now shows NOASSERTION, as GitHub's license detector reported from 8 December on. The 7 December table showed MIT. We read the repository's LICENSE file that day: it is the MIT text, followed by a notice that forks need their own Google Cloud OAuth client. Read that file before you reuse the code.


## FAQ

### Which AI coding agent has the most GitHub stars?

On 2026-12-12 at 08:08 UTC, OpenClaw had the most GitHub stars of the 12 coding agents we checked (396,029), followed by Hermes Agent (270,782) and OpenCode (232,539). Claude Code had 159,027 and Codex CLI had 138,012. Counts come from the GitHub REST API, collected by aiagentmemory.org. The table below is that 08:08 UTC pull.

### What is the newest release of Claude Code, Codex CLI, Gemini CLI and Hermes Agent?

As of 12 December 2026, 02:54 UTC, from each project's GitHub 'latest' release page: Claude Code v2.1.346 (published 11 December, 19:54 UTC), Codex CLI rust-v0.177.3 (11 December, 23:26 UTC), Gemini CLI v0.73.0 (8 December, 22:45 UTC) and Hermes Agent v1.0.2 (published 11 December, 08:05 UTC; a patch with desktop builds and no memory change; v1.0.1 came out the same day at 00:41 UTC). Claude Code v2.1.346 adds `sandbox.allowNewRepositories` for macOS and fixes long conversations failing with 'Prompt is too long' after a large CLAUDE.md change. Star and download counts on this page are from the 12 December 08:08 UTC pull, so they can lag these releases.

### What is the install command for Codex CLI?

On Mac or Linux, OpenAI's README says to run `curl -fsSL https://chatgpt.com/codex/install.sh | sh`. On Windows it is `powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"`. The npm package `@openai/codex` (120,881,010 downloads last month on 2026-12-11) is the other way to install it. Source: github.com/openai/codex README, read 10 December 2026.

### Which AI coding agent has the most npm downloads?

Codex CLI (@openai/codex) had 120,881,010 npm downloads in the last month on 2026-12-12, the most of the npm packages we checked. Claude Code (@anthropic-ai/claude-code) had 66,733,735. Download counts include CI and automated installs, so they measure installs, not active users.

### Does Hindsight work with these coding agents?

Hindsight's Coding Agents package (@vectorize-io/hindsight-coding-agents) lists 22 install targets for CLI agents, including Claude Code, Codex CLI, Cline and opencode, on its coding-agents page, checked on 10 December 2026 (22 agent names in its install commands). Gemini CLI is not on that list, so do not assume it works with Gemini CLI.

### How do I add Hindsight to Codex CLI?

Run `npx @vectorize-io/hindsight-coding-agents install codex`. It adds three hooks in `~/.codex/hooks.json` and an `[mcp_servers]` entry in `config.toml`. Codex needs `codex_hooks = true`; Hindsight's coding-agents page does not say where that setting goes. Memory goes to Hindsight Cloud by default, or to a server or local daemon you pick at install (Hindsight's coding-agents page, read 7 December 2026).

### Does Hindsight cut how often a coding agent needs correcting?

In Vectorize's own SDE-Bench run (61 bug-fix tasks, three runs each), corrections per task fell from 0.85 to 0.36 for Claude Code, from 1.34 to 0.47 for Codex CLI and from 1.20 to 0.80 for opencode, with Hindsight's gemini-2.5-flash-lite setup. With gemma-4-26b-a4b the figures were 0.20, 0.67 and 0.07. Vectorize runs Agent Memory Benchmark, so these numbers are not independent. Solved tasks stayed at 99% or 100%.

### Does Hermes Agent have an npm package?

An npm package named hermes-agent exists (12,657 downloads in the last month to 2026-12-05), but its repository is wyrtensi/hermes-agent-npm, a third-party wrapper, not NousResearch's. We did not count it. Hermes Agent's README installs it with a curl script from hermes-agent.nousresearch.com.

### Does Hindsight make a coding agent cheaper to run?

In Vectorize's own SDE-Bench run (61 tasks, mean of 3 runs), the agent's cost per task fell with Hindsight in every row, but the memory's model calls cost extra. With gemma-4-26b-a4b as the memory model, Claude Code went from $0.44 to $0.23 per task, plus about $0.13 to store memory and $0.003 per query. With gemini-2.5-flash-lite the table shows no memory cost, and Claude Code went from $0.44 to $0.34. Vectorize runs the benchmark, so these are its numbers, not an independent test.

### Which of these AI coding agents are open source?

On 2026-12-10, GitHub's license field showed a standard open-source license for 10 of the 12 repositories: MIT for OpenClaw, OpenCode and OpenHands, and Apache-2.0 for Codex CLI, Gemini CLI, Cline, Goose, Aider, Continue and Roo Code. Claude Code shows no license in GitHub's data, and Hermes Agent shows NOASSERTION, which is GitHub's detector result; its LICENSE file is the MIT text with a notice that forks need their own Google Cloud OAuth client (read 7 December 2026). Read each repository's LICENSE file before you reuse code.

### Does Hindsight slow a coding agent down?

The SDE-Bench table has no time column, so it does not show how much time Hindsight adds. Hindsight's Coding Agents 0.9.0 notes say its hooks stay fast when the server is slow or down, and that it lowered the hook time limits (release post of 30 November 2026, checked 9 December 2026). Each saved memory also calls an LLM, so writes cost money even when they do not slow the agent.

### What does Hindsight cost for a coding agent?

The Coding Agents package saves to Hindsight Cloud by default. You can point it at a server or local daemon you run yourself instead. Self-hosting is free under the MIT license with no usage limits (Hindsight's pricing page, checked 6 December 2026). New Cloud accounts start with $5 of free credit, per the same pricing page.

### Which AI coding agent is the most popular?

No public count gives users, so there is no true ranking. On 2026-12-12 OpenClaw had the most GitHub stars (396,029) and Codex CLI had the most npm downloads last month (120,881,010). Stars show interest and downloads include CI and automated installs, so neither counts people who use the tool each week.

