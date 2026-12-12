# How Does Memory Work in AI? Write, Store, Retrieve, Inject

> How does memory work in AI? The model forgets, so the app saves notes, searches them and adds them to the prompt. ChatGPT, Claude, Gemini, Mem0, Letta and Hindsight compared step by step.

Source: https://aiagentmemory.org/articles/how-ai-memory-works/ · Updated 2026-12-12 · aiagentmemory.org


**AI memory works by saving information outside the model and adding it back into the prompt later.** The language model forgets everything after each reply. So the app around it writes notes or keeps past chats, searches them when you send a new message, and pastes the relevant pieces into the model's input. ChatGPT, Claude, Gemini and custom agents all follow this loop. The vendor help-page quotes below were re-checked on 8 to 11 December 2026, and the settings paths on 7 December 2026.

## What is AI memory?

**AI memory is the ability of an AI system to use information from earlier conversations or tasks in a new one, by storing that information outside the model and retrieving the relevant parts when needed.** It's a feature of the app or agent, not of the model. The model sees only what's in its current input; memory decides what goes there.

That answers a common confusion. When ChatGPT greets you by name in a fresh chat, the model didn't "learn" your name. The app stored a note like "User's name is Sam" and added it to the hidden text the model reads before your message.

### What is AI memory called?

Different groups use different names for the same few ideas:

| Name you'll see | Who uses it | What it means |
|---|---|---|
| Saved memories, Memory | ChatGPT, Claude, Copilot | Short facts the app keeps about you |
| Reference chat history, chat search | ChatGPT, Claude | Searching your past conversations |
| Personal context | Gemini | Gemini's memory setting for past chats |
| Context window, short-term memory | Developers, researchers | What the model can see in one request |
| Parametric memory | Researchers | Knowledge baked into the model's weights during training |
| Long-term or external memory | Agent builders | A database the app reads and writes across sessions |
| Episodic, semantic, procedural memory | Agent builders, from cognitive science | Past events, facts, and skills or rules |

The last row comes from the [CoALA paper](https://arxiv.org/abs/2309.02427) (Sumers et al., 2023), which mapped human memory types onto LLM agents. Our [AI agent memory](/articles/ai-agent-memory-explained/) covers each type in depth. For the skills and rules part, see [procedural memory in AI agents](/articles/ai-agent-procedural-memory/).

## How AI memory works: the four steps

Every AI memory system, from a consumer chatbot to a custom agent, runs the same four steps. The details differ, the shape doesn't.

1. **Write.** After or during a chat, the app decides what's worth keeping. Some apps save only what you ask for ("remember that I'm vegetarian"). Others use a model to pull facts out of the conversation on their own.
2. **Store.** The saved items go into a database tied to your account. That might be a list of short text notes, your full chat log, or vector embeddings that allow search by meaning.
3. **Retrieve.** When you send a new message, the app looks up what's relevant. It may load a fixed set of notes every time, or search past chats for anything related to your question.
4. **Inject.** The app adds the retrieved items to the model's input, usually in the hidden system prompt, then sends everything to the model.

For the same loop written as code, with the memory calls an agent makes, see [AI agent memory explained](/articles/ai-agent-memory-explained/).

The model never touches the database. It only reads the text the app chose to include. That's why memory can feel patchy: if retrieval misses something, the model can't know it ever existed.

### A worked example

Say you told a chatbot last month that you're allergic to peanuts. Today you ask for a dessert recipe.

- **Write (last month):** the app saved "User is allergic to peanuts."
- **Store:** that note sits in your memory list.
- **Retrieve (today):** the app loads your saved notes, or a search for "dessert recipe" scores the allergy note as related.
- **Inject:** the system prompt now includes "Known about the user: allergic to peanuts."
- **Answer:** the model writes a peanut-free recipe.

If step three fails, the answer might include peanuts. Nothing in the model "forgot"; the app never showed it the note.

## How ChatGPT, Claude and Gemini do it

The three biggest consumer apps all use the write, store, retrieve, inject loop, with different choices at each step. The quoted sentences below were re-checked against each vendor's help page on 8 December 2026, and the settings paths on 7 December 2026.

| | ChatGPT | Claude | Gemini |
|---|---|---|---|
| What gets written | Saved memories, plus past chats | Individual memory topics, saved as you chat | Past chats (with Keep Activity on) |
| How it's retrieved | Saved memories, kept apart from chats; past chats drawn on, but not every detail is kept | Memory topics; past chats searched with RAG, shown as tool calls | Past chats used to personalize replies |
| Where you see it | Settings > Personalization > Memory | Settings > Your Claude, "Manage" next to Your memory, then Topics (older layout: Settings > Memory) | Personal context (Gemini Apps Activity for past chats) |
| Skip for one chat | Temporary Chat | Incognito chat, or turn off "Memory" from the "+" menu in a new chat | Delete the chat afterward |

### ChatGPT

In June 2026 OpenAI launched a memory architecture "built on top of dreaming", a background process that learns from many conversations and synthesizes ChatGPT's memory state. Dreaming dates from April 2025, and OpenAI says it "historically was never sufficient as a standalone memory system". The memories it makes can be reviewed in a memory summary page ([OpenAI, "Dreaming: Better memory for a more helpful ChatGPT", 4 June 2026](https://openai.com/index/chatgpt-memory-dreaming), read 11 December 2026). So some saving now happens in the background, not only during the chat.

ChatGPT has two settings. **Reference saved memories** covers details it stores as memories. **Reference chat history** lets it draw on past conversations. OpenAI's [Memory FAQ](https://help.openai.com/en/articles/8590148-memory-in-chatgpt) says: "Memory does not retain every detail from every conversation." It also says "Saved memories are stored separately from chat history" and "Deleting the original chat does not automatically delete a separate saved memory" (re-checked 12 December 2026). By that help page's list (read 10 December 2026), ChatGPT's memory can draw on past chats, saved memories, custom instructions, saved files in Library or Space, and content from connected apps such as Gmail, depending on plan and region. The same page says that for personal accounts, OpenAI may use chats and remembered information to improve models while "Improve the model for everyone" is on, and that you can turn this off in Data controls. By default it does not use content from ChatGPT Business, Enterprise, Edu or Healthcare workspaces to train its models (read 10 December 2026). To see and clean up what it holds, see [how to find ChatGPT memory](/articles/how-to-find-chatgpt-memory/). To give your own agent a memory you control, compare [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/).

### Claude

Claude saves memory as "a set of individual topics as you chat, rather than summarizing conversations after they end," per [Anthropic's help article](https://support.claude.com/en/articles/11817273-using-claude-s-chat-search-and-memory-to-build-on-previous-context). Its chat search uses retrieval-augmented generation, and those searches "will appear as tool calls during your conversations." Each project has its own memory space. By default Claude does not store topics related to personal or sensitive subject matter. Some things are never saved even if you ask, including government ID numbers, criminal history, financial account numbers and immigration status (the quotes re-checked 10 December 2026; the rest on 7 December).

### Gemini

Gemini's memory lives under **Personal context**. It needs a personal Google Account, age 18+, and Keep Activity switched on. To make Gemini forget, you delete the chats in Gemini Apps Activity; Google's [help page](https://support.google.com/gemini/answer/16598469?hl=en) warns there "might be a short delay" before it stops using a deleted chat. More on its settings and imports from other AI apps in [gemini ai long term memory](/articles/gemini-ai-long-term-memory/).

For a ranking of which app remembers best, see [best chatbot for memory](/articles/best-chatbot-for-memory/).

## What's an AI memory system made of?

An **AI memory system** is the set of parts that run those four steps. Whether it's inside ChatGPT or a library you add to your own agent, it has the same building blocks.

### The extractor

A model call that reads the conversation and decides what to save. It turns "ugh, I moved to Berlin last week, still unpacking" into "User lives in Berlin (moved recently)." Extraction makes later search far more precise, but it can also drop details or record things that weren't meant.

Some newer designs skip the model call at save time. LongMemOS ([arXiv 2612.04831](https://arxiv.org/abs/2612.04831), one author, submitted 3 Dec 2026) saves each turn with no LLM and no learned embedding on the write path, and tracks conflicts with "supersedes" links. Its author reports 95.40% on LongMemEval-S; these are self-reported, from one preprint, and not reproduced here.

### The store

The database. Common choices:

- **Plain text notes or profiles**: easy to show the user and edit.
- **Vector stores**: each item gets an embedding, so search works by meaning ("food allergy" finds "allergic to peanuts").
- **Knowledge graphs**: people, places and things as nodes, with links between them.
- **Raw chat logs**: kept whole and searched later.

### The retriever

The search step. It might load everything (fine for a short list of notes), run a similarity search, or combine keyword, meaning and time filters. Good retrieval matters more than storage size: an app that stores everything but finds the wrong items still answers badly.

Dates are a common miss: "last Tuesday" has to become a real day before the search can match it. Hindsight 1.3.1 (2 Dec 2026) reads the dates in a question with a small model, hs-date-1: MIT licence, a 9.7 MB file, about 1 ms on a CPU, no LLM call. On 834 date tests written for dateparser, Hindsight's own test, it scores 98.7%, against 91.0% for the dateparser library. Those are Hindsight's tests, not independent ones. The same post lists its limits: whole days only, no Hindu-calendar days such as Diwali yet, and personal events like "my birthday" give no date. Source: [hs-date-1, 4 Dec 2026](https://hindsight.ai/oss/blog/2026/12/04/hs-date-1), read 6 December 2026.

### The update and forget logic

Facts change. "Lives in Berlin" should replace "lives in Paris," not sit next to it. Systems handle this by overwriting, by marking old facts as outdated, or by letting the user edit the list. Deletion also has to work end to end for privacy.

Developers who build their own agent pick a tool for these parts or write them. Open-source memory servers bundle all four. **[Hindsight](https://github.com/vectorize-io/hindsight)** (MIT), for example, uses an LLM to extract facts, entities and dates on write, stores them in PostgreSQL with pgvector, and searches by meaning, keywords, entity links and time in parallel. For update logic, it merges related facts into **observations** that are refined as new evidence arrives, not overwritten. When a document is sent again under the same ID, its `update_mode` decides what happens: `replace` (the default) deletes the old document and its memories and processes the new text from scratch, while `append` adds to the stored text and re-reads only the new part (Hindsight's retain docs, checked 11 December 2026). The tradeoff: every write calls an LLM, so writes cost more than a plain vector store. Hindsight's own result is the long-history one: 73.9 at 1M tokens and 64.1 at 10M (Vectorize-run, from Hindsight's own site), against Mem0's 64.1 and 48.6 on Mem0's comparison page, checked 8 December 2026. On LongMemEval the two are level (94.6 against 94.4), so the lead is on long histories only. Its cost: by Mem0's measurement it returns about 27K tokens per retrieval at that size, against under 7K for Mem0, so set its token budget lower if prompt size matters. See [how Hindsight works](/articles/ai-memory-hindsight/).

### How popular memory tools run the four steps

The same loop, as five widely used tools build it, per their own docs:

| Step | [Mem0](/articles/what-is-mem0-ai/) | [Zep / Graphiti](/articles/what-is-zep-memory/) | [Letta](/articles/letta-ai-guide/) | [Hindsight](/articles/ai-memory-hindsight/) | [LangGraph](https://docs.langchain.com/oss/python/langgraph/memory) |
|---|---|---|---|---|---|
| Write | `add`: an LLM extracts facts and entities, skips duplicates | Episodes become graph nodes and edges, added incrementally | The agent edits its own memory files with file tools | `retain`: an LLM extracts facts, time, entities and links | Your code saves memories, in the hot path (before the reply) or in a background job |
| Store | SQL (facts), vector store, entity store | Knowledge graph with a valid time on each fact | Git-backed memory files (MemFS) | PostgreSQL + pgvector | JSON documents in a store, filed under a namespace (like a folder) and a key (like a file name) |
| Retrieve | `search`: semantic, keyword, entity and time signals on the managed platform; the open-source library uses your vector store and boosts entity matches. Since v3 it returns 20 results by default (it was 100) and filters out results below a 0.1 relevance score (Mem0 v3 migration guide, read 12 Dec 2026) | Hybrid search over graph edges | Files at the memory root load every turn; the agent searches the rest with file tools | Meaning, keyword, graph and time search in parallel, then rerank | Your code searches a namespace; cross-namespace search uses content filters |
| Inject | Your app decides which returned memories go in the prompt | Your app (or Zep's context block) | Root memory files go into the system prompt every turn | Your app, or Hindsight's plugins and LLM wrapper | Your app adds the results to the prompt |
| Update | Each add runs a context lookup, then ADD-only: the new fact sits beside the old one, and retrieval ranks current facts first | Old fact is invalidated, not deleted, so history stays queryable | The agent edits its files | Related facts merge into observations that get refined | A profile is rewritten: pass the old one to the model and save a new one, which the docs say gets error-prone as it grows |

Two more, from their own docs (read 9 December 2026): Anthropic's memory tool for the Claude API, and the sessions feature of the OpenAI Agents SDK.

| Step | [Claude memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) | [OpenAI Agents SDK sessions](https://openai.github.io/openai-agents-python/sessions/) |
|---|---|---|
| Write | Claude decides what to note and asks for a file write; your app runs it | Automatic: the SDK keeps the conversation history for one session ID across runs |
| Store | Files under `/memories`, in storage your application controls | A session store per session ID; SQLite in the SDK's example |
| Retrieve | Before a task starts, Claude checks `/memories` and reads the files it needs | Before each run, the runner loads that session's history |
| Inject | The file contents go back to the model as tool results | The loaded history is put in front of the new input |
| Update | Claude writes the changed notes back to the same files | Not named: the store holds conversation history, not extracted facts |

Sources, re-read 5 to 9 December 2026: Mem0's [How Mem0 Works](https://docs.mem0.ai/core-concepts/how-it-works) (7 December: its stores and its four retrieval signals, which the managed platform fuses) and its [v3 migration guide](https://docs.mem0.ai/migration/oss-v2-to-v3), the [Graphiti README](https://github.com/getzep/graphiti), Letta's [MemFS docs](https://docs.letta.com/concepts/memfs), LangGraph's [memory docs](https://docs.langchain.com/oss/python/langgraph/memory) (read 7 December), and Hindsight's [README](https://github.com/vectorize-io/hindsight). The big split is **who decides what to save**: an extractor model (Mem0, Graphiti, Hindsight), the agent itself (Letta), or your own code, which picks the hot-path or background timing (LangGraph).

Cloud platforms now ship the same parts as a managed service. [Azure AI Foundry memory](/articles/azure-ai-foundry-long-term-memory/) is in public preview; Microsoft says you pay for the chat and embedding models the store uses, and its pages list no separate memory meter (Microsoft Learn, read 2026-11-29).

## Memory inside the model vs memory around it

There are really two kinds of memory in an AI system, and only one of them is about you.

**Inside the model**, there's knowledge from training, stored in the weights. It's why a model knows the capital of France. It's fixed when training ends, has a cutoff date, and doesn't change when you chat. The model also has a context window: the text it can see during one request, which works like short-term memory and is wiped after the reply.

**Around the model**, there's the memory feature described above: a database the app writes to and reads from. This is the only part that remembers you between chats.

The model-level side (weights, context window, the KV cache) is explained in [how LLM memory works](/articles/how-llm-memory-works/).

## Does a memory system beat just searching old chats?

**On short histories, often not.** An October 2026 paper, [Is Complex Agentic Memory Always Needed? Naive RAG Is Stronger Than We Thought](https://arxiv.org/abs/2610.30755) (Bao et al.), skipped the write step's extraction: it stored the raw chat, searched it by meaning and reranked. That simple setup ranked first against the memory systems it tested in six of seven settings, 0.13 to 5.53 points ahead of the strongest one.

| System | LoCoMo, GPT-4.1-mini | LongMemEval, GPT-4.1-mini |
|---|---|---|
| Plain search over raw chat | **93.70** | **87.53** |
| EverMemOS (best memory system on LoCoMo) | 93.05 | 83.00 |
| Mem0 | 64.20 | 66.40 |
| Whole history in the prompt | 80.60 | 65.60 |

Accuracy %, from the paper's main table (numbers re-read in the paper's HTML on 5 December 2026). The reason, per the authors: extraction throws away some of the evidence a question needs. Two limits: these test histories are short enough to fit in a large context window, and scores don't carry across papers (Mem0 reports 94.4 on LongMemEval with its current platform). Where extraction and smarter retrieval pay off is long histories: on BEAM 10M (10 million tokens), Hindsight's own site reports 64.1 (Vectorize-run), and Mem0's own comparison page shows Mem0 at 48.6. The practical rule: keep the raw messages next to whatever you extract. More in [RAG vs agent memory](/articles/rag-vs-agent-memory/).

**A second test, from a memory vendor (7 December 2026).** Hindsight's team ran its memory against a raw event log with search, in a real agent, and wrote up the result in ["The bitter lesson of the bitter lesson for agent memory"](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson). On all 600 DolphinBench tests (Claude Haiku 5.5, high effort), Hindsight passed 428 (71.3%) and the raw log 422 (70.3%). Each passed tests the other missed (67 and 61), and the post calls the result a tie for finding facts. It is Hindsight's own run, not an independent one. The post's own limits: most of these benchmarks test one question at a time, and its 10,000-ticket cost figures are a projection. On a help-desk test, raw-log cost per ticket grew 2.3 times over the run while Hindsight's stayed flat. Keeping the raw log, the post says, is "correct".

## Why AI memory still fails

Knowing the four steps makes the failures easy to place:

- **Write fails:** the app never saved the detail, because it judged it unimportant.
- **Retrieve fails:** the detail is stored, but the search didn't match it to your question.
- **Stale facts:** an old fact and a new one are both stored, and the wrong one comes back.
- **Too much context:** long chats push early details out of the window, and models use long inputs unevenly. The [LongMemEval benchmark](https://arxiv.org/abs/2410.10813) (Wu et al., 2024) found commercial chat assistants and long-context models showed "a 30% accuracy drop on memorizing information across sustained interactions."

The causes and fixes for each are covered in [why AI memory is so bad](/articles/why-is-ai-memory-so-bad/). The practical rule for users: put facts that must always apply in custom instructions or saved memories, not in a passing chat message.


## FAQ

### How does AI memory work?

The language model itself forgets everything after each reply. Memory is a feature built around it: the app saves short notes or past chats in a database, searches them when you send a new message, and pastes the relevant bits into the model's input before it answers.

### What is AI memory called?

It goes by several names. Apps call it memory, saved memories, personal context or chat history reference. Researchers split it into parametric memory (knowledge in the model's weights), working or short-term memory (the context window), and long-term or external memory (stored outside the model). Agent builders often use episodic, semantic and procedural memory.

### Does ChatGPT remember everything I say?

No. ChatGPT keeps saved memories you or it chose to store, and it can draw on past chats, but OpenAI says reference chat history does not keep every detail. If something must always be applied, put it in saved memories or custom instructions.

### Is a memory system better than searching old chats?

Not always. In an October 2026 paper (Bao et al.), plain search over the raw chat history ranked first against the memory systems it tested on LoCoMo and LongMemEval, 0.13 to 5.53 points ahead of the strongest, because extracting facts drops some evidence. Those histories are short; memory systems make their case on much longer ones. In a 7 December 2026 test run by Hindsight's own team, Hindsight passed 71.3% of 600 DolphinBench tests and a raw log with search passed 70.3%, a tie. Keep the raw messages next to whatever you extract. On DolphinBench, the benchmark Mem0's team made, Mem0 leads: 70.67% against Hindsight's 69.50% (arXiv 2609.24971, Table 2, read 27 November 2026). Hindsight's team disputes the 69.5 figure.

### What apps keep long-term memory for AI?

The consumer apps keep it as a setting. ChatGPT saves memories and can draw on past chats, Claude builds memory topics as you chat and searches past chats, and Gemini uses past chats under Personal context. If you build your own agent, you add a memory layer such as Mem0, Zep/Graphiti, Letta or Hindsight; the tools table in AI agent memory explained lists them with their licenses.

### How do you store long-term memory for an AI app?

Pick a store that fits how much you keep. A short list of notes per user, in a file or a table, is enough while it stays small. Once you need search by meaning, add a vector index, and add keyword search for names and IDs. Memory servers bundle these: Hindsight keeps facts, entities and time data in PostgreSQL with pgvector, and it runs from one Docker command (its README). Save each item with the user's ID, its date and the source message, so you can delete it, audit it and find the bad ones later.

### What are the parts of an AI memory system?

The four steps of write, store, retrieve and inject each need a part. The extractor is a model call that decides what to save from a conversation, and it can drop details or record things never said. The store holds the memories, often a database with a vector or keyword index. The retriever searches the store for what matters to the current message. The injector puts those memories into the prompt. Some newer designs skip the model call at save time; LongMemOS (arXiv 2612.04831, one preprint, self-reported) is one.

### Who decides what gets saved, the model or the app?

Either. In Mem0 and Hindsight an extractor model reads each exchange and picks the facts to keep; Mem0's add call makes one LLM call per write, and Hindsight's retain uses an LLM to pull out facts, dates and entities. In Letta the agent itself decides: it edits its memory files with file tools, and its MemFS docs describe the memory as a git repo the agent edits. The extractor route costs a model call per write; the agent-edits route depends on the agent making good choices about what to keep. Anthropic's memory tool is the agent-edits route for the Claude API: Claude writes notes to files under /memories, and your app only runs the file operations (Claude API docs, re-read 11 December 2026).

### Can you see and change what ChatGPT remembers?

Yes. OpenAI's memory help pages describe a memory summary that shows what ChatGPT has remembered and refreshes as you chat. It is a partial view: OpenAI says it may leave out less relevant items, and you can ask in chat whether something was remembered. Deleting a memory stops it being used for personalization, but past chats can still mention it, so delete the chat too (OpenAI Help Center, memory FAQ, quotes re-checked 11 December 2026). The help pages are undated, so we cannot give a rollout date.

### Does deleting a chat also delete what ChatGPT saved from it?

Not necessarily. OpenAI's help page on saved memories says deleting a chat alone does not necessarily delete a separate saved memory made from that chat. Delete the memory in Memory settings too, and the chat as well if you want the text gone. OpenAI may keep logs of deleted memories for up to 30 days for safety and debugging (OpenAI Help Center, article 11146739, read 10 December 2026).

### Does AI load things into memory on its own?

No. The model reads only the text it is sent for one request. The app saves notes outside the model and chooses which ones go into that text, so the app does the loading, not the model.

