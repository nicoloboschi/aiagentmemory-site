# How to Give a Local LLM Memory (Ollama, SQLite, Python)

> Open-source Python agents with SQLite memory on Ollama: Agno (Apache-2.0) and Hermes Agent (MIT), plus a tested 1.5B-model script. Checked 12 Dec 2026.

Source: https://aiagentmemory.org/articles/how-to-give-local-llm-memory/ · Updated 2026-12-12 · aiagentmemory.org


A **local LLM has no memory of its own**. Ollama, LM Studio and llama.cpp process each request and keep nothing. To give a local LLM memory (as of 12 December 2026), use a chat app with a memory feature (Open WebUI, AnythingLLM), connect a local MCP memory server, or build it: save facts to SQLite or a local vector store, embed them with a local model, and add the relevant ones to each prompt. For a lightweight open-source agent in Python with SQLite memory on Ollama, use [Agno](#lightweight-open-source-agents-with-sqlite-memory) (Apache-2.0) or the [short script below](#example-1-local-memory-from-scratch-with-ollama-and-sqlite). Every tool here is free to run locally, with no usage limits beyond your hardware ([licenses](#licenses-and-cost-of-local-memory-tools)). To run the Claude Code coding agent on a local Ollama model, see [Claude Code with Ollama](/articles/claude-code-ollama/).

## Which local option to pick (checked 11 December 2026)

| If you want | Use | Stored in | Watch out for |
|---|---|---|---|
| A chat app that remembers you | Open WebUI (Memory switch in Settings) or AnythingLLM (turn on Personalization) | The app's own database | Small models save little or nothing ([details](#local-ai-apps-with-long-term-memory)) |
| Memory in code you write, no library | SQLite plus a local embedding model ([Example 1](#example-1-local-memory-from-scratch-with-ollama-and-sqlite)) | One `memory.db` file | You write the extraction and deletion yourself |
| A memory library on Ollama | Mem0 with Ollama as LLM and embedder ([Example 2](#example-2-mem0-fully-local-with-ollama)) | A Qdrant folder on disk, plus a history file | Set `embedding_model_dims` to match the embedder |
| A Python agent with SQLite memory | Agno with `update_memory_on_run=True` ([details](#lightweight-open-source-agents-with-sqlite-memory)) | One SQLite file | A small model may save no memories at all |
| A full memory server you run | Hindsight with Ollama, LM Studio or llama.cpp ([details](#other-memory-systems-that-run-locally)) | PostgreSQL (embedded `pg0` or your own) | Its LLM runs on every write, so a small local model extracts less |

## Does a local LLM have memory?

**Local LLM memory is information your app stores on your machine and puts back into the model's prompt, since the model itself retains nothing between calls.** There are two kinds: the current chat history, which the app resends each turn, and long-term memory, which survives a new chat or a restart.

You can see the statelessness in [Ollama's chat API](https://docs.ollama.com/api/chat): the `messages` field is the "chat history as an array of message objects," and there's no session ID. The client sends the whole conversation every time.

Even within one chat, the history is cut at the context length. Per [Ollama's context length docs](https://docs.ollama.com/context-length), checked 9 December 2026, the default depends on VRAM: 4k tokens under 24 GiB, 32k for 24-48 GiB, and 256k at 48 GiB or more. On a typical laptop, that means a long chat silently drops its early turns. You can raise it with `OLLAMA_CONTEXT_LENGTH=64000 ollama serve` or the app's slider, at the cost of more memory. Ollama's docs say tasks that use agents, web search or coding tools should be set to at least 64,000 tokens (context-length docs, read 9 December 2026). The trade-offs of bigger windows on local models are in [largest context window open-source LLMs](/articles/largest-context-window-llm-open-source/), and [context window limitations](/articles/context-window-limitations-solutions/) covers why accuracy drops as the window fills, and when plain retrieval or full context beats a memory system.

A bigger window still empties when the chat ends. Long-term memory needs storage outside the model.

## Local AI apps with long-term memory

If you just want a local chat app that remembers you, these are the options we could confirm in each project's docs (Open WebUI, AnythingLLM, Jan and LM Studio re-read 7 December 2026, and Jan, LM Studio, Open WebUI and AnythingLLM re-read again on 11 December 2026).

| App | Built-in memory | How it works | Where it's stored |
|---|---|---|---|
| [Open WebUI](https://docs.openwebui.com/features/memory/) | Yes | You turn it on with the Memory switch in Settings > Personalization; with Function Calling set to Native, the model gets memory tools and decides itself what to save, fix or look up | Its Open WebUI database, scoped to your account, plus a vector index: adding or editing a memory needs a working embedding model and vector database. Folder memories can also sit in a folder shared with you (docs read 10 Dec 2026) |
| [AnythingLLM](https://docs.anythingllm.com/features/memories) | Yes, off until you turn on Personalization | Workspace memories (up to 20 per workspace) and global memories (up to 5); automatic extraction is on by default once Personalization is on | Your AnythingLLM instance |
| Jan | Not yet | Homepage lists Memory as "Coming Soon" (checked 10 Dec 2026); assistants give fixed instructions only | n/a; can connect MCP servers |
| LM Studio | No memory feature found in its app docs (read 10 Dec 2026) | Search across all chats (0.3.27, Sep 2025); MCP host since 0.3.17 (Jun 2025) | Depends on the MCP server you connect |

Two caveats from the docs themselves. Open WebUI's memory page says "How well memories are saved and recalled depends on the model" and "Only very small models struggle." It names GPT-5.6 Luna, Gemini 3.5 Flash-Lite, MiniMax M3, or locally Qwen 3.6 27B or Muse Glimmer 30B as the minimum, and says any recent model with solid tool calling works (read 10 December 2026). AnythingLLM's automatic extraction needs a chat model that supports tool calling. A 1-3B model may store junk or nothing.

If your notes already live in Obsidian, you can keep them as the agent's memory without a database: see [Obsidian memory for AI agents](/articles/llm-memory-obsidian/) for the Karpathy-style wiki and the Hindsight sync.

**AnythingLLM's memory, in detail.** Memories are off by default; turn on Enable Personalization to start. Workspaces can hold up to 20 memories each, and global memories are capped at 5. Automatic extraction has its own toggle, on by default once Personalization is on. It runs in two steps: an Observer proposes up to 3 candidate facts per run, and a Reflector checks them against existing memories. The default schedule is every 3 hours. A workspace is skipped in a round if you chatted in it during the last 20 minutes (`MEMORY_IDLE_THRESHOLD_MS`, 1,200,000 ms), so a conversation still in progress is not processed. A workspace also needs at least 5 unprocessed chats before extraction runs there. Each run proposes up to 3 candidate memories per workspace. The memory block goes at the end of the system prompt under a `## Things I Remember About You` heading. The current docs (read 10 December 2026) say that, so whichever model you choose receives it. They no longer carry the privacy warning this article quoted on 9 December, so keep passwords and API keys out of memories either way. If privacy is why you run locally, pair AnythingLLM with a local model. Source: [AnythingLLM memories docs](https://docs.anythingllm.com/features/memories), read 2026-12-10.

**MCP memory servers** work with any app that can host MCP, including Jan and LM Studio. The reference [Knowledge Graph Memory Server](https://github.com/modelcontextprotocol/servers/tree/main/src/memory) stores entities, relations and observations in a local JSONL file you can point anywhere with `MEMORY_FILE_PATH`. Since version 2.0 (October 2026) it needs Node.js 24 or later; [what changed in 2.0](/articles/ai-memory-mcp-server/#what-changed-in-server-memory-10-and-20-october-2026) has the upgrade notes. More options are in [AI memory MCP servers](/articles/ai-memory-mcp-server/).

## How to give a local LLM memory in your own app

1. **Run a chat model and an embedding model.** For example `ollama pull llama3.2` and `ollama pull nomic-embed-text`.
2. **Pick a local store.** SQLite is enough for one user; Chroma, Qdrant (local mode) or Postgres with pgvector scale further.
3. **Save after each turn.** Store what the user said, or extract short facts with the local model.
4. **Embed and search before each reply.** Find the few memories closest to the new message.
5. **Inject them into the system prompt.** Keep the block small; small models get confused by long prompts.
6. **Keep recent turns too.** Send the last few messages for the flow of the current chat.
7. **Add deletion.** A local store is still personal data.

## Example 1: local memory from scratch with Ollama and SQLite

No memory library, no cloud. This stores every user message with a local embedding, then pulls the three closest ones into the system prompt. Tested with the `ollama` Python package 0.6 against Ollama 0.34:

```python
import json, math, sqlite3
import ollama

CHAT_MODEL = "llama3.2"
EMBED_MODEL = "nomic-embed-text"

db = sqlite3.connect("memory.db")
db.execute("CREATE TABLE IF NOT EXISTS memories (user_id TEXT, text TEXT, vec TEXT)")

def embed(text: str) -> list[float]:
    return ollama.embed(model=EMBED_MODEL, input=text).embeddings[0]

def cosine(a: list[float], b: list[float]) -> float:
    dot = sum(x * y for x, y in zip(a, b))
    return dot / (math.sqrt(sum(x * x for x in a)) * math.sqrt(sum(y * y for y in b)))

def remember(user_id: str, text: str) -> None:
    db.execute("INSERT INTO memories VALUES (?, ?, ?)", (user_id, text, json.dumps(embed(text))))
    db.commit()

def recall(user_id: str, query: str, k: int = 3) -> list[str]:
    q = embed(query)
    rows = db.execute("SELECT text, vec FROM memories WHERE user_id = ?", (user_id,))
    scored = sorted(((cosine(q, json.loads(v)), t) for t, v in rows), reverse=True)
    return [t for _, t in scored[:k]]

def chat(user_id: str, message: str, history: list[dict]) -> str:
    memories = "\n".join(f"- {m}" for m in recall(user_id, message))
    system = {"role": "system", "content": f"Things you remember about this user:\n{memories or '- nothing yet'}"}
    reply = ollama.chat(model=CHAT_MODEL, messages=[system, *history[-10:], {"role": "user", "content": message}])
    text = reply.message.content
    history += [{"role": "user", "content": message}, {"role": "assistant", "content": text}]
    remember(user_id, message)  # store what the user said for later sessions
    return text

print(chat("ana", "I'm allergic to peanuts and I live in Lisbon.", []))
# New session: empty history, but the fact comes back from SQLite.
print(chat("ana", "Suggest a snack for my flight home.", []))
```

In our run, even a 1.5B model (`qwen2.5:1.5b-instruct`) answered the second, fresh chat with peanut-free snack ideas. The file `memory.db` is the whole memory; copy it, inspect it with `sqlite3`, or delete a user's rows.

One gotcha: embeddings need an embedding model. Asking a chat model for embeddings on current Ollama returned "This server does not support embeddings" in our test, so pull `nomic-embed-text` or another embedding model. For other small local options, such as EmbeddingGemma 2 (Apache-2.0, released October 2026), see [embedding models for RAG and agent memory](/articles/vector-database-for-llm-memory/#embedding-models-for-agent-memory).

This stores raw messages, so it grows forever and never updates a changed fact. That's fine to start, and keeping raw messages is a good habit: on short histories, plain search over raw chat beat most fact-extracting memory systems in a 2026 study ([benchmarks by architecture](/articles/rag-vs-agent-memory/#does-plain-rag-lose-to-memory-systems-on-benchmarks)). For cleaner memories and facts that update, use a library that extracts facts; [how each system handles a changed fact](/articles/semantic-memory-ai-agents/#how-each-system-handles-a-changed-fact) compares their update rules.

## Example 2: Mem0 fully local with Ollama

[Mem0](https://github.com/mem0ai/mem0) can use Ollama for both fact extraction and embeddings, with Qdrant running embedded on disk. Nothing leaves your machine. This config follows Mem0's own [self-hosted companion cookbook](https://docs.mem0.ai/cookbooks/companions/local-companion-ollama), switched to a local Qdrant path. Tested with `mem0ai` 2.2.1:

```python
import os
os.environ["MEM0_TELEMETRY"] = "False"  # mem0 sends anonymous usage data unless disabled
from mem0 import Memory

config = {
    "llm": {"provider": "ollama", "config": {"model": "llama3.1:8b", "temperature": 0,
                                             "ollama_base_url": "http://localhost:11434"}},
    "embedder": {"provider": "ollama", "config": {"model": "nomic-embed-text",
                                                  "ollama_base_url": "http://localhost:11434"}},
    "vector_store": {"provider": "qdrant", "config": {"collection_name": "memories", "path": "./qdrant_data",
                                                      "on_disk": True, "embedding_model_dims": 768}},
    "history_db_path": "./mem0_history.db",
}
memory = Memory.from_config(config)

memory.add([{"role": "user", "content": "I'm vegetarian and I run Debian on my laptop."}], user_id="ana")
hits = memory.search("What should I cook for dinner?", filters={"user_id": "ana"}, top_k=3)
for h in hits["results"]:
    print(round(h["score"], 2), h["memory"])
```

Our run (with `qwen2.5:1.5b-instruct` as the LLM) printed `0.43 User is vegetarian and runs Debian on their laptop`: Mem0 had the local model rewrite the message as a fact before storing it. Notes from testing:

- `embedding_model_dims` must match the embedder (768 for `nomic-embed-text`).
- Without `on_disk: True`, local Qdrant keeps vectors in memory only.
- The base install logs that BM25 keyword search is disabled; `pip install "mem0ai[extras]"` adds it, and `mem0ai[nlp]` adds spaCy.

## Lightweight open-source agents with SQLite memory

If you want an agent framework rather than a memory library, two open-source options keep memory in a local SQLite file and run on Ollama. (OpenClaw does too for its search index: its memory is Markdown notes, embedded with Ollama when you set `memory.search.provider` to `ollama`; see [OpenClaw memory](/articles/openclaw-ai-agent-memory/). For its install and first run, see the [OpenClaw guide](/articles/openclaw-guide/).)

- **[Agno](https://docs.agno.com/memory/overview)** (Python): pass `db=SqliteDb(...)` and `update_memory_on_run=True`, and the agent saves sessions plus extracted user memories in one SQLite file. Agno's docs (read 9 December 2026) say the automatic mode and agentic memory (`enable_agentic_memory=True`) are alternatives: with both on, agentic memory wins and the automatic step is skipped, so choose one per agent.
- **[Hermes Agent](/articles/hermes-agent-memory/)** (a full agent, not a library): keeps session history in a full-text searchable store (FTS5 search, with LLM summarization for recall) and small `MEMORY.md` and `USER.md` files, as its README describes (re-read 12 December 2026). Its [provider docs](https://hermes-agent.nousresearch.com/docs/integrations/providers) point it at Ollama with `provider: custom` and `base_url: http://localhost:11434/v1`, and its example sets `context_length: 64000` with a warning that Ollama's default window is too small. The docs state no minimum, so set a value your hardware can hold. Hermes v1.0.0 (8 December 2026) put its conversation store behind one storage interface, with SQLite as the shipped backend (GitHub release notes, read 12 December). Its latest stable release is v1.0.2 (11 December 2026; GitHub API, read 12 December). The README read on 12 December still lists the FTS5 session search and the `MEMORY.md` and `USER.md` entries; check them on the version you install.

Upgrade note for Agno's SQLite storage: Agno 3.3.0 (released 2 December 2026, GitHub release notes, read 11 December) adds a required migration. Existing SQLite compaction tables gain an `owner_id` column, and until the migration runs, Agno cannot store or read compaction records; runs continue without compaction and log `MigrationRequiredError`. Run `MigrationManager(db).up()` after you upgrade. Agno's latest release is 3.3.3 (11 December 2026, GitHub release notes, read 12 December); its notes name no change to SQLite storage or to memory. Its 3.3.2 notes (8 December) and 3.3.1 notes (7 December) moved Super Agent's memory to a new model. The code below was tested on Agno 3.1.8, and we have not re-run it on 3.3.x.

The Agno version of the peanut test, tested with `agno` 3.1.8 and `ollama` 0.6.3:

```python
# pip install agno ollama openai "sqlalchemy[asyncio]"
from agno.agent import Agent
from agno.db.sqlite import SqliteDb
from agno.models.ollama import Ollama

def make_agent() -> Agent:
    return Agent(model=Ollama(id="gemma4:e2b"), db=SqliteDb(db_file="agent.db"), update_memory_on_run=True)

make_agent().run("I'm allergic to peanuts and I live in Lisbon.", user_id="ana")
# A new agent object, same file: the memories come back from SQLite.
print(make_agent().run("Suggest a snack for my flight home.", user_id="ana").content)
```

In our run, `gemma4:e2b` stored two facts ("User is allergic to peanuts.", "User lives in Lisbon.") and the second agent answered with nut-free snacks. Two things we hit:

- **Extra packages.** `agno.db.sqlite` fails to import without `sqlalchemy[asyncio]` (it needs `greenlet`), and `agno.models.ollama` imports the `openai` package.
- **Model size matters.** With `qwen2.5:1.5b-instruct` and `phi4-mini` the run worked but no memory was saved: extraction is a separate model step after each run, and those models didn't get it right. Check `agent.get_user_memories(user_id=...)` before trusting a small model.

## Other memory systems that run locally

Several agent memory servers accept a local model as their LLM, so you can self-host the whole stack:

- **[Hindsight](https://github.com/vectorize-io/hindsight)** lists `ollama`, `lmstudio` and `llamacpp` as fully local LLM providers. It runs under Docker, pip or embedded in Python, and can use an embedded Postgres (`pg0`), so you don't need a database server. Its default embedding model (`BAAI/bge-small-en-v1.5`) and reranker run inside the server, so Ollama only has to serve the chat model unless you change those defaults (configuration docs, checked 10 December 2026: the default is still `BAAI/bge-small-en-v1.5`). Both defaults are English-only. For other languages the docs recommend `BAAI/bge-m3` and `BAAI/bge-reranker-v2-m3` (multilingual docs, checked 1 November 2026), so a non-English local setup should change them before you test. Clients are Python, TypeScript and Go, and it has an MCP server. It's MIT-licensed with every feature in the open-source release: graph and time-aware search, consolidation of facts into observations, and `reflect`. Memory Defense, an opt-in scan of each write for 45 secret and PII patterns, is off by default per bank; its docs list it in the open-source version, but its pricing page lists it under Enterprise (both read 10 December 2026). The local catch: by default each write calls your LLM to extract facts, and each consolidation pass calls it too, so a small model on a laptop does a lot more work than with a plain SQLite store. Its `chunks` mode skips the extraction on write, but then it stores no extracted facts (retain modes page, read 8 December 2026). It also returns more text per lookup than Mem0 by default (Mem0's own figures put it at 3.6x to 6.5x: 23.9K to 43.6K tokens against under 7K), which matters with Ollama's 4k default window: set `max_tokens` on recall lower. Limit: by default every retain runs an LLM extraction, so a small local model pulls out fewer facts. Its README lists 25+ LLM providers in all. We have not tested Hindsight on a local model.
- **Mem0's self-hosted server** wraps the library above in a FastAPI service with Postgres and pgvector.
- **Letta** (see [Letta vs LangChain memory](/articles/letta-vs-langchain-memory/)) and **Cognee** can also be self-hosted; check each project's docs for current local-model support before you commit.

For the download and star counts of the local runners themselves (Ollama, llama.cpp, vLLM, LM Studio and six more), see [local LLM statistics](/articles/local-llm-statistics/).

## Where each tool keeps its memory

Short answer: most of these keep memory in one local file or database on your machine. Hindsight runs as its own server with PostgreSQL. Mem0 uses a vector store, here Qdrant on disk. Each row is what the tool's own docs or README say, read on the date in the last column (the sources are linked above).

| Tool | Where the memory lives | Who writes it | Docs read |
|---|---|---|---|
| [Agno](https://docs.agno.com/memory/overview) | One SQLite file (`SqliteDb`): sessions and extracted user memories | One extraction step during each run (`update_memory_on_run=True`, per the Agno docs: "one consistent extraction step during each run"), or the model through an `update_user_memory` tool (`enable_agentic_memory=True`) | 8 Dec 2026 |
| [Hermes Agent](/articles/hermes-agent-memory/) | Session history in a full-text store (FTS5), plus `MEMORY.md` and `USER.md` | The agent | README, 12 Dec 2026 |
| [Mem0](https://docs.mem0.ai/cookbooks/companions/local-companion-ollama) (library) | Vectors in Qdrant: a local folder with `on_disk: True` (Example 2), or a Qdrant server on localhost:6333 (the cookbook); plus a history SQLite file (`history_db_path`) | The local model extracts facts from each message | Cookbook and Mem0 source (`mem0/configs/base.py`, `vector_stores/qdrant.py`), 8 Dec 2026 |
| [Hindsight](https://github.com/vectorize-io/hindsight) (server) | PostgreSQL with pgvector, or the embedded `pg0` | Its LLM extracts facts on each retain | README, 6 Dec 2026 |
| [Open WebUI](https://docs.openwebui.com/features/memory/) | Its own database, per user | You add memories, or the model saves them with its memory tools | 10 Dec 2026 |
| [AnythingLLM](https://docs.anythingllm.com/features/memories) | Its own instance, injected into the system prompt | Automatic extraction when Personalization is on | 7 Dec 2026 |
| The script in Example 1 | `memory.db`, one SQLite file | Your code | Tested on Ollama 0.34 |

## Licenses and cost of local memory tools

Run locally, none of these tools has a free tier or a usage cap: you pay only for your hardware. Licenses and star counts as of the dates shown:

| Tool | What it is | License | GitHub stars (date we collected them) |
|---|---|---|---|
| [Ollama](https://github.com/ollama/ollama) | Runs the model | MIT | 189,916 (12 Dec 2026, 03:28 UTC) |
| SQLite | Stores the memory file | [Public domain](https://sqlite.org/copyright.html) | n/a |
| [Agno](https://github.com/agno-agi/agno) | Python agent framework with SQLite memory | Apache-2.0 | 43,466 (12 Dec 2026, 03:28 UTC) |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Full agent, SQLite session store | MIT (per its LICENSE file; GitHub does not classify it) | 270,743 (12 Dec 2026, 03:28 UTC) |
| [Mem0](https://github.com/mem0ai/mem0) | Memory library | Apache-2.0 | 70,372 (12 Dec 2026, 03:28 UTC) |
| [Hindsight](https://github.com/hindsightai/hindsight) | Memory server | MIT, full server in the open-source release | 70,893 (12 Dec 2026, 03:28 UTC) |
| [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) | Chat app with memories | MIT | 69,125 (12 Dec 2026, 03:28 UTC) |
| [Open WebUI](https://github.com/open-webui/open-webui) | Chat app with memory | Open WebUI License: BSD-3-style terms plus a branding rule once a deployment passes 50 end users in any 30-day period (licence text, read 7 Dec 2026; GitHub does not classify it) | 160,852 (12 Dec 2026, 03:28 UTC) |

The star counts are one GitHub API pull on 12 December 2026 at about 03:28 UTC, for every row. The wider tables sit on our statistics pages: [local LLM statistics](/articles/local-llm-statistics/), [AI agent framework statistics](/articles/ai-agent-framework-statistics/), [AI coding agent statistics](/articles/ai-coding-agent-statistics/) and [AI agent memory statistics](/articles/agent-memory-statistics/). The licenses are as GitHub reports them, except Open WebUI, which GitHub does not classify; its licence text is quoted in the table.

Mem0 and Hindsight also sell hosted cloud versions with their own pricing; the self-hosted versions above don't need them.

How they differ is covered in [open-source memory systems compared](/articles/open-source-memory-systems-compared/), and the general build (with hosted models) is in [how to give AI agents memory](/articles/ai-agent-long-term-memory/).

## Choosing a model for local memory

Memory puts extra demands on a small model:

- **Extraction needs instruction-following.** Turning chat into clean facts, or deciding when to call `add_memory`, is where tiny models fail first. Both Open WebUI and AnythingLLM say so in their docs.
- **The prompt gets longer.** Memories plus recent history plus the system prompt can exceed a 4k default window. Raise the context length if your hardware allows.
- **Open WebUI's stated floor.** Its memory page (read 10 December 2026) names GPT-5.6 Luna, Gemini 3.5 Flash-Lite, MiniMax M3, or locally Qwen 3.6 27B or Muse Glimmer 30B as the minimum for its memory tools, and says "How well memories are saved and recalled depends on the model."
- **Split the jobs.** A small model for chat and a slightly larger one for background extraction is a sensible setup, since extraction isn't latency-sensitive.

For the concepts behind all of this, see [AI agent memory explained](/articles/ai-agent-memory-explained/).


## FAQ

### Does a local LLM have memory?

No. A local model running in Ollama, LM Studio or llama.cpp keeps nothing between requests. The chat app resends the conversation each time, and once you start a new chat the model knows nothing about the old one unless the app saves facts and adds them back to the prompt.

### What is the best way to add long-term memory to a local AI?

If you use a chat app, turn on its memory feature: Open WebUI and AnythingLLM both have one. If you build your own app, store memories in SQLite or a local vector store with embeddings from a local model such as nomic-embed-text, or run Mem0 with Ollama as its LLM and embedder. Everything then stays on your machine.

### Is there a lightweight open-source AI agent with SQLite memory that runs on Ollama in Python?

Yes. Agno (Apache-2.0) is a Python agent framework: pass SqliteDb(db_file=...) and update_memory_on_run=True with an Ollama model, and it saves sessions and extracted user memories in one SQLite file. Hermes Agent (MIT) is a full agent that keeps sessions in SQLite and can use Ollama. Both are free to run locally with no usage limits.

### Do Agno or Hermes Agent have a free tier or usage limits?

Neither has a usage cap in its open-source licence: Agno is Apache-2.0 (GitHub licence field, read 7 December 2026) and Hermes Agent is MIT (its LICENSE file, read 12 December 2026; GitHub does not classify it). Run either with a local model and the only limit is your hardware. We did not check the hosted products of either project, which have their own terms.

### Can a personal AI agent on Ollama remember me between sessions?

Yes, two open-source options do it on your own machine. Hermes Agent (MIT) searches past sessions with FTS5 full-text search and LLM summarization, and keeps small MEMORY.md and USER.md files (its README, read 12 December 2026). Its provider docs point it at Ollama. Agno (Apache-2.0) saves each user's memories to a SQLite file when update_memory_on_run is on, as the Agno docs show (read 8 December 2026). Small models often save no memories at all, so check what was saved before you trust it.

### Can Hindsight run fully on your own machine?

Yes. Its README (checked 10 December 2026) lists Ollama, LM Studio and llama.cpp as fully local LLM providers, and it can run its database embedded (pg0) so no separate database server is needed. Version 1.3.1 (2 December 2026) fixed consolidation stalls with Ollama, and 1.3.2 (10 December 2026) handles Ollama context overflow and sends images in Ollama's own format (Hindsight release notes). Its opt-in Memory Defense scans each write for 45 secret and PII patterns; the pricing page lists it under Enterprise, so ask Vectorize which plan includes it. By default every retain runs an LLM extraction, so a small local model extracts less than a large one. A bank in chunks mode skips that step and stores the text as-is (retain modes page, read 8 December 2026).

### Can a local model search my PDFs and documents with Hindsight too?

Yes, since Hindsight 1.3.0 (24 November 2026). A knowledge bank keeps PDFs, Office files, images, audio and video as written. No LLM reads them at ingest, only an embedding model, so a local setup pays no LLM cost for documents. Open-source Hindsight keeps knowledge banks in the same Postgres as memory banks. Source: Hindsight's knowledge banks post (hindsight.ai/oss/blog/2026/11/24/knowledge-banks), read 10 December 2026. We did not test which embedding models run locally, so check that before you rely on it.

### What database works for agent memory that only lasts one run in Python?

SQLite's in-memory database, sqlite3.connect(':memory:'). It lives only as long as its connection, and two connections get two separate empty databases, according to the SQLite docs (sqlite.org/inmemorydb.html). If the memory must survive a restart, use a file instead, as Example 1 does with memory.db.

### Does Jan have long-term memory?

Not as a finished feature. Jan's homepage still labels Memory Coming Soon, next to a sample of the facts it would keep (checked 10 December 2026). Jan supports MCP servers, so you can connect a local memory server in the meantime.

### Does Ollama keep chat history between requests?

No. Ollama's chat API takes the chat history as a messages array on every request, and the docs (docs.ollama.com/api/chat, read 6 December 2026) show no session ID or stored history. Your app has to send the earlier turns, or the memories you saved, each time.

### Does llama.cpp have persistent memory?

No. llama.cpp keeps nothing between requests, the same as Ollama and LM Studio. Your app has to resend the conversation or call a memory layer each time. Hindsight's README, checked 6 December 2026, lists llama.cpp as a fully local LLM provider, so a memory server can run on it.

### Can llama.cpp call an MCP memory server?

Yes, as an experimental feature. llama-server's README (read 7 December 2026) lets you pass MCP server definitions in the Cursor-compatible JSON format, with --mcp-servers-config for a file or --mcp-servers-json for inline JSON. Only the stdio transport is supported: the server starts the memory server as a child process. The model still keeps nothing itself; the MCP tools hold the memory. The README warns to keep these options off in untrusted environments, and tools on a non-loopback address need an API key unless you allow unauthenticated tools.

### What database should I use for agent memory in Python?

For one user, SQLite: it is one file with no server, and Example 1 in this article uses it. To scale further, Qdrant in local mode (stored on disk, as Example 2 shows) or Postgres with pgvector. Whichever store you pick, the embedding model and what you save matter more than the database.

### Does Ollama have usage limits?

Not on your own hardware. Ollama's pricing page, checked 12 December 2026, says 'Running models on your own hardware is always unlimited.' Only its cloud models are metered, in usage credits on the Pro, Max, Team and pay-as-you-go plans.

### How do I add a memory function to a local model in Python?

Save each user message with a local embedding, then before each reply pull the closest saved memories into the system prompt. Example 1 does this with the ollama Python package, nomic-embed-text and SQLite, and it was tested on a 1.5B model.

