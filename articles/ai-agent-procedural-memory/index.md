# Procedural Memory in AI Agents: Prompts, Skills, Workflows

> Procedural memory in AI agents and LLMs: weights, code, prompts and skill files, how Voyager, AWM, Memp and Claude's memory folder learn rules, and LangMem prompt optimization.

Source: https://aiagentmemory.org/articles/ai-agent-procedural-memory/ · Updated 2026-12-12 · aiagentmemory.org


As of 12 December 2026, **procedural memory in AI agents** is the agent's knowledge of how to do things: the rules and skills that shape how it acts. For LLM agents it lives in three places: the model's weights, the agent's code and its prompts. Most current work on learning procedures edits the text parts, because rewriting text is cheaper and safer than retraining the model.

It's the memory type agents use on every single step, and the one developers change most carefully. This page covers what counts as procedural memory, how research agents learn new procedures, and how to optimize prompts from feedback. For the full set of memory types, see [AI agent memory explained](/articles/ai-agent-memory-explained/).

For the build steps, see [ai agent long-term memory](/articles/ai-agent-long-term-memory/), with tested Python.

## What is procedural memory in AI agents?

**Procedural memory in an AI agent is stored knowledge of how to perform tasks: implicit skill in the LLM's weights, plus explicit instructions in the agent's code, system prompt, tool definitions and skill files. Unlike episodic or semantic memory, it shapes how the agent acts rather than what it knows.**

The term comes from psychology, where [procedural memory](https://en.wikipedia.org/wiki/Procedural_memory) covers skills like riding a bike. LangGraph's [memory guide](https://docs.langchain.com/oss/python/langgraph/memory) applies it directly: for AI agents, procedural memory is "a combination of model weights, agent code, and agent's prompt that collectively determine the agent's functionality."

## Implicit vs explicit procedural memory

The CoALA framework ([Sumers et al., 2023](https://arxiv.org/abs/2309.02427)) splits procedural memory into two forms.

| Form | Where it lives | Example | How it changes | Cost and risk of change |
|---|---|---|---|---|
| **Implicit** | LLM weights | Knowing how to write Python, follow a chat format | Fine-tuning, RLHF, distillation | High cost; hard to inspect or undo |
| **Explicit: code** | Agent source code | Tool functions, retrieval logic, the agent loop | A developer edits it, or the agent writes new code skills | Testable, but bugs break every run |
| **Explicit: prompts** | System prompt, instruction files | "Always run tests before opening a PR" | Edits by a developer, or prompt optimization from feedback | Cheap; easy to version and roll back |
| **Explicit: skills** | Skill files loaded on demand | A `SKILL.md` describing how to file an expense report | Added by people or saved by the agent | Cheap; loaded only when relevant |

CoALA makes two points that still hold (both quotes match the paper's HTML text, checked 8 and 11 December 2026). First, procedural memory can't start empty: "procedural memory must be initialized by the designer." Second, writing to it is "significantly riskier than writing to episodic or semantic memory, as it can easily introduce bugs or allow an agent to subvert its designers' intentions."

LangGraph's docs add a practical note: agents rarely change their weights or code, but "it is more common for agents to modify their own prompts."

## How skill files load

The open Agent Skills format, a folder with a `SKILL.md` file, sets out three stages (per the [Agent Skills specification](https://agentskills.io/specification), read 12 December 2026: the ~100-token, under-5,000-token and under-500-line limits all still stand):

- **Metadata, about 100 tokens:** the `name` and `description` fields load at startup for every skill. This is how the agent knows which skill exists.
- **Instructions, under 5,000 tokens recommended:** the full `SKILL.md` body loads only when the skill is activated.
- **Resources, as needed:** files in `scripts/`, `references/` or `assets/` load only when a task needs them. The spec advises keeping the main `SKILL.md` under 500 lines and moving detail into separate files.

So a long procedure costs little until the task needs it. The trade-off: a skill the agent never activates is never used, so the `description` decides whether a stored procedure helps at all.

## How research agents learn procedures

Three lines of work show agents building procedural memory from experience, without touching model weights. All numbers below are the authors' own reported results.

### Voyager: a library of code skills

[Voyager](https://arxiv.org/abs/2305.16291) (Wang et al., 2023) plays Minecraft with GPT-4 and keeps "an ever-growing skill library of executable code." When a generated program succeeds, it's saved as a named skill (CoALA's examples: `combatZombie`, `craftStoneSword`) and retrieved later by embedding similarity. Complex skills call simpler ones. The abstract reports 3.3x more unique items and tech-tree milestones up to 15.3x faster than prior methods (checked 6 December 2026), and the library carried over to a new world.

### Agent Workflow Memory: reusable routines

[Agent Workflow Memory](https://arxiv.org/abs/2409.07429) (AWM, Wang et al., 2024) induces "commonly reused routines, i.e., workflows" from past web-navigation runs and gives the relevant ones to the agent on new tasks. It reports relative success-rate gains of 24.6% on Mind2Web and 51.1% on WebArena (abstract, checked 6 and 8 December 2026), with fewer steps per solved task. It works offline (from training examples) or online (from test queries as they come). Our [agent workflow memory](/articles/agent-workflow-memory/) page has the full WebArena and Mind2Web tables, the limits and a build sketch.

### Memp: build, retrieve and update procedures

[Memp](https://arxiv.org/abs/2508.06433) (Fang et al., 2025) distills past trajectories into two forms: step-by-step instructions and higher-level, script-like abstractions. It studies build, retrieval and update strategies separately, including a regimen that "updates, corrects, and deprecates" entries. On TravelPlanner and ALFWorld, success rates rose as the repository improved. In the paper's build-policy table (Table 1, re-read 11 December 2026), GPT-4o's ALFWorld test score went from 42.14 with no memory to 77.86 with its proceduralization granularity, and to 74.29 with raw trajectories only (Fang et al., [arXiv 2508.06433](https://arxiv.org/abs/2508.06433), Table 1). These are the authors' own runs on one benchmark, on the paper's scale. Procedural memory built with a stronger model also helped when moved to a weaker one.

A related approach, ReasoningBank (Ouyang et al., Google, [arXiv 2509.25140](https://arxiv.org/abs/2509.25140), ICLR 2026), distills reasoning strategies from an agent's self-judged successful and failed runs, which sits between episodic and procedural memory. Its headline numbers come from the WebArena-Shopping subset with Gemini-2.5-flash; the paper also has a Gemini-2.5-pro table (paper text re-read 6 December 2026). Success was 46.5% with success-only traces and 49.7% once failures were included (its Section 5). Its MaTTS method, which spends extra compute per task, lifted success from 49.7 at k = 1 to 55.1 at k = 5 with parallel scaling (its Section 4.3; 55.1 is the best of five runs, while its Section 4.4 gives a single-run Pass@1 of 53.0 at k = 5). These are the authors' own results, not independent ones.

### Anthropic's learning loop: validated rules in a memory folder

Anthropic's research post [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (November 6, 2026; re-read 10 December 2026) shows the same loop emerging in Claude without a library. On a Continual Learning Bench 1.0 task, Claude answered database questions one per fresh session, was told the correct answer after each, and could write to a memory directory that persisted between sessions.

The post describes what each model wrote in prose, not in a table. Our summary of that prose, checked 10 December 2026 (the post has no per-model table, and some details are only in the full text):

| Model | What the post says it wrote in the memory directory |
|---|---|
| Claude Sonnet 4.6 | A scattering of files, each listing several untested guesses |
| Claude Opus 4.7 | One consolidated reference document |
| Claude Sonnet 5 | Each answer marked as confirmed after the grader had checked it |
| Claude Opus 5 | Most entries included a rule |
| Claude Opus 5.5 and Sonnet 5.5 | Both "closed the loop," with scores about the same as Opus 5 |

The same post checks the other side too. In a Pokémon game run, Claude Sonnet 3.7 wrote 413 memory files across 225 folders. Claude Fable 5 kept a much smaller folder, nine files in two folders plus one top-level file called `global.md`, and progressed much further in the game (post re-read 10 December 2026, and again 12 December 2026: the nine files in two folders and the global.md file match). Writing less, but the right things, is the lesson.

Two findings matter for anyone designing writable procedural memory. First, Anthropic found it works best to tell Claude what memory is for, not how to use it: a fixed rule to "record only failures" cost Opus 5 and Opus 4.7 much of the gain memory gave them. Second, steering helped weaker models most: prompting Sonnet 4.6 to read its memory files before answering and to test its theories nearly doubled its score, while Sonnet 5 read its memory unprompted 9 times out of 10 (post text checked again 12 December 2026, with the "record only failures" result). Anthropic's offline "dreaming" pass, which checks such rules against the original transcripts and rewrites the wrong ones, is covered in [Claude dreaming and Managed Agents memory](/articles/claude-dreaming-agent-memory/).

## Four 2026 papers on learned procedures, side by side

Checked 10 and 11 December 2026 against each arXiv abstract. Every number is the authors' own, from their own runs.

| Paper (arXiv, date) | What it learns | Headline result (authors') | Caveat the authors give |
|---|---|---|---|
| [AFTER](https://arxiv.org/abs/2606.23127) (2606.23127, 22 June 2026) | Skills from 382 enterprise tasks across 6 roles and 22 skills | One refinement round adds 3.7 to 6.7 points; skills built from multi-model traces reach 73.1% cross-model test accuracy | Some skills generalize across tasks and models; others stay tied to one role's workflow |
| [Skill-Pro](https://arxiv.org/abs/2602.01869) (2602.01869, 2 February 2026) | Reusable skills from the agent's own interaction experience, with activation, execution and termination conditions | The full abstract, read 10 December, gives no number. It claims "superior reuse rates" and "extreme memory compression" across in-domain, cross-task and cross-agent tests | Learns without updating model weights (per the abstract); the full paper was not read |
| [ARISE](https://arxiv.org/abs/2611.23588) (2611.23588, 17 November 2026) | Rules consolidated from corrections to failed tasks; a rule is kept only if held-out accuracy rises | +10.9 points over baseline on SOP-Bench with Claude Opus 4.6 as teacher; +10.0 when the deployed model judges its own failures | Weights, tools and workflow logic stay unchanged; 14 domains, 5 models |
| [MOV-Evol](https://arxiv.org/abs/2612.01258) (2612.01258, 1 December 2026) | Procedures written from the agent's own runs and consulted on later tasks | On 134 unseen ALFWorld games: 130 solved with GLM-5.3, 123 with Qwen3.8, and 101 with Qwen3.8 and no memory | Only the comparison with no memory clears the significance threshold after correction |

The pattern across the four: procedures are text the agent writes and then checks against held-out tasks or later uses. All four are research papers, not shipped products, and their abstracts do not mention Hindsight.

Three more, from the same search. **ContraMem** (arXiv 2608.22533, Zheyuan Deng, 23 August 2026, revised 30 September) builds a procedure bank from trajectories of several models at once. Its abstract reports success on GAIA2/ARE rising from 26.2% to 55.3%, with GPT-5.5 going from 27.5% to 61.0%, against no memory and a single-model self-memory variant; it does not compare with plain RAG (abstract read 11 December 2026). **MACLA** (arXiv 2512.18950, December 2025, "Learning Hierarchical Procedural Memory for LLM Agents through Bayesian Selection and Contrastive Refinement") keeps the LLM frozen and stores all learned procedures outside it. Its authors report 78.1% average performance across ALFWorld, WebShop, TravelPlanner and InterCodeSQL, 90.3% on unseen ALFWorld tasks, and a memory built in 56 seconds from 2,851 trajectories (187 procedures), which they call 2,800 times faster than a parameter-training baseline (authors' numbers; abstract read 12 December 2026). A retrieval benchmark (arXiv 2511.21730, "A Benchmark for Procedural Memory Retrieval in Language Agents", November 2025) isolates whether an agent can find the right stored procedure: on ALFWorld, its abstract says embedding-based methods "degrade considerably" on novel contexts (abstract read 11 December 2026).

## Does a learned procedure beat no memory? Two late-2026 tests

MOV-Evol ([arXiv 2612.01258](https://arxiv.org/abs/2612.01258), single author, submitted 1 Dec 2026) stores procedures the agent writes from its own runs, then checks how often each one helps or hurts later. On 134 unseen ALFWorld household games, its authors report 130 solved with GLM-5.3 and 123 with Qwen3.8. With Qwen3.8 and no memory, the same model solved 101. The authors say half of that 22-game gap comes from two-object tasks. Their own comparison, Memento-Skills, solved 122 with the same actor. They also say that only the comparison with no memory passes their significance threshold after correction, and that their memory-removal and fixed-role ablations are inconclusive. So the honest reading: a learned procedure helped in this test, and the parts that made it work are not yet pinned down.

ARISE ([arXiv 2611.23588](https://arxiv.org/abs/2611.23588), Zhang et al., 17 November 2026) runs the same loop on enterprise workflows. It keeps each correction, attributed to a failure by the deployed model or a teacher model, as a retrievable micro memory, consolidates them into macro rules, and accepts a rule update only if held-out accuracy rises. Across 14 domains from SOP-Bench and tau2-bench with 5 models, the authors report 10.9 points over baseline on SOP-Bench with the Claude Opus 4.6 teacher, and 10.0 points on SOP-Bench when the deployed model judges its own failures. Those are their figures, and model weights, tools and workflow logic stay unchanged.

## How shipped tools store procedures

Each row comes from the vendor's own docs, opened 5 to 7 December 2026 (Hindsight's row from its README). The Hermes Agent and OpenClaw rows were read on 12 December 2026. Hermes's docs URL redirects to hermesagent.com, and we read the page there.

| System | Where the procedure lives | Who writes it | When it reaches the model |
|---|---|---|---|
| [Claude Code skills](https://code.claude.com/docs/en/skills) (re-read 9 December 2026) | `~/.claude/skills/<name>/SKILL.md` (personal) or `.claude/skills/<name>/SKILL.md` (project) | People. Claude can record a `/verify` recipe and edit it after a run it steered wrong | Name and description always, with the description and `when_to_use` cut at 1,536 characters (changeable with the `skillListingMaxDescChars` setting, docs read 9 Dec 2026); the full file when Claude invokes the skill (chosen by its description), or when the user types `/<name>` |
| [Codex skills](https://learn.chatgpt.com/docs/build-skills) (re-read 9 December 2026) | `.agents/skills` folders from the working directory up to the repo root; `$HOME/.agents/skills`; `/etc/codex/skills` | People | Name, description and file path in a list capped at 2% of the context window (8,000 characters when the window size is unknown); the full file when Codex uses the skill |
| [Hermes Agent skills](https://hermesagent.com/docs/user-guide/features/skills) (read 12 December 2026) | `~/.hermes/skills/`, one `SKILL.md` per skill; bundled and hub-installed skills go there too | The agent, through its `skill_manage` tool (create, update, delete), and people. With `skills.write_approval` on, agent changes wait for review; the setting is off by default | A list of each skill's name, description and category (`skills_list`, about 3k tokens) is part of the system prompt, fixed for the session; the full skill loads when the agent needs it |
| [OpenClaw skills](https://docs.openclaw.ai/tools/skills) (read 12 December 2026) | `SKILL.md` folders in the workspace (`skills/`, then `.agents/skills/`), then `~/.agents/skills`, the state directory, and bundled or plugin skills | You, with `openclaw skills install`, or the agent through Skill Workshop, which saves to the state directory and applies each change at once | Eligible skills are compiled into a compact XML block in the system prompt, snapshotted when a session starts |
| [Hindsight mental models](https://github.com/hindsightai/hindsight) | Stored in the memory bank | Hindsight, in the background, from retained memories | Read as a database lookup, with no retrieval or LLM call at read time. The Hermes plugin 2.0.0 (26 November 2026) puts a mental model or page in the system prompt, and the Coding Agents `sessionContext` setting pins them at session start (Hindsight release notes, read 12 December 2026) |
| [Azure AI Foundry memory stores](/articles/azure-ai-foundry-long-term-memory/) (preview; the API needs the `MemoryStores=V1Preview` flag) | A memory item with kind `procedural`: "a procedure extracted from conversations", per the API reference | The create-item call takes `content` and `kind`; the reference does not say when a procedure is extracted | Not stated in the create-item reference (Azure API reference read 6 December 2026) |
| [LangGraph memory docs](https://docs.langchain.com/oss/python/langgraph/memory) (read 9 December 2026; the "modify their own prompts" line still matches) | The agent's system prompt, kept in the store | The agent, or the developer; the docs say it is "more common for agents to modify their own prompts" | Read as the current prompt on each run |
| [Letta memory](https://docs.letta.com/agent-sdk/memory) (read 7 December 2026) | Markdown files in a git-backed memory repository that the agent owns; files at the memory root (older agents use `system/`) | The agent, which can "rewrite [its] own system prompts" per Letta's [docs index](https://docs.letta.com/llms.txt) | Root files are in the system prompt every turn (MemFS docs, read 11 December 2026); other files are read on demand |
| [Claude Code memory](https://code.claude.com/docs/en/memory) (read 6 December 2026) | CLAUDE.md files you write, plus auto memory, where Claude saves what it learns | You write CLAUDE.md; Claude writes auto memory | CLAUDE.md is read "at the start of every session" |

The first two are files people version and review, the same guardrails as code. The Hindsight row is written by the memory system, so it needs the review step in the guardrails below.

Mem0 is not in the table because its docs describe no procedure store. Its docs index (docs.mem0.ai/llms.txt, read 9 December 2026) has no procedural-memory page; the nearest are Custom Instructions and Memory Operations: Add.

## Where Hindsight fits for procedures, and where it doesn't

- **Win: MIT, free to self-host.** The full server is MIT-licensed. Mental models and consolidation, the parts that write procedures, are in the open-source version, so you can run them on your own machine.
- **Win: standing answers are cheap to read.** A mental model is kept up to date in the background, and reading it is a database read with no retrieval or LLM call. On Hindsight Cloud, a mental-model read is billed at $0.25 per 1M tokens; self-hosting is free under MIT. A skill file has to be found and loaded first.
- **Win: standing answers can load at session start.** Hindsight's Coding Agents setting `sessionContext` pins chosen pages and mental models into the agent's context when a session starts (Coding Agents 0.9.0, 30 November 2026). The model then reads the rule without having to search for it.
- **Win: one package covers many coding agents.** Hindsight's Coding Agents package works with 22 CLI agents, including Claude Code, Codex and Cursor, so the same memory can reach more than one tool.
- **Limit: writes cost more.** Retain and consolidation both call an LLM. Consolidation runs in the background after each retain, and also after a delete or update (observations and retain docs, checked 8 December 2026). No delay is documented, so you can't schedule when a procedure changes.
- **Limit: review what the system wrote.** People don't edit mental models by hand the way they edit a SKILL.md. Check them before they steer the agent, and delete any that are wrong.
- **Limit: no procedural type.** Hindsight's README names four memory types (world facts, experiences, observations and mental models) and no procedural or skill type; the closest are mental models and pages. Checked 11 December 2026. If you need a skill file the agent reads on demand, write it yourself, as above.

## Procedural memory in production agents

Most shipped agents store procedural memory as plain text files that people and agents can both edit.

- **System prompts and instruction files.** `AGENTS.md`, `CLAUDE.md` and similar files hold project rules that load every session. Deep Agents loads "persistent instructions and preferences" from `AGENTS.md` files at startup. More on this pattern in [AI coding agent memory](/articles/ai-coding-agent-memory/).
- **Agent Skills.** The [Agent Skills](https://agentskills.io/) format, first developed by Anthropic and released as an open standard, packages "procedural knowledge" as folders with a `SKILL.md` file. Agents load skills by **progressive disclosure**: only each skill's name and description at startup, the full instructions when a task matches, and bundled files only when needed. Claude Code, Codex, Gemini CLI, Cursor, GitHub Copilot and Letta are among the listed clients.
- **Self-editing agents.** Letta's [docs index](https://docs.letta.com/llms.txt) describes agents that "learn skills, rewrite their own system prompts, spawn subagents," and its [memory page](https://docs.letta.com/configuration/memory/index.md) describes background "dreaming" subagents that review recent conversations and consolidate lessons into memory (read 7 December 2026).
- **Memory servers with standing answers.** [Hindsight](https://github.com/vectorize-io/hindsight) keeps **mental models**: answers to questions you define (for example "how does this team want PRs reviewed?") that it keeps up to date from new memories in the background. Reading one is a database read, with no retrieval or LLM call. The difference from a skill file is that nobody edits it by hand, so review what it says before you let it steer the agent.

- **Memory banks mounted as folders.** On 1 December 2026, Strands Stash added Hindsight as a plugin source. It mounts a memory bank as a folder: `pages/` holds knowledge pages that Hindsight keeps current, and `memories/` holds observations grouped by topic. Claude Code, Codex or Kiro can read them with `ls`, `cat` and `grep` ([Hindsight blog, 1 December 2026](https://hindsight.ai/oss/blog/2026/12/01/strands-stash)). Hindsight writes these files itself, so the review rule above applies.

Progressive disclosure matters for scale. A system prompt holds every rule on every call. A skill library can hold hundreds of procedures while spending only a line of context on each one until it's needed.

## LLM procedural memory optimization with LangMem

Prompt optimization is the most practical way to update procedural memory today: feed past conversations and feedback to an LLM, and let it propose a better system prompt. LangMem's `create_prompt_optimizer` does this. Adapted from LangMem's [prompt optimization guide](https://langchain-ai.github.io/langmem/guides/optimize_memory_prompt/):

```python
from langmem import create_prompt_optimizer

trajectories = [
    # A conversation with no annotation: the optimizer infers what went wrong
    (
        [
            {"role": "user", "content": "Tell me about Mars"},
            {"role": "assistant", "content": "Mars is the fourth planet..."},
            {"role": "user", "content": "I wanted more about its moons"},
        ],
        None,
    ),
    # A conversation with explicit feedback
    (
        [
            {"role": "user", "content": "What are Mars' moons?"},
            {"role": "assistant", "content": "Mars has two moons: Phobos and Deimos..."},
        ],
        {"score": 0.9, "comment": "Should include more details and recommended follow-up questions"},
    ),
]

optimizer = create_prompt_optimizer(
    "anthropic:claude-sonnet-4-5",
    kind="metaprompt",  # also "gradient" (2-10 LLM calls) or "prompt_memory" (1 call)
    config={"max_reflection_steps": 1, "min_reflection_steps": 0},
)
new_prompt = optimizer.invoke(
    {"trajectories": trajectories, "prompt": "You are a planetary science expert"}
)
print(new_prompt)
```

The three `kind` options trade cost for depth. `prompt_memory` makes a single LLM call. `gradient` splits the work between one call that proposes improvements and one that applies them. `metaprompt` uses reflection steps you can bound with `config`.

LangGraph's docs describe the same loop without a library: store the instructions in the memory store, have one node rewrite them from conversation feedback, and have the main node read the latest version each run.

## Guardrails for writable procedural memory

Because procedural memory runs on every future task, treat updates like code changes:

1. **Version every change.** Keep prompts and skills in git or a store with history, so you can diff and roll back.
2. **Separate proposal from approval.** Let the agent propose prompt or skill edits; have a person or an evaluation gate approve them. Check the default: Hermes Agent's `skills.write_approval` switch is off by default, so agent-written skills apply at once unless you turn it on. OpenClaw's Skill Workshop applies each agent change immediately (both docs, read 12 December 2026).
3. **Evaluate before shipping.** Run the new prompt on a fixed test set and compare it with the old one. ARISE builds this gate into the loop: a learned rule is kept only if held-out accuracy rises (arXiv 2611.23588).
4. **Scope updates.** A rule learned from one user's feedback shouldn't silently change the agent for everyone.
5. **Watch for poisoning.** An attacker who can get text into the agent's learned instructions controls future behavior. Don't let untrusted content write procedural memory directly.
6. **Deprecate stale procedures.** Memp's results suggest removing outdated entries matters as much as adding new ones.

For how procedural memory relates to the other types, and how to decide which ones an agent needs, see [types of memory in AI agents](/articles/ai-agents-memory-types/).


## FAQ

### What is procedural memory in AI agents?

Procedural memory is the agent's knowledge of how to do things. In the CoALA framework it has two parts: implicit knowledge in the LLM's weights and explicit knowledge in the agent's code and prompts. In practice it shows up as the system prompt, tool code, skill files and learned workflows.

### How do LLM agents learn procedural memory?

Mostly by editing text, not weights. Agents rewrite their own instructions from feedback (LangMem's prompt optimizer), save working code as reusable skills (Voyager), or distill past trajectories into reusable workflows (Agent Workflow Memory, Memp). Anthropic's November 2026 tests show Claude doing this on its own: given a memory folder and the correct answer after each task, Opus 5's entries mostly held a rule, and Opus 5.5 and Sonnet 5.5 closed the loop too. Fine-tuning the model is the costly alternative.

### Can an agent learn new procedures from feedback without retraining?

Yes, in the tests published so far, by writing text rules rather than changing weights. ARISE (Zhang et al., arXiv 2611.23588, 17 November 2026) keeps corrections from failed enterprise tasks, consolidates them into rules, and accepts a rule only if held-out accuracy rises. Its authors report 10.9 points over baseline on SOP-Bench with Claude Opus 4.6 as teacher; these are their own numbers, abstract read 6 December 2026. MOV-Evol (arXiv 2612.01258, 1 December 2026, one author) stores procedures the agent writes from its own runs: 130 of 134 unseen ALFWorld games solved with GLM-5.3, against 123 with Qwen3.8, and 101 for Qwen3.8 with no memory. The authors say only the no-memory comparison passes their significance test after correction, so treat it as one early result.

### Who defined procedural memory for AI agents?

The CoALA paper, 'Cognitive Architectures for Language Agents' by Theodore Sumers, Shunyu Yao, Karthik Narasimhan and Thomas Griffiths (arXiv 2309.02427, 2023). It applied the psychology split of memory types to LLM agents and made procedural memory one of the long-term stores. The word itself comes from psychology.

### Do Claude Code and Codex load all their skills at startup?

No. Both use progressive disclosure. Claude Code loads each skill's name and description, and the full SKILL.md only when Claude invokes the skill (it picks skills by their description) or the user types its name. The description and any when_to_use text are cut at 1,536 characters in that list, so put the key use case first; the docs say that cap can be changed with the skillListingMaxDescChars setting (Claude Code skills docs, re-read 11 December 2026: the 1,536-character cap and the skillListingMaxDescChars setting still match). Codex lists each skill's name, description and file path in a list capped at 2% of the context window (8,000 characters when the window size is unknown), and reads the full SKILL.md when it uses the skill (OpenAI Codex skills docs, re-read 11 December 2026: the 2% cap and the 8,000-character fallback still match).

### Where do Claude Code and Codex keep skill files?

Claude Code reads personal skills from ~/.claude/skills/ and project skills from .claude/skills/, each as a folder with a SKILL.md file; if the same name exists in both, the personal one runs. Codex scans .agents/skills in each folder from the working directory up to the repository root, plus $HOME/.agents/skills and /etc/codex/skills for admin skills. Both docs were read 5 December 2026.

### What is progressive disclosure for AI agent skills?

It is how an agent loads a skill in three steps, so a long library costs little. The name and description (about 100 tokens) load at startup for every skill. The full SKILL.md body (under 5,000 tokens recommended) loads only when the task matches. Bundled scripts and reference files load only when needed. The Agent Skills specification sets out these three levels (read 12 December 2026). The catch: a skill the agent never matches is never used, so its description decides whether the procedure helps.

### What do the Wang et al. papers say about procedural memory?

Two papers named after first author Wang are the best-known procedural memory systems for agents. Voyager (Wang et al., 2023, arXiv 2305.16291) keeps a growing library of working code as skills for its Minecraft agent. Agent Workflow Memory (Wang et al., ICML 2025, arXiv 2409.07429) turns past web-navigation runs into reusable workflows and puts them in the prompt. Both store how to act, not facts about the user. Sources: the arXiv links above.

### What is ProceduralMemoryItem?

It is the item type for procedural memory in Microsoft Foundry's memory stores: a memory item with kind 'procedural', described in the API reference as 'a procedure extracted from conversations'. It is in preview and needs the MemoryStores=V1Preview flag. The create call takes content and kind. The reference does not say when a procedure is extracted. Checked 7 December 2026; see the Azure memory store page on this site for the setup.

### Why is writing procedural memory risky?

Procedural memory controls behavior on every future task. CoALA notes that writing to it is significantly riskier than writing to episodic or semantic memory because it can introduce bugs or let an agent subvert its designers' intentions. Version prompt and skill changes and review them before they go live.

### Is there a 2026 paper on procedural memory for language agents?

Yes, a position paper: Leung, Shen and Ye, 'Procedural Memory for Language Agents: A Neurosymbolic Perspective on Explicit Goal Structure' (arXiv 2610.25996, 19 October 2026; authors and abstract checked 10 December 2026). It argues that LLM agents fail long tasks partly because they have no explicit, editable record of how a task is done, and proposes Goal-Oriented Graphs, which encode goals and the steps that must come first. Its abstract reports no benchmark results, so treat it as a design argument, not a measured gain.

### Which 2026 benchmark tests procedural memory in agents?

AFTER (arXiv 2606.23127, 'Managing Procedural Memory in LLM Agents: Control, Adaptation, and Evaluation', 22 June 2026): 382 enterprise tasks across six roles and 22 procedural skills. Its authors report that one refinement round raises aggregate performance by 3.7 to 6.7 points, that skills built from several models' traces reach 73.1% cross-model test accuracy, and that some skills generalize across tasks and models while others stay tied to one role's workflow. These are the authors' numbers. A related method, Skill-Pro (arXiv 2602.01869, 2 February 2026), learns reusable skills from experience without updating model weights. Sources: arXiv abstracts, read 10 December 2026.

### Does Mem0 have procedural memory?

Not as a named memory type in its docs. Mem0's docs index (docs.mem0.ai/llms.txt, read 9 December 2026) has no procedural-memory page; the nearest pages are Custom Instructions and Memory Operations: Add. Mem0 is built to extract facts and preferences about users, so a procedure has to be saved as text you write yourself, or stored with the agent's own rules.

