# Episodic Memory in AI Agents (2026): Recall Events, FAISS

> Episodic memory in AI: a record of past events with their time and context. What an episode holds, how agents recall it, and a FAISS build.

Source: https://aiagentmemory.org/articles/episodic-memory-in-ai-agents/ · Updated 2026-12-12 · aiagentmemory.org


As of 12 December 2026, **episodic memory in AI agents** (also called episodic memory in agentic AI) is a store of specific past events, each tied to when it happened and in what context. It lets an agent answer "what happened last time?" and reuse what worked. LLMs don't have it built in: the agent's code saves episodes outside the model and retrieves the relevant ones into the prompt. The systems compared below differ on how each event keeps its time and outcome. Hindsight stores the time each event occurred; Mem0 stores each memory with the metadata you send; Zep keeps each source episode and stores the time a fact became invalid. Their docs were checked on 6 to 11 December 2026. On 11 December 2026 the Hindsight retain docs (the five retain modes and the mission heading), the Hindsight 7 December post (every number quoted on this page matches), Mem0's comparison page (94.4, 92.5, 64.1 and 48.6) and the Mem-∞ abstract (95.0, 77.0 and "above Hindsight, Zep and Mem0") were read again. On 10 December the EMemBench abstract was read again.

The term comes from psychology. Endel Tulving coined "episodic memory" in 1972 to separate remembering an event from knowing a fact ([Wikipedia](https://en.wikipedia.org/wiki/Episodic_memory)). Agent designers kept the split. This page covers what goes into an episode, how agents retrieve and learn from episodes, and a working FAISS example. For how episodic memory fits next to the other types, see the [AI agent memory explained](/articles/ai-agent-memory-explained/) guide. For how a stored episode gets back into the prompt, see [how does memory work in AI](/articles/how-ai-memory-works/).

For the build steps, see [long term memory design for conversational AI](/articles/ai-agent-long-term-memory/), with tested Python.

## What is episodic memory in AI agents?

**Episodic memory in an AI agent is a collection of records of past experiences, such as conversations, task attempts and tool results, each stored with its time, its context and often its outcome. The agent retrieves relevant episodes into its working context to guide what it does next.**

The CoALA framework ([Sumers et al., 2023](https://arxiv.org/abs/2309.02427)) defines it as memory that "stores experience from earlier decision cycles" (paper text checked 8 December 2026). Its examples include input-output pairs, event logs and game trajectories from earlier episodes. During planning, the agent pulls episodes back into working memory to reason over them. After acting, it can write new experiences back as a form of learning.

LangGraph's [memory docs](https://docs.langchain.com/oss/python/langgraph/memory) give the practical angle: for agents, episodic memory "is often used to help an agent remember how to accomplish a task," and it's often implemented as few-shot examples picked from past runs.

### What is episodic memory in an LLM?

A plain LLM has no episodic memory. Its weights store general patterns from training, not a record of your conversation from last week. Each API call starts fresh. What looks like recall within a chat is just the app resending earlier messages.

The 2025 position paper [Position: Episodic Memory is the Missing Piece for Long-Term LLM Agents](https://arxiv.org/abs/2502.06975) (Pink et al.) sets out five properties a real episodic memory needs, and checks which current techniques have them:

| Property | Meaning | Who has it today (per the paper) |
|---|---|---|
| Long-term storage | Memories last across a lifetime of use | External memory (RAG, GraphRAG) and parametric methods; not in-context memory |
| Explicit reasoning | Memories can be recalled and reasoned over | In-context, RAG, GraphRAG, fine-tuning |
| Single-shot learning | Learned from one exposure | In-context memory; knowledge editing partly |
| Instance-specific | Keeps the details of one particular event | In-context; unclear for RAG |
| Contextual | Bound to when, where and why it happened | Clearly only in-context methods |

The paper's conclusion is that no single technique covers all five. Long context forgets when the window ends. Retrieval over chunks loses the binding between an event and its context. Fine-tuning can't learn from one exposure. That's why practical episodic memory is a design problem, not a library call.

## What an episode record should contain

A useful episode stores more than raw text. The fields that matter most:

- **When:** a timestamp, so the agent can order events and answer time questions.
- **Who and where:** user ID, session, task or environment.
- **What happened:** the observation, the action taken, the result.
- **Why it mattered:** an outcome or score (success, failure, user feedback).
- **Importance:** a rating used at retrieval time.
- **A link to the source:** the original messages, so a bad summary can be checked.

LangMem's [episodic memory guide](https://langchain-ai.github.io/langmem/guides/extract_episodic_memories/) uses an `Episode` schema with four fields: `observation` (the context), `thoughts` (the reasoning that led to the action), `action` (what was done) and `result` (the outcome and what to do better next time). An LLM fills the schema after a successful interaction. The point is to record *how* a success happened, not just *that* it happened.

## How agents retrieve episodes

Similarity alone is a weak signal for episodes. A memory from five minutes ago usually matters more than an equally similar one from last year. [Generative Agents](https://arxiv.org/abs/2304.03442) (Park et al., 2023), the best-known episodic design, scores every memory on three signals (figures checked against the paper's full text on 8 and 11 December 2026):

- **Recency:** exponential decay over game hours since the memory was last retrieved, with a decay factor of 0.995.
- **Importance:** the LLM rates each memory from 1 (mundane) to 10 (poignant) when it's created. Cleaning up the room scores about 2; asking a crush on a date scores about 8.
- **Relevance:** cosine similarity between the memory's embedding and the query's embedding.

Each score is min-max normalized to [0, 1], and the three are summed with equal weights. The top memories that fit in the context window go into the prompt. Generative Agents also triggers **reflection** when the summed importance of recent events passes 150, which in practice happened two or three times per simulated day. Reflections are higher-level conclusions written back into the same memory stream.

Current memory servers add an explicit time signal. [Hindsight](https://github.com/vectorize-io/hindsight) (MIT) stores a time with each extracted fact and runs a time-range search next to semantic, keyword, graph and temporal recall, then fuses and reranks the results. That's what lets "what did we discuss two weeks ago?" hit the right episodes instead of the most similar ones. Since Hindsight 1.3.1, recall reads the dates in a question with hs-date-1, a small MIT model that makes no LLM call. On 834 date tests written for dateparser, Hindsight reports 98.7% against dateparser's 91.0% ([Hindsight blog, 4 December 2026](https://hindsight.ai/oss/blog/2026/12/04/hs-date-1); vendor-run). Its sourced win for long histories is BEAM 10M: 64.1 against Mem0's 48.6, on Mem0's own comparison page, where Mem0 ran the test. Hindsight's own LongMemEval S and LoCoMo scores are 94.6 and 92. The limits for episodes: retain stores extracted facts, not the event's wording, and by default every write calls an LLM. The default `concise` mode has an LLM pull facts out of each chunk; `verbatim` keeps the original chunk text with the extracted entities and dates added; `chunks` stores the text as-is with no LLM call. Pick the mode per bank before you write episodes you may need to quote (Hindsight's [retain docs](https://hindsight.ai/oss/developer/retain), read 5, 7 and 8 December 2026). The same docs say a tight `retain_mission` can leave a document with no facts: it is stored, but it creates no memories, so recall has nothing from it (retain docs, "When a mission excludes everything in a document", read 11 Dec 2026). Recall also returns more context per query than Mem0: 23.9K tokens against 6.7K on LongMemEval, by Mem0's measurement. Set `max_tokens` lower to cut that.

## How agents learn from episodes

Storing episodes only pays off if they change future behavior. Three patterns show up in research and frameworks.

### Few-shot examples from past runs

The agent retrieves similar past tasks and includes them as examples in the prompt. LangGraph notes that "sometimes it's easier to 'show' than 'tell'," and that the hard part is choosing the most relevant examples for each input. This works well for tool calling, formatting and classification tasks.

### Reflection on failures

[Reflexion](https://arxiv.org/abs/2303.11366) (Shinn et al., 2023) has the agent write a verbal reflection after a failed attempt and keep it in an "episodic memory buffer" for the next try. With this loop it reported 91% pass@1 on HumanEval, against 80% for GPT-4 at the time (paper abstract, checked 6 December 2026). CoALA classifies those reflections as semantic knowledge, since they're lessons rather than event records. The line between the two types is blurry by design.

### Consolidation into facts

Over time, many episodes should collapse into a few stable facts or beliefs. Generative Agents' reflections do this, and so do background jobs in current memory systems. Hindsight, for example, keeps **experiences** (the agent's own episodes) separate from **world facts**, then consolidates both into observations. More on this in [memory consolidation in AI agents](/articles/memory-consolidation-ai-agents/).

## Building episodic memory with FAISS

[FAISS](https://github.com/facebookresearch/faiss) is a vector index, not a memory system, so you keep metadata yourself. This sketch stores episodes, finds candidates by similarity, then reranks with recency and importance in the style of Generative Agents:

```python
import time
import faiss
import numpy as np
from openai import OpenAI

client = OpenAI()
DIM = 1536  # text-embedding-3-small

def embed(texts: list[str]) -> np.ndarray:
    resp = client.embeddings.create(model="text-embedding-3-small", input=texts)
    vecs = np.array([d.embedding for d in resp.data], dtype="float32")
    faiss.normalize_L2(vecs)  # unit vectors: inner product = cosine
    return vecs

class EpisodicMemory:
    def __init__(self):
        self.index = faiss.IndexFlatIP(DIM)
        self.episodes: list[dict] = []  # same order as vectors in the index

    def add(self, text: str, importance: int, outcome: str = "") -> None:
        self.index.add(embed([text]))
        self.episodes.append(
            {"text": text, "importance": importance, "outcome": outcome, "ts": time.time()}
        )

    def recall(self, query: str, k: int = 3, candidates: int = 20, decay: float = 0.995):
        if not self.episodes:
            return []
        n = min(candidates, len(self.episodes))
        sims, ids = self.index.search(embed([query]), n)
        now = time.time()
        scored = []
        for sim, i in zip(sims[0], ids[0]):
            ep = self.episodes[i]
            recency = decay ** ((now - ep["ts"]) / 3600)  # decay per hour
            score = float(sim) + recency + ep["importance"] / 10
            scored.append((score, ep))
        scored.sort(key=lambda x: x[0], reverse=True)
        return [ep for _, ep in scored[:k]]

memory = EpisodicMemory()
memory.add("Deploy failed: DB migration timed out after 300s on orders table.", 8, "failure")
memory.add("User asked for a CSV export of March invoices; sent via email.", 3, "success")
for ep in memory.recall("Why did the last deploy break?"):
    print(ep["text"], ep["outcome"])
```

Two simplifications to know about. Generative Agents decays from the time a memory was last *accessed*, not created, and it normalizes all three scores before summing. `IndexFlatIP` does exact search, scanning every vector per query; for large stores FAISS also offers approximate indexes such as HNSW.

## How the real systems store episodes (checked 6, 7 and 9 December 2026, and 12 December for Hermes and OpenClaw)

Six shipped memory systems, read from their own docs on 6, 7, 9 and 12 December 2026. The ChatGPT and Claude rows are in the section above.

| System | What it keeps from an event | Time and outcome | Source |
|---|---|---|---|
| [Hindsight](https://hindsight.ai/oss/developer/retain) | Retained text becomes facts. Hindsight tracks when each fact was told and, for events, when they occurred. The retain mode sets how much original text stays: `concise` (default) keeps extracted facts; `verbose` adds richer facts with context; `custom` uses your own extraction rules; `verbatim` keeps the original chunk text plus extracted entities and dates; `chunks` stores the text as-is with no LLM call | For events, the time it occurred ("married in June 2024"); for general facts, no occurrence time. It also keeps when it was told. Time-range search over those times; since 1.3.1, hs-date-1 reads dates in questions | Hindsight retain docs ("Understanding Time"), read 8 Dec 2026 |
| [Mem0](https://docs.mem0.ai/core-concepts/how-it-works) Facts extracted from messages, stored with the metadata you send. Memories are kept apart by `user_id`, `agent_id`, `app_id` and `run_id` (session scope), per [entity-scoped memory](https://docs.mem0.ai/platform/features/entity-scoped-memory) | The how-it-works page (read 11 Dec 2026) names no timestamp extracted at write time; any time value is metadata you supply. No outcome per event | Mem0 docs, read 7, 9 and 11 Dec 2026 |
| [Letta](https://docs.letta.com/agent-sdk/memory) | Each memory is a Markdown file in a git-backed repository the agent owns; `system/` files go in the prompt every turn, and other files are read on demand. Background "dreaming" subagents review recent conversations | The memory page states no timestamp for each entry; no outcome field | Letta memory docs, read 8 Dec 2026 |
| [Hermes Agent](https://hermesagent.com/docs/user-guide/features/memory) (memory page, read 12 December 2026) | Every CLI and messaging session is kept whole in a SQLite store with full-text search; the agent reads past sessions with `session_search`. Two small files, `MEMORY.md` and `USER.md`, hold notes and the profile | The memory page names no time or outcome field for each event | Hermes memory docs, read 12 Dec 2026 |
| [OpenClaw](https://docs.openclaw.ai/concepts/memory) (memory page, read 12 December 2026) | One dated note per day in `memory/YYYY-MM-DD.md`, which holds "detailed daily notes, observations, session summaries, and raw context". Session transcripts can be searched when session indexing is on; the page does not say whether it is on by default | The file date is the time; the page names no outcome field | OpenClaw memory docs, read 12 Dec 2026 |
| [Zep](https://help.getzep.com/concepts) | Raw "episodes" are the input: chat messages or business data. Facts and relationships are derived from them in a temporal graph, and each fact links back to the episodes it came from. Episodes are also one of the context types Zep returns, next to facts, entities and summaries | When new data contradicts a fact, Zep stores the time the fact became invalid | Zep concepts page (source episodes, context types and temporal graph, read 11 Dec 2026); invalidation from the [Zep paper](https://arxiv.org/abs/2501.13956), read 8 Dec 2026 |

Hindsight and Zep describe the keep-the-source idea this page recommends: a record of what happened, plus a way to get back to the original text. Mem0 and Letta describe memory files and extracted memories, not a record of each event's outcome. On 9 December 2026 the Zep fact-invalidation line, the Mem0 scope identifiers (Mem0's entity page lists `app_id` too) and Letta's dreaming section were read again, and they match the rows above. None of these docs is an independent test. The question to ask any system: does it keep the event's own text, and does each event carry a time and an outcome?

## Episodic vs semantic memory

| | Episodic memory | Semantic memory |
|---|---|---|
| Stores | Specific events with time and context | General facts and concepts |
| Example | "On 3 May the user asked for a refund and was angry about the delay" | "The user is a premium customer" |
| Grows | With every interaction | Slowly, as facts are learned or changed |
| Main retrieval signals | Similarity, recency, importance, time range | Similarity, entity match, exact keys |
| Typical use | Recall past conversations, reuse successful runs | Personalize, ground answers |

Semantic memory is often derived from episodic memory: many episodes about a user ordering vegetarian meals become one fact. The [semantic memory in AI agents](/articles/semantic-memory-ai-agents/) page covers the fact side.

## Newest research: episodic state inside the model (3 December 2026)

Mem-∞ ([arXiv 2612.05129](https://arxiv.org/abs/2612.05129), submitted 3 Dec 2026) keeps an "evolving episodic state" in a learned model instead of in a database of episode records. Its authors report that the 4B model (Mem-∞-4B) reaches 95.0% on LoCoMo with plain RAG, and 77.0% on BEAM-1M with a simple multi-turn agentic RAG loop, which they say is above Hindsight, Zep and Mem0. The arXiv abstract was re-read on 11 December 2026 (submitted 3 December): 95.0% on LoCoMo with naive RAG, and 77.0% on BEAM-1M with a multi-turn agentic RAG loop. These are the authors' own numbers, from a preprint a few days old. For the BEAM 1M score, Hindsight's own figure is 73.9 (see [agent memory leaderboard](/articles/agent-memory-leaderboard/)); the two may not use the same setup, so compare them with care. For now, the episode record you can inspect and delete is still the practical choice.

## How ChatGPT and Claude keep past episodes

Both products are consumer apps, not agent frameworks, but their help pages show how a shipped system handles episodes. Read 5 December 2026:

| | ChatGPT ([OpenAI Help: Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)) | Claude ([Anthropic Help: chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)) |
|---|---|---|
| What is kept | Saved memories, past chats, custom instructions, files and connected apps, depending on plan | Memory as separate topics, saved as you chat; past chats are searchable |
| How it is used | ChatGPT decides which information is relevant; memory "does not retain every detail from every conversation" | Search of past chats runs as a tool call on paid plans; memory context is carried into new conversations |
| Time and outcome per event | Not described on the help page | Not described; the page says memory is saved as topics, not as a summary at the end of each chat |
| User control | Review, correct or delete a memory; "Delete and turn off memory"; a Sources panel shows what was used | Switch off chat search in settings; incognito chats are not searched |

Neither page describes the episode record this page recommends (time, context, outcome). So for an event with a date, the time field is one you add yourself, or a memory system has to store it.

## Benchmarks that test episodic recall, and who ran each score

Checked 10 December 2026 (the EMemBench abstract) and 11 December 2026 (Mem0's comparison page). The LongMemEval and LoCoMo rows cite the papers' titles and dates and Mem0's own scores; those two papers were not re-read that day. Mixing harnesses in one row is misleading, so each score says who ran it.

| Benchmark (arXiv, date) | What it tests | Hindsight | Other systems, and who ran them |
|---|---|---|---|
| [LongMemEval](https://arxiv.org/abs/2410.10813) (Wu et al., 14 Oct 2024) | Recall and temporal reasoning across multi-session chats | 94.6 on LongMemEval S (Hindsight's site, Vectorize-run) | Mem0 94.4 (Mem0's comparison page, Mem0-run). OmniMemEval, MemTensor's harness: Hindsight 72.20 under its own setup (third-party harness, not comparable with the 94.6) |
| [LoCoMo](https://arxiv.org/abs/2402.17753) (Maharana et al., 27 Feb 2024) | Very long conversations across sessions | 92 (Hindsight's site, Vectorize-run) | Mem0 92.5 (Mem0-run; Mem0 leads this row). OmniMemEval harness: Hindsight 81.99 |
| [EMemBench](https://arxiv.org/abs/2601.16690) (23 Jan 2026) | Episodic memory of agents in 15 text games and visual settings; questions are built from game trajectories | No Hindsight run found | Authors' result: persistent memory helps open models on text games, less consistently for VLM agents; induction and spatial reasoning stay weak |

The Hindsight limit that matters here: its LoCoMo score is below Mem0's on Mem0's own page, and its recall sends more context per query (see the context section above). Benchmarks test chat recall, not how a memory system handles an event's outcome, so a high score does not show the event record is useful for a task.

## Where Hindsight fits

[Hindsight](https://github.com/vectorize-io/hindsight) (MIT) keeps the agent's own experiences as their own memory type, next to world facts, observations and mental models, and it stores when each event happened. Its sourced wins for episodes:

- **Time-range search.** Recall can filter by time, and since 1.3.1 its date reader hs-date-1 reads dates in questions. On 834 date tests written for dateparser, Hindsight scored 98.7% against dateparser's 91.0% (its own test, vendor-run).
- **Long histories.** On Mem0's comparison page, BEAM 10M is 64.1 for Hindsight against 48.6 for Mem0. Mem0 ran that test.
- **A raw log is close.** In Hindsight's 7 December post, its own DolphinBench run (Claude Haiku 5.5, 4,096-token recall budget) gave Hindsight 71.3% against 70.3% for a raw log. The post calls that a tie. DolphinBench is Mem0's benchmark: in Mem0's run, with Hermes and GPT-5.6 Luna, Mem0 scored 70.67% and Hindsight 69.50%, and Hindsight's team disputes the 69.5 figure. The post's own summary: on questions about a user's past, the raw log was as accurate as Hindsight but slower.

The limits for episodes:

- **Facts, not wording.** The default `concise` mode keeps extracted facts. Use `verbatim` or `chunks` mode to keep the event's own text.
- **An LLM call per write.** By default retain calls an LLM. `chunks` mode skips that call.
- **A tight mission can drop an episode.** With a tight `retain_mission`, extraction can return no facts, so the document is stored but cannot be recalled.
- **More context per recall.** Mem0 measured 23.9K tokens per recall for Hindsight against 6.7K for Mem0 on LongMemEval. Lower `max_tokens` to cut it.
- **No outcome field.** The docs describe no outcome for an event. Put the result in `metadata` (stored as strings) yourself.

Sources: Hindsight's retain docs and its 4 and 7 December 2026 posts (read 8 to 10 December 2026), and Mem0's comparison page (read 10 December 2026).

## Common problems with episodic memory

- **Unbounded growth.** Every turn adds episodes. Without importance filtering, consolidation or expiry, retrieval gets noisy and slow.
- **Lost context.** Chunking a conversation into fragments drops who said what and when. Store episodes at the level of a session or a task step, with metadata.
- **Weak time handling.** Questions like "what did we discuss two weeks ago?" need timestamps and a time-range filter, not just embeddings. See [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).
- **Recording failures as successes.** If outcomes aren't stored, the agent may copy a past approach that didn't work.
- **Privacy.** Episodes are raw personal data. Scope them per user and support deletion.

**See also:** episodic memory is one of the four [types of AI agent memory](/articles/ai-agents-memory-types/), next to working, semantic and procedural memory.


## FAQ

### What is episodic memory in AI agents and agentic AI, and does an LLM have it?

An LLM has no episodic memory of its own. Its weights hold general knowledge, and it forgets each conversation when the call ends. Episodic memory for LLMs is added by the application: it saves records of specific past events, with time and context, and retrieves the relevant ones into the prompt later. The published example is Generative Agents (Park et al., 2023, arXiv 2304.03442): it keeps a complete record of each agent's experiences in natural language and retrieves them to plan the next day. Checked on the arXiv abstract, 4 December 2026.

### What is the difference between episodic and semantic memory in AI agents?

Episodic memory stores specific events tied to a time and context, such as 'on 3 May the deploy failed after the migration'. Semantic memory stores general facts with no time attached, such as 'migrations must run before deploys'. Agents often turn many episodes into one semantic fact through reflection.

### Does ChatGPT or Claude have episodic memory?

Not inside the model. Both products add it around the model. OpenAI's ChatGPT Memory help page (read 5 December 2026) says memory can draw on past chats and saved memories, and that it 'does not retain every detail from every conversation.' Anthropic's Claude help page (read 5 December 2026) says Claude searches past chats on paid plans, as a tool call, and saves memory as separate topics while you chat. Neither help page describes a time and outcome field for each event, which is what this page recommends.

### Does generative AI have episodic memory?

Not in the model itself. The model keeps nothing between calls, so the episodic record is added around it: a saved event with its time, which the app fetches later. Generative Agents (arXiv 2304.03442) is the published example. In consumer products, OpenAI's post 'Dreaming: Better memory for a more helpful ChatGPT' (4 June 2026, openai.com/index/chatgpt-memory-dreaming/, read 7 December 2026) says memories are updated as time passes: 'You're going to Singapore in July' becomes 'You went to Singapore in July 2026' after the trip. That is closer to a dated event than the help pages describe, but OpenAI does not describe an outcome field.

### Is episodic memory just the chat history?

Not quite. Chat history is the raw log of every message, in order, and it grows until it fills the context window. Episodic memory is a set of records of specific events, each with a time and context, that the agent can search and bring back. You can build episodic memory from chat history: write one record per event (what happened, when, and the outcome), and keep the raw log behind it for checks. A searchable raw log can be enough for some jobs. Hindsight's 7 December 2026 post (vendor-run, not independent) says: 'For answering questions, a searchable log of past messages and a good model are enough. For agents that need to learn, answer fast or run at volume, they aren't.' Its DolphinBench test had a raw log at 70.3% against Hindsight's 71.3%, which the post calls a tie. On CL Bench, the database the agent learned changes halfway through; over the 20 questions after the change, the raw log's score fell from .451 to .215, and Hindsight's went from .581 to .449 (before the change the raw log had .451 and Hindsight .581). Hindsight cost more per question there ($0.024 against $0.004). These are Hindsight's own runs, 5 runs of 40 questions, read 9 December 2026. The same post concedes that for answering questions about a user's past, the raw log was as accurate as Hindsight but slower. Storing the raw log alone is not episodic memory, because the agent has to find the right event later.

### Does Hindsight have episodic memory?

Hindsight keeps a separate type for the agent's own experiences, next to world facts, observations and mental models. It records when an event occurred (for example 'Alice got married in June 2024'), and when it was told the fact. Recall can filter by time range. Two limits: retain extracts facts by default, so the event's wording is not kept unless you use the verbatim or chunks mode; and with a tight retain mission, extraction can return no facts, so the document is stored but cannot be recalled. Sources: Hindsight's retain docs, read 12 December 2026 ('When You Learned It' for the occurred-and-told split, and 'When a mission excludes everything in a document' for the zero-memory case). Its benchmark scores are vendor-run.

### Which benchmarks test episodic memory in agents?

The usual ones test recall of past conversations: LongMemEval (Wu et al., arXiv 2410.10813, 'Benchmarking Chat Assistants on Long-Term Interactive Memory') and LoCoMo (Maharana et al., arXiv 2402.17753, 'Evaluating Very Long-Term Conversational Memory of LLM Agents'). Hindsight's own site reports 94.6 on LongMemEval S and 92 on LoCoMo (vendor-run). Mem0's comparison page, read 11 December 2026, gives Mem0 94.4 and 92.5, so Mem0 leads on LoCoMo; that page is Mem0's run. The table below lists both. Two 2026 papers go past dialogue: REMem (arXiv 2602.13530, Shu, 13 February 2026) reports beating Mem0 and HippoRAG 2 on four episodic benchmarks, by 3.4 points on recollection and 13.4 on reasoning (authors' numbers). AMA-Bench (arXiv 2602.22769, February 2026) argues that dialogue benchmarks miss agent-environment trajectories, and its own AMA-Agent scores 57.22%, 11.16 points above its strongest baseline (authors' numbers; abstracts read 11 December 2026).

### Is there a 2026 benchmark for episodic memory in agents?

Yes: EMemBench (arXiv 2601.16690, 23 January 2026, 'Interactive Benchmarking of Episodic Memory for VLM Agents'). It generates questions from game trajectories, with checkable answers, across 15 text games and multiple visual seeds. Its authors report that persistent memory gives clear gains for open models on text games, but the gains are less consistent for vision agents, and that induction and spatial reasoning remain bottlenecks. These are the authors' results. Source: the arXiv abstract, read 10 December 2026.

### What is the difference between episodic memory, external memory and a cache?

They answer different questions. Episodic memory is a type: specific events, each with a time and context. External memory is a place: the memory lives outside the model's weights, in a database or files. A cache is a stored copy kept to save time or money; it is not one of the memory types, and a cache hit returns an earlier result rather than recording a new event. Episodic memory is usually external. The where-it-lives view is set out in types of memory in AI agents.

### How do you implement episodic memory with FAISS?

Embed each episode's text, add the vectors to a FAISS index, and keep the metadata (timestamp, importance, outcome) in a parallel list. At query time, search the index for the nearest episodes, then rerank them with recency and importance, as Generative Agents does.

