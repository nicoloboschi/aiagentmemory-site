# Hermes Built-in Memory vs Hindsight (November 2026): When Built-in Is Enough

> Hermes built-in memory (MEMORY.md and USER.md, 2,200 and 1,375 characters) vs adding Hindsight as a Hermes plugin. Hermes docs and Hindsight docs read 2026-11-29, DolphinBench numbers from its paper, when the built-in files are enough.

Source: https://aiagentmemory.org/articles/hermes-memory-vs-hindsight/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer:** Keep the built-in files for a few standing facts about you and your setup. Add Hindsight when you need the agent to find things from many past sessions, not only what fits in 2,200 characters. On the one head-to-head number we have, the gain is small (about 4 points) and it costs more and runs slower.

This page compares the two options for [Hermes Agent](/articles/hermes-agent/). The built-in side is described in the [Hermes memory guide](/articles/hermes-agent-memory/). Sources: the [Hermes memory docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory) and the [Hindsight Hermes integration page](https://hindsight.vectorize.io/sdks/integrations/hermes), both read 2026-11-29. The benchmark numbers come from the [DolphinBench paper](https://arxiv.org/abs/2609.24971) (Table 2).

## What each option does

| | Hermes built-in memory | Hindsight (Hermes plugin) |
|---|---|---|
| **Where facts live** | `MEMORY.md` (2,200 characters) and `USER.md` (1,375 characters), in `~/.hermes/memories/` | An external memory bank: Hindsight Cloud, or a server or local daemon you run |
| **How it is loaded** | Both files go into the system prompt at session start, as a frozen snapshot | Automatic recall before turns (`hybrid` mode, the default), plus tools the agent can call |
| **How the agent finds old facts** | `session_search` over past chats (full-text search). No search over the two files: they are always loaded | Semantic, keyword, graph and time search over the bank, merged and trimmed to a token budget |
| **Tools added** | `memory` tool with add, replace and remove | `hindsight_retain`, `hindsight_recall`, `hindsight_reflect` |
| **Setup** | None | `hermes plugins install hindsight`, then `hermes memory setup` |
| **Extra service needed** | No | Yes: cloud account, a server you run, or a local daemon that needs an LLM key |
| **Cost** | Free, no extra calls | Cloud is usage-based; self-hosting is free. Each retain and recall calls a model |

The built-in files are always in context. That is their strength and their limit: when `MEMORY.md` is full, a new add fails until the agent rewrites entries to make room. The Hermes docs say memory does not auto-compact, so the agent has to consolidate entries itself. Hindsight keeps the history in its own bank, outside the prompt.

Hermes runs external providers alongside the built-in files. Adding Hindsight does not turn `MEMORY.md` off.

## What the benchmark shows

DolphinBench is a set of 600 tasks that need memory of earlier work. It was designed and run by Mem0's team, so it is not an independent test, and Mem0 leads it. The rows below are the Hermes harness with GPT-5.6-Luna. Costs are total run cost in dollars; latency is the median task time.

| Memory | Accuracy (%) | Total cost ($) | Median latency (s) |
|---|---|---|---|
| Built-in memory (Hermes) | 65.67 | 61.48 | 44.35 |
| **Hindsight** | **69.50** | **84.65** | **55.31** |
| Honcho | 68.50 | 142.85 | 44.66 |
| Mem0 | 70.67 | 96.21 | 37.69 |
| Supermemory | 59.17 | 345.64 | 52.68 |

Source: DolphinBench, Table 2 (arXiv 2609.24971), read 2026-11-29. Hindsight was not run in the Claude Code harness.

What this says:

- **Accuracy:** Hindsight is about 3.8 points above built-in memory, and 1.2 points below Mem0. Among the external options it is second on accuracy and the cheapest external system in this table.
- **Cost and speed:** Hindsight costs about $23 more than built-in memory on this task set and has the slowest median latency of the external options in this table. Built-in memory had the lowest cost and the second-lowest latency.
- **Another harness:** With Hermes and MiniMax M3, built-in memory scored 26.50% and Hindsight 41.00% (Mem0 47.83%). That is a bigger gap, but the same test set, the same caveats and a different model.

## When built-in is enough

Use the built-in files alone when:

- Your facts fit in about 2,200 characters for the agent and 1,375 for you: your name, your stack, your house rules.
- You use one profile and one machine, and you do not need the agent to find a decision from months ago.
- You do not want another service or another model call on every turn.

The Hermes docs make the same point: put long-lived reference material in a skill, which loads only when it is relevant, so it does not compete for the 2,200 characters.

## When Hindsight is worth adding

Add Hindsight when:

- The agent keeps losing decisions from older sessions, and `session_search` (keyword search over raw chats) does not find them.
- You run several profiles or projects and want memory to follow the work. Hindsight's plugin can derive a bank from the profile, the platform or the git repository, and read from more than one bank.
- You want a Hindsight server you control. The [Hindsight README](https://github.com/vectorize-io/hindsight) says the full server is MIT-licensed.

## Limits to know before you install

- **Memory is not free.** On this benchmark, Hindsight cost about 38% more than built-in memory. Each retain uses a model, and recall adds model calls too.
- **Recall is set to observations by default.** The Hindsight Hermes page says `recall_types` defaults to `observation` only, so raw facts are not recalled unless you add `world,experience`.
- **Recall budget.** `recall_max_tokens` defaults to 4,096. Lower it if recall fills the prompt.
- **Local daemon.** `local_embedded` stops after 5 minutes idle and needs an LLM key. If the daemon is down, automatic writes can be lost: the Hermes plugin keeps the retry backlog in memory only, and a crash while the server is down loses it (Hindsight release notes for v1.2.0, PR #6013).
- **Cloud data.** In cloud mode your memories live on Hindsight's service. Self-hosting keeps them on your machine.
- **Not independent.** The only head-to-head number here comes from Mem0's benchmark. Hindsight's own published numbers are run by Vectorize, not by an independent party.

## Setup

```bash
hermes plugins install hindsight
hermes memory setup    # select "hindsight"
hermes memory status   # check it is active
```

Cloud mode asks for an API key from ui.hindsight.vectorize.io. For a server you run, pick `local_external` and give its URL.

## Verdict

- **Built-in only:** a short list of standing facts, one machine, no extra cost.
- **Built-in plus Hindsight:** long history, several projects or profiles, and you accept a small accuracy gain for more cost and latency on this benchmark.
- **Something else:** if you want the most accuracy on this benchmark, DolphinBench ranks Mem0 first. Compare on your own tasks before you choose.

## Related

- Past sessions are Hermes's closest thing to episodic memory. For what that memory type is and how other systems keep events, see [episodic memory in AI agents](/articles/episodic-memory-in-ai-agents/).


- [Hermes Agent memory](/articles/hermes-agent-memory/): the built-in layers in detail, and the external providers list.
- [Hermes Agent plugins](/articles/hermes-agent-plugins/): how plugins are installed and updated.
- [hermes memory providers](/articles/hermes-memory-provider-statistics/): stars, downloads and what the Hermes docs say each provider is for, with Mem0 and Honcho on the same DolphinBench run.
- Plugin 2.0.0 (26 November 2026) changed the Hindsight defaults: cron runs no longer auto-recall, kanban workers no longer write, and cloud mode needs an API key. Details in [Hermes Agent memory](/articles/hermes-agent-memory/) (Vectorize blog, [Hermes plugin 2.0.0](https://hindsight.vectorize.io/blog/2026/11/26/hermes-plugin-2-0-0)).
- [Hermes Agent guide](/articles/hermes-agent/): install and setup.
- [Agent memory leaderboard](/articles/agent-memory-leaderboard/): the DolphinBench rows with every system.
- [OpenClaw vs Hermes Agent memory](/articles/openclaw-vs-hermes-agent-memory/): the same question for OpenClaw.


## FAQ

### Is Hermes built-in memory enough?

For a small set of facts, yes. MEMORY.md (2,200 characters) and USER.md (1,375 characters) are loaded into every session, and the docs say they are for essentials. Add an external provider when you need more history than fits in those two files, or recall by meaning across many sessions. External providers run alongside the built-in files; they do not replace them.

### What does Hindsight add to Hermes?

Hindsight stores facts outside the two small files and recalls them with search (semantic, keyword, graph and time), then trims the result to a token budget. The Hermes plugin adds three tools: hindsight_retain, hindsight_recall and hindsight_reflect. Its recall returns up to 4,096 tokens by default.

### How much better is Hindsight than Hermes built-in memory?

On DolphinBench, a benchmark run by Mem0's team, with Hermes and GPT-5.6-Luna, Hindsight scored 69.50% and built-in memory 65.67%. Total cost was $84.65 vs $61.48, and median task time was 55.31 s vs 44.35 s. The gap is about 4 points, and Hindsight costs more and is slower. Hindsight's team disputes the 69.50% figure, because Mem0's setup let no recalled memory reach the agent; its own run with Claude Haiku 5.5 scored 71.3% (a different model, vendor-run).

### How do I install Hindsight in Hermes?

Run hermes plugins install hindsight, then hermes memory setup and select hindsight. Cloud mode needs an API key from ui.hindsight.vectorize.io. local_embedded starts a local daemon with built-in PostgreSQL and needs an LLM key. local_external points at a Hindsight server you run.

