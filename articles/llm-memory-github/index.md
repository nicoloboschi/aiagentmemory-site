# GitHub Persistent Memory Projects for AI Assistants (2026)

> 20 GitHub projects that give an AI assistant persistent memory: license, stars, last push and self-hosting, as of 12 Dec 2026. Hindsight, Mem0, MemPalace.

Source: https://aiagentmemory.org/articles/open-source-memory-systems-compared/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (12 December 2026):** for GitHub projects that give an AI assistant persistent memory, start with Hindsight if you want every feature open source (MIT, 71,054 stars). Start with Mem0 for per-user memory in a chat app (Apache-2.0, 70,376 stars), and with MemPalace for a local, verbatim archive of coding-agent sessions (MIT, 60,919 stars). Stars show attention, not quality. The table below lists the open-source projects we checked, with license and last push.

The leading **open-source AI agent memory systems** on GitHub are Mem0, MemPalace, Hindsight, Graphiti, Cognee, Letta, LangMem, MemOS, Memori, Honcho, Basic Memory and Memobase. Most are Apache-2.0 or MIT, written in Python, and self-hostable with Docker. They differ in storage (vectors, graphs, files), in how much is truly open versus paid, and in what they're built for.

For the vendor scores on these projects and who ran each one, see the [agent memory leaderboard](/articles/agent-memory-leaderboard/).

If you want the most complete fully open option, it's **Hindsight**: its MIT server includes graph and temporal recall, consolidation and `reflect`, which Mem0 keeps on its paid Platform, and it leads Mem0 on the long-history BEAM benchmark by 9.8 points at 1M tokens and 15.5 at 10M (vendor-run). That lead is over Mem0 only: Cognee's README gives its own BEAM runs as 0.79 (100K) and 0.67 (10M) on a 0-1 scale, which is not comparable with Hindsight's figures. This page covers only open-source projects: repos, licenses, stars, languages and strengths. Star counts come from the GitHub API on **12 December 2026** (about 08:27 UTC); licences and last-push dates were re-checked the same day; the change column runs from our 26 October count. For hosted options and benchmarks, see the [LLM memory comparison](/articles/llm-memory-comparison/). For background, see [AI agent memory explained](/articles/ai-agent-memory-explained/).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What is an open-source AI memory system?

**An open-source AI memory system is a library or server, published under an open license, that stores what an LLM agent learns from conversations and work, then retrieves relevant memories into later prompts.** You can read the code, run it on your own infrastructure, and keep memory data under your control. Most also offer a paid hosted version.

## Open-source memory systems on GitHub: the table

| Project | Repo | License | Stars (12 Dec 2026) | Change since 26 Oct | Main language | Good at |
|---|---|---|---|---|---|---|
| Mem0 | [mem0ai/mem0](https://github.com/mem0ai/mem0) | Apache-2.0 | 70,376 | +2,537 | Python | Drop-in user, session and agent memory for chat apps; lowest tokens per retrieval in Mem0's own measurement |
| Hindsight | [hindsightai/hindsight](https://github.com/hindsightai/hindsight) | MIT | 71,054 | +17,087 | Python | Agents that learn over time; long histories; every feature open source, `reflect` |
| MemPalace | [MemPalace/mempalace](https://github.com/MemPalace/mempalace) | MIT | 60,919 | +1,175 | Python | Verbatim local archive of coding-agent sessions and files; no LLM needed |
| Cognee | [topoteretes/cognee](https://github.com/topoteretes/cognee) | Apache-2.0 | 33,965 | +1,197 | Python | Knowledge graphs from docs, code and conversations; runs without an LLM key |
| Graphiti | [getzep/graphiti](https://github.com/getzep/graphiti) | Apache-2.0 | 33,496 | +1,266 | Python | Temporal knowledge graphs where facts have validity windows |
| Supermemory | [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) | MIT (see note) | 32,177 | +776 | TypeScript | Memory + RAG + connectors behind one API; coding-agent plugins |
| TencentDB Agent Memory | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | MIT (LICENSE file) | 31,465 | +1,385 (since 29 Oct) | TypeScript | Shared team memory for coding agents through an LLM proxy: chat memory, skills, wiki, code graph |
| Letta | [letta-ai/letta](https://github.com/letta-ai/letta) / [letta-code](https://github.com/letta-ai/letta-code) | Apache-2.0 | 25,719 / 4,003 | +459 / +294 | TypeScript (letta-code) | Stateful agents that edit their own memory, skills and prompts |
| Memori | [MemoriLabs/Memori](https://github.com/MemoriLabs/Memori) | Apache-2.0 | 18,459 | +1,318 | Python | Memory on your existing SQL database through a wrapped LLM client |
| MemOS | [MemTensor/MemOS](https://github.com/MemTensor/MemOS) | Apache-2.0 | 12,624 | +520 | TypeScript (per GitHub) | Memory "operating system" with memory cubes, skill reuse, OpenClaw/Hermes plugins |
| Honcho | [plastic-labs/honcho](https://github.com/plastic-labs/honcho) | AGPL-3.0 | 8,468 | +689 | Python | Modeling users, agents and groups ("peers") over time |
| Basic Memory | [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | AGPL-3.0 | 4,915 | +554 | Python | Local markdown knowledge base shared by you and your AI over MCP |
| agent-memory | [tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory) | MIT | 3,731 | -1,001 | Python | Markdown files as the source of truth with a deletable local index on top; no API key |
| Mnemosyne | [mnemosyne-oss/mnemosyne](https://github.com/mnemosyne-oss/mnemosyne) | MIT | 3,814 | +293 | Python | One SQLite file and one pip install, no server; end-to-end encrypted sync between your own machines |
| Memobase | [memodb-io/memobase](https://github.com/memodb-io/memobase) | Apache-2.0 | 2,973 | +36 | Python | User profiles and event timelines for chatbots, low-latency reads |
| Microsoft Kernel Memory | [dluc/kernel-memory](https://github.com/dluc/kernel-memory) (moved from microsoft/kernel-memory) | MIT | 2,229 | -4 | C# | .NET memory and RAG; labeled a research project |
| LangMem | [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | MIT | 1,822 | +100 | Python | Memory tools and background manager for LangGraph agents |
| MemoryOS | [BAI-LAB/MemoryOS](https://github.com/BAI-LAB/MemoryOS) | Apache-2.0 | 1,636 | +23 | Python | Research system (EMNLP 2025 Oral) for personalized agent memory |
| Leviathan | [elstongun/leviathan](https://github.com/elstongun/leviathan) | Apache-2.0 | 890 | +29 | Rust | Searching big record sets (logs, exports, tables) from an agent, in one binary |
| OKF Agent Memory | [okf-memory/okf-agent-memory](https://github.com/okf-memory/okf-agent-memory) | MIT | 890 | +51 | Go | Git-versioned project memory for coding agents, as files in the repo |

Stars are from the GitHub REST API, collected 12 December 2026 at about 08:27 UTC, one pull for every row. GitHub shows no licence for TencentDB Agent Memory and Memori (it reads their files as "NOASSERTION"); the table uses the LICENSE files themselves, which say MIT and Apache-2.0 (read 8 December 2026). For the same projects with PyPI and npm download counts, see [agent memory statistics](/articles/agent-memory-statistics/). For the memory libraries alone, with licences, forks and download counts from one pull, see [memory library statistics](/articles/memory-library-statistics/). The change column runs from the 26 October count to 11 December (47 days). TencentDB Agent Memory's change runs from its 29 October count. Letta's row shows the `letta` repo and `letta-code`, as before.

**Growth since 26 October (47 days):** Hindsight added 17,087 stars (+32%), more than the next five projects together (Mem0, TencentDB Agent Memory, Memori, Graphiti and Cognee, about 7,700). The fastest-growing small project by percentage is Basic Memory (+557, +12.8%). tigerless-labs' agent-memory lost 1,001 stars (-21%), and Memori gained 1,318.

Stars measure attention, not quality. LangMem has few stars because it ships as part of the LangChain ecosystem; Letta's older `letta` repo holds most of its stars while new work happens in `letta-code`.

**Check the last commit, not only the star count.** Three of the repos above are quiet: [Memobase](https://github.com/memodb-io/memobase) has had no push since 11 January 2026, Microsoft's Kernel Memory none since 8 June 2026, and [MemoryOS](https://github.com/BAI-LAB/MemoryOS) none since 7 July 2026. The old `letta-ai/letta` repo moves rarely (last push 18 October 2026), but that is deliberate: work happens in `letta-code`. [Memori](https://github.com/MemoriLabs/Memori) has had no push since 3 October 2026. Everything else in the table was pushed within the last month. One project with a familiar name, [Memary](https://github.com/kingjulio8238/Memary), hasn't had a commit since October 2024.

## Verbatim text or extracted facts: what the tests show

Several projects in the table keep text as written (MemPalace, agent-memory, Basic Memory, OKF Agent Memory). Others, such as Mem0, Cognee and Hindsight, extract facts with an LLM when they write. Which works better is still open. In Hindsight's 7 December 2026 test on one model (Claude Haiku 5.5, Vectorize-run), its extraction memory and a raw log with search tied on accuracy, and the raw log was slower on chat questions. Bao et al. (arXiv 2610.30755) reached a similar result on short conversation benchmarks. The case for extraction is long histories and cost that grows with the log. The full comparison, with the numbers, is in [RAG vs agent memory](/articles/rag-vs-agent-memory/#is-a-raw-log-with-search-enough).

## How open is "open source"? Read the fine print

Several projects are **open core**: the repo is open, but some features or the best-performing version are paid. Check these before you build on one.

- **Mem0:** its v3 migration guide says graph memory "is removed from the open-source SDK" and "is not being replaced by an OSS equivalent". It is now a Mem0 Platform feature (read 7 December 2026). The open-source SDK is Apache-2.0 and is the version this table counts.
- **Zep:** the getzep/zep repo now holds examples and integrations for Zep Cloud, not the server (README, 6 December 2026). **Graphiti** is the open-source part; Zep itself is a managed service.
- **Supermemory:** the repo is MIT, but its self-hosting docs say the local server's "source is not in the public repository." It's a free binary under a "lite license," not code you can build.
- **Cognee:** the core is Apache-2.0, but running the graph store on Postgres is a demo; "the production-ready version is available as a licensed product." Its changelog's newest release, v1.6.12 (4 December 2026), moves SQLite and Ladybug off object stores and adds Azure Blob Storage (docs.cognee.ai/changelog, read 10 December 2026).
- **Letta:** the Letta V1 API server is retired to an `archive` branch. Current development is the Letta Code harness, which defaults to Letta Cloud but has a local backend.
- **Hindsight:** MIT, with no open-core split: graph, temporal recall, consolidation, `reflect` and mental models are all in the open-source server. Its pricing page lists self-hosting as free with no usage limits. The paid part is the managed cloud.
- **AGPL projects (Honcho, Basic Memory):** free to self-host, but if you modify them and offer them as a network service, AGPL-3.0 requires you to publish your changes. Many companies' legal teams treat AGPL differently from MIT or Apache.
- **Open licence, closed format:** even the MIT and Apache projects store memory in their own shape, and none reads another's. Letta exports `.af` agent files, Hindsight exports a bank as a transfer ZIP another Hindsight instance restores, Mem0 exports through its API; moving between them means an adapter or re-ingestion. Hindsight has a partial open format too: its experimental Observation Tree (v1.2.2, 19 November 2026) writes a bank's observations as Markdown files, one per topic, in Open Knowledge Format, the format the OKF Agent Memory project above also uses. The transfer ZIP is still Hindsight's own. The proposals to fix that are compared in [is there a standard format for agent memory?](/articles/open-agent-memory-format/)
- **Source-available, not open source:** [aoci-code](https://github.com/aoci-spec/aoci-code) (3,253 stars) keeps a Git-versioned map of a codebase and database schema for coding agents to read, and is often listed with the projects above. Its licence is the Functional Source License 1.1 with an MIT future grant, so you may read and use the code but not compete with it until the grant converts two years after each release. That is a different thing from the MIT and Apache repos in the table, and it is worth knowing before you build a product on it.

## What each open-source memory system is built for

### Mem0

Extracts facts from conversations and stores them per user, session or agent. Runs as a library (local Qdrant and SQLite by default), a Docker server (Postgres + pgvector), or Mem0's cloud. Hybrid BM25 and entity search need the `[nlp]` extra. Good first choice for chat personalization. More in [what is Mem0](/articles/what-is-mem0-ai/) and [Mem0 alternatives](/articles/mem0-alternatives-compared/).

### Hindsight

Built by Vectorize. Organizes memory into world facts, the agent's experiences, consolidated observations and mental models, with `retain`, `recall` and `reflect` operations. Recall runs semantic, BM25, graph and temporal search in parallel. Ships as Docker, pip, Helm or an embedded Python package, with clients for Python, Node.js, Go and a CLI, and a built-in MCP server. It works with 25+ LLM providers, local ones included, and has 60+ integrations, including one Coding Agents package for 22 CLI agents (Claude Code, Codex, Cursor, Copilot and more). Its opt-in Memory Defense scans every retain against 45 secret and PII patterns and redacts or blocks a match before it is stored. Described in the paper [Hindsight is 20/20](https://arxiv.org/abs/2512.12818).

Its strongest case is long histories: on BEAM it scores 73.9 at 1M tokens against Mem0's 64.1, and 64.1 at 10M against Mem0's 48.6. Mem0's own [comparison page](https://mem0.ai/compare/mem0-vs-hindsight) lists the Mem0 numbers. Cognee's README self-reports 0.79 (100K) and 0.67 (10M) on a 0-1 scale, from its own exploratory runs. On LongMemEval it reports 94.6. The costs: by Mem0's measurement it returns 3.6x to 6.5x more context per retrieval than Mem0 (23.9K against 6.7K tokens on LongMemEval, 43.6K against 6.7K on BEAM 1M; you set `max_tokens`), writes call an LLM twice (retain and consolidation), and its README says it may be overkill for simple workflows. See [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

Since v1.3.0 (24 November 2026) its knowledge banks also hold documents: PDFs and other files are stored as written and searched without an LLM at ingest. In Vectorize's own runs it ranks first on LegalBench-RAG (87.2). A knowledge bank does not learn about people or connect chats; that is the memory bank's job. See [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

### MemPalace

Stores conversations and project files verbatim, sorted into wings and rooms, and searches them locally with BM25 and vectors over ChromaDB. No LLM or API key needed. Ships auto-save hooks for Claude Code, Codex CLI and Cursor. Its LongMemEval figure (96.6% recall@5) is retrieval recall, not answer accuracy. See [MemPalace](/articles/mempalace-ai-memory-system/) and [Mem0 vs MemPalace](/articles/mem0-vs-mempalace/).

### Graphiti

Builds temporal knowledge graphs: entities, facts with validity windows, and the raw episodes they came from. Old facts are invalidated, not deleted, so you can query past states. Needs a graph database (Neo4j, FalkorDB or Amazon Neptune). Its Kuzu driver was removed in version 0.32.0 (November 2026, per its release notes). Its first 1.0 release candidate, 1.0.0rc1 (a prerelease, published 9 December 2026), has breaking API changes: group IDs become required on ingestion, reads, updates, deletes and search. Read its migration guide before you move from 0.x (GitHub releases API, read 12 December 2026). Includes REST and MCP servers with no authentication; since 0.31.2 the servers listen on localhost only by default, per its release notes ([running Graphiti in Docker](/articles/zep-memory-docker/)). See [Zep alternatives](/articles/zep-alternatives/) and [knowledge graphs for AI memory](/articles/ai-memory-knowledge-graph/).

### Cognee

Turns text, code and conversations into a graph plus vector index, with file-based defaults (SQLite, LanceDB, LadybugDB) so it runs with no setup. Version 1.6.0 (September 2026) added keyless workflows using local models, and 1.6.6 (29 October) added [open-source conflict review](/articles/cognee-alternatives/#conflict-handling-in-open-source-cognee-166): it flags facts that disagree and lets a user pick the one to keep. It has plugins for Claude Code, Codex and OpenClaw. See [Mem0 vs Cognee](/articles/mem0-vs-cognee/) and [Cognee alternatives](/articles/cognee-alternatives/).

### Supermemory

The main repo is TypeScript and MIT licensed, and its plugins for Claude Code, Cursor, Codex, OpenCode and OpenClaw are separate open-source repos. The memory engine you self-host is the free local binary noted above, not code from the repo. See [Supermemory explained](/articles/supermemory-long-term-ai-memory-as-a-service/).

### Letta

From the authors of [MemGPT](https://arxiv.org/abs/2310.08560). Letta Code agents keep memory in MemFS, a git-backed filesystem, and rewrite their own memory, skills and prompts. Best when you want the whole agent runtime, not just a memory layer. See [Letta alternatives](/articles/letta-alternatives/).

### LangMem

Memory tools an agent calls during a conversation, plus a background manager that extracts and consolidates memories, on top of LangGraph's store. Least effort if you already run LangGraph. See [LangChain memory with LangGraph](/articles/chatbot-with-memory-langgraph/). For a head-to-head with Hindsight, see [LangMem vs Hindsight](/articles/langmem-vs-hindsight/).

### Smaller and specialized projects

- **Honcho**: peer-centric memory with background reasoning, on Postgres + pgvector. Since 3.5.0 (30 October 2026) its conclusions cite the messages they came from. See [Honcho LLM memory](/articles/honcho-llm-memory/#honcho-350-conclusions-cite-their-messages), and [Mem0 vs Honcho](/articles/mem0-vs-honcho/) for what each one runs when self-hosted (Honcho ships with auth off).
- **MemOS**: memory cubes, async ingestion, local SQLite plugins for OpenClaw and Hermes Agent. See [MemOS vs Hindsight](/articles/memos-vs-hindsight/).
- **TencentDB Agent Memory**: a proxy between coding agents (Claude Code, Codex, OpenClaw) and their LLM that turns sessions, documents and code into shared chat memory, skills, a wiki and a code graph, with a Memory Hub panel for team access. Version 2.0.3 (26 October 2026) added default session bindings and Word/Excel/PowerPoint/PDF wiki imports, and fixed a proxy that could not recover from a Redis outage. See [TencentDB Agent Memory](/articles/tencentdb-agent-memory/).
- **Memori**: stores agent state in your own database ("BYODB"); its older home was GibsonAI. See [Memori's storage, extraction and benchmark caveats](/articles/llm-memory-comparison/#honcho-memos-and-memori).
- **Basic Memory**: plain markdown files plus a local SQLite index, exposed over MCP.
- **Mnemosyne**: everything lives in one SQLite file, searched with sqlite-vec for vectors and FTS5 for keywords, in three tiers: working memory that is injected before the LLM call and expires, episodic memory for the long term, and a temporal triple store with version chains. Ships an MCP server, a native OpenClaw provider and a Hermes Agent plugin that is on by default. Its sync between your own machines encrypts content client-side, so the remote server sees only event IDs, timestamps and device IDs. It is also unusually careful with its own numbers: it withdrew a 98.9% LongMemEval figure in September 2026 because no methodology or run log for it existed, and labels its BEAM scores as measured on v3.0.0 (May 2026) and not re-run since. A side-by-side with the system its README ranks above it is in [Mnemosyne vs Hindsight](/articles/mnemosyne-vs-hindsight/).
- **Memobase**: a profile and event timeline per user, built on FastAPI, Postgres and Redis. No commits since January 2026.
- **agent-memory** (tigerless-labs): markdown files are the store and the SQLite index beside them is a cache you can delete and rebuild. Recall answers with file paths and one-line abstracts rather than pasted text, so the agent opens only what it needs, and a background pass consolidates while deletions wait for your confirmation. No API key, and the store stays greppable and git-able.
- **Leviathan**: a single Rust binary that indexes JSONL, CSV, SQLite or any database CLI's output for full-text search, so an agent asks in plain words instead of grepping. Its README reports a median 436 tokens per answer at 1M records on one synthetic maintenance log, which is a vendor benchmark on a dataset of its own making. Closer to agent-facing search than to memory that is written as the agent works.
- **OKF Agent Memory**: keeps project knowledge as Google's Open Knowledge Format files inside the repo, with a capped `AGENTS.md` for rules that must always load and on-demand BM25 search for everything else. Go, no dependencies, MCP server included.

## What is an LLM memory bank?

**A memory bank is an isolated store of memories for one user, agent or project.** The idea goes back to [MemoryBank](https://arxiv.org/abs/2305.10250) (Zhong et al., 2023), which added long-term memory to chatbots and used a forgetting mechanism inspired by the Ebbinghaus forgetting curve. Today the word shows up in three places:

- **Hindsight** calls each isolated store a bank, with strict isolation between banks.
- **Google's Vertex AI Agent Engine** has a managed Memory Bank; see [Vertex AI Agent Engine Memory Bank](/articles/vertex-ai-agent-engine-memory-bank/).
- **Coding-agent "memory bank" setups** keep project notes in markdown files that the agent reads at the start of each session. Anything saved there loads into every later session, including a rule planted by a web page the agent read; how often that works on Claude Code and OpenClaw is on [AI coding agent memory](/articles/ai-coding-agent-memory/).

People searching GitHub for "awesome LLM memory" lists will find several, but as of October 2026 the ones we checked were small (under 10 stars). The repos in the table above are a better starting point.

## How to try an open-source memory system in ten minutes

Cognee's quickstart runs fully local, with no API key:

```python
# pip install "cognee[gliner]"
import asyncio
import cognee

async def main():
    # Extracts a small graph and embeds the text with local models
    await cognee.remember(
        "Marie Curie was born in Warsaw and worked at the University of Paris.",
        dataset_name="local_quickstart",
    )
    results = await cognee.recall(
        "Where was Marie Curie born?",
        datasets=["local_quickstart"],
    )
    for result in results:
        print(result)

asyncio.run(main())
```

To pick a repo for production, run through this list:

1. **Check the license** against how you'll ship (internal tool, SaaS, on-prem product).
2. **Check what's gated**: read the pricing page for features that are cloud-only. The plan prices and limits for Mem0, Zep, Supermemory and Hindsight are side by side in [ai memory pricing](/articles/ai-memory-pricing-compared/).
3. **Check activity**: recent commits, open issues and release notes in the last 90 days.
4. **Check dependencies**: Postgres only, or also a graph DB, Redis and a vector DB?
5. **Check the LLM cost per write**: most systems call an LLM on every memory add.
6. **Run your own test**: 20-50 real questions on your data, with two candidates.

For a decision guide by use case, see [the best AI memory framework for your agent](/articles/best-ai-memory-framework/).

For how to test these systems yourself, and why a score moves with the harness, see [LLM memory evaluation](/articles/llm-memory-evaluation/).


## FAQ

### Are there GitHub projects for persistent memory for an AI assistant?

Yes, about twenty. The table above lists 20 open-source projects with their license and stars as of 12 December 2026 (GitHub API, about 08:27 UTC). The most starred are Mem0 (70,376), Hindsight (71,054, MIT) and MemPalace (60,919). If you want memory kept as plain files you can read and edit, look at Basic Memory (AGPL-3.0, Markdown files) and OKF Agent Memory (MIT, git-versioned files in the repo). Stars show attention, not fit: run two or three of them on your own data before you pick one.

### Is claude-mem an open-source GitHub memory project?

Yes. claude-mem (thedotmack/claude-mem) is Apache-2.0. Its repo describes it as a plugin that captures what a coding agent does in a session, compresses it with AI and injects relevant context into future sessions, for Claude Code, OpenClaw, Codex, Gemini, Hermes and others. It is a plugin for coding agents, so it sits outside the table above. GitHub API, read 12 December 2026 at 13:50 UTC: 122,664 stars, not archived, last push 12 December at 03:43 UTC. The compression step calls a model on your sessions, so it has a model cost. Install steps and costs are on our claude-mem page.

### What is OpenViking, and is it a memory project?

OpenViking (volcengine/OpenViking) describes itself as a self-evolving context database for AI agents that unifies agent memory, knowledge RAG and skills. GitHub API, read 12 December 2026 at 13:50 UTC: 43,579 stars, AGPL-3.0, not archived, last push 11 December. Under AGPL, a modified copy run as a network service must publish its changes. Memory is one of its three jobs, so it sits outside the table above. Our OpenViking page covers what it stores and its limits.

### What is the most popular open-source AI memory system on GitHub?

As of 12 December 2026, 08:27 UTC, Hindsight (hindsightai/hindsight) has the most GitHub stars of the dedicated memory projects at 71,054, just ahead of Mem0 (70,376), then MemPalace (60,919), Cognee (33,965), Graphiti (33,496) and Supermemory (32,177). The lead is 678 stars on the 08:27 UTC pull, up from 376 on the 11 December evening pull. The two swapped places during 11 December: Mem0 was ahead on the 05:00 UTC pull. Hindsight is growing fastest: 17,087 new stars since 26 October, more than the next five projects combined (about 7,700). Stars measure attention, not quality or fit.

### Which open-source memory system is growing fastest on GitHub?

Between 26 October and 12 December 2026 (GitHub API, 08:27 UTC pull), Hindsight gained 17,087 stars (+32%), Mem0 2,537, TencentDB Agent Memory 1,385 (since 29 October), Memori 1,318, Graphiti 1,266 and Cognee 1,197. The 26 October counts are from this page's earlier table; the changes are the 12 December counts minus those. tigerless-labs/agent-memory lost 1,001 stars in that time (-21%), 322 of them since 11 December; we did not check why.

### Which GitHub agent memory tools run fully local on one machine?

Mnemosyne ships as one SQLite file and one pip install, with no server. Basic Memory keeps a local Markdown knowledge base. MemPalace is a local archive that needs no LLM. Hindsight runs in Docker with a built-in Postgres and can use local models through Ollama, LM Studio or llama.cpp. Sources: the table below and Hindsight's README.

### Which open-source memory systems are fully open, with no paid-only core?

Hindsight, Graphiti, LangMem, MemPalace, Letta Code and Cognee's core can all be self-hosted from source under Apache-2.0 or MIT. Hindsight is the most complete of these: graph, temporal recall, consolidation and reflect are all in its MIT server. Its Memory Defense scan is opt-in per bank. Watch for open-core limits: Mem0 moved graph memory to its paid platform, Cognee's Postgres graph backend is a demo with a licensed production version, and Supermemory's local server is a free binary whose source isn't public.

### Is there one GitHub repo that holds the whole AI memory?

No single open-source project covers every job. Each row in the table above covers part: Mem0 stores facts about users (Apache-2.0, 70,376 stars, 12 December 2026), Cognee builds graphs from documents and chats, Basic Memory keeps Markdown files. Hindsight (MIT, 71,054 stars) is the widest of the set in one server: agent memory, a knowledge bank for files (v1.3.0) and a Coding Agents package for 22 CLI agents. Its limits: it has no Google Drive, Gmail or Notion connectors, and each write calls an LLM.

### What is an LLM memory bank?

A memory bank is an isolated store of memories for one user, agent or project. The term comes from the MemoryBank paper (Zhong et al., 2023) and is used by Hindsight (memory banks), Google's Vertex AI Agent Engine (Memory Bank) and several coding-agent setups that keep project notes in markdown files.

### Can I self-host Honcho, and is its license a problem?

Yes. Honcho is free to self-host under AGPL-3.0 (its GitHub licence field, checked 12 December 2026; the repo is not archived). If you change it and offer it as a network service, the license requires you to publish your changes, which some legal teams treat differently from MIT or Apache. Its stack is Postgres with pgvector, and it ships with auth off, so put it behind your own access control.

### Mem0 or Honcho: which is easier to self-host?

Both run on Postgres with pgvector. Mem0 is Apache-2.0 and its open-source server defaults to Postgres with pgvector storage. Honcho is AGPL-3.0, its stack is Postgres with pgvector, and it ships with auth off, so you add your own access control before exposing it. Mem0 is the more permissive license; Honcho is the one for peer-centric modelling.

### Is Mem0 open source, and can I self-host it?

Yes. The mem0ai/mem0 repo is Apache-2.0 (GitHub API and README, checked 7 December 2026). The library defaults to local Qdrant and the self-hosted server to Postgres with pgvector. Both default to OpenAI's text-embedding-3-small (Mem0 open-source overview, checked 7 December 2026). Its v2-to-v3 migration guide says graph memory 'is removed from the open-source SDK' and is now a Mem0 Platform feature (docs.mem0.ai/migration/oss-v2-to-v3, read 7 December 2026).

### Is Hindsight fully open source?

Its server is MIT-licensed (README, checked 5 December 2026) and includes graph and temporal recall, consolidation, reflect and mental models, with no open-core split. Self-hosting is free with no usage limits, per its pricing page (re-checked 10 December 2026). The paid parts are Hindsight Cloud and Memlake, the storage engine that runs on Enterprise only and is not in the open-source version. Two limits: it returns more context per retrieval than Mem0 by default, and each write calls an LLM.

### Which GitHub memory tool should I try first?

It depends on the job. For user memory in a chat app, Mem0 (Apache-2.0, 70,376 stars). For agents that learn over long histories, Hindsight (MIT, full server, 71,054 stars). For a local, verbatim archive of coding-agent sessions with no LLM needed, MemPalace (MIT, 60,919 stars). Stars were collected from the GitHub API on 12 December 2026, about 08:27 UTC. They show attention, not quality.

### Which open-source memory system has the best benchmark scores?

No single system wins every test, and every score here is vendor-run. Mem0's team made and ran DolphinBench (arXiv 2609.24971). In its Hermes setup with GPT-5.6-Luna, Mem0 scores 70.67% task accuracy, 1.2 points ahead of Hindsight at 69.50%. Hindsight's team disputes the 69.50 figure: it says the setup never let recalled memory reach the agent. Its own run on Claude Haiku 5.5 scores 71.3%, a different model, so the two don't compare. On its own pages, Hindsight reports 94.6 on LongMemEval S and 73.9 on BEAM 1M. Mem0's comparison page lists Mem0 at 94.4 on LongMemEval and 64.1 on BEAM 1M. Cognee's README self-reports 0.79 on BEAM 100K and 0.67 on BEAM 10M, on a 0-1 scale. Read the agent memory leaderboard before you trust one table.

### Is a verbatim or file-based memory better than one that extracts facts?

It depends on the test. Hindsight's 7 December 2026 post (run by its team) found its fact-extracting memory tied a raw log with search: 71.3% against 70.3% on 600 chat-recall questions, and 91.8% against 92.0% on help-desk tickets. The raw log's cost per ticket grew with history until it was 40% above Hindsight's. An October 2026 arXiv paper (Bao et al.) found plain RAG over raw chat history ranked first against several memory systems on short conversation tests. Verbatim tools such as MemPalace, agent-memory and Basic Memory keep the text as written; run both styles on your own questions.

### Which open-source memory works with Ollama and SQLite?

Mnemosyne is the simplest: one SQLite file and one pip install, with no server. Hindsight runs against local models through Ollama, LM Studio or llama.cpp; its self-hosted server needs PostgreSQL, and an embedded option runs without a separate server. Cognee uses file-based defaults (SQLite and LanceDB) and runs with local models and no API key. Basic Memory keeps Markdown files with a local SQLite index.

### Which GitHub projects add persistent memory to an AI assistant or AI model?

The table on this page lists the open-source projects that keep memory between sessions, with licence, stars and last push date from the GitHub API (12 December 2026). For a memory layer you can run yourself, start with Hindsight (MIT, runs in Docker, 71,054 stars), Mem0 (Apache-2.0, 70,376 stars) or MemPalace (MIT, 60,919 stars). For fully local setups with no separate server, see the Ollama and SQLite answer above. Stars show attention, not quality.

### How do Mem0, Graphiti and Letta compare on GitHub?

On the 12 December 2026 pull (about 08:27 UTC): Mem0 has 70,376 stars (Apache-2.0, last push 11 December), Graphiti 33,496 (Apache-2.0, last push 11 December) and Letta 25,719 for the letta repo (Apache-2.0, last push 18 October). Letta's active work is in letta-code (4,003 stars, pushed 12 December), so the quiet main repo is deliberate. The three are different kinds of project: Mem0 is a memory library, Graphiti a graph framework that needs a graph database, and Letta a full agent runtime. Pick by the job, not the star count.

