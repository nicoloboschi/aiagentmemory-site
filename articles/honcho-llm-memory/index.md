# Honcho Memory: What It Is, Price and Self-Hosting (2026)

> Honcho memory is Plastic Labs' AGPL memory service that models each user as a peer. What it is, $2 per 1M tokens on the managed service, self-hosting, and 3.5.0 (30 Oct 2026).

Source: https://aiagentmemory.org/articles/honcho-llm-memory/ · Updated 2026-12-05 · aiagentmemory.org


**Honcho** is an open-source memory service for LLM agents, built by Plastic Labs. Instead of only storing extracted facts, it **reasons about the people and agents in your conversations**. You save messages; a background worker derives conclusions about each participant; then you ask Honcho what it knows, in plain language or as prompt-ready context.

In short: Honcho memory is a peer model, not a fact list. It is AGPL-3.0, self-hostable on Postgres with pgvector, priced at $2 per million ingested tokens on the managed service, and built into Hermes Agent as a memory provider. The current server is **3.5.0** (30 October 2026).

This page covers Honcho's data model, how its reasoning pipeline works, the Python SDK, self-hosting, what changed in 3.4, 3.4.1 and 3.5.0, pricing and its benchmark claims. Sources are the [Honcho GitHub README](https://github.com/plastic-labs/honcho), the [Honcho docs](https://honcho.dev/docs/v3), [honcho.dev](https://honcho.dev/) and the [v3.4.0](https://github.com/plastic-labs/honcho/releases/tag/v3.4.0) [v3.4.1](https://github.com/plastic-labs/honcho/releases/tag/v3.4.1) and [v3.5.0](https://github.com/plastic-labs/honcho/releases/tag/v3.5.0) release notes, checked on 2 November 2026.

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 3 December 2026).

## What is Honcho?

**Honcho is memory infrastructure for stateful agents. It stores messages and events on sessions, reasons over them asynchronously, and maintains a representation of every participant, called a peer. Agents query those representations, search history, or ask natural-language questions such as "what learning style does this user respond to?"**

Its README describes it as memory for agents "that understand changing people, agents, groups, projects, and ideas over time." The server is a FastAPI app, licensed **AGPL-3.0**, at version 3.5.0 (30 October 2026), with about 7,900 GitHub stars. The Python SDK is `honcho-ai` (2.7.0) and the TypeScript SDK is `@honcho-ai/sdk`.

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

This follows the README quickstart, which is unchanged in `honcho-ai` 2.7.0:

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
print(student.chat("How does this student prefer to learn?", reasoning_level="low"))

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

Honcho needs **PostgreSQL with pgvector**. It uses several model providers by default: Gemini for the deriver, summaries and low reasoning levels; Anthropic for higher reasoning levels and dreaming; and OpenAI for embeddings. Each can be reconfigured. Running a self-hosted instance means running those LLM calls on your own keys.

The **AGPL-3.0** license is worth checking with your legal team. It requires you to share source changes if you offer a modified Honcho to users over a network.

## Integrations for coding agents

Honcho ships first-party memory plugins for **Claude Code, Codex, Cursor, OpenCode, OpenClaw** and the DeepSeek Harness, and it's built into **Hermes Agent** as a memory provider (`hermes memory setup`). All of them read one `~/.honcho/config.json`, so pointing two tools at the same workspace gives them shared memory. A hosted MCP server at mcp.honcho.dev covers other clients. [Hindsight](https://github.com/vectorize-io/hindsight) covers the same ground with one Coding Agents package for Claude Code, Codex, Cursor, Copilot and other CLI agents (one bank per repo, shared by all of them), an MCP server per memory bank and 60+ integrations in total. See [Hermes Agent memory](/articles/hermes-agent-memory/) and OpenClaw memory for how Honcho compares with other providers there.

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

Ingest suggestions for merging accounts that are one person, and bot detection in imported chats, are also experimental in 3.8.0. Auto workspaces and ingest are off unless the server turns them on with `EXPERIMENTAL_AUTO_WORKSPACES_ENABLED`.

## Honcho pricing

From the [honcho.dev home page](https://honcho.dev/), checked 4 December 2026. Its old `/pricing` address now returns 404, so the table follows the home page's own price list:

| Item | Price |
|---|---|
| Ingestion (storage plus reasoning) | $2.00 per 1M tokens |
| `context()` retrieval | Free, unlimited reads (home page) |
| Dreaming | Included |
| Chat (reasoning) queries | $0.001 (minimal), $0.01 (low), $0.05 (medium), $0.10 (high), $0.50 (max) per query |
| Startups under $5M raised | $1,000 credits and 12 months of subsidized pricing |

New accounts get free starter credits; the amount shown differs between the site and the docs, so check at sign-up.

## Honcho benchmark results

Plastic Labs publishes evals at [honcho.dev/evals](https://honcho.dev/evals/), with configurations in the `plastic-labs/honcho-benchmarks` repo:

| Benchmark | Honcho | Claude Haiku 4.5 with full context | Hindsight (its own site) |
|---|---|---|---|
| LongMemEval-S | 90.4% | 62.6% | 94.6% |
| LoCoMo | 89.9% | 75.6% | 92% |
| BEAM 100K | 0.630 | 0.533 | 75 (0.75) |
| BEAM 10M | 0.409 | not reported | 64.1 (0.641) |

The default setup used gemini-2.5-flash-lite for the deriver and claude-haiku-4.5 for dreaming and chat. These are **self-reported** results, graded by an LLM judge, and other vendors use different models and judges. The Hindsight column comes from its [benchmark site](https://benchmarks.hindsight.vectorize.io/), also vendor-run with its own setup, so read it as a rough guide rather than a head-to-head test. Our [LLM memory comparison](/articles/llm-memory-comparison/) lists claims side by side, and [LLM memory evaluation](/articles/llm-memory-evaluation/) explains the benchmarks.

## When Honcho fits

Honcho fits when understanding the person matters more than recalling a fact: tutors, coaches, companions, and support agents that should adapt to how each user thinks. It's also one of the few systems that models what one agent knows about another, which helps in multi-agent apps.

It fits less well when you need document RAG, explicit fact validity windows, or a permissive license. Mem0 and Graphiti (Apache 2.0) and Hindsight (MIT) are alternatives with different memory models.

Hindsight is the closest match if you like Honcho's background reasoning but want a permissive license. The [Honcho vs Hindsight comparison](/articles/honcho-vs-hindsight/) puts both in one table, with the DolphinBench run that tests them side by side. Its open-source server includes consolidation into evidence-backed **observations**, standing **mental models**, and a `reflect` call that reasons over memories, much like Honcho's chat endpoint. Its published scores are higher on every benchmark both report, with the widest gap at BEAM 10M (64.1 vs 40.9), though neither vendor ran the other's setup. Honcho's peer model of what one participant knows about another is its own; Hindsight's README doesn't list an equivalent. Like Honcho, it calls an LLM on every write. See [Mem0 vs Honcho](/articles/mem0-vs-honcho/), [Supermemory alternatives](/articles/supermemory-alternatives/) and [Mem0 alternatives](/articles/mem0-alternatives-compared/). For how user modeling fits into agent memory overall, start with [AI agent memory explained](/articles/ai-agent-memory-explained/).


## FAQ

### What is Honcho?

Honcho is an open-source memory service for LLM agents from Plastic Labs. You store conversations as messages on sessions; Honcho reasons over them in the background and builds a representation of each participant (a peer), which you can query in natural language or pull as prompt-ready context.

### Is Honcho open source?

Yes. The Honcho server is licensed AGPL-3.0 on GitHub (plastic-labs/honcho). You can self-host it with Docker Compose or run a local stack with the honcho CLI. Plastic Labs also runs a managed service at api.honcho.dev.

### How is Honcho different from Mem0?

Mem0 extracts facts from messages and returns them by search. Honcho stores the messages themselves and runs background reasoning to derive conclusions about each peer, including what one peer knows about another, and answers natural-language questions about them through its chat endpoint. Mem0 is Apache 2.0; Honcho is AGPL-3.0.

### What is new in Honcho 3.4?

Honcho 3.4.0 (22 October 2026) adds API keys bound to one named scope, a fixed uid on workspaces, peers and sessions, opt-in working memory for the dreamer, and a deriver that fails loudly instead of silently dropping malformed batches. It includes a database migration with concurrent index builds that self-hosters should plan for on large databases. 3.4.1 (27 October 2026) fixes how a '*' wildcard or an empty {} behaves inside AND, OR and NOT filters, and stops retrying LLM requests the provider rejected outright.

### What is new in Honcho 3.5.0?

Honcho 3.5.0 (30 October 2026) makes explicit conclusions cite the messages they came from (source_message_ids, filterable in POST /conclusions/list; conclusions written before the upgrade have no citations). It also adds bulk removal of sessions from a scope, a configurable peer-chat query limit up to 200,000 characters, and single-turn peer-chat answers. One change can surprise you: updating a workspace configuration now replaces it instead of merging, so send the full configuration.

### Did Honcho 3.4.1 change what my filters return?

Yes, if a filter puts a '*' wildcard or an empty {} inside AND, OR or NOT. Before 3.4.1 that clause was dropped; now it counts as TRUE. An OR of id '*' and id 'bob' used to return only bob and now returns every row. A NOT of id '*' used to return every row and now returns none. source_ids ['a', '*'] now returns conclusions linked to a instead of every conclusion. Top-level wildcards and the workspace boundary are unchanged.

