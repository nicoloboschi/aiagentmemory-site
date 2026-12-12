# Honcho Memory: What It Is, Price and Self-Hosting (2026)

> Honcho memory from Plastic Labs, an AGPL-3.0 memory service for AI agents. Price ($2 per 1M tokens), self-hosting, the LLM it needs, and 3.8.0 (Dec 2026).

Source: https://aiagentmemory.org/articles/honcho-llm-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Honcho** is an open-source memory service for LLM agents, built by Plastic Labs. Instead of only storing extracted facts, it **reasons about the people and agents in your conversations**. You save messages; a background worker derives conclusions about each participant; then you ask Honcho what it knows, in plain language or as prompt-ready context.

In short: Honcho memory is a peer model, not a fact list. It is AGPL-3.0, self-hostable on Postgres with pgvector, priced at $2 per million ingested tokens on the managed service, and built into Hermes Agent as a memory provider. The latest server is **3.8.0** (4 December 2026). It needs an LLM key to start; by default that is OpenAI's gpt-5.4-mini. If you want a permissive license, Hindsight (MIT) is the closest alternative: it reports 73.9 on BEAM 1M against Honcho's 61.8, each from its own vendor's run, and its whole server is open source.

## Honcho at a glance (checked 12 December 2026)

| Fact | Value | Where it comes from |
|---|---|---|
| Server licence | AGPL-3.0 | GitHub README (read 9 Dec 2026) |
| Latest server release | v3.8.0, 4 December 2026; still the newest release on 12 Dec | GitHub releases API (read 12 Dec 2026) |
| Managed ingestion | $2.00 per 1M tokens stored, covering storage and reasoning | honcho.dev home page (read 12 Dec 2026) |
| Managed reads | `context()` is free and unlimited; the home page says about 200 ms | honcho.dev home page (read 12 Dec 2026) |
| New-account credit | $5 at sign-up, then $5 a month once a card is on file | honcho.dev home page (read 12 Dec 2026) |
| Self-hosting needs | Postgres with pgvector and one LLM key; the default LLM is OpenAI's gpt-5.4-mini | v3.8.0 `.env.template` and README (read 5 to 6 Dec 2026) |

This page covers Honcho's data model, how its reasoning pipeline works, the Python SDK, self-hosting, what changed in 3.4, 3.4.1 and 3.5.0, pricing and its benchmark claims. Source read dates, by source: the GitHub README, releases and the v3.4.0 to v3.8.0 release notes (5 to 11 Dec 2026); the honcho.dev home page and evals page (6 to 11 Dec; the honcho.dev/pricing address still returned 404 on 9 Dec); PyPI honcho-ai (2.11.0 on 4 Dec, still the latest on 11 Dec); the GitHub API for stars (8,469 at about 03:16 UTC on 12 Dec). The Hindsight BEAM 100K figure is 73.4, the number on its benchmark site (checked 11 Dec); an earlier version said 75.

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What is Honcho?

**Honcho is memory infrastructure for stateful agents. It stores messages and events on sessions, reasons over them asynchronously, and maintains a representation of every participant, called a peer. Agents query those representations, search history, or ask natural-language questions such as "what learning style does this user respond to?"**

Its README describes it as memory for agents "that understand changing people, agents, groups, projects, and ideas over time." The server is a FastAPI app, licensed **AGPL-3.0**, at version 3.8.0 (4 December 2026, still the newest release on 12 December 2026 per the GitHub releases API), with 8,469 GitHub stars on 12 December 2026 (GitHub API, about 03:16 UTC). The Python SDK is `honcho-ai` (2.11.0 on PyPI, 5 December 2026) and the TypeScript SDK is `@honcho-ai/sdk`.

The emphasis is **user modeling** rather than retrieval. Most memory layers answer "which stored facts match this query?" Honcho also tries to answer "what kind of person is this, and what do they likely want?"

## Honcho's data model: workspaces, peers and sessions

| Concept | What it is |
|---|---|
| **Workspace** | Top-level container that isolates one app or use case (formerly "App") |
| **Peer** | Any participant, human or AI agent (formerly "User") |
| **Session** | A conversation; many-to-many with peers |
| **Scope** | A named group of sessions that limits what recall can see |
| **Message** | One unit of data: a chat turn, an event, or an ingested document chunk |

The **peer model** is Honcho's distinctive choice. Humans and agents are both first-class, sessions can have many of each, and you can configure which peers observe which. Internally, observations live in collections keyed by an `(observer, observed)` pair, so Honcho can hold both a peer's view of itself and **peer X's understanding of peer Y**. That matters for multi-agent setups where agents shouldn't share everything.

## How Honcho's memory pipeline works

Honcho splits into two services, per its architecture section:

- **Storage** is synchronous: workspaces, peers, sessions and messages, written through the API.
- **Insights** is asynchronous: a background worker called the **deriver** consumes a queue and produces conclusions, representations, summaries and peer cards. It also runs **dreaming**, a background consolidation task.

The loop the README describes:

1. **Store** conversations, events, documents or tool traces as messages on a session.
2. **Reason.** The deriver processes the queue and updates peer representations.
3. **Query.** Ask for context, search results, a representation, or a natural-language answer.
4. **Inject** the result into any LLM call.

What you can read back:

- **Conclusions**: deductive and inductive statements Honcho has derived about a peer. Since 3.5.0, explicit conclusions list the messages they came from.
- **Representations**: low-latency snapshots of what Honcho knows, optionally per session.
- **Peer cards**: compact identity summaries.
- **Session context**: prompt-ready bundles with summaries, sized to a token budget.
- **Chat endpoint** (the "dialectic" settings in the config): a reasoning model that answers questions about a peer, at a reasoning level from `minimal` to `max`.

Because reasoning is asynchronous, new messages take a moment to show up in chat answers. The docs suggest the representation endpoint for low-latency reads. Search over messages is hybrid BM25 plus vector.

## Using Honcho from Python

This follows the README quickstart as of 5 December 2026 (`honcho-ai` 2.11.0):

```python
import os
from honcho import Honcho
from openai import OpenAI

honcho = Honcho(
    workspace_id="tutoring-app",
    api_key=os.environ["HONCHO_API_KEY"],  # self-hosted: base_url="http://localhost:8000"
)

student = honcho.peer("student-42")
tutor = honcho.peer("tutor")
session = honcho.session("lesson-1")

session.add_messages([
    student.message("Can you explain fractions with a picture? Text walls lose me."),
    tutor.message("Sure, let's draw a pizza cut into eight slices."),
])

# Natural-language question about the peer (answered by Honcho's reasoning)
print(student.chat("How does this student prefer to learn?"))

# Prompt-ready context for the next turn, capped at a token budget
context = session.context(summary=True, tokens=4_000)
reply = OpenAI().chat.completions.create(
    model="gpt-4o-mini",
    messages=context.to_openai(assistant=tutor),
)
print(reply.choices[0].message.content)
```

`peer.search(...)`, `peer.representation(...)` and `peer.card()` give the other read paths, and `honcho.chat(...)` asks a question across the whole workspace instead of one peer. `student.chat(..., target=tutor)` asks what one peer knows about another. A `to_anthropic()` formatter exists alongside `to_openai()`.

## Self-hosting Honcho

Three ways to run it:

1. **Managed** at api.honcho.dev. Each organization gets its own dedicated Honcho instance, per the README.
2. **Local stack with the CLI**: `uv tool install honcho-cli`, then `honcho start --setup`. It writes your LLM provider key and starts the API, the deriver, Postgres and Redis in Docker.
3. **From source**: clone the repo, copy `docker-compose.yml.example` and `.env.template`, add LLM keys, and run `docker compose up`.

Which setting changes which part, from the README's configuration section (read 6 December 2026):

| Part | What it does | Setting prefix |
|---|---|---|
| Deriver | Reads queued messages and writes conclusions | `DERIVER_MODEL_CONFIG__` |
| Dialectic chat | Answers `peer.chat()` questions at each reasoning level | `DIALECTIC_LEVELS__` |
| Summaries | Session summaries used by `session.context()` | `SUMMARY_` |
| Dreaming | Background consolidation | `DREAM_` |

`LLM_OPENAI_API_KEY` is the one key the default setup needs. To send one part to OpenRouter or another OpenAI-compatible server, set that part's `__MODEL` and `__OVERRIDES__BASE_URL` values. The README says the models must support tool calling.

Honcho needs **PostgreSQL with pgvector**. Its LLM defaults at the v3.8.0 tag are all OpenAI: `gpt-5.4-mini` for the deriver, summaries, dialectic chat at every reasoning level and dreaming, and `text-embedding-3-small` for embeddings. Each part can be reconfigured, and the template shows how to point one at OpenRouter or another OpenAI-compatible endpoint. Running a self-hosted instance means paying for those LLM calls on your own keys.

The **AGPL-3.0** license is worth checking with your legal team. It requires you to share source changes if you offer a modified Honcho to users over a network.

## Integrations for coding agents

Honcho's README (read 5 December 2026) lists first-party plugins for **Claude Code, Codex, OpenCode, Kilo Code, OpenClaw, Pi** and the DeepSeek Harness, and it's built into **Hermes Agent** as a memory provider (`hermes memory setup`). Its `honcho-cli` installer sets up the Claude Code, Hermes, OpenClaw and Pi plugins, and the Codex MCP server and skill. The plugins read one `~/.honcho/config.json`, so pointing two tools at the same workspace gives them shared memory. Cursor and Grok Bot are named in the README's use-case table, and a hosted MCP server at mcp.honcho.dev covers other clients. [Hindsight](https://github.com/vectorize-io/hindsight) covers the same ground with one Coding Agents package for Claude Code, Codex, Cursor, Copilot and other CLI agents (one bank per repo, shared by all of them), an MCP server and 60+ integrations in total. See [Hermes Agent memory](/articles/hermes-agent-memory/) and OpenClaw memory for how Honcho compares with other providers there.

## What changed in Honcho 3.4

Honcho 3.4.0 shipped on 22 October 2026. The changes that affect memory, from the [release notes](https://github.com/plastic-labs/honcho/releases/tag/v3.4.0):

| Change | What it does | Default |
|---|---|---|
| Named-scope API keys | A key bound to one scope can only recall from and write into that scope's sessions. Useful when one agent or tenant must not see the rest of a workspace. | New keys only; older servers reject them |
| `uid` on workspaces, peers and sessions | A fixed internal id next to your chosen `id`, so references survive if names become renameable | Additive, no migration |
| Dreamer working memory | The dreamer sees its remaining tool budget, a brief of how memory is laid out, and keeps capped notes between dreams; deduction and induction get separate iteration limits | Off (`DREAM_BRIEF_ENABLED`, `DREAM_NOTES_MODE` and others) |
| Stricter deriver | Malformed model output is retried and then fails, instead of being dropped silently as "nothing learned" | On |
| Database migration | Adds a counter and five partial indexes built `CONCURRENTLY`; one needs the `btree_gin` extension | Runs on upgrade |

For self-hosters, the migration is the part to plan. The index builds wait for open transactions on the queue table and fail after 60 minutes; on a large or busy database, the notes say to build the indexes ahead of time with the statements in the troubleshooting guide. Scoped keys are minted with `scripts/generate_jwt.py` on self-hosted instances. The high-level Python SDK and CLI helpers still try to create the workspace, so a restricted key has to go through REST or the SDKs' HTTP transports for now. [Hindsight](https://github.com/vectorize-io/hindsight) handles the same need differently: you give each user, project or tenant its own memory bank, and banks are isolated from each other.

The silent-drop fix matters for anyone running the deriver on an OpenAI-compatible local model: before 3.4, a batch the model answered in the wrong shape could vanish without an error, so memory had gaps you couldn't see.

## Honcho 3.4.1: filters now match what they say

Honcho 3.4.1 shipped on 27 October 2026. It is a patch, but one fix changes **which memories a query returns**, so check your filters before you upgrade. Per the [release notes](https://github.com/plastic-labs/honcho/releases/tag/v3.4.1), a `"*"` wildcard or an empty `{}` now counts as TRUE inside `AND`, `OR` and `NOT`. Before, it was dropped:

| Filter | Before 3.4.1 | 3.4.1 |
|---|---|---|
| `{"OR": [{"id": "*"}, {"id": "bob"}]}` | Only bob | Every row |
| `{"NOT": [{"id": "*"}]}` or `{"NOT": [{}]}` | Every row | No rows |
| `source_ids: ["a", "*"]` | Every conclusion | Conclusions linked to `a` |
| `"*"` or `{}` at the top level | Every row | Every row (unchanged) |

The `source_ids` case touches memory quality most: a filter like that used to read every conclusion, not just the ones linked to source `a`. The notes say queries never widen past their workspace. If your code merges optional filter clauses, a leftover `"*"` inside `OR` used to do nothing and now matches everything.

The other changes:

- **No retries on hard rejections.** With no fallback model set, a 4xx from the LLM provider (other than 408, 409, 425 and 429), such as a 400 for a prompt over the context window or a 401, now fails on the first try. Before, it was sent three times with about 8 seconds of backoff. This covers the deriver, summarizer, dialectic chat and dreamer. With a fallback set, nothing changes.
- **Self-hosting.** The Docker image ships a newer certifi CA bundle and builds with uv 0.13.5. If you install from `uv.lock`, you need uv 0.13.5 or newer; older uv ignores a lockfile override and installs an older CA bundle.

## Honcho 3.5.0: conclusions cite their messages

Honcho 3.5.0 shipped on 30 October 2026. Per the [release notes](https://github.com/plastic-labs/honcho/releases/tag/v3.5.0), the change that matters most for memory is **provenance**: the deriver now records which messages each explicit conclusion came from.

| Change | What it does | Watch out for |
|---|---|---|
| Conclusions cite messages | Responses carry `source_message_ids`; `POST /conclusions/list` can filter on it, so you can ask "which conclusions cite this message?" | Migration adds a table with no backfill: conclusions written before 3.5.0 show null. Derived levels (not explicit) have no citations |
| Workspace config replaces, not merges | `{}` clears explicit settings and falls back to defaults | Before, left-out keys were kept. Send the full configuration to change one setting. Peer and session updates still merge |
| Single-turn peer chat | Answers no longer end with "If you want, I can..." or a question back; contradictions in memory are still reported | Workspace chat is unchanged |
| Streaming reuses the answer | No second LLM call for a streamed answer; it usually arrives as one chunk at the end | Clients that expect token-by-token output see one chunk |
| Longer chat queries | `DIALECTIC_MAX_QUERY_LENGTH`, up to 200,000 characters | Default stays 10,000 |
| Scope tools | Bulk remove up to 100 sessions from a scope (all or nothing), filter sessions by scope, count sessions per scope | None |
| Langfuse 5.0.2 | Traces use the Langfuse v4 ingestion path | Self-hosted Langfuse must be v4.59.0 or later |

Two fixes close silent memory loss. Removing a session from a scope and adding it back no longer lets a late cleanup task delete the scope's conclusions and dream notes for that session. And when a message is both a short and a long summary boundary, both summaries are now kept; before, one save could overwrite the other, and a failed summary could be dropped with no log line. The release also makes Claude 5.x models work as configured models instead of falling back.

Citations bring Honcho closer to what [Hindsight](https://github.com/vectorize-io/hindsight) does with its observations, which are consolidated, evidence-backed beliefs. If you need to show a user *why* the agent believes something, both now give you a path back to the source. With Honcho, that path exists only for conclusions derived after the upgrade.

## Honcho 3.6 to 3.8: dream history, peer cards and imports

Honcho 3.6.0 (10 Nov 2026), 3.6.1 (11 Nov), 3.6.2 (23 Nov), 3.7.0 (1 Dec) and 3.8.0 (4 Dec) shipped in this window. The memory changes, from the [3.6.0](https://github.com/plastic-labs/honcho/releases/tag/v3.6.0), [3.7.0](https://github.com/plastic-labs/honcho/releases/tag/v3.7.0) and [3.8.0](https://github.com/plastic-labs/honcho/releases/tag/v3.8.0) release notes (read 5 Dec 2026):

| Release | Change | Watch out for |
|---|---|---|
| 3.6.0 (10 Nov) | Each dream is recorded as a run. `POST /dreams/list` and `GET /dreams/{run_id}` show the conclusions a dream created | Multi-tenancy is off by default (`MULTI_TENANT`) |
| 3.7.0 (1 Dec) | Representation History is kept indefinitely by default. `DREAM_HISTORY_RETENTION_DAYS` now defaults to unset, not 30 | If you relied on the 30-day cleanup, set the value yourself |
| 3.7.0 (1 Dec) | Auto workspaces and the ingest API import history from another system, such as a chat server or a repository | Experimental |
| 3.8.0 (4 Dec) | Peer card entries may cover durable work facts: roles, projects, what a peer owns, the tools it works in. The old rule kept anything likely to change within six months off the card | Cards can now hold more work detail; review them after upgrading |
| 3.8.0 (4 Dec) | Dreams edit the peer card one entry at a time with a new `edit_peer_card` tool, instead of resending the whole card | None |
| 3.8.0 (4 Dec) | Card rebuilds read session summaries through `get_session_summaries` | None |
| 3.8.0 (4 Dec) | Each message write records a receipt of the background work it queued, with `applied` or `failed` per representation and summary tier | Failed work is retried and stays pending until it applies |
| 3.8.0 (4 Dec) | Experimental conclusion graph: `GET /workspaces/{id}/graph` returns conclusions and their links as an Arrow stream, for drawing | Routes may change or stop without notice; more than 150,000 conclusions is a 422 unless you narrow by observer or observed |

Ingest suggestions for merging accounts that are one person, and bot detection in imported chats, are also experimental in 3.8.0. Auto workspaces and ingest are off unless the server turns them on with `EXPERIMENTAL_AUTO_WORKSPACES_ENABLED`.

## Honcho pricing

From the [honcho.dev home page](https://honcho.dev/), read 9 December 2026 (same prices as 5 to 8 December). Its `/pricing` address still returns 404, so the table follows the home page's own price list:

| Item | Price |
|---|---|
| Ingestion (storage plus reasoning) | $2.00 per 1M tokens |
| `context()` retrieval | Free, unlimited reads (~200 ms, per the home page) |
| Dreaming | Included |
| Chat (reasoning) queries | $0.001 (minimal), $0.01 (low), $0.05 (medium), $0.10 (high), $0.50 (max) per query. Low is the default tier. Minimal, low and medium return instantly or fast; high and max run async (home page tier table, read 11 December 2026) |
| New accounts | $5 of free credits; another $5 each month with a card on file |
| Startups (under $5M raised) | "Extra credits" and integration support; no dollar amount on the page |

The cost side is where Honcho is cheap. Hindsight Cloud's list price for retain is $10 per 1M tokens (hindsight.ai/pricing, the page vectorize.io/pricing now redirects to; checked 7 December 2026), so for write-heavy memory Honcho's ingestion is the lower bill. The DolphinBench table below has run costs too, from a Mem0-team benchmark, not from either vendor.

## Honcho benchmark results

Plastic Labs publishes evals at [honcho.dev/evals](https://honcho.dev/evals/) (re-read 7 and 8 December 2026; the figures in the table match), with configurations in the `plastic-labs/honcho-benchmarks` repo. The evals page (read in plain HTML on 8 December 2026) names Mem0 and Zep as competitors on LoCoMo, and Zep and Supermemory on LongMemEval. Their numbers load behind a "show competitors" toggle that plain HTML does not show, so this table does not list them. The same page says Honcho uses 52% fewer tokens than the full-context baseline on LoCoMo and 89% fewer on LongMemEval-S. Those token figures are Honcho's own. Its own run uses gemini-2.5-flash-lite as deriver and claude-haiku-4.5 as dreamer and chat. Honcho reports BEAM on a 0 to 1 scale; we multiply by 100 so both columns read the same way.

| Benchmark | Honcho (Honcho's run) | Claude Haiku 4.5 with full context | Hindsight (Vectorize's AMB run, on its benchmark site) |
|---|---|---|---|
| LongMemEval-S | 90.4 | 62.6 | 94.6 |
| LoCoMo | 89.9 | 75.6 | 92 |
| BEAM 100K | 63.0 (reported 0.630) | 52.9 (the evals page's detail card; its summary table shows 0.533) | 73.4 |
| BEAM 500K | 64.6 (reported 0.646) | not reported | 71.1 |
| BEAM 1M | 61.8 (reported 0.618) | not reported | 73.9 |
| BEAM 10M | 40.9 (reported 0.409) | not reported | 64.1 |

Honcho's evals page (read 6 December 2026, and again on 9 December 2026 with the same figures) also reports 92.6% on LongMemEval S with Gemini 3 Pro, a setup that is not in the table above. Each column is the vendor's own run, not an independent test. Hindsight's column is Vectorize's own Agent Memory Benchmark (AMB) run, not an independent one, and its rows are not self-published numbers. Both grade answers with an LLM judge, but the models and setups differ, so this is not a head-to-head test. Honcho's own page says LoCoMo is "not well suited to test memory systems today" and that LongMemEval is "no longer well suited" for the same reason. Hindsight's numbers come from its [benchmark site](https://benchmarks.hindsight.vectorize.io/). Our [LLM memory comparison](/articles/llm-memory-comparison/) lists claims side by side, and [LLM memory evaluation](/articles/llm-memory-evaluation/) explains the benchmarks.

### A run by Mem0's team: DolphinBench

The only run here that both systems took part in is DolphinBench (arXiv 2609.24971, Table 2). It was made and run by Mem0's team, so Mem0 is not neutral either. It scores task completion over 600 tasks. The first table uses Hermes Agent with GPT-5.6-Luna. Read it as one row of evidence, not a verdict.

| Memory in Hermes + GPT-5.6-Luna | Accuracy (%) | Total cost | Median latency |
|---|---|---|---|
| Mem0 | 70.67 | $96.21 | 37.69 s |
| Hindsight | 69.50 | $84.65 | 55.31 s |
| Honcho | 68.50 | $142.85 | 44.66 s |
| Hermes built-in memory | 65.67 | $61.48 | 44.35 s |

With Hermes + MiniMax M3, the order changes: Mem0 47.83, Honcho 47.33, Hindsight 41.00. So Honcho beat Hindsight on that row. Hindsight was not run in the Claude Code row.

Hindsight disputes its 69.50 in the first table. Its [7 December post](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson) disputes that figure, saying Mem0 published it with a setup where no recall reached the agent. Its own run with Claude Haiku 5.5 on all 600 tests scored 71.3%, against 70.3% for a raw log. The post is Hindsight's own, so read these rows as claims, not a test.

## Where Hindsight wins, and where it doesn't

**Wins, sourced:**

- **Long histories.** Hindsight reports 73.9 on BEAM 1M and 64.1 on BEAM 10M, against Honcho's 61.8 and 40.9 in their own runs.
- **Cheaper than Honcho on DolphinBench's GPT-5.6-Luna row.** Hindsight cost $84.65 against Honcho's $142.85. Its accuracy was 69.50 against 68.50, a gap too small to call, and Hindsight disputes its 69.50 (see above). It was 1.2 points behind Mem0 on accuracy.
- **Everything open source under MIT.** Observations, mental models and `reflect` are in the open server. Honcho is AGPL-3.0, which asks you to publish changes if you run a modified copy as a network service.
- **Model freedom.** Hindsight lists 25+ LLM providers, including fully local ones.
- **Secrets and personal data.** Hindsight's opt-in Memory Defense scans each retain against 45 secret and PII patterns, then redacts the match or blocks the item before storage. It is off unless a bank turns it on, and it only catches what those patterns match. On Hindsight's pricing page (checked 10 December 2026) Memory Defense is listed as an Enterprise feature, not on the free or Cloud plans, so check your plan before you count on it. (Honcho's DeepSeek plugin redacts messages on the client; see [DeepSeek harness memory](/articles/deepseek-harness-memory/).)
- **Documents.** Hindsight's knowledge banks (v1.3.0, 24 November 2026) store PDFs and other files as written, with no LLM at ingest, and are kept apart from memory banks. Honcho's data model treats an ingested document chunk as one kind of message that goes through its reasoning pipeline. Vectorize's knowledge-bank results are its own runs, not independent; see [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

**Limits, stated plainly:**

- **Write cost.** Hindsight Cloud retain is $10 per 1M tokens against Honcho's $2 ingestion. Honcho's home page (re-read 11 December 2026) lists context() reads as "Free unlimited reads", where Hindsight recall is $0.75 per 1M tokens.
- **Slower in DolphinBench.** Its median latency was 55.31 s against Honcho's 44.66 s in the same row.
- **Context per retrieval.** Hindsight returns more context per retrieval by default; set `max_tokens` lower if that costs you.
- **Other BEAM runs.** Cognee's README reports 0.79 at BEAM 100K and 0.67 at 10M (checked 11 December 2026; a 0 to 1 scale, so 79 and 67 out of 100, and the 10M row is marked exploratory). Those are above Hindsight's 73.4 and 64.1 on paper, under different settings, so Hindsight does not lead BEAM at every size.
- **Peer model.** Honcho models what one peer knows about another. Hindsight's README lists no equivalent.

## When Honcho fits

Honcho fits when understanding the person matters more than recalling a fact: tutors, coaches, companions, and support agents that should adapt to how each user thinks. It's also one of the few systems that models what one agent knows about another, which helps in multi-agent apps.

It fits less well when you need document RAG, explicit fact validity windows, or a permissive license. Mem0 and Graphiti (Apache 2.0) and Hindsight (MIT) are alternatives with different memory models.

Hindsight is the closest match if you like Honcho's background reasoning but want a permissive license. The [Honcho vs Hindsight comparison](/articles/honcho-vs-hindsight/) puts both in one table. Its open-source server includes consolidation into evidence-backed **observations**, standing **mental models**, and a `reflect` call that reasons over memories, much like Honcho's chat endpoint. On all six benchmark rows above, Hindsight's number is the higher one, with the widest gap at BEAM 10M (64.1 vs 40.9). Hindsight's numbers are Vectorize-run AMB results and Honcho's are its own runs; neither vendor ran the other's setup, so that gap is a claim, not a test. Honcho's peer model of what one participant knows about another is its own; Hindsight's README doesn't list an equivalent. Like Honcho, Hindsight calls an LLM on most writes: its default retain modes do, and its `chunks` mode does not. See [Mem0 vs Honcho](/articles/mem0-vs-honcho/), [Supermemory alternatives](/articles/supermemory-alternatives/) and [Mem0 alternatives](/articles/mem0-alternatives-compared/). For how user modeling fits into agent memory overall, start with [AI agent memory explained](/articles/ai-agent-memory-explained/).


## FAQ

### What is Honcho memory?

Honcho memory is an open-source memory service for LLM agents from Plastic Labs. You store conversations as messages on sessions; Honcho reasons over them in the background and builds a representation of each participant (a peer), which you can query in natural language or pull as prompt-ready context. Its home page (read 8 December 2026) says it remembers each user across sessions, tools and machines, so no session starts cold.

### Is Honcho an AI model?

No. Honcho is a memory service you call from your app, not a chat model. Its background reasoning calls an LLM you configure: the server needs one LLM key to start, and by default that is OpenAI's gpt-5.4-mini for text work and text-embedding-3-small for embeddings (the v3.8.0 .env.template, read 5 December 2026).

### Is Honcho open source?

Yes. The Honcho server is licensed AGPL-3.0 on GitHub (plastic-labs/honcho). You can self-host it with Docker Compose or run a local stack with the honcho CLI. Plastic Labs also runs a managed service at api.honcho.dev.

### How is Honcho different from Mem0?

Mem0 extracts facts from messages and returns them by search. Honcho stores the messages themselves and runs background reasoning to derive conclusions about each peer, including what one peer knows about another, and answers natural-language questions about them through its chat endpoint. Mem0 is Apache 2.0; Honcho is AGPL-3.0.

### What is new in Honcho 3.4?

Honcho 3.4.0 (22 October 2026) adds API keys bound to one named scope, a fixed uid on workspaces, peers and sessions, opt-in working memory for the dreamer, and a deriver that fails loudly instead of silently dropping malformed batches. It includes a database migration with concurrent index builds that self-hosters should plan for on large databases. 3.4.1 (27 October 2026) fixes how a '*' wildcard or an empty {} behaves inside AND, OR and NOT filters, and stops retrying LLM requests the provider rejected outright.

### What is new in Honcho 3.5.0?

Honcho 3.5.0 (30 October 2026) makes explicit conclusions cite the messages they came from (source_message_ids, filterable in POST /conclusions/list; conclusions written before the upgrade have no citations). It also adds bulk removal of sessions from a scope, a configurable peer-chat query limit up to 200,000 characters, and single-turn peer-chat answers. One change can surprise you: updating a workspace configuration now replaces it instead of merging, so send the full configuration.

### What does Honcho cost?

On the managed service (honcho.dev home page, checked 7 and 11 December 2026): $2.00 per 1M tokens stored, which covers storage and reasoning; context() reads are free and unlimited; dreaming is included. Chat questions cost $0.001 (minimal), $0.01 (low), $0.05 (medium), $0.10 (high) or $0.50 (max) per query; low is the default tier, and high and max run async. New accounts get $5 of free credits, plus $5 a month when a card is added. Self-hosting is free apart from your own LLM and database costs.

### Which LLM does Honcho use, and which parameters set it?

Honcho 3.8.0 needs one LLM provider to start. Set LLM_OPENAI_API_KEY and it uses gpt-5.4-mini for text work (deriver, summaries, chat, dreaming) and text-embedding-3-small for embeddings. Each part has its own MODEL_CONFIG, so you can send it to any OpenAI-compatible endpoint with MODEL_CONFIG__OVERRIDES__BASE_URL, or to Anthropic or Gemini. The models must support tool calling. Plastic Labs' own benchmarks used gemini-2.5-flash-lite for the deriver and claude-haiku-4.5 for dreaming and chat.

### Is Honcho AI memory the same as Honcho?

On this page, yes. 'Honcho AI memory' is how many people search for Honcho, the memory service from Plastic Labs. Its Python package is honcho-ai (2.11.0 on PyPI, uploaded 4 December 2026, still the latest on 11 December; read 9 December 2026), its server is at github.com/plastic-labs/honcho (v3.8.0, released 4 December 2026), and its managed service is at honcho.dev. The Honcho home page (read 9 December 2026) prices it the same way as before.

### How do I run Honcho locally?

Install the CLI with uv tool install honcho-cli, then run honcho start --setup. It asks for your LLM key and starts the API, the deriver, Postgres with pgvector, and Redis in Docker. From source, copy docker-compose.yml.example and .env.template, add your keys, and run docker compose up. Point the Python SDK at http://localhost:8000 with base_url.

### Is a self-hosted Honcho server open to anyone on my network?

It can be. Auth is off by default (AUTH_USE_AUTH=false in its .env.template and README, read 11 December 2026). Set AUTH_USE_AUTH=true before you expose the server to a network, and set AUTH_JWT_SECRET, which the README says is required then; generate one with python scripts/generate_jwt_secret.py. Mint tokens for local use with scripts/generate_jwt.py.

### Can Hermes Agent use Honcho as its memory?

Yes. Honcho is built into Hermes Agent as a memory provider. Run hermes memory setup, select honcho, then point it at api.honcho.dev or at your own local server. Honcho's README lists this setup next to its plugins for Claude Code, Codex, OpenClaw, OpenCode and Kilo Code.

### Can Honcho give an AI agent long-term memory?

Yes. Honcho treats agents and humans as peers, so an agent can have its own peer and a memory of its own. You write each chat turn to a session, Honcho builds conclusions about each peer in the background, and the agent reads them back with peer.chat(), peer.search(), peer.card() or session.context() before its next LLM call. Plugins for coding agents and a hosted MCP server at mcp.honcho.dev cover other clients.

### Is Honcho cheaper than Hindsight?

On list prices, Honcho is cheaper to write to: $2 per 1M ingested tokens against Hindsight Cloud's $10 per 1M for retain. Honcho's context() reads are free, while Hindsight recall is $0.75 per 1M. The one run with both systems in the same task points the other way: in DolphinBench's Hermes + GPT-5.6-Luna row (Table 2, arXiv 2609.24971, a Mem0-team benchmark), Honcho's total cost was $142.85 and Hindsight's $84.65.

### How do I install Honcho memory in Claude Code or Codex?

Get a key at app.honcho.dev, then run honcho init. Honcho's README (read 7 December 2026) says it writes the key once to ~/.honcho/config.json for every integration. For Claude Code, run /plugin marketplace add plastic-labs/claude-honcho, then /plugin install honcho@honcho. For Codex, run npm install -g @honcho-ai/codex-honcho. Any other MCP client can add the hosted server at mcp.honcho.dev with claude mcp add honcho --transport http.

### What changed in Honcho 3.8.0?

Honcho 3.8.0 (4 December 2026) lets peer cards hold durable work facts, such as roles, projects and tools, and dreams edit one card entry at a time with edit_peer_card. Each message write now records a receipt of the background work it queued, marked applied or failed. The experimental conclusion graph returns a workspace's conclusions and their links, for drawing. Review your peer cards after upgrading.

### Did Honcho 3.4.1 change what my filters return?

Yes, if a filter puts a '*' wildcard or an empty {} inside AND, OR or NOT. Before 3.4.1 that clause was dropped; now it counts as TRUE. An OR of id '*' and id 'bob' used to return only bob and now returns every row. A NOT of id '*' used to return every row and now returns none. source_ids ['a', '*'] now returns conclusions linked to a instead of every conclusion. Top-level wildcards and the workspace boundary are unchanged.

### How does Honcho compare with Zep?

They solve different problems. Zep is a managed temporal graph: each fact has a validity window, so it can say what was true on a given date. Its Flex plan is $125 a month for 50,000 credits (Zep pricing page, read 12 December 2026). Honcho is a peer model: it stores messages, reasons about each user and agent in the background, and answers questions about them. Its managed price is $2 per 1M ingested tokens with free context reads (honcho.dev home page, read 12 December 2026). Honcho's docs describe no validity windows. Its server is AGPL-3.0; Zep's open-source path is Graphiti (Apache 2.0). Compare both on the same facts before you choose; see Zep alternatives for the full table.

### Who makes Honcho?

Plastic Labs makes Honcho. The server is open source under AGPL-3.0 at github.com/plastic-labs/honcho, and Plastic Labs runs a managed service at honcho.dev (home page and README, read 7 December 2026).

### What do Honcho's reasoning levels do, and what do they cost?

Honcho's chat endpoint has five reasoning levels: minimal, low, medium, high and max. On honcho.dev (read 7 and 11 December 2026) they cost $0.001, $0.01, $0.05, $0.10 and $0.50 per query. Low is the default tier, and high and max run asynchronously. Minimal runs one semantic search and max runs a full history search. On a self-hosted server, the DIALECTIC_LEVELS__ settings choose the model for each level.

