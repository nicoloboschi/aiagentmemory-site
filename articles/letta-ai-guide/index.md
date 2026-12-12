# Letta AI (formerly MemGPT): Memory, Dreaming and Pricing

> What Letta is today: the MemGPT successor, how its memory works (MemFS, memory blocks, dreaming, archival memory), when dreaming runs (after a set number of steps or at context compaction), how to use it from Python, and its pricing.

Source: https://aiagentmemory.org/articles/letta-ai-guide/ · Updated 2026-12-12 · aiagentmemory.org


**Letta** is an open-source platform for stateful AI agents, built by the team behind **MemGPT**. As of 10 December 2026, its memory is a set of Markdown files kept in a git repository (MemFS). The agent rewrites those files as it learns, and background "dreaming" subagents review recent conversations and update them. Its main product, **Letta Code**, is free under Apache 2.0 and runs on your own model keys. Letta Cloud hosting starts at $20 a month. Letta Code is an agent harness with a CLI, desktop app and TypeScript SDK.

**Short answer on dreaming (checked 10 December 2026):** dreaming runs after a set number of agent steps, or when the context window is compacted. You choose which in `/sleeptime`. Letta publishes no latency or token figures for either trigger, so measure both on your own workload (Letta memory docs, read 6 and 7 December 2026).

That's a big change from the Letta most tutorials describe. The old Python API server is retired, and a lot of guides online now point at code paths Letta no longer supports. This page sticks to what the current [Letta Code repository](https://github.com/letta-ai/letta-code) and [docs](https://docs.letta.com) say as of 9 December 2026. Letta Code's newest release is v0.34.98 (GitHub API, published 8 December 2026 at 18:56 UTC). v0.34.97 came out at 00:17 UTC that day, and v0.34.94 on 7 December 2026 at 20:18 UTC (GitHub API), and v0.34.93 on 6 December 2026 at 09:18 UTC.

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## Letta at a glance (checked 10 December 2026)

| Fact | Value | Where it comes from |
|---|---|---|
| Newest Letta Code release | v0.34.98, published 8 December 2026 at 18:56 UTC; still the newest on 10 Dec | releases API (10 Dec) |
| Letta Code licence | Apache 2.0 | GitHub API (10 Dec) |
| Letta Code stars | 4,004 (12 Dec 2026, about 03:20 UTC); 4,003 at 21:07 UTC on 11 Dec | GitHub API (10, 11 and 12 Dec) |
| `letta` server repository | 25,719 stars (12 Dec 2026, about 03:20 UTC); last push 18 October 2026; its README says the V1 server is retired | GitHub API (12 Dec) and README |
| Python client | `letta-client` 1.12.1, uploaded 2 June 2026; its docs page says it is deprecated (read 5 Dec) | PyPI and Letta docs |
| Hosted plans | Free $0 (up to 3 agents); Pro $20 a month; Teams Pro $20 per seat | docs.letta.com/pricing (re-read 9 Dec; no self-hosting fee listed) |
| npm package | `@letta-ai/letta-code`, dist-tag `latest` = 0.34.98 | npm registry (9 Dec) |
| Database engine | Docker server (letta/letta image): PostgreSQL, data in `~/.letta/.persist/pgdata`. Letta Code local backend: files under `~/.letta/lc-local-backend`. The Letta Code README and MemFS page name no database | Letta Docker guide (11 Dec); MemFS docs (9 Dec) |
| Docker setup | `letta-ai/letta-app-server-deployment`: Docker Compose and a Railway button. The self-hosting docs say Compose exposes port 4500 and needs `LETTA_APP_SERVER_TOKEN`; the repo README says the container connects out to Letta Cloud | Repo README (read 8 Dec); self-hosting docs (9 Dec) |

## What is Letta AI?

**Letta is a harness for stateful AI agents: the runtime that connects an LLM to persisted context, manages turns, and runs tools.** Each agent has long-lived memory stored as files it can read and edit, a searchable message history, and background "dreaming" that consolidates lessons. It grew out of the 2023 MemGPT research paper.

The [MemGPT paper](https://arxiv.org/abs/2310.08560) (Packer et al., 2023) framed the LLM as an operating system. A small, fast "main context" sits in the prompt. Larger external stores sit outside it. The model itself decides what to page in and out, using function calls. That idea, an agent that manages its own memory, is still the core of Letta.

The project has changed form several times:

| Period | What "Letta" meant |
|---|---|
| 2023 | MemGPT, a research project and Python library |
| 2024 to 2026 | Letta, a Python API server (`letta-ai/letta`) with a REST API and Python/TypeScript clients |
| 2026 | Letta Code (`letta-ai/letta-code`): CLI, desktop app, App Server, TypeScript Agent SDK, Letta Cloud |

The `letta-ai/letta` README now says the current source lives in `letta-code`, and that the `archive` branch holds "the retired Letta V1 API server." Old tags still exist for reproducibility. The last release on that repository was 0.16.8, in May 2026.

## How Letta memory works

Letta's memory model has three layers: memory the agent always sees, memory it searches, and background processes that clean it up. The names changed between versions, so it helps to map old terms to new ones.

### Core memory: memory blocks, now memory files

In the classic Letta API, **core memory** was a set of **memory blocks**. Each block had a label (like `persona` or `human`), a value, and a size limit. Blocks were pinned into the context window on every turn, and the agent edited them with built-in memory tools. Blocks could also be shared between agents.

Letta Code keeps the idea but stores it differently. Memory lives in **MemFS**, which the [MemFS docs](https://docs.letta.com/concepts/memfs) call "a git-backed memory filesystem." Each memory is a Markdown file with YAML front matter, and its label maps to a path: a memory labeled `persona` is `persona.md`. Root-level files load into the system prompt on every turn. Subdirectories with their own `MEMORY.md` index stay out of context until the agent needs them.

Every memory edit is a git commit. That gives you version history, and you can sync an agent's memory to your own GitHub repository with `/memory-repository set`.

### What changed in Letta Code memory, October to December 2026

Letta Code ships several releases a week. These are the memory changes since early October, from the [release notes](https://github.com/letta-ai/letta-code/releases) and the linked pull requests:

| Version (date) | Change | What it means |
|---|---|---|
| 0.34.5 (Oct 8) | Local agents always start on the `MEMORY.md` layout | New local agents use **MemFS v2**: root files in the prompt, subfolders behind `MEMORY.md` indexes |
| 0.34.7 (Oct 8) | Built-in `Memory` tool ([PR 4884](https://github.com/letta-ai/letta-code/pull/4884)) | Opens deferred memory one level at a time: a folder's `MEMORY.md` plus up to 10 children, most recently edited first, each with its description. Before, agents guessed paths with `Read`/`LS`/`Bash` |
| 0.34.14 (Oct 14) | Local backend honors `memfs: false` | You can run a local agent without MemFS |
| 0.34.18 (Oct 19) | `maintaining-core-memory` and `maintaining-deferred-memory` skills ([PR 5156](https://github.com/letta-ai/letta-code/pull/5156)) | A written procedure for "remember this": merge corrections into existing principles, keep names, dates and quotes in the git commit message, not the memory file |
| 0.34.19 (Oct 20) | Subagents get a pointer to the parent's memory folder ([PR 5193](https://github.com/letta-ai/letta-code/pull/5193)) | Claude Code and Codex workers launched by Letta can read the user and project context the parent agent keeps |
| 0.34.81 (Dec 2) | Memory sync and repair failures are shown to the user ([PR 5965](https://github.com/letta-ai/letta-code/pull/5965)) | Persistent memory sync and repair failures now reach the user |
| 0.34.89 (Dec 4) | Memory sync failures are summarized in user notices ([PR 6115](https://github.com/letta-ai/letta-code/pull/6115)) | The notice about a failed sync is a summary now |
| 0.34.95 (Dec 7) | Dream workers: the Workflow worker models are locked to an allowlist ([PR 6217](https://github.com/letta-ai/letta-code/pull/6217), commit tagged `dream`) | The background dreaming work can use only the models on that list |
| 0.34.98 (Dec 8) | Sandbox isolation for headless shell processes (added, reverted and added again within the release), subagent report persistence, worker launch options | No memory or dreaming change in its notes |

The PR for the skills explains why they were needed: before, an agent asked to "remember this" in a normal chat had no procedure and often wrote subject knowledge into a root file, so it landed in the system prompt on every turn. The releases from 0.34.90 to 0.34.94 (5 to 7 December) change no memory or dreaming behaviour in their notes; their fixes cover telemetry, the listener, subagents and packaging. The one reflection item in that range (0.34.91) is a test change. The 0.34.95 allowlist is the one dreaming change in the release notes since then. The 0.34.96 and 0.34.97 notes (7 and 8 December) list a sandbox flag for headless runs, a packaging fix and a dependency bump, with no memory change. The 0.34.98 notes (8 December, 18:56 UTC) list sandbox, subagent report and worker fixes; none touches memory or dreaming.

The star counts in the table above are from GitHub on 11 December 2026 at 21:07 UTC, in one pull of 13 repos. The `letta-code` repository has an Apache 2.0 license and a last push at 21:06 UTC on 11 December. On 11 December the releases API, npm (`latest` 0.34.98) and PyPI (`letta-client` 1.12.1) showed no new release. The MemFS docs page was read again that day: its statement that MemFS has no semantic or vector index by default, and that local backends search conversation transcripts with full-text matching only, still matches. The `letta` server repository's last push was 18 October 2026; its README says the V1 server is retired.

### Archival memory and recall memory

The MemGPT design had two out-of-context stores:

- **Recall memory**: the full message history, searchable by the agent.
- **Archival memory**: a vector-indexed store of passages the agent (or your code) inserts and searches later.

Both still exist in the Letta REST API. The Python client exposes `agents.passages.create` and `agents.passages.search` on the `/archival-memory` endpoints. In Letta Code, message search is a first-class command (`/search`, `letta messages search`). On Letta Cloud it supports full-text, vector and hybrid search; local backends use full-text matching only, according to the MemFS docs.

### Sleep-time agents, now called dreaming

**Sleep-time compute** comes from a 2025 Letta paper ([Lin et al., arXiv 2504.13171](https://arxiv.org/abs/2504.13171)). The model does work between queries, so less work is needed when a question arrives. The paper's abstract (read 12 December 2026) reports about 5x less test-time compute for the same accuracy on Stateful GSM-Symbolic and Stateful AIME, both math benchmarks.

In the old API this was the `enable_sleeptime` flag, which moved memory management to a background agent. In Letta Code it's called **dreaming**. Background subagents "review recent conversations, consolidate useful lessons, and update memory" (Letta memory docs). You configure it with `/sleeptime`, and it can run after a set number of agent steps or when the context window is compacted. There's an optional second review pass before updates apply, which costs more tokens. Anthropic adopted the same word and credits the sleep-time paper; its Managed Agents version writes the result to a new store instead of editing in place, compared in [Claude dreaming and Managed Agents memory](/articles/claude-dreaming-agent-memory/).

### When dreaming fires, next to Hindsight (checked 9 December 2026)

Both systems consolidate memory in the background. They differ in when it fires. Neither publishes latency figures.

| | Letta Code dreaming | Hindsight consolidation |
|---|---|---|
| Trigger | After a set number of agent steps (`step-count`), or when the context window is compacted (`compaction-event`). Set with `/sleeptime` | After each retain, and after each delete or update. No schedule |
| What runs | A background subagent reviews recent conversations and updates memory. The SDK can instead send the agent a reminder (`behavior`, set at creation) | New facts merge into observations: evidence-backed beliefs with a proof count |
| Extra pass | "Agent reviews before applying" uses more model tokens | None documented |
| Turn it off | Trigger `off` in the SDK (Letta's memory docs, read 6 December) | `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`, then call `POST /v1/default/banks/{bank_id}/consolidate` yourself |
| Latency or token cost published | No. Measure it on your own workload | No delay or schedule is documented |

Sources: Letta's memory docs (read 6 and 7 December 2026) and Hindsight's observations and retain docs (checked 8 December 2026). Hindsight's own claims are vendor-run.

### Skills and self-editing

Letta Code agents also learn **skills**: reusable instruction files stored in MemFS, in a project's `.agents/skills`, or globally in `~/.letta`. Commands like `/remember` tell the agent to file a lesson where it belongs, and `/doctor` audits memory for duplication and prompt bloat.

## How to get started with Letta

The supported path is the Letta Code CLI. Here's the shortest route, from the README and Letta's slash-command docs (read 9 December 2026):

1. Install it: `npm install -g @letta-ai/letta-code`, or `uv tool install letta` (the PyPI `letta` package now ships the Letta Code CLI with a bundled Node runtime).
2. Run `letta` in your project directory.
3. Choose Letta Cloud or local mode on first launch. Change later with `letta backend cloud` or `letta backend local`.
4. Run `/connect` to add your own model keys (OpenAI, Anthropic and others) and `/model` to switch models.
5. Run `/init` so the agent inspects the repo and builds its first memory.
6. Use `letta server` to run the App Server for self-hosted or always-on agents.

### Using Letta from Python

This is where older guides go wrong. Letta's FAQ answers "Is there a Python version of the SDK?" with: "No. The Letta Agent SDK is currently available only for TypeScript." When Python is a hard requirement, Letta suggests running the App Server and connecting to its WebSocket protocol from Python.

The generated REST client, `letta-client` on PyPI (version 1.12.1, June 2026), still works against agents hosted in Letta Cloud with a `LETTA_API_KEY`. Its docs page says the package "is deprecated" and "receives no new features," so treat it as a bridge for existing code, not a base for new projects. With that caveat, this is what the classic memory model looks like through it:

```python
import os
from letta_client import Letta

client = Letta(api_key=os.environ["LETTA_API_KEY"])  # Letta Cloud

# Core memory: blocks pinned into the context window on every turn
agent = client.agents.create(
    name="support-agent",
    model="openai/gpt-4o-mini",  # handle format: provider/model-name
    memory_blocks=[
        {"label": "human", "value": "Name: Dana. Plan: Pro. Prefers short answers."},
        {"label": "persona", "value": "You are a concise support agent."},
    ],
)

# Archival memory: passages stored outside the context, searched on demand
client.agents.passages.create(agent.id, text="Refunds are processed within 5 business days.")

response = client.agents.messages.create(agent.id, input="How long do refunds take?")
for message in response.messages:
    if message.message_type == "assistant_message":
        print(message.content)

# Read back what the agent now holds in core memory
print(client.agents.blocks.retrieve("human", agent_id=agent.id).value)
```

The method names and parameters above match `letta-client` 1.12.1. Check the package changelog before relying on it, since no new features are planned.

## Letta pricing and hosting

Letta Code itself is Apache 2.0 and free to run. You pay your model provider, or use your own keys on any plan. Hosted plans, from the [Letta pricing page](https://docs.letta.com/pricing) (the older `/letta-code/pricing` address redirects there), re-read 11 December 2026 (Free, Pro, Teams Pro, the sandbox rates and the 1,000 credits = $1 line all match):

| Plan | Price | What you get |
|---|---|---|
| Free | $0/month | Up to 3 stateful agents, 5 MiB per memory repository, bring your own API keys or an external coding plan; buy credits for Letta-hosted models and sandboxes |
| Pro | $20/month | $20 of credits each month for any model, remote sandboxes, up to 20 stateful agents, 50 MiB per memory repository |
| Teams Pro | $20/seat/month | Everything in Pro, plus shared agents, access control and team members |
| Enterprise | Custom, volume-based | Role-based access control, SAML/OIDC SSO, dedicated support |

Cloud sandboxes bill by running hour: $0.24 (regular), $0.47 (large) and $0.70 (xlarge). Server-side tools on the Letta API cost $0.00015 per second of CPU time. The pricing page's usage examples are not guarantees: chat users often stay within the $20 of Pro credits, casual coding users (a few hours a day) typically spend about $100 a month, and power users often approach or pass $200. Free accounts can also buy runtime credits without Pro, at 1,000 credits for $1. For heavy use, the page suggests pairing Letta Code with an external coding plan. The same page lists external plans such as ChatGPT/Codex, Kimi and Z.AI as ways to bring your own model access on the Free plan.

Hosting choices:

- **Local backend**: agents and MemFS stay on your disk. Letta's docs warn you're responsible for backing them up.
- **Letta Cloud**: agent state, memory and conversations live in Letta's cloud, while tools run on your laptop, a remote computer or a managed sandbox.
- **Self-hosted App Server**: `letta server` runs the full runtime on your own machine.

One thing to know if you're migrating: the open-source Docker image "is no longer supported as a backend for Letta Code" (Letta deprecated docs, read in October 2026). AgentFile (`.af`) import and export were also removed.

## When Letta fits, and when something else does

Letta fits when the agent itself is the product: a long-lived assistant or coding agent that edits its own memory, learns skills and runs on a schedule. Its memory is readable Markdown under git, which makes it easy to inspect and diff. If you already use Claude Code, Codex or Cursor and only want them to remember the project, start with their built-in layers; see [AI coding agent memory](/articles/ai-coding-agent-memory/).

It fits less well when you want a memory layer to bolt onto an agent you already built in another framework, or a Python-first SDK. Tools like Mem0, Zep, Cognee and [Hindsight](https://github.com/vectorize-io/hindsight) are built as memory services that sit beside your agent rather than as the agent runtime.

If you want Letta's "learns over time" idea but keep your own agent loop, look at Hindsight. Like dreaming, it consolidates in the background: related facts merge into **observations** that keep their evidence, and **mental models** hold standing answers that stay up to date. It has Python, Node/TypeScript, Go and CLI clients. Its server is MIT-licensed, and graph and temporal recall, consolidation, reflect and mental models are all in the open-source version. Memory Defense, a write scan, is one of the items Hindsight's pricing page lists under Enterprise (with SSO and audit logs; hindsight.ai/pricing, read 11 December 2026), so check your plan before you count on it. Its Coding Agents package installs one memory setup into 22 CLI agents, including Claude Code, Codex and Cursor, so existing coding agents get memory without switching harness. On the long-history BEAM benchmark it reports 73.9 at 1M tokens and 64.1 at 10M, where Mem0's own comparison page shows Mem0 at 64.1 on 1M and 48.6 on 10M. Those are Vectorize's own runs, not independent ones; the [agent memory leaderboard](/articles/agent-memory-leaderboard/) lists them next to other published scores.

| | Letta (Letta's docs) | Hindsight (its README and pricing page) |
|---|---|---|
| Runs the agent, its tools and its schedule | Yes: Letta Code, App Server | No. It is a memory layer you call from your own agent |
| Where memory lives | MemFS: Markdown files in a git repository, one commit per edit; the Docker server for the letta/letta image keeps its data in PostgreSQL | Facts, observations and mental models in PostgreSQL with pgvector, or in Hindsight Cloud |
| Background learning | Dreaming: subagents review conversations after a set number of steps or at compaction, with an optional review pass | Consolidation into observations; mental models kept up to date in the background |
| Search | Keyword by default; semantic and hybrid need the MemFS Search mod and QMD | Semantic, keyword, graph and time search run together, merged and reranked |
| License | Letta Code: Apache 2.0 | MIT, full server |
| Hosted price | Free up to 3 agents; Pro $20 a month with $20 of credits | Usage-based: retain $10 per 1M tokens, recall $0.75 per 1M; $5 free credit for new accounts (hindsight.ai/pricing, read 11 December 2026) |
| Documents (PDFs, spreadsheets, audio) | Not covered in the Letta pages we read (7 and 8 Dec); its memory is Markdown files and skills | Knowledge banks (v1.3.0, 24 Nov 2026): stored as written and searched next to memory; Hindsight Cloud or self-hosted |
| Secret and PII scan on writes | Not described in the MemFS page we read (10 Dec) | Memory Defense: opt-in per bank, scans each write against 45 secret and PII patterns, then redacts or blocks. Hindsight's pricing page lists it under Enterprise |
| BEAM 1M and 10M | Not in the Letta pages we read for this update (7 Dec) | 73.9 and 64.1 (Hindsight's runs) |
| Cost of each write | The agent edits its own files as it works; dreaming runs in background subagents, and Letta publishes no token figure for it | Retain and consolidation each call an LLM by default. `chunks` mode skips the retain call, and consolidation can be turned off (Hindsight docs, checked 8 Dec) |
| Context per recall | Root memory files load on every turn; subfolders load only when the agent opens them (Letta MemFS docs) | About 24K to 44K tokens per retrieval by default, against about 7K or less for Mem0, by Mem0's own measure (its comparison page: 6.7K to 6.9K). Set `max_tokens` lower |

The main limit of Hindsight: it does not run the agent or its schedule, which Letta does. It is a memory layer you call from your own agent. Its BEAM numbers above are Vectorize's own runs, so check them against the leaderboard before you rely on them.

Those tradeoffs are covered in our guides to [Letta alternatives](/articles/letta-alternatives/), [Mem0 alternatives](/articles/mem0-alternatives-compared/), [Zep alternatives](/articles/zep-alternatives/) and [Cognee alternatives](/articles/cognee-alternatives/). If you're choosing between Letta and an agent framework's built-in memory, see [Letta vs LangChain memory](/articles/letta-vs-langchain-memory/). For the idea Letta started from, see [MemoryOS explained](/articles/memory-os-ai-agent/), which compares MemGPT with the other tiered designs.


## FAQ

### Is Letta the same as MemGPT?

Yes. Letta is the company and project built by the MemGPT researchers, and the GitHub README calls it 'Letta (f.k.a. MemGPT)'. The MemGPT paper (Packer et al., 2023) introduced the idea of an LLM that manages its own memory tiers, and Letta is the product that grew from it.

### Is the Letta server still maintained?

The old V1 API server is not. The letta-ai/letta README (read 10 December 2026) says its archive branch contains 'the retired Letta V1 API server', and that active projects should use the current source, letta-ai/letta-code. Letta Code is maintained: its newest release is v0.34.98, published 8 December 2026 (GitHub API, read 10 December).

### Does Letta have a Python SDK?

No, not for a new project. Letta's FAQ (read 10 December 2026) says the Letta Agent SDK is TypeScript only, and that application developers should not build directly on the generated clients. The generated Python package, letta-client (1.12.1, still the latest on PyPI), talks to the REST API. For Python, Letta's FAQ says to run the App Server and connect to its WebSocket protocol, or use the App Server's OpenAI-compatible API.

### What are core memory, archival memory and recall memory in Letta?

In the classic Letta API, core memory was a set of memory blocks, each with a label and a size limit, pinned into the prompt on every turn. Archival memory is a vector-indexed store of passages the agent or your code inserts and searches (agents.passages.create and search). Recall memory is the full message history, searchable by the agent. Letta Code replaces the blocks with MemFS files, and its docs use the same idea: root files load every turn, subfolders load on demand.

### Which database does Letta store agents in?

The Docker server for the letta/letta image stores its data in PostgreSQL. Letta's Docker guide (docs.letta.com/guides/selfhosting, read 11 December 2026) mounts a Postgres data folder at ~/.letta/.persist/pgdata and says you can set LETTA_PG_URI to connect your own Postgres. Letta Code's local backend keeps files instead: by default ~/.letta/lc-local-backend, with each agent's memory in memfs/<agent-id>/memory. Set LETTA_LOCAL_BACKEND_DIR to move it. Message search on a local backend is full-text only. Letta Cloud holds agent state, memory and conversations in its hosted service. The App Server deployment container keeps its settings and cron files under /root/.letta.

### What is MemFS?

MemFS is the git-backed memory filesystem every Letta agent uses. Letta's MemFS page also calls it a context repository. Each memory is a Markdown file, and its label is its path: persona.md, human.md. Every edit is a git commit, and Letta Cloud agents push those commits to a hosted repository.

### What is a Letta context repository?

It is another name for MemFS, the git-backed memory filesystem in Letta Code. Letta's MemFS page (read 7 December 2026) says the memory sits in a git repository that belongs to the agent, hosted by Letta for cloud agents. Root memory files load on every turn; subfolders load only when the agent opens them.

### Does Letta have semantic or vector search over memory?

Not by default. The MemFS page says it has no semantic or vector index: agents read the Markdown files with normal file tools. Keyword search works out of the box. Semantic and hybrid modes need the MemFS Search mod (letta install npm:@letta-ai/memfs-search) and QMD indexed over the memory folder. Message search is separate: on Letta Cloud, letta messages search supports vector and hybrid search, but local backends use full-text matching only.

### How do I set up memory in Letta?

Install Letta Code with npm install -g @letta-ai/letta-code, or uv tool install letta. Run letta in your project folder and choose Letta Cloud or local mode (change it later with letta backend cloud or letta backend local). Run /connect to add your model keys, then /init so the agent inspects the repository and writes its first memory. Teach it durable facts with /remember, and review what it saved with /palace. The Letta Code README (read 9 December 2026) covers /connect, /model and /palace; /init and /remember are in Letta's slash-command docs (read 9 December 2026). If npm install -g fails with EACCES, do not use sudo; use uv, pipx or a user-owned npm prefix (README, read 12 December 2026).

### Как настроить память в Letta AI?

Установите Letta Code командой npm install -g @letta-ai/letta-code (или uv tool install letta). Запустите letta в папке проекта, выберите Letta Cloud или локальный режим, выполните /connect, чтобы добавить ключи модели, и /init, чтобы агент изучил репозиторий и записал первую память. Факт, который нужно запомнить, сохраняется командой /remember, а /palace показывает, что уже сохранено (README Letta Code, проверено 9 декабря 2026). Полная инструкция на английском: раздел «How to get started with Letta».

### When does Letta's dreaming run?

Dreaming runs background subagents that review recent conversations and update memory, without interrupting your active work (Letta's memory docs, read 7 December 2026). You choose the trigger in /sleeptime: after a set number of completed agent steps, or when the context window is compacted. An optional second pass, Agent reviews before applying, uses more model tokens. Letta's docs do not publish latency or token figures for either trigger, so measure them on your own workload.

### How do I set when dreaming runs in code?

When you create an agent with the Letta SDK, pass a dreaming option. trigger is 'step-count' (after stepCount agent steps, for example 25), 'compaction-event' (when the context window is compacted) or 'off'. behavior is 'reminder' (the agent is asked to update its memory) or 'auto-launch' (a background dreaming subagent starts). behavior can only be set at creation. A session can override trigger and stepCount. Letta's memory docs, read 6 December 2026.

### Can I start dreaming by hand?

Yes. Letta Code has manual /dream and /reflect commands. They stay available on native Windows even though automatic dreaming is off there by default (Letta Code README, read 7 December 2026). Automatic dreaming runs on a step count or at context compaction, as set in /sleeptime.

### How many extra tokens does dreaming use?

The background review runs as a subagent, so it does not interrupt your chat. The optional Agent reviews before applying pass uses more model tokens, and Letta's memory docs say so without a figure. Letta does not publish token or latency numbers for the step-count or compaction triggers, so measure both on your own workload before you pick one.

### Does dreaming run automatically on Windows?

Not by default on native Windows. The Letta Code README says automatic client-side dreaming is off there, even when saved /sleeptime settings enable it. Manual /dream and /reflect still work. Set LETTA_ENABLE_WINDOWS_AUTO_REFLECTION=1 to turn automatic dreaming on. macOS, Linux and WSL are not affected, and neither is server-side dreaming. Letta Code README, read 6 December 2026.

### What is the Memory tool in Letta Code?

A built-in tool added in Letta Code 0.34.7 (October 2026) for MemFS v2 agents. Root memory files are always in the system prompt; everything in subfolders is deferred. Memory('folder') returns that folder's MEMORY.md index plus up to 10 children, most recently edited first, and Memory('folder/file.md') returns one file, so the agent no longer guesses paths with Read or Bash.

### Is there a Letta auto-memory setting?

Not under that name. The Letta Code README and Letta's memory docs (both read 9 December 2026) describe no auto-memory option. Memory is written by the agent, into MemFS files and through /remember, and background dreaming is set with /sleeptime (step count or compaction). Manual /dream and /reflect also exist. Claude Code has its own feature called auto memory, which is separate from Letta.

### How much does Letta cost?

Letta Code is open source (Apache 2.0, letta-ai/letta-code) and free to run locally with your own model keys. Letta's pricing page (re-read 9 December 2026) lists Free ($0, up to 3 stateful agents, 5 MiB per memory repository, bring your own keys), Pro ($20 a month, with $20 of monthly credits, up to 20 agents and 50 MiB per memory repository), Teams Pro ($20 per seat a month, with shared agents) and custom Enterprise pricing. Sandboxes bill per running hour: $0.24 (regular), $0.47 (large) and $0.70 (xlarge).

### Does Letta support multi-agent setups?

Yes, in two ways. In the classic Letta API, memory blocks could be shared between agents. In Letta Code, a subagent gets a pointer to its parent's memory folder (release 0.34.19, PR 5193), and background dreaming runs as subagents. The Letta Code docs we read (8 December 2026) do not describe a separate multi-agent server mode, so check the current docs before you design around one.

### Which model does Letta use for memory and dreaming?

The model you pick with /model, using your own keys from /connect. Background dreaming workers can use only the models on an allowlist (Letta Code release 0.34.95, 7 December 2026, PR 6217). The release note does not list the models, so check the release or the /sleeptime settings on your install before you assume one.

### Do my model calls use Letta credits if I bring my own keys?

No. With your own keys (added with /connect in Letta Code), usage goes straight to your provider account instead of your Letta credits. Client-side tools, such as bash in Letta Code, run on your machine and cost no credits. Server-side tools on the Letta API cost $0.00015 per second of CPU time. Remote MCP tools run at the MCP provider, so they carry no Letta credit cost, and Letta's built-in tools are free except web search and fetch (Letta's pricing page, read 12 December 2026).

### Is there a Letta Code 2.0?

Not as of 12 December 2026. Letta Code's newest release is v0.34.98, published 8 December 2026 at 18:56 UTC (GitHub releases API, read 12 December 2026). The npm package @letta-ai/letta-code has the same latest tag, 0.34.98. The 100 most recent releases, back to v0.32.19 in late September, are all 0.3x tags, so searches for '2.0' most likely mean the memory and dreaming changes listed in this guide. Letta's deprecation notes say AgentFile (.af) import and export were removed.

### What is the Letta AgentFile (.af) format, and is it still supported?

AgentFile (.af) was Letta's file format for exporting an agent and importing it again. It is no longer supported in Letta Code: the letta-ai/letta-code README (read 11 December 2026) has a section titled 'AgentFile deprecation' that says export and import are deprecated and have been removed. Agent memory now lives in MemFS, a git repository of Markdown files, so the README's own guidance is the place to check for a replacement before you plan a move.

### How much does it cost to run Letta yourself?

Nothing from Letta. Letta Code is Apache 2.0 and free to run, and its pricing page (read 7 December 2026) says you pay your own model provider. Hosted plans are the only ones with fees: Pro is $20 a month, and cloud sandboxes bill $0.24 to $0.70 per running hour. The page lists no separate fee for the self-hosted App Server.

### How much does Letta cost for daily coding use?

Letta's pricing page (docs.letta.com/pricing, read 11 December 2026) gives rough usage tiers, not a price per task. Chat users often stay within the $20 of credits included with Pro. Limited coding users may fit within them. Casual coding users (a few hours a day) typically pay about $100 a month or more, and power users (long sessions, many parallel agents) often reach $200 a month or more. Coding and tool-heavy work spends credits faster. Free accounts can buy sandbox runtime credits without Pro at 1,000 credits = $1. Letta's own estimates; we did not measure them.

### Where is the Letta pricing page?

Use docs.letta.com/pricing. The address site.letta.com did not resolve when we checked on 9 December 2026, so links to it are dead. The page lists Free ($0), Pro ($20 a month), Teams Pro ($20 per seat a month) and custom Enterprise pricing, plus sandbox rates of $0.24, $0.47 and $0.70 an hour. It lists no fee for self-hosting.

### Can I self-host Letta?

Yes. Run letta server --backend local --listen ws://127.0.0.1:4500 to start the App Server on your own machine (Letta self-hosting docs, read 9 December 2026). Add --openai-api for an OpenAI-compatible endpoint (the Letta FAQ, read 8 December 2026). If you are coming from an older setup, note that Letta's deprecation notes say the open-source Docker image is no longer supported as a backend for Letta Code, and AgentFile (.af) import and export were removed.

### How do I run Letta in Docker?

Letta's deployment repo, letta-ai/letta-app-server-deployment, runs a Letta computer in a container. Its README (read 8 December 2026) lists Docker Compose and a Railway button, not Fly.io, and says the container connects out to Letta Cloud. The self-hosting docs (read 9 December 2026) say the Compose file exposes port 4500, creates volumes for /root/.letta and /workspace, and needs LETTA_APP_SERVER_TOKEN and a model key in .env. Copy .env.example to .env, then run docker compose up --build -d. Set LETTA_API_KEY to skip the sign-in link the logs print. This container is not a full local server; for that, run letta server on your own machine (see the self-hosting question). The Docker guide for the letta/letta image (read 11 December 2026) says that image 'is no longer an actively maintained or supported Letta product surface', so do not start a new deployment on it without checking that page first.

### Does Letta publish a memory benchmark score?

No, not for its memory. The Letta Code README and the letta server README (both read 12 December 2026) list no LoCoMo, LongMemEval or BEAM score. The only published number is from the 2025 sleep-time compute paper (Lin et al., arXiv 2504.13171, abstract read 12 December 2026): sleep-time compute cuts the test-time compute needed for the same accuracy by about 5x on Stateful GSM-Symbolic and Stateful AIME. Those are math tasks, not memory tests. To compare Letta with another system, run both on your own data.

