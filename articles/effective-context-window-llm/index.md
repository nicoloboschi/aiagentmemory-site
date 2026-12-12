# Context Window Limitations (2026): Causes and Fixes

> Context window limitations are real: accuracy drops well before the advertised size (lost in the middle, RULER, NoLiMa). One Oct 2026 test, one conversation, GPT-6 Luna: full context 92%, Mem0 80%. Fixes compared.

Source: https://aiagentmemory.org/articles/context-window-limitations-solutions/ · Updated 2026-12-12 · aiagentmemory.org


**Context window limitations** are the ways an LLM falls short as its prompt grows. As of 12 December 2026, no major model has removed them: it misses facts buried in the middle, its accuracy drops long before the advertised limit, and every extra token adds cost and latency. The fixes all do the same thing: keep the window small and relevant through retrieval, summarization and external memory.

A 1M-token window doesn't remove these problems. It moves them. Anthropic's docs (read 12 December 2026) give a 1M-token window to Claude Fable 5.2, 5.1 and 5, Claude Mythos 5.2, 5.1, 5 and Preview, Opus 5.5 back to Opus 4.6, Sonnet 5.5, 5 and 4.6, and Haiku 5.5; other Claude models have 200K. This page covers what the research shows and which fixes work for which problem.

## What are context window limitations?

**Context window limitations are the constraints on how much text an LLM can use well in one request: a hard token cap, plus accuracy, cost and latency penalties that grow with prompt length.** The cap is the advertised size. The penalties start much earlier, which is why a model that accepts 1M tokens can still miss a fact at 50K.

Anthropic's documentation names the core issue directly: "more context isn't automatically better. As token count grows, accuracy and recall degrade, a phenomenon known as *context rot*" ([Anthropic, context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)). For the basics of how the window works, see [the context window of an LLM](/articles/context-window-of-an-llm/).

## Lost in the middle: position matters

The best-known finding comes from **"Lost in the Middle: How Language Models Use Long Contexts"** by Liu et al., published in TACL ([arXiv 2307.03172](https://arxiv.org/abs/2307.03172)). The authors placed one relevant document among many distractors and moved it around.

Their result: "performance is often highest when relevant information occurs at the beginning or end of the input context," and it drops when the model has to use information in the middle. The effect showed up even in models built for long contexts. Plotted by position, accuracy forms a U shape.

What this means in practice:

- **Order your prompt.** Put instructions and the question at the end, with key material near the start or end. [Google's long-context guide](https://ai.google.dev/gemini-api/docs/long-context) says that "in most cases, especially if the total context is long," performance is better with the query at the end of the prompt, after all the other context (read 11 December 2026).
- **Don't trust a single needle test.** A model that finds one fact anywhere may still miss facts that need combining across the middle.

## Effective vs advertised context window

The advertised window is the most tokens the API accepts. The **effective context window** is how far the model can go before quality falls apart. Four studies are worth knowing:

| Study | What it tested | Key result |
|---|---|---|
| [Lost in the Middle](https://arxiv.org/abs/2307.03172) (Liu et al., 2023) | Multi-document QA and key-value retrieval with the answer at different positions | Best when the fact is at the start or end, worse in the middle |
| [RULER](https://arxiv.org/abs/2404.06654) (Hsieh et al., 2024) | 17 models on 13 tasks beyond needle-in-a-haystack | All claim 32K+, but "only half of them can maintain satisfactory performance at the length of 32K" |
| [NoLiMa](https://arxiv.org/abs/2502.05167) (Modarressi et al., ICML 2025) | 13 models claiming 128K+, needles with no word overlap with the question | At 32K, 11 models fell below 50% of their short-context baseline; GPT-4o dropped from 99.3% to 69.7% |
| [Context Rot](https://www.trychroma.com/research/context-rot) (Chroma, 2025) | 18 models including GPT-4.1, Claude 4, Gemini 2.5 and Qwen3 | "LLMs do not maintain consistent performance across input lengths," even on simple tasks |

### Why simple needle tests mislead

Nearly every model aced the classic needle-in-a-haystack test in RULER, then dropped sharply on harder tasks such as multi-hop tracing and aggregation. NoLiMa showed why: when the question and the answer share words, attention finds the match easily. Remove the literal overlap and the model has to reason, which gets much harder as the context grows.

Chroma's report adds two details. A single distractor lowered accuracy, and four lowered it further. The report also runs LongMemEval with a focused prompt of about 300 tokens and with the full input of about 113K tokens. Its scores are in charts, which we did not read, so we give no numbers for that comparison.

### What changed since these studies

These benchmarks tested 2023 to 2025 models. Current models with 1M-token windows do better at length, and their providers say so. None of them claim the problem is gone: Anthropic's current docs still describe context rot, and Google's long-context guide says that with multiple needles "the model does not perform with the same accuracy." The safe assumption is that your effective window is smaller than the advertised one until you measure it.

## Cost and latency grow with every token

A long context costs money and time on every call, not once.

**The model is stateless.** The whole conversation is resent on each turn, so an agent with a 300K-token history pays for 300K input tokens per step. Prompt caching lowers the price of repeated prefixes, but cached tokens still take up window space.

**Some providers charge more past a threshold.** Checked on the vendor pricing pages on 6 December 2026, and the Google, xAI and OpenAI rows again on 8 December 2026 (all match):

- Google Gemini 3.1 Pro (preview, paid tier): $2 input and $12 output per million tokens for prompts up to 200K; $4 and $18 above 200K.
- xAI grok-4.3: $1.25 input and $2.50 output per million tokens under 200K prompt tokens; $2.50 and $5.00 at 200K and above, billed at the higher rate for every token in the request.
- OpenAI GPT-6.2 Sol: prompts over 272K input tokens are priced at 2x input and cache rates and 1.5x output, for the full request ([OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol), read 6 December 2026).
- Anthropic: on its 1M-token models, long-context requests are billed at the standard price, with one exception. On Claude Haiku 5.5, prompts over 100,000 tokens cost more ([Anthropic context windows docs](https://platform.claude.com/docs/en/build-with-claude/context-windows), read 11 December 2026).

A 500K-token prompt to Gemini 3.1 Pro costs $2.00 in input alone at the long-context rate ($4 per million). Twenty agent steps at that size is $40 of input. Current figures for every provider are in the [LLM context window comparison](/articles/context-window-llm-ranking/).

**Latency rises too.** Self-attention compares tokens with each other, so its cost grows with the square of sequence length ([Vaswani et al., 2017](https://arxiv.org/abs/1706.03762)). [Google's guide](https://ai.google.dev/gemini-api/docs/long-context) notes that "longer queries will have higher latency (time to first token)."

## Advertised window vs input limit, checked 12 December 2026

The number in a model's name is not always the largest input the API takes. Each row is from the vendor's own docs. All three rows were re-read on 12 December 2026 and match: OpenAI's model page (1,050,000 window, 922,000 max input), Google's model page (1,048,576 input limit) and Anthropic's context window docs (the list of 1M-token models below):

| Model | Window or input limit | Other limit the page lists | Source |
|---|---|---|---|
| GPT-6.2 Sol (OpenAI) | 1,050,000-token context window | 922,000 max input tokens; 128,000 max output tokens | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| Gemini 3.1 Pro (Google) | 1,048,576-token input limit | Not split out on the page | [Google model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro) |
| Claude 1M models (Anthropic) | 1M tokens, the default on those models; other Claude models 200K | Up to 128K output tokens per request (`max_tokens`) on the 1M models | [Anthropic context windows docs](https://platform.claude.com/docs/en/build-with-claude/context-windows) |

For GPT-6.2 Sol the window is 1,050,000 tokens but the largest input is 922,000. Size a prompt from the input limit, not from the window's name. The page does not say why the two differ.

## Context window overflow: what happens at the limit

When a request doesn't fit, APIs fail loudly. On Anthropic's API, input over the limit returns a 400 "prompt is too long" error. On newer Claude models, if generation runs past the limit, the response stops with `model_context_window_exceeded`.

Chat apps fail quietly. Anthropic notes that interfaces like claude.ai can manage the window "first in, first out," so the oldest turns drop off. Local runtimes do something similar: Ollama allocates a context size based on your VRAM (as low as 4K tokens), and anything beyond it doesn't fit. Many "the AI forgot what I said" complaints are overflow, not a model bug.

Coding agents fill the window faster. Claude Code's context window page (read 7 December 2026) lists what loads before you type anything: the system prompt, CLAUDE.md, auto memory (MEMORY.md), MCP tool names and skill descriptions. Its example session adds about 7,850 tokens of that before the first prompt; the page says the counts are illustrative and depend on your files. Each file read, command output and rule adds more. `/compact` replaces the history with a summary and reloads CLAUDE.md, auto memory and skill descriptions from disk, and a subagent can do large reads in its own window so they stay out of yours. We found no equivalent page for other coding agents, so check their own docs.

## How to fix context window limitations

Every fix follows the same idea: send the model less, but better. In rough order of effort:

1. **Order the prompt.** Stable instructions first, key facts near the edges, the question last.
2. **Clear tool output.** Drop old tool results once the agent has used them. Anthropic's API offers tool result clearing for this.
3. **Summarize or compact.** Replace old turns with a summary. Anthropic's server-side compaction "automatically summarizes earlier parts of the conversation" so it can continue past the limit.
4. **Retrieve instead of pasting.** Index documents and load only the passages a question needs.
5. **Split work across sub-agents.** Each sub-agent works in a clean context and returns a short summary.
6. **Add external memory.** Store facts, preferences and past outcomes outside the model, and recall the relevant ones each turn.
7. **Measure.** Test your task at the lengths you actually run, not just at 1K tokens.

| Fix | Solves | Trade-off |
|---|---|---|
| Prompt ordering | Lost in the middle | Free, but limited effect |
| Tool result clearing | Agent windows filling with logs | The agent can't re-read cleared output |
| Summarization / compaction | Long conversations, overflow | Details lost in the summary |
| Retrieval (RAG) | Large documents, cost, accuracy | Retrieval misses mean wrong answers |
| Sub-agents | Long multi-step tasks | More calls, coordination overhead |
| External memory system | Cross-session memory, growing history | Extra service, write-time LLM cost |

### Which fix for which symptom

Match what you see to the cause, then try the first fix in its row. Each row uses a fact from this page.

| Symptom | Usual cause | First fix | Section above |
|---|---|---|---|
| Facts in the middle of a long prompt get missed | Lost in the middle: position matters | Move key facts and the question to the edges; test a few positions | Lost in the middle |
| A long conversation forgets early decisions | Old turns pushed out or buried under new ones | Compact old turns; keep long-lived facts outside the prompt | Summarization and compaction |
| A coding agent says the window is full after a few prompts | Setup files and tool output fill the window before you type | Run /compact, check /context, start a new session per task | Overflow, coding agents |
| Answers on a long document are wrong or costly | The whole document is sent on every call | Retrieve only the matching passages; compare against that baseline | Retrieval |
| The API rejects input with "prompt is too long" | The input is over the model's limit | Shorten it or retrieve; the error is the limit working | Overflow |
| Cost climbs with every agent step | The whole history is resent each call | Clear old tool output, use sub-agents; caching lowers the price of a repeated prefix but still uses window space | Cost and latency grow with every token |

### Retrieval

**Retrieval-augmented generation** stores documents in an index and puts only the top matches into the prompt ([Lewis et al., 2020](https://arxiv.org/abs/2005.11401)). It turns a 500K-token document into a few thousand relevant tokens, which helps cost, latency and accuracy at once. The weak point is retrieval quality: if the right passage isn't retrieved, the model can't use it.

### Summarization and compaction

Anthropic's [context engineering guide](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) treats context as "a finite resource with diminishing marginal returns" and recommends compaction: when a conversation nears the limit, condense it and continue in a fresh window, keeping decisions and open issues while dropping redundant tool output. The same guide recommends structured note-taking and sub-agents; [what context engineering is](/articles/context-engineering/) compares these techniques across Anthropic, LangChain and Manus. Our page on [LLM memory compression](/articles/llm-memory-compression/) covers summarization methods in more depth.

Anthropic's own numbers for this kind of cleanup come from its [context management post](https://claude.com/blog/context-management) (29 September 2025, read 11 December 2026). Context editing alone gave a 29% gain on an internal agentic-search evaluation. Context editing plus the memory tool gave 39%. On a 100-turn web search evaluation, context editing cut token use by 84%. These are Anthropic's own evaluation results, not independent tests.

Hindsight's Coding Agents package (version 0.9.0, blog post 30 November 2026) says that after a compaction, memory comes back in ten coding agents, Claude Code and Codex among them, with nothing to switch on. That is Hindsight's own claim, not an independent test. It covers the memory layer that sits outside the window, not the compaction step itself.

### Memory systems

A memory system goes further than summarization. It extracts facts from conversations, stores them outside the model, and recalls the relevant ones on later turns or in later sessions. The window stays small no matter how long the agent has been running.

The Mem0 paper reports the size of the effect: compared with sending the full conversation, its approach cut p95 latency by 91% and token cost by more than 90% ([Mem0: building production-ready AI agents with scalable long-term memory](/articles/mem0-building-production-ready-ai-agents/), Chhikara et al., 2025, [arXiv 2504.19413](https://arxiv.org/abs/2504.19413)). That's the vendor's own benchmark, so treat it as an indication, not a guarantee.

Open-source options take different approaches:

- **[Letta](https://github.com/letta-ai/letta)** grew out of MemGPT, which treats the context window like an operating system's main memory and pages information in and out ([Packer et al., 2023](https://arxiv.org/abs/2310.08560)).
- **[Mem0](https://github.com/mem0ai/mem0)** extracts and updates facts from conversations into a memory layer an agent queries.
- **Zep** builds on [Graphiti](https://github.com/getzep/graphiti), a temporal knowledge graph that tracks how facts change over time.
- **[Hindsight](https://github.com/vectorize-io/hindsight)** (MIT license) extracts facts, entities and timestamps when you retain information, then recalls with semantic, keyword, graph and time-based search in parallel, reranked and trimmed to a token budget you set (`max_tokens`).

### Where Hindsight fits

**Win:** for histories far bigger than any window, Hindsight leads Mem0 on BEAM at 1M and 10M tokens. On Mem0's own comparison page, Hindsight scores 73.9 and 64.1 and Mem0 scores 64.1 and 48.6; Mem0 ran that comparison. Other vendors report higher BEAM scores under their own settings. past.dev's own run reports 90.65 at 1M, above Hindsight's 73.9, and its BEAM leaderboard (read 9 and 11 December 2026) ranks its own system first at every size. On that same list Hindsight is second at 100K and 500K tokens, third at 1M (behind past.dev and Graphon's 80.7) and fourth at 10M (behind past.dev, Graphon and Exabase). Cognee's README, for one, reports 0.67 at 10M on a 0-1 scale and calls it exploratory. So Hindsight's BEAM lead is over Mem0, not over every system. **Limit:** Hindsight returns more text per call. On Mem0's comparison page, its retrievals are 23.9K to 43.6K tokens on the LongMemEval, LoCoMo and BEAM 1M tests (about 27K on BEAM 10M), while Mem0's is under 7K on BEAM 10M. Hindsight caps each recall with a `max_tokens` budget you set, so lower it if prompt size is the reason you added memory. The budget is a real setting. In Hindsight's own 7 December 2026 test (DolphinBench, Claude Haiku 5.5, a Vectorize-run benchmark), a question with a 1,024-token recall cost $0.0037, against $0.0067 for a raw log of the same history, but it passed 64.8% of the questions against 70.3% for the raw log, so the cheaper budget lost about 6 points. The 4,096-token default passed 71.3%, level with the raw log, for about 18% less. A smaller budget gives the model less to read, so check your answers at the lower setting. [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/) has the full numbers. Hindsight's own decision model, hs-decide-1-flash (new checkpoint, 27 November 2026), now takes up to 131,072 tokens per request, about 320 memories, up from 65,536 (Vectorize's own 68-case evals, not independent).

Which fits depends on your data and stack; our [comparison of open-source memory systems](/articles/open-source-memory-systems-compared/) goes through the differences.

### Long context or memory? Two October 2026 studies

Two papers from October 2026 tested whether a memory system still beats simply giving the model the raw history. Neither is run by a memory vendor, and neither tested Hindsight.

| Study | Setup | Result (self-reported) |
|---|---|---|
| [MemoryTax](https://arxiv.org/abs/2610.29823) (Peng, Shanghai Jiao Tong University) | One LoCoMo conversation (419 turns, 152 questions): full context, BM25, Mem0, Zep and three coding agents, each with GPT-4o-mini, GPT-6 Luna and Claude Opus 5.5; one run per cell | Mem0 beat full context only with GPT-4o-mini (78% vs 74%); with GPT-6 Luna full context led (92% vs 80%); with Opus 5.5 both scored 95%. Mem0's build alone cost more than a whole full-context run. The Pi coding agent searching the raw history scored 99% with Opus 5.5 for under half the cost of full context (Table 2: $0.046 against $0.117 per question) (part of that lead came from photo captions only the agents could read) |
| [Is Complex Agentic Memory Always Needed?](https://arxiv.org/abs/2610.30755) (Bao et al.) | Raw-RAG: dense retrieval plus reranking over the raw history, tested on LoCoMo, LongMemEval, MEME and MemoryAgentBench | Raw-RAG ranked first in six of seven benchmark-model settings, 0.13 to 5.53 points above the strongest agentic memory system compared |

What this means for the context window problem:

- **With a strong model and a history that fits, full context is a fair baseline.** MemoryTax found memory helped most when the model was weak. But it used one conversation that fits in the window; it says nothing about histories of millions of tokens, where full context isn't possible.
- **Keep the raw text.** Bao et al. found that even full access to transformed memory stores left an accuracy gap against raw evidence. MemoryTax found that a memory written by a weak model caps what a stronger model can answer later.
- **Measure against a simple baseline.** Before adding a memory system, compare it with full context (if it fits) and with plain retrieval over the raw history, on your own questions. The test in the next section works for both.

More on these benchmarks is in [how to evaluate LLM memory](/articles/llm-memory-evaluation/) and [RAG vs agent memory](/articles/rag-vs-agent-memory/).

## How the real systems handle a long prompt

Each row is from that system's own page, opened on 4 December 2026; the Letta and Mem0 rows were re-opened on 8 December 2026 and still match. The OpenAI compaction row was read on 10 December 2026. Pages change, so check them before you build on a row.

| System | What it does when the prompt gets long | Its own page |
|---|---|---|
| Hindsight | Recall is trimmed to a token budget you set (`max_tokens`). By default it sends more per retrieval than Mem0: about 27K tokens at BEAM 10M against under 7K for Mem0 (Mem0's measurement, see the numbers below). Set `max_tokens` lower to cut it | [Hindsight README](https://github.com/vectorize-io/hindsight) |
| Mem0 | At query time it returns only the most relevant memories; its own comparison page puts a retrieval at under 7K tokens on BEAM 10M | [Mem0 platform overview](https://docs.mem0.ai/overview) |
| Letta | Core memory blocks are injected into the context window; messages stay in a database, so they are not lost when they leave the window | [Letta memory guide](https://docs.letta.com/guides/agents/memory) |
| Zep | Returns one prompt-ready Context Block per turn from the user's graph. The default can hold a user summary, facts, entities, episodes, observations and thread summaries, and it favors recall, so it includes more facts and some noise. A context template sets the types and item limits (its examples use `limit=10`); the docs name no token budget | [Zep Context Block docs](https://help.getzep.com/v4/retrieving-context) |
| ChatGPT | Saved memories are stored separately from chat history; OpenAI states no separate storage limit for what ChatGPT can reference from chat history, and gives no number | [ChatGPT Memory FAQ](https://help.openai.com/en/articles/8590148-memory-faq) |
| Claude (chat app) | Saves memory as separate topics while you chat, and loads past chats by search (RAG), not by summary | [Claude chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) |
| OpenAI API (Responses compaction) | Compacts the conversation inside the window. With `context_management` and `compact_threshold` set (the guide's example: 200,000), the server runs compaction once the input crosses it and returns an encrypted compaction item to carry into the next turn. Its state is kept in that item, not as readable text. A standalone `/responses/compact` call also exists | [OpenAI compaction guide](https://developers.openai.com/api/docs/guides/compaction) |
| Claude API (compaction) | Claude writes a summary of the older turns on the server, and the summary replaces them. Three modes, all in beta: on demand (you send a request when you want one); background (the same request, but it runs while the conversation carries on, and the summary is swapped in when it arrives; header `compact-2026-09-04`); and at a token threshold (the API compacts when input reaches a number you set). Each mode has its own beta header | [Claude compaction overview](https://platform.claude.com/docs/en/build-with-claude/compaction), [background compaction](https://platform.claude.com/docs/en/build-with-claude/compaction-background), read 11 December 2026 |

In the six memory systems above, the full history is kept outside the prompt and only a part of it is pulled back per call. The two compaction rows work the other way: they shrink the history that stays in the window. A bigger window does not change either design.

## Numbers checked 6 to 9 December 2026

On 12 December 2026 the Anthropic context-window docs were read again: the 1M default, the Haiku 5.5 rule (prompts over 100,000 tokens cost more) and the "context rot" quote all match. The OpenAI GPT-6.2 Sol model page matches too (1,050,000-token window, 922,000 max input). On 11 December 2026 the Anthropic context-window docs (the 1M list, the Haiku 5.5 rule, the "context rot" quote), the Claude compaction docs (three modes, all in beta) and Google's long-context guide (query at the end; "does not perform with the same accuracy") were re-read, and each matches the rows below or the text above.

Each number was read from the source named in its row. Rows for Anthropic, Claude Code, Gemini, Haiku 5.5 and the Mem0 comparison page were re-opened on 7 December 2026; the Anthropic and Claude Code pages were read again on 8 December 2026, and the 1M-model list, the Haiku 5.5 rule, the "context rot" quote, the 400 error and the Claude Code token rows all matched. The Mem0 comparison page and the Letta memory guide were re-opened on 8 December 2026; their figures matched. The RULER and NoLiMa abstracts were also re-opened on 8 December 2026, and their figures match. The Zep row was read on 9 December 2026. The rest were read on 6 December. The pricing rows are list prices for the paid tier, per million tokens.

| Claim | Value | Source |
|---|---|---|
| Context rot | Anthropic: "As token count grows, accuracy and recall degrade" (read 7 December) | [Claude context windows docs](https://platform.claude.com/docs/en/build-with-claude/context-windows) |
| Over-limit error | HTTP 400 "prompt is too long" on input; `model_context_window_exceeded` stop reason on output (read 7 December) | same page |
| 1M-token models | Claude Fable 5.x, Mythos, Opus 4.6+, Sonnet 4.6+, Haiku 5.5; other Claude models 200K (read 7 December) | same page |
| Haiku 5.5 long-context price | Standard price on 1M models, except prompts over 100,000 tokens cost more on Haiku 5.5 (read 7 December) | same page |
| Hindsight vs Mem0 on BEAM | 73.9 vs 64.1 at 1M; 64.1 vs 48.6 at 10M. Tokens per retrieval: Hindsight ~27K at 10M, Mem0 under 7K at 10M. Both sets are on Mem0's own comparison page (Mem0 ran the comparison; re-read 8 December 2026) | [Mem0 vs Hindsight comparison](https://mem0.ai/compare/mem0-vs-hindsight) |
| Hindsight recall budget (Vectorize-run, DolphinBench, Claude Haiku 5.5) | 1,024 tokens: 64.8% passed, $0.0037 per question. Raw log: 70.3%, $0.0067. 4,096 tokens (default): 71.3%, $0.0055. Read 9 December 2026 | [Hindsight blog, 7 Dec 2026](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson) |
| Claude Code before the first prompt | Example rows sum to about 7,850 tokens (system prompt 4,200, project CLAUDE.md 1,800, auto memory 680, skill descriptions 450, MCP tool names 120, environment 280, user CLAUDE.md 320); counts are illustrative | [Claude Code context window docs](https://code.claude.com/docs/en/context-window) |
| Mem0 vs full context | 91% lower p95 latency; more than 90% token cost saved (authors' claim) | [arXiv 2504.19413](https://arxiv.org/abs/2504.19413) abstract |
| RULER | 17 models, 13 tasks; "only half of them can maintain satisfactory performance at the length of 32K" | [arXiv 2404.06654](https://arxiv.org/abs/2404.06654) abstract |
| NoLiMa | 13 models; 11 fall below 50% of their short-context baseline at 32K; GPT-4o 99.3% to 69.7% | [arXiv 2502.05167](https://arxiv.org/abs/2502.05167) abstract |
| MemoryTax (one LoCoMo conversation) | Full context vs Mem0: GPT-4o-mini 74% vs 78%; GPT-6 Luna 92% vs 80%; Claude Opus 5.5 95% vs 95% | [arXiv 2610.29823](https://arxiv.org/html/2610.29823v1) Table 2 |
| Raw-RAG vs strongest agentic memory | First in six of seven benchmark-model settings; 0.13 to 5.53 points ahead | [arXiv 2610.30755](https://arxiv.org/abs/2610.30755) abstract |
| Gemini 3.1 Pro (paid, preview) | $2 input and $12 output up to 200K prompt tokens; $4 and $18 above | [Google AI Studio pricing](https://aistudio.google.com/docs/pricing) |
| grok-4.3 | $1.25 input and $2.50 output under 200K prompt tokens; $2.50 and $5.00 at 200K and above | [xAI pricing docs](https://docs.grok.com/developers/pricing.md) |
| OpenAI GPT-6.2 Sol, long-context tier | Above 272K input tokens: 2x input and cache rates, 1.5x output, for the full request (the pricing page itself does not show it; the model page does) | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| BEAM, other vendors (read 9 and 11 December 2026) | past.dev's own run: 90.65 at 1M tokens, above Hindsight's 73.9 on Hindsight's own site. Its leaderboard ranks past.dev first at 100K, 500K, 1M and 10M, and lists Hindsight at 86.2, 80.1, 79.1 and 64.1 (its Vectorize-run row, linked to agentmemorybenchmark.ai). Settings differ from run to run | [past.dev BEAM leaderboard](https://past.dev/benchmarks/beam) |
| Zep Context Block (read 9 December 2026) | Default types: user summary, facts, entities, episodes, observations, thread summaries; recall-first, so more facts and some noise; template examples use item limits such as `limit=10`; no token budget named | [Zep Context Block docs](https://help.getzep.com/v4/retrieving-context) |

## How to measure your effective context window

Published benchmarks won't match your task. A quick in-house test:

1. **Pick 20 to 50 real questions** where you know the correct answer and where it sits in your source material.
2. **Build prompts at several lengths**, for example 8K, 32K, 128K and 512K tokens, padding with real but irrelevant material from your domain.
3. **Vary the position** of the answer: start, middle, end.
4. **Include questions that need two facts** from different places, not just one lookup.
5. **Score each length and position.** The length where accuracy drops below what you can accept is your effective window.
6. **Compare with a retrieval baseline** that sends only the relevant passages. If it matches or beats the long prompt, use it; it's cheaper.

Re-run the test when you switch models. Effective context differs a lot between models with the same advertised size.

Memory that lives outside the window is covered in [AI agent memory](/articles/ai-agent-memory-explained/).


## FAQ

### What are the main limitations of LLM context windows?

Four things: accuracy drops as the prompt grows (context rot), facts in the middle of long prompts get missed (lost in the middle), the usable length is often far below the advertised one, and every token is paid for again on every call, which adds cost and latency.

### What is the effective context window of an LLM?

It's the length at which a model still performs well on your task, as opposed to the maximum the API accepts. The RULER benchmark found that only half of 17 models claiming 32K tokens or more performed well at 32K, and NoLiMa found 11 of 13 models fell below half their short-context score at 32K.

### How do you get around the context window limit?

Keep the window small and relevant instead of full. Retrieve only the passages a question needs, summarize or compact old conversation turns, clear old tool output, and store long-lived facts in an external memory system that loads them back on demand.

### Is a memory system better than just using the full context window?

Not always. In the October 2026 MemoryTax study (one LoCoMo conversation), Mem0 beat full context only with the weak GPT-4o-mini model; with GPT-6 Luna full context scored 92% against 80%, and with Claude Opus 5.5 both scored 95%. Another October 2026 paper found plain retrieval over the raw history ranked first in six of seven benchmark settings. Memory still matters when the history is too big for the window or cost per call matters, so test both on your own data.

### Is the context window still a limitation for LLMs today?

Yes. A 1M-token window is large, but accuracy still drops well before the advertised size, facts in the middle of a long prompt still get missed, and every token is paid for again on each call. A bigger window moves the limit; it does not remove it.

### Is there a length where accuracy falls off a cliff?

A January 2026 study says yes, for one open model family. Its authors (arXiv 2601.15300, 'Intelligence Degradation in Long-Context LLMs') found that Qwen2.5-7B holds up to a critical point at 40 to 50% of its maximum context length, then its F1 score falls from about 0.55 to 0.3, a 45.5% drop. They define degradation as a drop of over 30%. The study tests only Qwen models, so read the threshold as that model's, not a rule for every model. Source: the arXiv abstract, read 10 December 2026.

### How do you keep context from getting lost in a long conversation?

Two ways: summarize or compact old turns, and keep long-lived facts outside the prompt so only what matters for this call goes back in. The table above shows how Letta, Mem0, ChatGPT and Claude do the second.

### Why does my coding agent say the context window is full after a few prompts?

Because much of the window is used before you type. In Claude Code, the system prompt, CLAUDE.md, auto memory, MCP tool names and skill descriptions load first, and each file read or command output adds more. Run /compact to replace the history with a summary, or start a new session for a new task. To see what fills your window, use /context (Claude Code's docs, read 7 December 2026); the docs' token counts are examples.

### How does a context window limit affect prompt design?

Put the stable rules first, the key facts near the start or end of the prompt, and the question last. Keep each prompt short enough that the facts you need are not buried in the middle, where models miss them most. Test at a few lengths, for example 8K, 32K and 128K tokens, with the same question, and measure answer quality, not only whether the call fits. If a short prompt with retrieved passages matches the long one, keep the short one: it costs less on every call.

### What are the trade-offs between a long context window and retrieval?

A long window keeps the whole text in view, but it costs more on every call and accuracy drops as the prompt grows, well before the advertised size. Retrieval sends only the passages that match, so it is cheaper and faster, but if retrieval misses the right passage, the model never sees the fact. The fix table above lists the trade-off for each option.

### Why are LLM context windows still around 1 million tokens?

The top models sit at about one million tokens: OpenAI's model page lists a 1,050,000-token window for GPT-6.2 Sol and Google's lists a 1,048,576-token input limit for Gemini 3.1 Pro (OpenAI's read 12 Dec 2026, Google's 11 Dec 2026). We found no vendor that explains its window size in one place, so the reason below is our reading, not a stated reason. A bigger window costs more on every call, accuracy drops well before the advertised size, and attention cost grows with the square of the length. A larger window moves the limit; it does not remove it.

### What are the AI memory optimization techniques in 2026?

Seven, in rough order of effort: order the prompt, clear old tool output, summarize or compact old turns, retrieve passages instead of pasting documents, split work across sub-agents, add external memory, and measure your own task at the lengths you run. The fixes table on this page gives each one's trade-off. External memory is the newest and most costly: it calls a model on every write, and the Mem0 paper's 91% latency cut is the vendor's own figure. We found no single benchmark that ranks these techniques against each other on one task, so test them on your own data.

### Is a context window limit a bug?

Usually not. It is the size the model accepts. Input over the limit fails with a 400 'prompt is too long' error, and on Claude 4.5 models and newer, a reply that runs into the limit stops with the stop reason model_context_window_exceeded. Earlier Claude models return a validation error instead, unless you send the model-context-window-exceeded-2025-08-26 beta header (Anthropic's docs, read 11 December 2026). If an app says the window is full, first find which limit it hit: the model's size, the app's own cap, or a coding agent's session. To tell them apart, send a prompt of known length: a 400 'prompt is too long' error at that length is the limit. If the prompt is accepted but the model forgets earlier turns, that is a behaviour to test, not a size limit.

### How does a context window limit affect long-document processing? Give an example.

Take 500K tokens of contracts. Sent whole to Gemini 3.1 Pro, the input alone costs $2.00 per call, because prompts over 200K tokens cost $4 per million input tokens (Google's pricing page, read 12 December 2026; the page lists this model as gemini-3.1-pro-preview). Accuracy can also drop for a clause in the middle. Retrieval sends only the matching passages, which is cheaper, but a passage retrieval misses is never seen by the model.

### Why do deep research agents miss sources?

Usually retrieval. If the search step does not return the passage that holds the fact, the model never sees it, however large its window. Each search adds more tool output, so the window fills and the agent has to compact or summarize old steps, which loses details. Keep sub-agent results short, store findings outside the prompt, and check that the search returns the right passage before tuning the model.

### Does a long context window make LLMs hallucinate more?

The studies behind this page measure wrong and missed answers, not invented ones. None of them measures hallucination rate against context length, so we have no number to give. What they do show: accuracy falls as the prompt grows (RULER, NoLiMa, Chroma's context rot), and facts in the middle of a long prompt get missed. To test the failure you care about, give the model a document with known facts, ask questions whose answers are not in it, and count the invented answers at each prompt length.

