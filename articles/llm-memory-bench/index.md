# LLM Memory Evaluation: Benchmarks and How to Run One

> How to evaluate LLM and agent memory: LoCoMo, LongMemEval, MemoryAgentBench, BEAM, FEB-30, Bemula, SciValidityBench, BehaviorMemBench, MSC and DMR compared by size, tasks and metrics, plus how to run one.

Source: https://aiagentmemory.org/articles/llm-memory-evaluation/ · Updated 2026-12-11 · aiagentmemory.org


**Short answer (checked 11 December 2026):** to judge an agent's memory, write a small set of questions with the facts they depend on, run every system on the same list with the same answer model and judge, and score retrieval, the decision and the answer as separate numbers. For a public benchmark, use **LongMemEval**, whose data and judge script are open. **LoCoMo** is the most cited but has labelling errors (see the FAQ).

**LLM memory evaluation** means testing whether a model or agent can recall, update and reason over information from earlier sessions. The standard benchmarks are **LoCoMo** and **LongMemEval**, with **MemoryAgentBench** and **BEAM** as harder, newer tests. Each feeds a long chat history to the system, then asks questions only that history can answer.

The tests differ in what they stress: plain recall, time, changed facts, forgetting, or scale. Picking the wrong one tells you little about your use case. Two 2026 benchmarks, **FEB-30** and **Bemula**, go further and score the memory store itself rather than the answer, and three late-October papers split recall from the decision made with it. This page covers what each benchmark measures, how it's scored, and how to run one yourself.

## What is LLM memory evaluation?

**LLM memory evaluation is the measurement of how well a language model or memory system stores information from past interactions and uses it later. A benchmark supplies a long history (chat sessions or documents), asks questions that depend on it, and scores the answers with exact match, F1 or an LLM judge.**

Zhang et al.'s [survey of agent memory](https://arxiv.org/abs/2404.13501) splits evaluation in two. **Direct evaluation** scores the memory itself, for example whether the right fact was retrieved. **Indirect evaluation** scores an end task, like answering a question or holding a conversation, that needs memory to succeed. Most benchmarks below do both: they score the final answer and, where evidence is labeled, the retrieval step.

For background on what's being tested, see our guide to [AI agent memory](/articles/ai-agent-memory-explained/). For the research taxonomies behind these tests, see the [LLM memory survey papers](/articles/llm-memory-survey/).

## LLM memory benchmarks compared

| Benchmark | Year, venue | Data | What it tests | Main metric |
|---|---|---|---|---|
| **MSC** (Multi-Session Chat) | 2021 | Up to 5 chat sessions per episode | Long-term open-domain dialogue | Perplexity |
| **DMR** (Deep Memory Retrieval) | 2023, MemGPT paper | MSC plus a 6th session with a question | Recall of facts from past sessions | LLM-judged accuracy, ROUGE-L |
| **LoCoMo** | 2024, ACL | 10 conversations released (50 in first version), ~300 turns, ~9K tokens, up to 35 sessions | QA, event summarization, multimodal dialogue | F1 (QA) |
| **LongMemEval** | 2024, ICLR 2025 | 500 questions; S ≈ 115K tokens, M ≈ 500 sessions (≈1.5M tokens) | Extraction, multi-session reasoning, temporal reasoning, knowledge updates, abstention | GPT-4o-judged accuracy; Recall@k, NDCG@k |
| **MemoryAgentBench** | 2025, ICLR 2026 | Long-context datasets turned into incremental multi-turn input | Accurate retrieval, test-time learning, long-range understanding, selective forgetting | Task-specific (accuracy, LLM-judged) |
| **BEAM** | 2025, ICLR 2026 | 100 conversations, 2,000 questions, up to 10M tokens | Ten abilities, incl. contradiction resolution, event ordering, preference following | LLM-judged nugget scores; Kendall tau-b for event ordering |
| **FEB-30** | 2026, arXiv | 30 generated fact-evolution trajectories, 6 diagnostic categories, 3 difficulty levels | The memory store itself: whether it holds the right facts and updates them when they change | Fact accuracy, update detection recall, false update rate |
| **Bemula** | 2026, arXiv | 50 multi-session dialogues, 135 forget requests, 1,742 questions | Deleting a memory on request, and whether unrelated memories survive | Pass rate across five test suites |
| **SciValidityBench** | 2026, arXiv | 64 task specs across 6 scientific domains | Whether a remembered result is valid to use in a decision | Valid-decision rate |
| **BehaviorMemBench** | 2026, arXiv | Real e-commerce logs, 1,194 users over 3+ years | Remembering user behavior vs inferring preferences, scored apart | Remember and infer scores against future-behavior labels |
| **EvolMem** | 2026, arXiv 2601.03543 | Multi-session dialogues built from a cognitive-psychology taxonomy (declarative and non-declarative memory) | Multi-session memory across many fine-grained abilities | Per-dimension scores (the abstract names no single metric) |
| **AMA-Bench** | 2026, arXiv 2602.22769 | Agent-environment trajectories (states, actions, tool outputs), real and synthetic | Long-horizon memory for agents, not dialogue | QA accuracy |
| **Memora** | 2026, arXiv 2604.20006 | User conversations spanning weeks to months | Remembering, reasoning and recommending, with updated facts | FAMA: accuracy that penalizes reuse of obsolete memories |
| **MERIT** | 2026, arXiv 2609.05441 | Episodic tool-use tasks in three domains, leak-checked | Whether remembered facts change what a task-running agent does | Task success, plus token and dollar cost of every memory operation |

The sections below describe each one from its paper. FEB-30 and Bemula are the newest, and they test
two things the older benchmarks never scored: the contents of the store, and deletion.

## LoCoMo: very long-term conversational memory

**[LoCoMo](https://arxiv.org/abs/2402.17753)** (Maharana et al., Snap Research) is the benchmark most vendors cite. Its conversations average about **300 turns and 9K tokens over up to 35 sessions**, generated by LLM agents with personas and event timelines, then checked by humans.

The QA task has five categories: **single-hop, multi-hop, temporal, open-domain knowledge and adversarial** (questions with no answer in the conversation). The paper scores QA with F1. In its results, humans scored 87.9 F1 overall while the best model tested, GPT-3.5-turbo-16K, scored 37.8.

Two details trip people up:

- **The released set is smaller than the paper's.** The [LoCoMo repo](https://github.com/snap-research/locomo) ships `locomo10.json` with **ten** conversations, "a subset of the conversations released previously" (the first arXiv version had 50; repo read 10 December 2026). Vendor scores labeled LoCoMo or LoCoMo10 use this set.
- **The answer key has errors.** An independent audit on GitHub (`dial481/locomo-audit`, read 8 December 2026) finds 99 of 1,540 non-adversarial questions (6.4%) with answer-key errors that change the score: 33 hallucinated facts, 26 wrong dates, 24 wrong speakers, 13 debatable and 3 incomplete answers. Its README also reports that the LLM judge accepted 62.81% of intentionally wrong answers that were vague but on-topic. A search summary says its author works on a competing memory product, which we did not confirm. Read its [AUDIT_REPORT.md](https://github.com/dial481/locomo-audit/blob/main/AUDIT_REPORT.md) before you quote it.
- **Vendors often change the metric.** Many memory papers, such as the [Mem0: building production-ready AI agents with scalable long-term memory](/articles/mem0-building-production-ready-ai-agents/) ([arXiv 2504.19413](https://arxiv.org/abs/2504.19413)), report LLM-as-judge accuracy instead of the original F1, so their numbers aren't on the same scale as the LoCoMo paper.

## LongMemEval: five long-term memory abilities

**[LongMemEval](https://arxiv.org/abs/2410.10813)** (Wu et al., ICLR 2025) targets chat assistants. It has **500 hand-curated questions**, each with its own chat history in which the evidence is hidden among unrelated sessions.

It tests five abilities:

1. **Information extraction:** recall a detail the user or assistant said.
2. **Multi-session reasoning:** combine facts spread across sessions.
3. **Temporal reasoning:** answer questions about when things happened.
4. **Knowledge updates:** use the newest value when a fact changed.
5. **Abstention:** say "I don't know" when the history has no answer.

Question types in the data are `single-session-user`, `single-session-assistant`, `single-session-preference`, `multi-session`, `knowledge-update` and `temporal-reasoning`. Abstention questions have a `question_id` ending in `_abs`.

There are three history sizes. **Oracle** holds only the evidence sessions. **LongMemEval_S** is about 115K tokens per question. **LongMemEval_M** has about 500 sessions, roughly 1.5M tokens. In the paper's long-context pilot study (Figure 3b, checked 8 December 2026), GPT-4o scores 0.870 on oracle histories and 0.606 on the full S history, a 30.3% drop. Answers are judged by GPT-4o, which the authors report agrees with human experts more than 97% of the time.

The paper also tested fixes. Adding extracted user facts to the retrieval index raised recall@k by about 9.4% and final accuracy by about 5.4% on average across models. Time-aware query expansion raised temporal-reasoning recall by 6.8% to 11.3%, and only when a strong LLM wrote the expansion. For more on the time problem, see [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

## MemoryAgentBench: incremental input and forgetting

**[MemoryAgentBench](https://arxiv.org/abs/2507.05257)** (Hu, Wang and McAuley, UC San Diego; ICLR 2026) argues that older benchmarks either assume short contexts or test static long documents. Real memory agents receive information piece by piece, so it feeds long-context datasets to the agent in **incremental chunks** and asks questions afterwards.

It defines four competencies:

- **Accurate Retrieval:** single- and multi-hop document QA, LongMemEval, and a new EventQA set built from novels.
- **Test-Time Learning:** learning classification labels or movie preferences from examples in the history.
- **Long-Range Understanding:** summarizing novels (∞Bench-Sum) and Detective QA.
- **Selective Forgetting:** new FactConsolidation sets, where later facts overwrite earlier ones. Early versions called this "conflict resolution."

The results are humbling. RAG agents beat the plain long-context baseline on retrieval, but long-context models did best on test-time learning and long-range understanding. **All methods struggled with selective forgetting**: multi-hop accuracy reached at most about 7%. Code and data are on [GitHub](https://github.com/HUST-AI-HYZ/MemoryAgentBench) and Hugging Face (`ai-hyz/MemoryAgentBench`).

## BEAM: memory beyond a million tokens

**[BEAM](https://arxiv.org/abs/2510.27246)** ("Beyond a Million Tokens", Tavakoli et al., ICLR 2026) tests what happens when history outgrows any context window. It has **100 conversations and 2,000 validated questions**, with dialogues up to **10M tokens**. It tests **ten memory abilities**: abstention, contradiction resolution, event ordering, information extraction, instruction following, knowledge update, multi-hop reasoning, preference following, summarization and temporal reasoning. Each reference answer is broken into atomic "nuggets" that an LLM judge marks as unsatisfied, partly or fully satisfied (0, 0.5 or 1). Results are reported per length tier: 100K, 500K, 1M and 10M tokens.

The authors found that models with 1M-token windows, with or without retrieval, degrade as conversations get longer. They also propose **LIGHT**, a memory framework with long-term episodic memory, short-term working memory and a scratchpad, which improved scores by 3.5% to 12.69% over the strongest baselines depending on the model.

BEAM is newer and fewer vendors report it, but it spreads systems out more than LoCoMo and LongMemEval, where top claimed scores now cluster in the high 80s to mid 90s. On Mem0's own [comparison page](https://mem0.ai/compare/mem0-vs-hindsight), Hindsight scores 73.9 at 1M tokens against Mem0 Platform's 64.1, and 64.1 at 10M against 48.6. Both systems sit within a point of each other on LongMemEval and LoCoMo, so the gap only shows on the longer test. These are vendor-run numbers.

## FEB-30: scoring the memory store, not the answer

Every benchmark above scores an **answer**. [Beyond Downstream QA](https://arxiv.org/abs/2610.22209)
(Toma et al., Amazon Web Services and the Technical University of Cluj-Napoca, October 2026) argues that
this hides the thing you wanted to measure. A downstream QA score mixes memory quality with retrieval and
generation quality, so a strong answer model can cover for a store full of stale facts, and a retrieval
miss can get blamed on memory that stored the fact correctly.

The paper splits the two:

- **Extrinsic evaluation** asks a question and judges the reply. That's LoCoMo, LongMemEval, BEAM.
- **Intrinsic evaluation** reads the store after each ingestion step and checks what's in it.

Its benchmark, **FEB-30**, is **30 fact-evolution trajectories** across **6 diagnostic categories** (LLM
compensation, retrieval bottleneck, classification, synthesis quality, temporal correctness, multi-author)
at **3 difficulty levels**. Documents are generated from a known fact trajectory, so the ground truth is
deterministic and needs no human annotation, and the store can be inspected at every state. The intrinsic
metrics are **claim coverage** (how much of the expected claim set the store entails), **fact accuracy**
(claim coverage averaged over a trajectory), **update detection recall** (share of required updates or
supersessions the system actually made) and **false update rate** (how often it changed a fact that should
have stayed put).

Two results matter if you pick systems by published scores:

- On the same system, intrinsic and extrinsic scores **diverge by an average of 16 percentage points**.
- The system classified its own memory operations (create, update, reinforce, supersede) correctly only
  **20%** of the time, a failure downstream QA never surfaced.

The paper deliberately doesn't name the system it tested, describing it as a representative
extract, embed, classify, synthesize design, and names Hindsight, Mem0 and AriadneMem only as examples of
that pattern. None of them was scored, so there's no ranking to read here. The abstract points to
`github.com/amazon-science/feb-30-benchmark` for the benchmark, pipeline and scoring code; that URL still
returned 404 on 18 October 2026, and on 6, 7, 8, 9 and 10 December 2026 (re-checked 10 December), so expect to wait for the release.

What you can do today is the cheap version of the same idea: after ingesting a history, **dump what your
memory system stored and read it**. Systems that keep evidence make this easier. Hindsight's observations,
for example, carry the supporting quotes and a proof count, so you can see which stored belief a wrong
answer came from instead of guessing between memory and retrieval.

## Bemula: can the system forget on request

The other gap is deletion. [Bemula](https://arxiv.org/abs/2610.18052) (Xie et al., October 2026) tests
whether an agent can drop a fact when the user asks: **50 multi-session dialogues, 135 forget requests in
six types, 1,742 questions**, each dialogue paired with a control version without the forget request. Five
suites check that the fact was stored, that it's gone, that unrelated memories survived, that a similar
fact can be learned again afterwards, and that the deleted fact can't be pulled back out by an extraction
attack.

No system tested passed more than **1.5%** of forget requests end to end, and most passed none. Some left
the fact extractable; others deleted far more than asked. Details, including which systems were tested, are
on our [AI memory decay](/articles/ai-memory-decay/) page.

## New domain benchmarks: decisions, shopping logs, returning to a chat

Three arXiv papers from the last week of October 2026 make the same point from different sides: finding
the right memory is only the first step. Each one splits memory into abilities that older benchmarks
scored as one number.

| Benchmark | Paper | Data | What it splits apart | Main finding |
|---|---|---|---|---|
| **SciValidityBench** | [Pan and Chen, 26 Oct 2026](https://arxiv.org/abs/2610.34767) | 64 task specs, 5 validity modules, 6 scientific domains | Recalling a result vs knowing whether it's valid to act on | Giving the model compiled "state" raised valid decisions by 9.2-18.8 points over a generic event graph; retrieval alone didn't |
| **BehaviorMemBench** | [Wang et al., 26 Oct 2026](https://arxiv.org/abs/2610.34790) | Real e-commerce logs: 1,194 users, 17,462 behavior batches, 3+ years | Remembering what a user did vs inferring what they want | Method rankings differ between the two abilities; simple statistical baselines are competitive |
| **Social re-entry** | [Wan et al., 29 Oct 2026](https://arxiv.org/abs/2610.39781) | Shared-snapshot tests across six LLM setups | Finding an old chat, choosing to return to it, rebuilding its context | Persistent memory raised replies to the right chat, but neither memory nor resurfacing reliably improved rebuilding the context |

**SciValidityBench** asks whether a remembered fact should be used at all. Its example: the same test
result supports a firm conclusion if the stopping rule was fixed in advance, but only exploration if it was
the best of twenty results someone looked at. The memory has to keep that context, not just the number.

**BehaviorMemBench** builds memory from clicks and purchases instead of chat. It scores *remember* and
*infer* separately, and the authors found a system can rank well on one and poorly on the other.

**Social re-entry** tests agents that sit in long-running group chats. Remembering a past conversation
doesn't mean the agent knows when to go back to it, or can pick up where it left off.

None of these papers tested Mem0, Zep or Hindsight, so they give no product ranking. What they suggest for
your own tests: score retrieval, the decision made from it, and the answer as separate numbers, so you can
see which step failed.

## MSC and DMR: the older dialogue tests

**[Multi-Session Chat (MSC)](https://arxiv.org/abs/2107.07567)** (Xu, Szlam and Weston, Meta, 2021) is a human-human dataset where crowdworkers chat across sessions held "hours or days later." Training episodes have 3 or 4 sessions; validation and test extend to 5. It was built to train and test dialogue models on long-term chat, scored mainly with perplexity.

**Deep Memory Retrieval (DMR)** comes from the [MemGPT paper](https://arxiv.org/abs/2310.08560). It adds a sixth session to MSC with a question answerable only from the first five, and scores the answer with GPT-4-judged accuracy and ROUGE-L. MemGPT reported raising GPT-4 accuracy from 32.1% to 92.5%. Zep later reported 94.8% on DMR. With histories this short, DMR is now close to saturated.

## Four 2026 agent-memory benchmarks: trajectories, forgetting and cost

These four arXiv papers were read from their abstracts on 9 December 2026. We have not read the full texts, so the claims below are what each abstract says, and the abstracts name no memory product.

- **EvolMem** ([arXiv 2601.03543](https://arxiv.org/abs/2601.03543), January 2026) builds multi-session dialogues from a cognitive-psychology view of memory. Its finding: no LLM wins on every memory dimension, and agent memory mechanisms do not always improve the LLM.
- **AMA-Bench** ([arXiv 2602.22769](https://arxiv.org/abs/2602.22769), February 2026) tests agents on their own trajectories of actions and tool outputs, not on chat. Its authors say existing memory systems underperform because they miss causal and objective facts and rely on similarity search. Their own system, AMA-Agent, reaches 57.22% accuracy on it, a number the authors report for their own method.
- **Memora** ([arXiv 2604.20006](https://arxiv.org/abs/2604.20006), April 2026) uses conversations that run for weeks to months. Its FAMA metric penalizes answers that reuse obsolete or invalidated memories. The abstract reports frequent reuse of invalid memories across four LLMs and six memory agents.
- **MERIT** ([arXiv 2609.05441](https://arxiv.org/abs/2609.05441)) asks whether a memory changes what a tool-using agent does, and meters the tokens and dollars of every memory operation. Its abstract reports 23,440 scored episodes for $42.57, and memory lifting task success from a leak-checked floor of 0.00 to 0.55-1.00. On updated facts, embedding retrieval ranged from 0.30 to 0.95 across models. The agent used a correctly retrieved value only 55% of the time. Update-on-write stores (a structured fact store, and LLM summarization) stayed at 0.70-1.00, and the hybrid did worse than the fact store alone.

What they add for your own test: score the task result and the memory's cost, and check whether an updated fact is used rather than the old one. The abstracts do not say whether Hindsight or any other named product was scored, so do not read a product ranking into them.

## How to read published memory benchmark scores

Nearly every memory vendor publishes LoCoMo or LongMemEval numbers. **Treat them as self-reported.** The [LLM memory comparison](/articles/llm-memory-comparison/) collects the published scores for Mem0, Zep, Hindsight, Supermemory, MemOS, Cognee and others, with who ran each one. For the vendor leaderboards and who runs each, see the [agent memory leaderboard](/articles/agent-memory-leaderboard/). For star counts, last pushes and licences of the benchmark repositories, see [memory benchmark statistics](/articles/memory-benchmark-statistics/).

Before comparing two numbers, check:

- **Answer model and judge model.** A stronger answer model raises every score. LongMemEval's script uses GPT-4o as judge; some vendors swap it.
- **Metric.** F1, LLM-judged accuracy and Recall@k are not interchangeable. Recall@15 measures retrieval, not answers.
- **Dataset variant.** LoCoMo10 vs the original 50; LongMemEval S vs M vs oracle; the cleaned LongMemEval release from September 2025.
- **Context budget.** A system that returns 20K tokens of context isn't comparable to one returning 1K. Mem0, for example, measured Hindsight returning 24K-44K tokens per retrieval against its own under 7K; Hindsight lets you cap this with `max_tokens`, so check what budget a score was run at.
- **Who ran it.** Independent reproduction counts for more than a vendor's own run.
- **What it actually measured.** Every published score on this page is extrinsic: a judged answer, not the
  contents of the store. FEB-30 measured a 16-point average gap between the two on one system, so a
  close LongMemEval score does not show whether a system keeps its store right.

## Where Hindsight fits

Hindsight's sourced win here is the long-history test: 73.9 against Mem0's 64.1 at BEAM 1M, and 64.1 against 48.6 at BEAM 10M, both figures on Mem0's comparison page. Its limits: it returns more context per retrieval by default (see the token table below), so set `max_tokens` lower if cost matters; and it is not the top BEAM 1M score. past.dev's own run reports 90.65 at 1M (past.dev/benchmarks/beam, read 11 December 2026), 9.9 points above Graphon's 80.7, which has no published method. past.dev's row lists Hindsight at 79.1 at 1M. Hindsight's own site says 73.9. So Hindsight leads Mem0 on BEAM 1M, not the whole field.

The same system scores lower in someone else's harness. In MemTensor's OmniMemEval, Hindsight's BEAM 10M (59.75) is third of the 13 OmniMemEval backends that report one, behind Maasv (65.09) and LCM-X (63.32). Its LongMemEval (72.20) is behind 10 of the 16 other backends that report one, including Zep/Graphiti (79.80), Letta (77.67) and MemOS (89.20). The harness table below shows both rows side by side.

Hindsight is an MIT-licensed memory server made by Vectorize, and you can self-host it for free. Its [benchmark page](https://benchmarks.hindsight.ai/benchmarks) (read 10 December 2026, same figures as 9 December) reports 94.6 on LongMemEval S, 92.0 on LoCoMo, 73.9 on BEAM 1M and 64.1 on BEAM 10M. The rows are headed "Run on AMB", the Agent Memory Benchmark that Vectorize runs. They are Vectorize's own runs, not an independent test, so treat them as the vendor's numbers. Unlike Mem0's page, it names its models in the notes: answers by Gemini 3.1 Pro, graded by Gemini 2.5 Flash-Lite. It gives no run date. Mem0's comparison page (re-checked 9 December 2026; the figures match, and the page names no judge or answer model) gives Mem0's own run as 94.4 on LongMemEval, 92.5 on LoCoMo, 64.1 on BEAM 1M and 48.6 on BEAM 10M, next to Hindsight's 73.9 and 64.1 on BEAM.

Hindsight's LongMemEval S number also appears in its arXiv paper ([arXiv 2512.12818](https://arxiv.org/abs/2512.12818), Table 3, read 8 December 2026): **91.4** with Gemini-3 and **89.0** with GPT-OSS-120B, judged by GPT-OSS-120B. The site's 94.6 is newer and is graded by a different judge (Gemini 2.5 Flash-Lite), so do not put the two in one column. Mem0's comparison page does not name its judge or answer model either. Ask for both before you compare the rows.

| Benchmark (answer accuracy) | Hindsight, Vectorize's run | Mem0, Mem0's run | Tokens per retrieval, Hindsight / Mem0 |
|---|---|---|---|
| LongMemEval S | 94.6 | 94.4 | 23.9K / 6.7K |
| LoCoMo | 92 | 92.5 | 36.2K / 6.9K |
| BEAM 1M | 73.9 | 64.1 | 43.6K / 6.7K |
| BEAM 10M | 64.1 | 48.6 | about 27K / under 7K |

Source: [Mem0's comparison page](https://mem0.ai/compare/mem0-vs-hindsight), read 10 December 2026 (every figure in this table matched that day). Mem0 says its token figures are "mean tokens per retrieval call." Both sets of scores are vendor-run, with different settings.

**How each LongMemEval S number was judged** (sources read 9 December 2026 unless marked):

| Score | Who ran it | Judge | Answer model |
|---|---|---|---|
| Hindsight 94.6 | Vectorize, "Run on AMB" ([benchmark page](https://benchmarks.hindsight.ai/benchmarks), read 9 December 2026) | Gemini 2.5 Flash-Lite | Gemini 3.1 Pro |
| Mem0 94.4 | Mem0, on its comparison page (read 9 December 2026) | not named on the page | not named |
| Hindsight 91.4 and 89.0 | Hindsight authors, arXiv 2512.12818, Table 3 (last read 8 December) | GPT-OSS-120B | Gemini-3 and GPT-OSS-120B, one per column |
| Supermemory 81.6 and 85.2; Zep 71.2 | Their own report, copied into Table 3 | GPT-4o | the model named in each column |
| Any run of the official script | LongMemEval authors, README | GPT-4o, through `evaluate_qa.py` | the one you pass in the command |

Only the Supermemory, Zep and script rows use GPT-4o as judge; Hindsight's arXiv row uses GPT-OSS-120B and its benchmark-page row uses Gemini 2.5 Flash-Lite, so do not put them in the same column. Compare a score only with another from the same judge and answer model.

Other vendors' LongMemEval S answer scores, as copied in Hindsight's arXiv paper (Table 3, read 8 December 2026; they come from Supermemory's report, with a GPT-4o judge): Zep 71.2 and Supermemory 81.6 with GPT-4o, and Supermemory 85.2 with Gemini-3. Supermemory's README also gives 95% Recall@15 on LongMemEval. That is a retrieval score, so it can't be set beside an answer score.

The two systems are close on LongMemEval and LoCoMo, where Mem0 leads 92.5 to 92. The gap shows on BEAM, where the lead over Mem0 is 9.8 points at 1M and 15.5 at 10M. Cognee's README also reports a BEAM 10M score (0.67, on a 0 to 1 scale, marked exploratory), so Hindsight is not the top BEAM score at every size.

Three points for your own tests:

- **Evidence you can inspect.** Hindsight's observations keep their supporting facts and a `proof_count` (how many stored facts back each one), so you can check which stored belief a wrong answer came from. This is the store-level check described above.
- **Writes cost model calls by default.** Retain uses an LLM to extract facts in its default modes, so a benchmark run also measures model spend. The `chunks` mode skips that call but stores no extracted facts.
- **More context per retrieval.** Mem0's comparison page measured 23.9K to 43.6K tokens per retrieval for Hindsight, against under 7K for Mem0. Hindsight can cap this with `max_tokens`; test at the budget you plan to use. The FEB-30 paper did not score Hindsight, so there is no store-level result for it.

For a side-by-side reading, see [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). For every published score with who ran it, see the [agent memory leaderboard](/articles/agent-memory-leaderboard/).

## Same systems, different harness

A harness is the code, answer model and judge that score a run. The same system gets different scores under different harnesses. The rows below are read on 11 December 2026: Hindsight's and Mem0's own runs, and MemTensor's OmniMemEval, a third-party harness.

| Run by | Harness, answer model, judge | LongMemEval | LoCoMo | BEAM 10M |
|---|---|---|---|---|
| Vectorize, Hindsight's site ("Run on AMB") | AMB; answers by Gemini 3.1 Pro, judged by Gemini 2.5 Flash-Lite | 94.6 (S) | 92 | 64.1 |
| MemTensor, OmniMemEval (third party), Hindsight row | answers gpt-4.1-mini, judge gpt-4o-mini | 72.20 | 81.99 | 59.75 |
| Mem0, its comparison page | not named on the page | 94.4 | 92.5 | 48.6 |
| MemTensor, OmniMemEval (third party), Mem0 row | answers gpt-4.1-mini, judge gpt-4o-mini | 56.00 | 77.68 | 43.33 |

Read it this way:

- **Mem0 moves the most.** Its LongMemEval score is 94.4 on its own page and 56.00 in OmniMemEval, a gap of 38 points for the same product.
- **Hindsight moves less, but it moves.** On LongMemEval it is 94.6 on its site and 72.20 in OmniMemEval, and in that run it is behind Zep/Graphiti (79.80) and Letta (77.67). In the same run it is behind Cognee on LoCoMo (83.48, against 81.99). Its BEAM 10M score of 59.75 is third of the 13 backends that report one, behind Maasv (65.09) and LCM-X (63.32). Among the 19 backends, the 10 that beat it on LongMemEval include MemOS (89.20), Maasv (91.20) and LCM-X (87.00).
- **Who ran what.** OmniMemEval's own page says its adapters may not be each product's best setup, and it does not say who ran the Hindsight row. Mem0's comparison page names no judge or answer model.

Compare only rows from one harness. The table mixes harnesses on purpose, to show how far one system's score can move.

## How to run a memory benchmark yourself

The fastest way to test your own system is LongMemEval, because the data and judge script are public. Its README, re-read 11 December 2026, still gives the same download file (`longmemeval_s_cleaned.json` from Hugging Face) and the same `evaluate_qa.py gpt-4o` and `print_qa_metrics.py` commands used in the steps below.

1. **Clone the repo:** `git clone https://github.com/xiaowu0162/LongMemEval`.
2. **Download the data** from Hugging Face into `data/`, for example `longmemeval_oracle.json` and `longmemeval_s_cleaned.json` from `xiaowu0162/longmemeval-cleaned`.
3. **Ingest each question's `haystack_sessions`** into your memory system, in date order (`haystack_dates`).
4. **Ask the `question`** with `question_date` as the current date, and save the answer.
5. **Write a JSONL file** with one `{"question_id", "hypothesis"}` object per line.
6. **Score it** from `src/evaluation`: `python3 evaluate_qa.py gpt-4o your_hypothesis_file ../../data/longmemeval_oracle.json` (needs `OPENAI_API_KEY`).
7. **Print per-type results:** `python3 print_qa_metrics.py gpt-4o your_hypothesis_file.log ../../data/longmemeval_oracle.json`.

Here's a full-context baseline for steps 3 to 5. It pastes the whole history into the prompt, which is the number any memory system should beat on cost or accuracy:

```python
import json
from openai import OpenAI

client = OpenAI()
data = json.load(open("data/longmemeval_oracle.json"))

def render_history(item):
    parts = []
    for date, session in zip(item["haystack_dates"], item["haystack_sessions"]):
        turns = "\n".join(f'{t["role"]}: {t["content"]}' for t in session)
        parts.append(f"### Session on {date}\n{turns}")
    return "\n\n".join(parts)

with open("hypotheses.jsonl", "w") as out:
    for item in data:
        prompt = (
            f"{render_history(item)}\n\n"
            f"Current date: {item['question_date']}\n"
            f"Question: {item['question']}\n"
            "Answer from the chat history. If it has no answer, say so."
        )
        resp = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[{"role": "user", "content": prompt}],
        )
        out.write(json.dumps({
            "question_id": item["question_id"],
            "hypothesis": resp.choices[0].message.content,
        }) + "\n")
```

To test a memory system, replace `render_history` with your system's ingest and search calls, and log how many tokens of context it returns per question. Run the same answer model and judge for every system you compare. For a list of systems to try, see [open source agent memory on GitHub](/articles/open-source-memory-systems-compared/).


## FAQ

### What is the best benchmark for LLM memory?

LongMemEval (ICLR 2025) and LoCoMo (ACL 2024) are the most reported. LongMemEval has 500 questions over five memory abilities (arXiv abstract re-read 4 December 2026); LoCoMo tests very long multi-session chats. For harder tests, MemoryAgentBench adds test-time learning and selective forgetting, and BEAM scales conversations up to 10M tokens.

### How is LongMemEval scored?

Each answer is judged correct or incorrect by GPT-4o using the evaluate_qa.py script in the LongMemEval repo. The paper's meta-evaluation (arXiv 2410.10813, checked 10 December 2026) reports that the GPT-4o judge has more than 97% agreement with human experts. The README does not state that figure. Retrieval can also be scored with Recall@k and NDCG@k against labeled evidence sessions.

### What is intrinsic vs extrinsic memory evaluation?

Extrinsic evaluation asks the agent a question and scores the answer, which is what LoCoMo, LongMemEval and BEAM do. Intrinsic evaluation inspects the memory store itself: are the right facts in there, were they updated when they changed. The FEB-30 paper (October 2026) found the two scores diverge by an average of 16 percentage points on the same system, so a good QA score can hide a broken store.

### What are the newest agent memory benchmarks?

In late October 2026, three arXiv papers added domain tests: SciValidityBench (whether a remembered scientific result is valid to act on), BehaviorMemBench (memory built from 3+ years of real e-commerce logs, scoring remembering and inferring apart) and a social re-entry test (finding, returning to and rebuilding an old conversation). Earlier in October, FEB-30 scored the memory store itself and Bemula tested deletion. Earlier in 2026, EvolMem (January), AMA-Bench (February) and Memora (April) added multi-session, agent-trajectory and forgetting tests, and MERIT (arXiv 2609.05441) prices each memory operation in tokens and dollars (abstracts read 9 December 2026).

### Can I trust memory benchmark scores published by vendors?

Treat them as self-reported claims. Each vendor picks its own answer model, judge model, prompts and retrieval budget, so scores from different vendors aren't directly comparable. Some name their models and some don't: Hindsight's benchmark page names Gemini 2.5 Flash-Lite as judge, while Mem0's comparison page names none (both read 9 December 2026). Rerun the benchmark yourself with fixed settings before choosing a system.

### Are the LoCoMo scores reliable?

Treat them with care. A public audit (github.com/dial481/locomo-audit, read 8 December 2026) found 99 of 1,540 non-adversarial LoCoMo questions (6.4%) with answer-key errors that change the score: 33 hallucinated facts, 26 wrong dates, 24 wrong speakers, and 16 debatable or incomplete answers. Its README reports that the LLM judge accepted 62.81% of intentionally wrong answers that were vague but on-topic. A search summary says the author works on a competing memory product; we did not confirm that. Read its AUDIT_REPORT.md before quoting it, and rerun on a fixed set of questions.

### How do I run an ablation on my agent memory?

Change one part at a time, keep the questions, the answer model and the judge fixed, and score retrieval and the final answer as separate numbers. LongMemEval's paper did this: adding extracted user facts to the search index raised recall@k by 9.4% and final accuracy by 5.4% on average across models, and time-aware query expansion raised temporal-reasoning recall by 6.8% to 11.3% when a strong LLM wrote the expansion (paper, read 7 December 2026). Its metrics are Recall@k and NDCG@k, not precision, so if you want precision, count how many returned items are labeled evidence yourself. Run each variant at a stated token budget, since more context per retrieval raises scores and cost.

### How do I test my own agent memory with a minimal setup?

Use LongMemEval, since its data and judge script are public. Clone the repo, load the Hugging Face data, ingest each question's sessions in date order into your memory system, ask each question with the current date, and save one JSON line per answer. Then score it with the evaluation script, which needs an OpenAI API key. Score retrieval, the decision made from it and the final answer as separate numbers, so you can see where a failure starts. The step-by-step list is in the section below.

### How do I measure retrieval hit rate in my own memory test without cherry-picking?

Hit rate is the share of test questions whose evidence appears in the top k results a memory returns. Build a small test of your own: write seed facts into several sessions, ask each question after a delay, and note for each question which session holds the evidence. Write the question list and the evidence before you run any system, keep every question including the ones a system fails, and run every system on the same list with the same k, the same answer model and the same LLM judge. The minimal setup: one or a few simulated users, seed facts written into sessions, questions asked after a delay, and an LLM judge that scores each answer. Publish the list with the score so others can rerun it.

### What is a 4-tuple benchmark task for LLM memory?

We found no paper or project that defines a 4-tuple format for memory tests (search, 7 December 2026). Two papers come closest. Minerva (arXiv 2502.03358) is a programmable benchmark of atomic memory tasks: searching, recalling, editing, matching and comparing information in context. MemFail (arXiv 2605.26667) tests three operations, summarization, storage and retrieval, with five adversarial datasets across four tasks. If you want a 4-tuple for your own test, pick the four fields yourself, for example question, expected answer, evidence session and operation tested, and publish the list with your scores.

### What does one LongMemEval test item contain?

Each item has a question_id, question_type, question, answer and question_date, plus the chat history as haystack_sessions with haystack_dates. answer_session_ids lists the evidence sessions, and turns marked has_answer: true are the evidence turns. That labelling lets you score retrieval separately from the judged answer (LongMemEval README, read 6 December 2026).

### How do you evaluate memory in an LLM agent?

Test it two ways. First, score the final answers on a public benchmark such as LongMemEval, using the same answer model and judge for every system you compare. Second, score retrieval on its own, and read what the system stored after ingesting a history, so a wrong answer can be traced to a missed memory or a bad retrieval. The second check is the store-level idea from the FEB-30 paper (October 2026).

### Is there a LongMemEval leaderboard?

No official one. The LongMemEval README (read 9 December 2026) lists the data, the evaluation scripts and the retrieval scripts, with no ranking. Scores you see on leaderboards come from vendors or third parties, each with its own answer model, judge and token budget. The [agent memory leaderboard](/articles/agent-memory-leaderboard/) lists who ran each one.

