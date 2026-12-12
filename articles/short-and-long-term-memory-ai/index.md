# Types of AI Agent Memory: Working, Episodic, Semantic

> AI agent memory comes in four types: working, episodic, semantic and procedural (the CoALA split). The page also covers parametric vs external memory and how LangGraph, Letta and Mastra name them.

Source: https://aiagentmemory.org/articles/ai-agents-memory-types/ · Updated 2026-12-12 · aiagentmemory.org


As of 12 December 2026, the **types of AI agent memory** are usually split four ways: **working memory** for the current step, and three long-term stores, **episodic** (what happened), **semantic** (what is true) and **procedural** (how to act). The split comes from cognitive science. The CoALA paper mapped it onto LLM agents in 2023. LangGraph and LangMem use these names directly. Most other tools map onto them loosely, and several (Mem0, Google ADK, CrewAI, the OpenAI Agents SDK) use none of the labels. LangGraph's memory overview, re-read on 7 December 2026, still splits long-term memory into semantic, episodic and procedural.

That four-way split is not the only useful one. You can also sort memory by where it lives (model weights, the prompt, or an external store) and by scope (one thread or many). This page covers all three views and shows how real frameworks name their memory types. For the bigger picture of how memory systems store and retrieve data, see the pillar guide, [AI agent memory](/articles/ai-agent-memory-explained/). For the write, store, retrieve and inject steps that every type goes through, see [how does memory work in AI](/articles/how-ai-memory-works/).

## What are the types of AI agent memory?

**AI agent memory types are categories for the information an agent keeps, based on what that information is for: holding the current task (working memory), recalling past events (episodic), knowing facts (semantic), or knowing how to act (procedural).** Each type gets written, stored and retrieved differently, so the type decides the design.

The reference taxonomy is [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427) (CoALA) by Sumers, Yao, Narasimhan and Griffiths, accepted to TMLR in 2024. It starts from a plain fact: language models are stateless, so any memory an agent has is something its code keeps for it. CoALA then organizes that kept information into "multiple memory modules, each containing a different form of information."

## The four CoALA memory types

CoALA borrows its modules from older cognitive architectures like Soar, which already split working memory from long-term procedural, semantic and episodic stores.

| Memory type | What it holds (CoALA) | Typical agent example | Who usually writes it |
|---|---|---|---|
| **Working** | Active information for the current decision cycle: inputs, goals, intermediate results | The current messages, the plan, the last tool output | The agent loop, every step |
| **Episodic** | Experience from earlier decision cycles | "Last Tuesday the deploy failed because the migration timed out" | The agent, after an interaction |
| **Semantic** | Knowledge about the world and about itself | "The user is vegetarian", "API rate limit is 600/min" | The agent (via extraction) or a human-curated corpus |
| **Procedural** | How to act: LLM weights (implicit) and agent code and prompts (explicit) | System prompt, tool code, a skill library | Mostly the developer |

### Working memory

**Working memory** is the hub. CoALA defines it as information kept "for the current decision cycle," including perceptual inputs, retrieved knowledge and active goals. It is more than the context window: it's a data structure that persists across LLM calls, and each prompt is built from a subset of it. In practice this is the message list plus agent state such as a task list. LangGraph calls this short-term memory.

### Episodic memory

**Episodic memory** stores experiences: past trajectories, event logs, earlier conversations. CoALA notes these episodes are typically pulled back into working memory during planning to support reasoning. Generative Agents (Park et al., 2023) is the classic example: every observation goes into a timestamped memory stream. See [episodic memory in AI agents](/articles/episodic-memory-in-ai-agents/).

### Semantic memory

**Semantic memory** stores facts. Classic RAG over Wikipedia is, in CoALA's framing, retrieval from a read-only semantic memory. What makes agents different is that they can also write new knowledge into it, for example facts extracted from a chat or lessons inferred from failures (Reflexion stores reflections like "there is no dishwasher in kitchen"). See [semantic memory in AI agents](/articles/semantic-memory-ai-agents/).

### Procedural memory

**Procedural memory** stores how to act. CoALA splits it into **implicit** knowledge in the LLM weights and **explicit** knowledge in the agent's code and prompts. Unlike the other types, procedural memory can't start empty: the developer has to write it. A research form that learns routines from past runs is [agent workflow memory](/articles/agent-workflow-memory/); the shipped skill formats are compared in [procedural memory in AI agents](/articles/ai-agent-procedural-memory/). CoALA also warns that writing to it is "significantly riskier" than writing to episodic or semantic memory, since a bad update can break the agent or subvert its designer's intent.

## Types of long-term memory in agentic AI

When people ask about long-term memory types, they mean the three persistent stores. LangGraph's [memory guide](https://docs.langchain.com/oss/python/langgraph/memory) uses exactly these three for cross-thread memory.

| Long-term type | LangGraph "what is stored" | LangGraph agent example | Common storage shape |
|---|---|---|---|
| Semantic | Facts | Facts about a user | A profile (one JSON document) or a collection of small records |
| Episodic | Experiences | Past agent actions, often used as few-shot examples | A collection of episodes, searched by similarity |
| Procedural | Instructions | The agent's system prompt | A prompt stored in the store and rewritten from feedback |

The types interact. Generative Agents store raw events (episodic), periodically reflect on them, and write the conclusions ("I like to ski now") as higher-level memories that act like semantic knowledge. CoALA describes the same loop for a code-writing agent: read manuals (semantic), gain experience (episodic), reflect to get new facts (semantic), and build up a code library (procedural).

CoALA also suggests deciding **read and write access per type**. In its retail-assistant example, the agent can read and write episodic memory (to store each customer interaction) but only read semantic memory (the product catalog) and procedural memory (its own code). That's a practical rule: give the agent write access only where mistakes are cheap to undo.

## LLM memory types by where the memory lives

A second view sorts memory by its physical home. This is the split most LLM papers use.

| Where it lives | What it is | How it's updated | Example |
|---|---|---|---|
| **Parametric** | Knowledge stored in the model's weights during training | Pretraining, fine-tuning, model editing | A model knowing Paris is in France |
| **In-context** | Tokens in the current prompt (and their KV cache) | Every call; gone when the call ends | The chat history you resend |
| **External (non-parametric)** | A database the app reads and writes | Any time, per user | A vector store, a knowledge graph, memory files |

The RAG paper (Lewis et al., 2020) introduced the parametric vs non-parametric naming: a seq2seq model as parametric memory, a dense Wikipedia index as non-parametric memory. Weights hold general knowledge, but they can't be updated per user or per conversation. For how plain retrieval compares with agent memory, see [RAG vs agent memory](/articles/rag-vs-agent-memory/).

The two views line up. Working memory is in-context. Episodic and semantic memory for agents are almost always external. Procedural memory spans all three: weights (implicit skill), code and prompts (explicit rules), and sometimes external skill files loaded on demand.

## Memory types by scope: short-term vs long-term

The third view is about scope and lifetime. LangGraph uses it as its main split:

- **Short-term memory** is thread-scoped. LangGraph's docs say it "lets your application remember previous interactions within a single thread or conversation," and LangGraph saves it as agent state through a checkpointer.
- **Long-term memory** is shared across threads. It is "saved within custom namespaces," so the same memories can be recalled in any conversation for that user or app.

Scope is a deployment question, not a content question. A user's dietary preference is semantic memory either way; it becomes long-term once you save it outside the thread.

### Short-term vs long-term memory side by side

| | Short-term memory | Long-term memory |
|---|---|---|
| Scope | One thread, session or task run | Across threads; per user, agent, team or app |
| Lifetime | Until the thread ends or is deleted | Until explicitly updated, expired or deleted |
| Where it lives | Agent state, rendered into the prompt | External store: vectors, graph, tables, files |
| Size limit | The model's context window | Storage; only a small slice is retrieved per call |
| What goes in | Everything in the current exchange | Extracted facts, events, lessons, rules |
| Write cost | Free (append to state) | An LLM extraction call per write, in most systems |
| Read cost | Every token is resent each call | One search per turn, fixed token budget |
| CoALA name | Working memory | Episodic, semantic, procedural memory |
| LangGraph primitive | Checkpointer + `thread_id` | Store + namespace |
| Typical failure | Overflow, lost-in-the-middle, rising cost | Missed recall, stale facts, leaks between users |

Short-term memory is **lossless but small**: the model sees exactly what was said. Long-term memory is **large but lossy**: something decides what to keep, and retrieval decides what comes back. Most memory bugs live in that gap. Short-term memory alone is covered in [short-term memory in AI agents](/articles/short-term-memory-ai-agents/) and long-term memory in [AI agent long-term memory](/articles/ai-agent-long-term-memory/).

### What belongs in which memory

| Information | Short-term | Long-term | Why |
|---|---|---|---|
| The last few messages | Yes | No | Needed verbatim now; little value later |
| A large tool output (web page, log) | Reference only | No | Offload to a file; keep the path |
| The current plan or to-do list | Yes | Sometimes | Save it only if the task spans sessions |
| "I'm vegetarian" | Yes | Yes | Durable preference |
| "I'm on a train right now" | Yes | No, or with expiry | Temporary state |
| What was decided in this meeting | Yes | Yes, as an episode | Users will ask "what did we decide?" |
| A lesson from a failed attempt | Yes | Yes | Prevents repeating the mistake |
| A change to the agent's own rules | No | Yes, with review | Procedural memory; affects every future task |

A quick test: if the user would be annoyed to repeat it next week, promote it. If it would be wrong or creepy to bring up next week, don't.

### Common mistakes

- **Treating a long context as long-term memory.** A bigger window still resets per session and costs more per call.
- **Promoting everything.** Saving every message as a memory recreates the long-context problem inside your database, with worse ordering.
- **Never consolidating.** Without updates, both "lives in NYC" and "moved to SF" stay in the store forever.
- **Weak scoping.** Short-term memory is isolated by thread; long-term memory is only as isolated as your namespaces. Use a user or tenant ID in every key and test deletion.
- **No time on long-term items.** Store timestamps on everything you promote, so the agent can tell old facts from new ones.

## How frameworks name their memory types

Every framework uses its own words. The Hermes Agent and OpenClaw rows were read on 12 December 2026. Dates for the other rows: on 10 December 2026 the Google ADK memory docs were read again, and they do not name episodic, semantic or procedural memory (checked on the page). The Letta memory page was re-read on 11 December for its dreaming trigger. The CrewAI row was checked on 11 December against its current docs page (no episodic, semantic or procedural labels). The LlamaIndex row is from 7 December 2026. Most other rows were re-read on 7 December 2026 (Hindsight's README was checked 5 December 2026; the Claude memory tool on 10 December). On 9 December 2026, LangGraph's overview (semantic, episodic and procedural long-term types) and Mem0's scope identifiers (user_id, agent_id, app_id, run_id) were read again and match:

| Framework | Its memory types | Rough CoALA mapping |
|---|---|---|
| [LangGraph / LangMem](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/) | Short-term (thread state); long-term semantic, episodic, procedural | Direct mapping |
| [Letta](https://docs.letta.com/agent-sdk/memory) (read 8, 10 and 11 December 2026) | Memory files in a git-backed MemFS; files at the memory root are in the prompt every turn (older agents keep them in `system/`), others are read on demand (MemFS docs, 11 December); background "dreaming" subagents review recent conversations and consolidate lessons. Its Dreaming section (read 11 December 2026) gives two triggers, after a set number of completed agent steps (`step-count`, the docs' example is 25) or on context compaction (`compaction-event`), plus an `off` setting; the SDK sets them with a `dreaming` option when the agent is created | root files (older agents: `system/`) act as working plus semantic memory; the agent can also rewrite its own system prompt (procedural), per Letta's [docs index](https://docs.letta.com/llms.txt) |
| [Mastra](https://mastra.ai/docs/memory/observational-memory) | Message history, "working memory" (persistent structured user data like names and goals), semantic recall, Observational Memory | Mastra's working memory is closer to CoALA semantic memory; Observational Memory compresses history into an observation log |
| [Hindsight](https://github.com/vectorize-io/hindsight) | World facts, experiences, observations, mental models (plus pages: mental models written as wiki-style documents) | World facts = semantic; experiences = episodic; observations and mental models = consolidated semantic knowledge |
| [Mem0](https://docs.mem0.ai/platform/features/entity-scoped-memory) | No type names. Separates memories by `user_id`, `agent_id`, `app_id` and `run_id` (session scope), so users, agents, apps and sessions don't mix | A scope split; the pages read name no CoALA type |
| [Graphiti](https://github.com/getzep/graphiti) (Zep's open-source engine; README read 7 December 2026) | Episodes: the raw data as ingested, the source each fact traces back to; facts (edges) between entities, each with a validity window | Episodes = episodic; facts and entities = semantic. No procedural part |
| [Google ADK](https://adk.dev/sessions/memory/) (checked 7 December 2026) | A session (the events and state of one chat) for short-term; a MemoryService for long-term, a searchable archive of past chats | Short-term = session; long-term = MemoryService. Its docs use no episodic, semantic or procedural labels |
| [Claude Code memory](https://code.claude.com/docs/en/memory) (read 6 December 2026) | CLAUDE.md files you write, read at the start of every session; auto memory, where Claude saves what it learns | Our reading, not the docs' wording: CLAUDE.md is mostly procedural (rules); auto memory mixes episodic and semantic notes |
| [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) (Anthropic API docs, read 10 December 2026) | A directory of memory files under `/memories`, which your app stores. Claude creates, reads, updates and deletes files that persist between sessions. The docs name no memory types, and neither does Anthropic's research post on agent memory (6 November 2026; re-read 11 December 2026) | Our reading: each file can hold a fact, an event or a rule, so the type depends on what Claude writes there |
| [CrewAI](https://docs.crewai.com/en/concepts/memory) (read 7 and 11 December 2026) | One `Memory` class that replaces its older short-term, long-term, entity and external types. Default storage is LanceDB in `./.crewai/memory`. No episodic, semantic or procedural labels | The old short-term and long-term names are gone from the current docs; none of the four CoALA labels appears |
| [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/sessions/) (sessions page, read 7 December 2026) | "Session memory" keeps conversation history across runs, in SQLite or another store. No type names | Conversation history only; closest to working memory across runs (our reading) |
| [LlamaIndex](https://developers.llamaindex.ai/python/framework/module_guides/deploying/agents/memory/) (read 7 December 2026) | Chat memory is "short-term memory (i.e. a FIFO queue of messages)". Long-term memory is memory blocks: static, fact extraction and vector. No episodic, semantic or procedural labels | Chat memory is working memory; a fact-extraction block is closest to semantic (our reading) |
| [Hermes Agent memory](https://hermesagent.com/docs/user-guide/features/memory) (read 12 December 2026) | `MEMORY.md` (agent notes, 2,200-character limit) and `USER.md` (user profile, 1,375 characters), both loaded at session start; full past sessions in a SQLite store, searched with `session_search`; skills in `~/.hermes/skills/`. No type names | Our reading: the two notes files are semantic; the session store is episodic; skills are procedural |
| [OpenClaw memory](https://docs.openclaw.ai/concepts/memory) (read 12 December 2026) | `USER.md` (profile) and `MEMORY.md` (durable facts and decisions) load at session start; dated daily notes in `memory/YYYY-MM-DD.md` are searched on demand; a dreaming sweep promotes items into `MEMORY.md`. No type names | Our reading: `USER.md` and `MEMORY.md` are semantic; daily notes are episodic, with a date; skills are procedural and live in separate folders |
| [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) (README, 7 December 2026) | Four layers: L0 conversation, L1 atom, L2 scenario, L3 core and persona. None of the four type names appears | Our reading: L1 atoms are closest to semantic facts, L0 to raw episodes |

### What is observational memory?

**Observational Memory** is Mastra's name for a long-context memory feature added in `@mastra/memory` 1.1.0 (npm release 4 February 2026). Mastra's docs say the observation log is "typically 5 to 40 times smaller" than the messages it replaces (its own figure, not measured here; observational memory docs, read 8 December 2026). Two background agents, an **Observer** and a **Reflector**, watch the agent's conversations and maintain a "dense observation log." Mastra's docs say raw messages and tool results "compress into a dense observation log, which lowers the cost and latency of every call" (checked 6 December 2026). The Observer writes observations; the Reflector merges related ones and condenses the log.

In CoALA terms, it's a working-memory compression scheme that produces something between episodic notes and semantic facts. The idea is close to Generative Agents' reflection step and to the background ("subconscious") memory formation that LangMem describes.

Hindsight's **observations** solve a related problem differently. Instead of replacing the message log, it keeps the raw facts and consolidates them in the background into beliefs with supporting quotes and a proof count, refined as new evidence arrives. It costs an LLM call per write, but the original evidence stays searchable. Since v1.2.2 (19 November 2026) an experimental Observation Tree can write those observations out as a folder of Markdown files, one per topic, grouped by entity, with no LLM call. Details in [Hindsight AI memory](/articles/ai-memory-hindsight/).

Hindsight's observations carry a proof count, the number of stored facts behind each one (Hindsight 1.3.1, 2 December 2026). Hindsight also has **knowledge banks** (v1.3.0, 24 November 2026). They hold documents such as PDFs as written and search them by meaning and keyword, with no LLM reading them at ingest. They are not a memory type: a knowledge bank does not learn about people, so the agent's own memories stay in a memory bank. See [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

**Where Hindsight fits.** It keeps the kinds apart: world facts (semantic), experiences (episodic), and observations and mental models (consolidated semantic knowledge). Its sourced wins and limits for this page:

- **Win: long histories.** BEAM 10M: 64.1 for Hindsight against 48.6 for Mem0, on Mem0's own comparison page. Mem0 ran that test. Hindsight's own BEAM 10M figure is the same 64.1.
- **Win on a changing store, with a cost.** On CL Bench, a database migration changes the facts after question 20. Over the next 20 questions the raw log's score fell from .451 to .215 and Hindsight's from .581 to .449 (Hindsight's own run, 5 runs of 40 questions). Hindsight cost more per question there ($0.024 against $0.004).
- **Limit: a raw log tied it on DolphinBench.** In Hindsight's 7 December 2026 post, its run gave 71.3% against 70.3% for a raw log, and the post calls that a tie. DolphinBench is Mem0's benchmark (arXiv 2609.24971, Table 2, checked 27 November 2026). In Mem0's run, Mem0 scored 70.67% and Hindsight 69.50%. Hindsight's team disputes the 69.5 figure.
- **Limit: writes call an LLM.** By default retain and consolidation both call an LLM, so a stored memory costs more than a line in a list. The `chunks` retain mode skips the retain call.
- **Limit: more context per recall.** Mem0 measured 23.9K tokens per recall for Hindsight against 6.7K for Mem0 on LongMemEval. Set `max_tokens` lower to cut it.

The post's own summary: for questions about a user's past, the raw log was as accurate as Hindsight but slower. Hindsight's runs are vendor-run, not independent. Sources: Hindsight's 7 December 2026 post and retain docs (read 10 to 12 December 2026); Mem0's comparison page (read 11 December 2026). Cognee's README reports 0.67 on BEAM 10M on a 0-1 scale from its own exploratory run, so do not compare it directly with Hindsight's figure.

## How to choose which memory types your agent needs

CoALA's design advice boils down to a short checklist:

1. **Start with working memory.** Every agent needs it. Decide what state lives beyond the message list (plan, task list, retrieved facts).
2. **Add semantic memory if users repeat themselves.** Preferences, profile data and domain facts belong here.
3. **Add episodic memory if past events matter.** Support history, "what did we decide last time," or examples of tasks done well.
4. **Treat procedural memory as code.** Keep the system prompt and skills versioned. Let the agent propose changes, and review them before they ship.
5. **Set read and write access per type.** Write access only where a wrong memory is cheap to fix.
6. **Pick write timing.** Hot path (the agent saves during the turn) or background (a job extracts after the turn).
7. **Measure recall on real questions** before adding more memory types.

Most production chat assistants need only working plus semantic memory. Long-running task agents gain the most from episodic and procedural memory, because that's where learning from past runs happens.

The design choices behind it are covered in [AI agent long-term memory](/articles/ai-agent-long-term-memory/).


## FAQ

### What are the types of memory in an AI agent?

The standard split, from the CoALA paper (Sumers et al., 2023), is one short-term working memory plus three long-term memories: episodic (past experiences), semantic (facts about the world and the user) and procedural (how to act, stored in the model's weights, the agent's code and its prompts).

### What are the types of long-term memory in agentic AI?

Episodic, semantic and procedural. Episodic memory stores what happened, semantic memory stores what is true, and procedural memory stores how to do things. LangGraph and LangMem use the same three types for cross-session memory.

### What is observational memory in AI?

Observational Memory is a feature of the Mastra framework. Two background agents, an Observer and a Reflector, watch the conversation and keep a dense log of observations that replaces raw message history as it grows. In CoALA terms it is a way of compressing working memory into episodic and semantic notes.

### What is working memory in an AI agent?

Working memory is what the agent holds for the current decision: the current messages, the plan and the latest tool outputs. It is the only memory the model reads directly on each call. CoALA defines it as information kept for the current decision cycle. LangGraph calls its thread-level version short-term memory.

### How do you store each type of agent memory?

Working memory lives in agent state and the prompt. Episodic memory is a log of events, searched by similarity. Semantic memory is facts, kept as a profile document, small records or a graph. Procedural memory is the system prompt, tool code and skill files, kept under version control. LangGraph stores long-term memories in a store, grouped by namespace, for example one per user.

### Can episodic memory turn into semantic memory?

Yes. In Generative Agents (Park et al., 2023) the agent stores raw events as episodic memories, periodically reflects on them, and saves the conclusions as higher-level memories that work like semantic facts. CoALA describes the same loop: experience (episodic) leads to new facts (semantic).

### How do you categorize AI agent memory?

Three common ways: by kind (CoALA: working, episodic, semantic, procedural), by where it lives (model weights, the prompt or an external store), and by scope (short-term per thread, long-term across threads). One memory can fall in all three: a user's diet is semantic memory, and once it is saved outside the thread it counts as long-term.

### What is the difference between external memory, a cache and episodic memory for agents?

They answer different questions. Episodic memory is a type: specific events with their time and context. External memory is a place: it lives outside the model's weights, in a database or files. A cache is a stored copy kept to save time or money; it is not one of the four types, and a cache hit returns an earlier result rather than recording a new event. Episodic memory is usually external, so a cache and an episode store can both exist in one system.

### Is a vector database one of the memory types?

No. A vector database is a place where memory can live, not a type of memory. The types say what the memory is for (working, episodic, semantic, procedural). The where-it-lives view says whether it sits in the model's weights, in the prompt or in an external store. Episodic and semantic memory are usually external, and a vector store is a common home for them, alongside graphs, tables and files.

### Does Google use the four memory types (session, semantic, procedural, episodic)?

Not in its agent framework docs. Google's Agent Development Kit (ADK) splits memory in two: a session (its events and state) is the short-term memory of one chat, and long-term knowledge through a MemoryService is a searchable archive that can hold many past chats. The ADK docs do not name episodic, semantic or procedural memory. Checked 10 December 2026 at adk.dev/sessions/memory/ (google.github.io/adk-docs now redirects there).

### What is the difference between episodic and semantic memory in AI agents?

Episodic memory is a record of events, each with its time and context, such as 'the deploy failed last Tuesday because the migration timed out'. Semantic memory is a fact that stays true until it changes, such as 'the user is vegetarian'. The two often feed each other: Generative Agents (Park et al., 2023) store events as episodic memories, reflect on them, and save the conclusions as higher-level memories that work like facts.

### What is the difference between short-term and long-term memory in AI agents?

Short-term memory is what the agent keeps inside one thread or conversation. LangGraph saves it as agent state through a checkpointer. It is lossless but small: the model sees every message until the context window fills. Long-term memory is saved across threads, in a store the agent searches by namespace, such as one per user or app. It is larger but lossy, because something decides what to keep. LangGraph's memory overview, read 7 December 2026, uses this split.

### Does TencentDB Agent Memory use working, episodic, semantic and procedural memory?

Not by name. Its README (read 7 December 2026) describes four layers: L0 conversation, L1 atom, L2 scenario and L3 core and persona. None of the four CoALA type names appears in it. Any mapping to CoALA is our reading: L1 atoms are closest to semantic facts and L0 to raw episodes.

### Which memory types does Hindsight use?

Hindsight's memory types are world facts (general knowledge, the semantic kind), experiences (the agent's own episodes, the episodic kind), observations (beliefs built from facts in the background, with the evidence kept) and mental models (standing answers kept up to date). Its list has no procedural type; the closest are mental models and pages, which the bank writes itself from its memories. Source: the Hindsight README on GitHub, read 11 December 2026 (its memory types section names world facts, experiences, observations and mental models); the mapping to CoALA is ours.

### How do memory types work together in agent planning?

Planning happens in working memory. The agent pulls what it needs into working memory (past episodes, facts, the current goal), reasons over them to pick the next step, and then writes the result back. CoALA describes the episode part: during planning, earlier experiences are pulled back into working memory to reason over them. Procedural memory supplies the rules for how to plan (our reading). The planning patterns are covered in [AI agent planning memory](/articles/ai-agent-planning-memory/). Source: the CoALA paper (Sumers et al., arXiv 2309.02427), read 10 December 2026.

### What is an example of each type of AI agent memory?

Working memory is the current messages and plan, and episodic memory is a past event, such as 'the deploy failed last Tuesday because the migration timed out'. Semantic memory is a fact, such as 'the user is vegetarian', and procedural memory is how to act, such as the system prompt and tool code. CoALA's own retail assistant example gives the agent write access to episodic memory (each customer interaction) and read-only access to semantic and procedural memory.

### Does the CoALA split of memory types hold up?

A 2026 position paper says it leaves out a layer. Roynard, 'The Missing Knowledge Layer in Cognitive Architectures for AI Agents' (arXiv 2604.11364, 13 April 2026, one author; checked 10 December 2026), argues that CoALA has no layer with its own rules for facts, so systems either let facts decay like memories or update facts and experiences the same way. It proposes four layers with their own rules: Knowledge (kept until replaced), Memory (decays over time), Wisdom (changed only on evidence) and Intelligence (not stored). Its abstract mentions companion Python and Rust implementations, and it reports no results of its own (per the abstract, read 10 December 2026).

