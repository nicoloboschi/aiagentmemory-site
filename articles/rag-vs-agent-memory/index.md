# RAG vs Agent Memory: Differences and When to Use Each

> RAG vs agent memory: what retrieval-augmented generation is, how long-term memory differs (writes, updates, time, per-user scope) and how to combine both.

Source: https://aiagentmemory.org/articles/rag-vs-agent-memory/ · Updated 2026-12-12 · aiagentmemory.org


As of 12 December 2026, **RAG vs agent memory** comes down to who writes the data. **Retrieval-augmented generation (RAG)** searches a corpus of documents someone curated, like product docs or policies, and adds the best matches to the prompt. **Agent memory** searches information the agent wrote itself from its interactions, like a user's preferences or what happened last week. RAG is mostly read-only and shared; memory is read-write, per user, and keeps changing.

**Short answer:** use RAG for knowledge that is the same for everyone (docs, policies, manuals). Use agent memory for what the agent learns about each user or task. Most production assistants need both, with two stores searched side by side. In an October 2026 paper, plain RAG over the raw messages scored first on LoCoMo and LongMemEval, two benchmarks with short histories. So measure a RAG baseline before you add a memory system (details below).

They use the same building blocks ([embeddings](/articles/vector-database-for-llm-memory/#embedding-models-for-agent-memory), vector search, reranking), which is why they're often confused. This page explains each one, the differences that matter, and how to run both in one agent.

## What is retrieval-augmented generation (RAG)?

**Retrieval-augmented generation is a technique that answers a question by first retrieving relevant passages from an external collection of documents, then giving them to an LLM together with the question. The model grounds its answer in the retrieved text instead of relying only on what it learned in training.**

The term comes from [Lewis et al. (NeurIPS 2020)](https://arxiv.org/abs/2005.11401), who described "models which combine pre-trained parametric and non-parametric memory for language generation." The **parametric memory** was the model's weights. The **non-parametric memory** was a dense vector index of Wikipedia, searched by a neural retriever.

A typical RAG pipeline today:

1. Split documents into chunks.
2. Embed each chunk and store it in a vector database, often with a keyword index too.
3. At query time, embed the question and retrieve the top matches.
4. Optionally rerank them.
5. Put the best chunks in the prompt and generate an answer.

RAG is good at one thing: answering from knowledge that exists before the conversation starts, and that's the same for everyone who asks.

## What is agent memory?

**Agent memory is a system that saves information from an agent's own interactions, such as facts about a user, past events and lessons from earlier tasks, and retrieves the relevant parts into the prompt in later turns and sessions. It has a write path that decides what to keep and an update path that handles change.**

The model is stateless, so without memory each session starts from zero. A memory system typically:

- **Extracts** facts from conversations with an LLM ("user is vegetarian", "prefers short answers").
- **Scopes** them to a user, agent or project.
- **Updates** or invalidates facts that change.
- **Consolidates** duplicates and old details over time.
- **Retrieves** a few relevant memories per turn.

The full picture of memory types and tools is in [AI agent memory](/articles/ai-agent-memory-explained/).

## RAG vs agent memory: the key differences

| | RAG | Agent memory |
|---|---|---|
| Source of data | Documents curated by people | The agent's own conversations and actions |
| Who writes | An ingestion job | The agent or a memory service, every turn |
| Scope | Usually shared across users | Per user, agent or project |
| Rate of change | When documents are updated | Constantly |
| Changed facts | Replace the document | Must detect and resolve contradictions |
| Time | Rarely matters | Often matters ("what did I say last week?") |
| Unit stored | Document chunks | Extracted facts, events, summaries |
| Main failure | Retrieves the wrong chunk | Remembers wrong or stale facts, or leaks between users |
| Typical tools | Vector DB + chunking + reranker | Mem0, Zep/Graphiti, Letta, LangMem, Hindsight, Memory Bank |

The [Zep paper](https://arxiv.org/abs/2501.13956) (Rasmussen et al., 2025) puts the gap this way (abstract, read 10 December 2026): existing RAG frameworks for LLM agents "are limited to static document retrieval," while enterprise applications "demand dynamic knowledge integration from diverse sources."

## Why RAG over chat history isn't enough

The obvious shortcut is "RAG memory": embed every past message and search it like documents. It works for simple recall, and it's how many memory setups start. It breaks in four places.

**Changed facts.** "I live in NYC" from January and "I just moved to SF" from June both match "where do I live?" Plain RAG has no notion that one replaced the other. The [LongMemEval benchmark](https://arxiv.org/abs/2410.10813) (Wu et al., ICLR 2025) tests this as **knowledge updates**, along with multi-session reasoning, temporal reasoning, information extraction and abstention. Its authors found that commercial assistants and long-context LLMs show a 30% accuracy drop on memory across sustained interactions (abstract, read 10 December 2026).

**Time.** "What did we decide in the last meeting?" needs to know which meeting was last. Chunk similarity doesn't encode order. Hindsight 1.3.1 (2 December 2026) reads dates in a question such as "last Tuesday" with its default reader, text2date: 16 languages, about a millisecond per question, with the old dateparser reader still available by setting `HINDSIGHT_API_QUERY_ANALYZER=dateparser` (its release blog, read 3 December 2026).

**Noise.** Raw messages are full of small talk. A question about diet can retrieve ten "thanks!" messages that happen to sit near a food mention. Memory systems extract facts first, so the search runs over cleaner units. Mem0's paper reports its extraction-based approach saved more than 90% of token cost versus full context (a vendor-run evaluation; abstract read 10 December 2026, which does not name the benchmark).

**Granularity.** LongMemEval's authors found that how you split history into stored units matters, and proposed session decomposition, fact-augmented keys and time-aware query expansion to fix it. Those are memory-specific steps a document RAG pipeline doesn't have. Coding agents show the same thing: in the [REM paper](https://arxiv.org/abs/2610.27377) (October 2026), injecting a past bug-fixing run as a raw trajectory or a plain summary did not help, even when the right run was picked for it. REM, which stores a phase-structured document and recalls it under its own rules, did better: 27.6% resolution against 24.9% on SWE-ContextBench Lite, at 17% lower cost, in the authors' runs. It also found the related past run more often (68.7% against 55.6% match@1, abstract read 10 December 2026). That gap is small, and it comes from the whole REM system, not from the document alone; see [AI coding agent memory](/articles/ai-coding-agent-memory/#does-reusing-past-coding-sessions-help).

Dedicated memory systems handle these four problems at write time, not query time. Graphiti, for example, marks a replaced fact as superseded. **[Hindsight](https://github.com/vectorize-io/hindsight)** tags each fact with its time and entities as it's stored, runs a time-range search next to semantic, keyword and graph search, and folds related facts into **observations** that get refined as new facts arrive instead of piling up. Hindsight reports 94.6 on LongMemEval, the benchmark built around these failure modes (a Vectorize-run result on its Agent Memory Benchmark harness, not independent). That shows its score, not that this design caused it.

## Does plain RAG lose to memory systems on benchmarks?

**Not always. An October 2026 paper found that plain RAG over raw chat history ranked first against the memory systems it tested on LoCoMo and LongMemEval. Its edge was small, and the histories in those tests are short. The case for memory systems rests on histories far longer than these tests, which the paper didn't cover.**

The paper is [Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought](https://arxiv.org/abs/2610.30755) (Bao et al., arXiv, October 22, 2026). Its baseline, Raw-RAG, does no extraction: it embeds the raw conversation, retrieves with dense search, reranks, and hands the evidence to the reader LLM. Overall accuracy (%) from its main table:

| System | LoCoMo, GPT-4o-mini | LoCoMo, GPT-4.1-mini | LongMemEval, GPT-4.1-mini |
|---|---|---|---|
| **Raw-RAG** | **89.07** | **93.70** | **87.53** |
| EverMemOS | 86.76 | 93.05 | 83.00 |
| MemMachine | 88.12 | 91.69 | 74.33 |
| Memora | 80.61 | 86.30 | 87.40 |
| EMem | 78.00 | 84.20 | 83.00 |
| SimpleMem | 78.25 | 83.87 | 76.87 |
| Mem0 | 66.88 | 64.20 | 66.40 |
| Full context | 72.30 | 80.60 | 65.60 |

Every figure in the table matches the paper's Table 3 (both LoCoMo columns and the LongMemEval column; re-checked 10 December 2026 in the paper's arXiv HTML; the same HTML still carries these figures on 12 December 2026). The paper also tested MemOS, MemU, Nemori, MemoryOS, A-MEM and RecMem; all scored below Raw-RAG. Across seven benchmark and model settings (adding MEME and MemoryAgentBench), Raw-RAG came first in six. The paper's abstract puts its lead over the best memory system at 0.13 to 5.53 points.

Why it won, per the authors: raw history keeps more of the evidence a question needs, and extraction throws some away. Even given full access to their own stores, the memory systems trailed raw evidence. So **keep the raw messages** next to whatever you extract.

A second October 2026 paper asks the same question from the cost side. "Memory Tax: Dissecting the Net Value of Agent Memory" (arXiv 2610.34073, Xuan He, submitted 25 October 2026) uses plain RAG as the reference point for measuring what memory adds, and its abstract says many dedicated memory systems "underperform naive RAG in many cases." Its abstract gives no numbers, so read it as a warning to run a RAG baseline, not as a score (abstract read 11 December 2026).

The other side of the argument is a 2026 benchmark that blames plain retrieval. AMA-Bench (arXiv 2602.22769, submitted 26 February 2026, revised 27 May 2026) says existing memory systems "rely heavily on lossy similarity-based retrieval" and "fail to capture causal and objective information." Its authors' system, AMA-Agent, builds a causality graph and scores 57.22% on AMA-Bench, 11.16 points above the strongest baseline; the abstract does not say whether that gap is in points or relative. It is the authors' own benchmark and system, read 9 December 2026. Read the two papers together: retrieval over raw history wins on conversation tests, and cause-and-effect tasks are where similarity search is said to fail.

How far this goes:

- **Short histories.** LoCoMo conversations and LongMemEval's S set fit in a large context window. The authors list longer histories as future work, and say their evidence is "limited to offline conversation on public benchmarks."
- **Storage and privacy.** They name these as costs of keeping raw history, and list privacy and deletion limits as things future work must account for.
- **Scores don't carry across papers.** Mem0 scores 66.40 on LongMemEval here, but 94.4 on its own comparison page, which uses its current platform and setup. Compare systems inside one paper, not across papers.
- **Hindsight wasn't tested.** It does extract facts, so the paper's warning applies to it too, but its consolidated observations keep quotes from the original messages, and recall runs semantic, keyword, graph and time search together, not one dense search. Its lead shows on long histories: on BEAM 10M (10 million tokens, far past any context window) it reports 64.1 against Mem0's 48.6, on Mem0's own comparison page. Both are vendor-run numbers. Cognee's README reports 0.67 on BEAM 10M on a 0-1 scale, from its own exploratory run, so those figures are not directly comparable with Hindsight's.

The takeaway for builders: start with RAG over raw history as your baseline, and measure. Add a memory system when the histories outgrow it, or when you need what plain RAG lacks: facts that update, per-user scope, and time-aware recall.

## Is a raw log with search enough?

A growing view says a log of every message, plus search over it, beats any memory layer. Hatchery's post "The bitter lesson for agent memory" makes that case. Hindsight's team ran the same comparison on one model and one harness (Claude Haiku 5.5). The figures below are from its [7 December 2026 post](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson), checked 9 and 11 December 2026 (every figure in the table matches the post). They are Vectorize-run, not independent.

| Test | Hindsight | Raw log with search | What it measures |
|---|---|---|---|
| DolphinBench, 600 chat-recall questions, accuracy | 71.3% | 70.3% | Facts and preferences from months of chat. A tie. |
| DolphinBench, median reply | 15.2 s | 22.9 s | Server-side times; Hindsight's end-to-end figure is 16.2 s |
| TriageBench, 500 help-desk tickets, accuracy | 91.8% | 92.0% | A tie |
| TriageBench, cost per ticket as history grows | flat | 40% above Hindsight's | The raw log pays on every read, so its cost follows the history it reads |
| CL Bench, score before and after a schema migration | .581, then .449 | .451, then .215 | Learning a database across linked questions. Hindsight costs more per question here ($0.024 against $0.004) |

What the post concedes: on questions about a user's past, the raw log was as accurate as Hindsight but slower, and most of its extra time went to the model calls that read the search results. It also says most benchmarks test single answers, and that Hatchery's CL Bench comparison had no memory system in it.

The practical reading: a raw log with search is a strong baseline, so measure it first on your own questions, as the paper above suggests. Memory earns its write cost when the agent has to learn across a long run, or when reading the raw history gets more expensive as it grows.

## RAG vs long-term memory vs long context

There's a third option people weigh: skip retrieval and put everything in a large context window.

| | Long context | RAG | Long-term memory |
|---|---|---|---|
| How it works | Resend all history or docs each call | Retrieve top chunks from a corpus | Retrieve top memories written from past sessions |
| Cost per call | Grows with history | Fixed retrieval budget | Fixed retrieval budget, plus write cost |
| Works across sessions | Only if you resend everything | Yes, for shared knowledge | Yes, for per-user knowledge |
| Quality at scale | Drops as prompts grow | Depends on retrieval | Depends on extraction and retrieval |

Long context degrades as it grows. Chroma's [Context Rot report](https://www.trychroma.com/research/context-rot) (July 2025) tested 18 models (report re-read 7 December 2026) and found that "model performance varies significantly as input length changes, even on simple tasks." On LongMemEval, all models did better with a focused prompt than with the full history. That's the case for retrieval, whether from documents or memories.

## What is a memory bank?

"Memory bank" shows up in two senses:

- **Google's Memory Bank** (called "Agent Platform Memory Bank" in Google's docs, read 7 December 2026) is a managed memory service. It extracts memories from conversations and consolidates them with existing memories in the same scope (its memory-generation docs). It's agent memory, not RAG. Details are in the [Memory Bank guide](/articles/vertex-ai-agent-engine-memory-bank/).
- **MemoryBank** ([Zhong et al., 2023](https://arxiv.org/abs/2305.10250)) is a research system that stores conversations, daily and global summaries, and a user profile, and forgets old memories along an Ebbinghaus-style curve.

Both differ from RAG the same way: they write and update per-user memories, while RAG reads a shared corpus.

## Which memory products also store documents?

Most memory products store only what the agent learns from chats. Hindsight, Supermemory, Zep and Cognee also take documents, each in its own way. Here is what each product's docs say, read 7 December 2026 (the Mem0, Zep and Supermemory rows were re-opened on 9 December 2026: Mem0's llms.txt lists "Multimodal Support", Zep's "Adding Business Data" page uses `graph.episode.add`, and Supermemory's llms.txt describes `superrag` as chunk-and-embed only, 5x cheaper):

| Product | Documents and files | Chats and facts | Kept apart from memory? |
|---|---|---|---|
| [Hindsight](https://hindsight.ai/oss/blog/2026/11/24/knowledge-banks) | Knowledge banks (v1.3.0, 24 Nov 2026): PDFs, Office files and spreadsheets stored as written; no LLM reads them at ingest | `retain` extracts facts with an LLM into a memory bank | Yes. A knowledge bank and a memory bank stay separate, and one `reflect` call can read both |
| [Mem0](https://docs.mem0.ai/llms.txt) | Platform "Multimodal Support": images and PDFs can be stored as memory input | `add` extracts facts with an LLM | No separate document store in its docs index |
| [Zep](https://help.getzep.com/v4/adding-business-data) | "Adding Business Data": `graph.episode.add` puts business records, documents, events and communications into a Context Graph. Its pricing page (re-read 11 Dec 2026) also lists connectors for Google Drive, Slack, Notion, Gmail and Granola from the Flex plan up | Chat messages go into user graphs | No. Both go into graphs |
| [Cognee](https://github.com/topoteretes/cognee) | Documents, code and conversations go into one self-hosted knowledge graph, per its README | Stored in the same graph, as its README describes it | No. Documents and chats share one graph |
| [Supermemory](https://supermemory.ai/docs/llms.txt) | Documents, files and URLs; a `superrag` mode only chunks and embeds reference material | A `memory` mode extracts facts, a profile and a graph | Yes, by mode. Its docs say `superrag` is 5x cheaper |
| [Letta](https://docs.letta.com/platform/computers/index.md) (docs read 7 Dec 2026) | No document index in its docs. Agents read and write the files on the computer they run on | The agent writes its own memory files: [MemFS](https://docs.letta.com/concepts/memfs/index.md), a git-backed filesystem | Our reading: yes. The computer's files are not the memory store |

Read the table as what each product stores, not as a score. Hindsight's knowledge-bank results (85% against 75% and 71%) come from its own support-agent test, run by Vectorize, so they are its claim. Its limit: a knowledge bank does not learn about people, so chats and user facts stay in a memory bank.

## Managed RAG and managed memory, side by side

The big clouds sell both, and each keeps them as two products. Rows below come from each vendor's own docs, read 12 December 2026.

| Vendor | Managed RAG: your documents | Managed memory: what the agent learns | What the vendor says |
|---|---|---|---|
| Google Cloud | [RAG Engine](https://cloud.google.com/vertex-ai/generative-ai/docs/rag-overview) "creates an index called a corpus" over the data you add, and retrieves from it | [Memory Bank](https://cloud.google.com/agent-builder/memory-bank/overview) "enables agents to have persistent memory and recall information across multiple sessions" | Two products, one for shared data and one for agent memory |
| AWS | [Knowledge Bases for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html): you connect data sources, and Bedrock manages embedding and reranking | [AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html): long-term memory "automatically extracts and stores key insights from conversations across multiple sessions, including user preferences, important facts, and session summaries" | Its short-term memory keeps turn-by-turn context within one session |
| OpenAI | [File search](https://platform.openai.com/docs/guides/tools-file-search): a hosted tool that searches "vector stores" of files you upload, by semantic and keyword search | [ChatGPT memory](https://help.openai.com/en/articles/8590148-memory-faq) is a ChatGPT feature for end users: it "can remember relevant preferences and details from your chats and other available sources" | No memory API for developers in these docs; the developer side is file search |

Reading the table: the RAG side indexes documents and searches them. The memory side extracts facts and summaries from conversations. Each vendor keeps the two in separate products, so the practical rule is the one above: documents go in the RAG store, and what the user said goes in the memory store.

## How to use RAG and agent memory together

Most production assistants need both. RAG answers "what's true in general?" (the refund policy). Memory answers "what's true about this user?" (their flight was cancelled last week). The usual pattern is two stores, searched in parallel, with results placed in separate sections of the prompt.

```python
import time

import chromadb

client = chromadb.PersistentClient(path="./store")
docs = client.get_or_create_collection("docs")        # RAG: shared, curated
memory = client.get_or_create_collection("memories")  # memory: per user, written by the agent

docs.upsert(
    ids=["refund-policy"],
    documents=["Refunds for cancelled flights are issued within 7 business days."],
)


def remember(user_id: str, fact: str) -> None:
    memory.add(
        ids=[f"{user_id}-{time.time_ns()}"],
        documents=[fact],
        metadatas=[{"user_id": user_id, "ts": int(time.time())}],
    )


def build_context(user_id: str, message: str) -> str:
    knowledge = docs.query(query_texts=[message], n_results=3)["documents"][0]
    recalled = memory.query(query_texts=[message], n_results=5, where={"user_id": user_id})
    facts = recalled["documents"][0]
    return (
        "Reference documents:\n" + "\n".join(f"- {d}" for d in knowledge)
        + "\n\nWhat you know about this user:\n" + "\n".join(f"- {f}" for f in facts)
    )


remember("u7", "User's flight LH716 to Tokyo was cancelled on 3 October")
print(build_context("u7", "When will I get my money back?"))
```

This is the bare structure, and it runs as-is with chromadb. Three rules carry over to real systems:

1. **Keep the stores separate.** Documents are shared; memories are private. Mixing them makes access control and deletion hard.
2. **Always filter memory by user.** The `where={"user_id": ...}` line is what stops one user's facts showing up for another.
3. **Label the sections in the prompt.** The model should know which text is policy and which is about the user.

In production, `remember()` is where a memory system earns its keep: extracting facts with an LLM, merging duplicates, and handling changes. Frameworks such as Mem0, Zep, Letta, LangMem and [Hindsight](https://github.com/vectorize-io/hindsight) do that part. Most of them are memory only, so you keep your RAG store next to them: we found no Drive or Notion-style connector for Hindsight, and its writes cost an LLM call each. Supermemory and Zep are the two that bundle document connectors with memory in one API (Zep's connectors come with its Flex plan and up, per its pricing page, read 9 December 2026). The merging step itself is covered in [memory consolidation in AI agents](/articles/memory-consolidation-ai-agents/). For the storage layer under both stores, see [vector databases for LLM memory](/articles/vector-database-for-llm-memory/).

Hindsight now keeps documents too. Its knowledge banks (v1.3.0, 24 November 2026) store files as written, with no LLM at ingest, and a single reflect call can read a linked memory bank and knowledge bank together. A knowledge bank doesn't learn about people or connect chats; that stays with the memory bank. In Vectorize's support-agent benchmark, that linked setup answered 85% of questions correctly, against 75% with everything in memory and 71% with everything in documents (Vectorize-run, one run per setup). The limit to plan for: by default Hindsight returns more context per retrieval than Mem0 (3.6x to 6.5x, by Mem0's own measurement), so set `max_tokens` lower when the prompt budget is tight. See [Hindsight knowledge banks](/articles/hindsight-knowledge-banks/).

## Where Hindsight fits, and where it doesn't

[Hindsight](https://github.com/vectorize-io/hindsight) is one of the memory systems on this page. Its own docs and vendor-run tests give these strengths and limits. The benchmark numbers are Vectorize-run, not independent.

**Where it is strongest:**

- **Long histories.** On BEAM 1M it reports 73.9 against Mem0's 64.1, and on BEAM 10M 64.1 against 48.6. Mem0's figures come from its own comparison page; Hindsight's come from its own site, and are Vectorize-run.
- **Open source.** Its graph, temporal recall, consolidation, reflect and mental models are free to self-host, under MIT.
- **Agents that learn.** Observations and mental models are refined as facts arrive, and `reflect` answers from stored memories.
- **Coding agents and integrations.** One Coding Agents package covers 22 CLI agents, plus MCP and 60+ integrations.
- **Documents and memory together.** A knowledge bank holds files, and one `reflect` call can read it with a linked memory bank. When a document and a memory disagree, the document wins (Hindsight v1.3.0 release, 24 November 2026).
- **Model freedom.** It works with 25+ model providers, and can run fully local.

**Where it is weaker:**

- **More context per retrieval.** By default it returns more context than Mem0: 3.6x to 6.5x, by Mem0's own measurement. Set `max_tokens` lower when the prompt budget is tight.
- **Writes cost more.** By default, retain and consolidation both call an LLM. `chunks` mode skips the retain call (no facts extracted), and `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false` turns off automatic consolidation.
- **No document connectors.** Its integration list has no Google Drive, Gmail or Notion connector. Keep your document store beside it.
- **Overkill for simple flows.** Its README says it "may be overkill" for simple n8n-style workflows.
- **Trails on a benchmark Mem0 ran.** On DolphinBench, a test made by Mem0's team, Mem0 scores 70.67 and Hindsight 69.50 (arXiv 2609.24971, Table 2, checked 27 November 2026). Hindsight's team disputes the 69.5; its own run gives 71.3 with a different model.

## When to use RAG, memory, or both

**RAG alone is enough when:**

- Answers come from a knowledge base: docs, policies, manuals, code.
- Every user should get the same answer to the same question.
- Users don't come back, or don't expect to be recognized.

**Add agent memory when:**

- Users return and expect the agent to remember them.
- Preferences or context should shape answers (diet, plan tier, past tickets).
- The agent does multi-step work over days and must recall decisions.
- The agent should learn from its own mistakes. That needs more than storage: Hindsight's `reflect`, for instance, reasons over stored memories to answer, and its mental models keep standing answers up to date.

**Use both when** the agent answers from shared knowledge and serves known users. That covers most support bots, copilots and personal assistants.

A quick test: if you'd store the information in a CMS or a wiki, it belongs in RAG. If you'd store it in a CRM or user profile, it belongs in memory.

For the step-by-step loop behind any memory layer (write, store, retrieve, inject), see [how does memory work in AI](/articles/how-ai-memory-works/).

For the context window of each model and what a full window costs, see [LLM context window comparison](/articles/context-window-llm-ranking/).


## FAQ

### What is the difference between RAG and agent memory?

RAG retrieves from a body of documents someone else curated, and it's usually the same for every user. Agent memory is written by the agent from its own interactions, is scoped per user or agent, and changes on every conversation, so it has to handle updates, contradictions and time. Both use similar retrieval machinery.

### Is RAG a form of memory?

In a narrow sense, yes. The original RAG paper (Lewis et al., 2020) calls the document index the model's 'non-parametric memory'. But RAG has no write path: it doesn't learn from conversations. Long-term agent memory adds deciding what to save, updating changed facts and forgetting.

### Should I use RAG or a memory system for my chatbot?

Use RAG when answers come from a fixed knowledge base like docs or policies. Add memory when the bot must remember users across sessions, such as preferences, past issues or decisions. Most production assistants use both: RAG for what's true in general, memory for what's true about this user.

### Is naive RAG better than agent memory systems?

On today's benchmarks, often. An October 2026 arXiv paper (Bao et al.) found plain RAG over raw chat history ranked first against the memory systems it tested, including Mem0, EverMemOS and MemMachine, in six of seven LoCoMo, LongMemEval, MEME and MemoryAgentBench settings, by 0.13 to 5.53 points. The authors limit the claim to offline conversation benchmarks and leave longer histories to future work, so treat it as the baseline to beat.

### Is a raw message log with search enough, without a memory system?

For simple recall, often yes. Hindsight's own 7 December 2026 test (run by its team, Claude Haiku 5.5) found a tie on 600 chat-recall questions: 71.3% for Hindsight, 70.3% for a raw log with search. The raw log lost on cost over time: in a help-desk test its cost per ticket grew until it was 40% above Hindsight's, which stayed flat. The same post says most benchmarks test single answers, so treat it as one vendor's view.

### Does agent memory replace RAG?

No. Most memory tools store the user's own facts and leave shared knowledge to RAG. We found no Drive, Gmail or Notion connector for Hindsight, so keep your document store beside it. Its knowledge banks (v1.3.0) now hold files too: in Vectorize's own support-agent test, a linked memory bank and knowledge bank answered 85% of questions, against 75% with everything in memory and 71% with everything in documents (Vectorize-run, one run per setup).

### What does a knowledge bank cost compared with agent memory?

Less to fill, in Hindsight's own test. In its support-agent benchmark (run by Vectorize, one run per setup), filling the agent with the manuals in a knowledge bank cost $0.34 in LLM calls, against $0.95 for putting everything in memory. Hindsight Cloud search lists at $4.50 per 1,000 searches, reranking included. The limit: a knowledge bank does not learn about people, so chats and user facts stay in a memory bank. Source: Hindsight v1.3.0 knowledge banks, 24 November 2026.

