# AI Coding Agent Memory: CLAUDE.md, AGENTS.md and More

> How AI coding agents remember projects: Claude Code CLAUDE.md and auto memory, Codex AGENTS.md and memories, Cursor rules, Copilot Memory, and external memory tools.

Source: https://aiagentmemory.org/articles/ai-coding-agent-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (checked 11 December 2026):** coding agents remember a project in three ways. Instruction files (CLAUDE.md, AGENTS.md, Cursor rules) load at the start of every session. Some agents also write their own notes (Claude Code auto memory, Codex memories, Copilot Memory). A memory server adds history that several agents and people can share. Start with instruction files, and add a server when the same lessons keep getting lost.

**AI coding agent memory** is how tools like Claude Code, Codex, Cursor and GitHub Copilot carry project knowledge from one session to the next. The main mechanism is a plain **instruction file** (CLAUDE.md, AGENTS.md or Cursor rules) loaded into every session. Some agents add **automatic memory** that saves lessons as they work. For more, teams add an external memory server. For Claude Code specifically, see [Claude Code memory](/articles/claude-code-memory/). For how popular each agent is (GitHub stars, npm and PyPI downloads), see [AI coding agent statistics](/articles/ai-coding-agent-statistics/).

Every session starts with an empty context window, so anything the agent should know about your build, conventions or past mistakes has to be written down somewhere and loaded back. This page compares how the major coding agents do it, from their official docs. Read dates: Claude Code memory docs on 8, 10 and 11 December 2026 (the 200-line and 25 KB limits, the `autoMemoryEnabled` and `CLAUDE_CODE_DISABLE_AUTO_MEMORY` switches and the `claude-md-and-agents-md` option all match; newest Claude Code release 2.1.345, 10 December); Codex on 5, 6 and 9 December (AGENTS.md guide: 32 KiB default cap); GitHub Copilot on 5 to 8 December; Cline and Gemini CLI on 6 and 7 December, and the Gemini CLI README banner on 10 December; Kiro, Devin and OpenCode on 8 December; Grok Build on 11 December. Cursor's memory row and Gemini CLI's auto-memory part still rest on earlier reads. Where a row says disputed or not stated, the docs disagree or stay silent.

Kiro has its own memory too: see [Kiro memory](/articles/kiro-memory/) for its folders, access levels and sync.

## What is AI coding agent memory?

**AI coding agent memory is any information that persists outside the model and gets put back into a coding agent's context in a later session: instruction files you write, notes the agent writes for itself, indexed past sessions, and facts stored in an external memory service. Without it, the agent rediscovers your repo from scratch every time.**

It splits into two kinds, which map to the memory types in [AI agent memory explained](/articles/ai-agent-memory-explained/):

- **Instructions** (procedural memory, see [procedural memory ai](/articles/ai-agent-procedural-memory/)): rules and commands you want followed every time, like "use pnpm" or "run `make lint` before committing."
- **Learnings** (episodic and semantic memory): things discovered while working, like "the API tests need a local Redis," or a fix that worked last week.

Instructions belong in version control. Learnings are often machine-local and generated.

## How each coding agent handles memory

| Agent | Instruction files | Automatic memory | Default | Limits (per docs) |
|---|---|---|---|---|
| **Claude Code** | `CLAUDE.md`, `CLAUDE.local.md`, `.claude/rules/`. Reads `AGENTS.md` only when no `CLAUDE.md` or `CLAUDE.local.md` sits in or above the working folder (default) | Auto memory in `~/.claude/projects/<project>/memory/` | On (local sessions) | First 200 lines or 25 KB of `MEMORY.md` loaded |
| **Codex** | `AGENTS.md`, `AGENTS.override.md`, fallback names | Memories in `~/.codex/memories_v2/` (older setups: `memories/`) | Off | Combined AGENTS.md capped by `project_doc_max_bytes`: 32 KiB by default (AGENTS.md guide, read 9 Dec) |
| **Cursor** | `.cursor/rules/*.mdc`, `AGENTS.md`, user and team rules | Memories: forum staff say removed in 2.1.x, another staff reply says only the UI went (disputed) | n/a | Rule modes control loading |
| **GitHub Copilot** | `AGENTS.md` and repo instructions | Copilot Memory (repo facts and user preferences), GA since 28 Oct 2026, in the Copilot app, CLI, VS Code, cloud agent, code review, autofix, Mobile, Slack and Teams | On for paid individual plans; admin policy for orgs; VS Code default disputed (GitHub docs: off; VS Code docs: on) | Expires 90 days after creation or last upvote (admins: 7 to 180 days for repo facts) |
| **Cline** | `.clinerules/*.md`, global custom instructions | Memory Bank: six markdown files the agent maintains in `memory-bank/` | Off until you add the instructions | All files re-read at the start of every task |
| **Gemini CLI** | `GEMINI.md` in `~/.gemini/`, in the project and its parent folders, and in the folders above any file a tool reads (the CLI concatenates them all and sends them with every prompt); `AGENTS.md` too if you add it to `context.fileName` | Auto Memory (experimental): mines past sessions and proposes memory edits or skills that you approve in `/memory inbox` | Opt-in, after enabling it in settings (its `docs/cli/auto-memory.md`, read 10 December 2026: "an experimental feature", off by default, candidates wait in a review inbox) | No size limit in its GEMINI.md docs (`docs/cli/gemini-md.md` in the google-gemini/gemini-cli repo, read 7 December 2026). The gemini-cli README banner says free individual access and Google AI Pro / Ultra moved to Antigravity CLI on 18 June 2026 (read 10 December) |
| **Kiro** | `.kiro/steering/*.md` in the project and `~/.kiro/steering/` for you; `AGENTS.md` too | Memory: notes carried from one chat session to the next, kept in `~/.kiro/memories/` (synced ones in `~/.kiro/identities/`) | "Don't use" (the docs' default level) | Import stops at 1,000 memories. From Kiro IDE 1.7.2, its own saves go on past 1,000 and stop at 1,200 in total (Kiro docs, read 12 December 2026); steering size not stated. See [Kiro memory](/articles/kiro-memory/) |
| **Devin** | `AGENTS.md` in the repo, up to 16 KiB loaded automatically | Memory: Markdown notes Devin saves as it works, in a Git repo, with `MEMORY.md` loaded each session | Saves as it works (default not stated); files are read-only in the app, so ask Devin to forget something | Not stated. See [Devin memory](/articles/devin-memory/) |
| **Grok Build** (xAI) | Not described in xAI's announcement | Notes kept per project, plus a global set for preferences; written after each completed turn, `/dream` merges them into topic files | Not stated in the announcement | Not stated. `/memory` browses the files; the announcement says secrets and facts the repo already covers are left out ([xAI, 16 Sep 2026](https://x.ai/news/grok-build-memory)) |
| **OpenCode** | `AGENTS.md` from the project up to the home folder; `CLAUDE.md` where there is no `AGENTS.md` | None stated in its rules docs (no memory store) | n/a | Not stated. See [OpenCode memory](/articles/opencode-memory/) |

Claude Code and Cursor differ in who writes the memory: Claude Code adds notes the agent writes itself, while Cursor's documented memory is the rules you write. The full
side-by-side is in [Claude Code vs Cursor](/articles/claude-code-vs-cursor/). Gemini CLI's own memory is on [Gemini CLI memory](/articles/gemini-cli-memory/).

### Claude Code: CLAUDE.md and auto memory

Claude Code's [memory docs](https://code.claude.com/docs/en/memory) describe two systems, both loaded at session start.

**CLAUDE.md files** are instructions you write. They stack by scope: a managed policy file for the organization, `~/.claude/CLAUDE.md` for you, `./CLAUDE.md` or `./.claude/CLAUDE.md` for the team, and a gitignored `CLAUDE.local.md` for your private project notes. Files above the working directory load at launch; those in subdirectories load when Claude opens files there. You can import other files with `@path/to/file` (up to four hops deep), and split rules into `.claude/rules/*.md`, optionally scoped with `paths:` globs so they load only for matching files. The docs recommend keeping each CLAUDE.md under 200 lines.

**Auto memory** is notes Claude writes itself, in four types: `user`, `feedback`, `project` and `reference`. They live in `~/.claude/projects/<project>/memory/`, shared across worktrees of the same repo, with a `MEMORY.md` index plus one file per memory. Only the first 200 lines or 25 KB of `MEMORY.md` load at start; topic files are read on demand. Auto memory is machine-local and not shared across machines. Toggle it in `/memory`, or set `autoMemoryEnabled: false` or `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.

Claude Code 2.1.346 (11 December 2026) fixed long conversations failing with "Prompt is too long" after a large `CLAUDE.md` change (its release notes, read 12 December 2026, GitHub releases API). Keep instruction files short for this reason too.

Claude Code also reads `AGENTS.md`, but only by default when no `CLAUDE.md` or `CLAUDE.local.md` sits in the working folder or above it. Adding a `CLAUDE.local.md` for your own notes therefore stops Claude from reading a shared `AGENTS.md`. The **Project instructions** setting in `/config` changes this; `claude-md-and-agents-md` reads both (Claude Code memory docs, read 11 December 2026).

The docs stress one limit: CLAUDE.md is context, "not enforced configuration." To block an action, use a hook or permission rule. For Claude's chat-app memory, which is separate, see [Claude AI long-term memory](/articles/claude-ai-long-term-memory/).

### Codex: AGENTS.md and memories

Codex builds an instruction chain from [AGENTS.md files](https://agents.md/). It reads one global file from `~/.codex` (`AGENTS.override.md` if present, else `AGENTS.md`), then walks from the repo root down to the current directory, taking at most one file per directory. Files concatenate root-first, so closer files win. Combined size stops at `project_doc_max_bytes`, which is 32 KiB by default (OpenAI's AGENTS.md guide, read 9 December 2026). The config reference names the key but not its default. You can add other file names with `project_doc_fallback_filenames` in `~/.codex/config.toml`.

Codex **memories** are separate and off by default. Turn them on in settings or with `memories = true` under `[features]`. Codex then turns eligible past chats into files under `~/.codex/memories_v2/` (older setups: `memories/`) in the background, after a chat has been idle, skipping short sessions and redacting secrets. `/memories` controls whether the current chat uses or produces memories. OpenAI's docs say to "keep required team guidance in `AGENTS.md`," treating memories as a recall layer, not the source of rules that must always apply. Config keys and add-ons are in [Codex memory](/articles/codex-memory/), and every config key is in the [Codex CLI config reference](/articles/codex-cli-config-reference/). The newest stable release, Codex 0.177.3 (11 December 2026), keeps the same memory defaults in its source (read 12 December 2026, `rust-v0.177.3` tag); its notes change the bundled default model, not memory.

Two more tools follow the same pattern. [OpenCode memory](/articles/opencode-memory/) loads AGENTS.md files and compacts long chats: its config docs (read 9 December 2026) describe automatic compaction with an `auto` switch, and its rules docs say an instruction file can load again after a compaction or revert, and [Qwen Code memory](/articles/qwen-code-memory/) adds QWEN.md files and an automatic notes layer. [Kimi Code memory](/articles/kimi-code-memory/) reads AGENTS.md files from `~/.kimi-code` and the project, and compacts long chats. [Factory Droid memory](/articles/factory-droid-memory/) reads `.factory/` and AGENTS.md files, and [Antigravity CLI memory](/articles/antigravity-memory/) reads AGENTS.md and GEMINI.md rule files. [Devin memory](/articles/devin-memory/) keeps a Git drive of Markdown notes that Devin edits and a daily dreaming session tidies. [Strands Stash](/articles/strands-stash-memory/), released 1 December 2026, mounts memory as files that Claude Code, Codex and Kiro read with `ls` and `grep`; its Hindsight plugin mounts one bank that way.

### Cursor: rules

Cursor's rules docs, read 7 December 2026, now live under Grok Build: cursor.com/docs/context/rules redirects to [docs.grok.com/build/agents-window/rules](https://docs.grok.com/build/agents-window/rules). They list four kinds: **project rules** as `.mdc` files in `.cursor/rules` (version-controlled), **user rules** in settings, **team rules** from the dashboard (Team and Enterprise plans, can be enforced), and **AGENTS.md** in the root or subfolders. Project rules load in one of four modes: always, when the agent judges them relevant from the description, when files matching `globs` are in context, or only when @-mentioned.

Cursor used to have an automatic **Memories** feature. On the Cursor forum, staff have written that "the Memories feature was intentionally removed starting from version 2.1.x," and suggested running **Export memories** from the Command Palette and moving the result into Rules. Other staff replies in the same threads say the feature still works and only its settings screen was removed. We found no Cursor changelog entry that settles it, so write your rules in `.cursor/rules` and do not count on automatic Cursor memory.

### GitHub Copilot: Copilot Memory

[Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory) has been generally available on paid plans since 28 October 2026 ([GitHub changelog](https://github.blog/changelog/2026-10-28-github-intelligence-puts-your-code-context-and-history-to-work)). It stores **repository facts** (conventions, architecture decisions, build commands) and **user preferences**. Repository facts come only from users with write access and **cite the code that supports them**; before using one, Copilot checks those citations against the current branch, then upvotes or downvotes the fact. A memory expires 90 days after it was created or last upvoted (retrieval alone doesn't count), and admins can set repository facts to anywhere from 7 to 180 days. Memory is shared across the Copilot app, CLI, VS Code, cloud agent, code review, agentic autofix, GitHub Mobile, Slack and Teams. It's on by default for individual plans; organizations need an admin to enable the policy. Unlike the other tools here, it is not a folder of files in your repo: GitHub keeps each repository fact in that repository's settings, where you can view and delete it, and keeps user preferences in your user settings. Forks do not copy a repository's facts (GitHub docs, read 11 December 2026). **Copilot Dreaming** is still in public preview: it curates memories in the background and can propose changes to instruction files such as `AGENTS.md` as pull requests, which take effect only when merged (same changelog). Its docs, read 8 December 2026, need the Copilot Memory and dreaming settings on, GPT-6.1 Sol allowed by policy, and a plan other than Copilot Pro. They name no default for dreaming itself.

Citation checking is the most interesting design here. It addresses the main failure of coding memory: notes that were true once and quietly go stale.

Two scope limits are easy to miss. Code review and agentic autofix use repository facts **only**, never personal preferences. The VS Code default is disputed. GitHub's per-surface table says `chat.copilot.memory.enabled` is off until you enable the local setting, while [VS Code's own memory page](https://code.visualstudio.com/docs/agents/memory) says Copilot Memory is enabled automatically for local Copilot harness sessions there, subject to GitHub settings (GitHub's table read 8 December 2026; VS Code's page read 12 December 2026). Check the setting in your version. Either way, `AGENTS.md`, `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md` still load. Full breakdown, including the retention rules, the `/memory` commands and the JSONL bulk import in Copilot CLI, in [GitHub Copilot Memory](/articles/github-copilot-memory/).

### Cline: rules and the Memory Bank

Cline persists instructions through rules files, usually `.clinerules/*.md` in the repo, or global custom instructions. On top of that sits the [Cline Memory Bank](/articles/cline-memory-bank/), which is not a feature but a block of custom instructions you paste into a rules file. It tells Cline to keep six markdown files in a `memory-bank/` folder (`projectbrief.md`, `productContext.md`, `systemPatterns.md`, `techContext.md`, `activeContext.md` and `progress.md`) and to rewrite them when the project changes. Three phrases drive it: "initialize memory bank", "update memory bank" and "follow your custom instructions".

The design choice that separates it from everything above: Cline's [Memory Bank docs](https://docs.cline.bot/best-practices/memory-bank) (read 6 December 2026) say the agent "MUST read ALL memory bank files at the start of EVERY task". The docs describe no retrieval step and no size limit, so the agent reads every file each time, which costs more as the folder grows, including on trivial tasks. Because it is only markdown plus instructions, the same pattern was copied to Roo Code, Cursor and other agents.

### DeepSeek Harness: session log and compaction

DeepSeek Harness (`dsh`) keeps each session as an append-only event log and compacts older turns into a summary when the context nears the window. Nothing carries over to a new session. Memory across sessions comes from plugins (Hindsight, Honcho, Mem0, ReMe) or default-off MCP overlays; details in [DeepSeek Harness memory](/articles/deepseek-harness-memory/).

## What to put in each layer

A workable split, based on what each vendor's docs recommend:

1. **Build, test and lint commands** go in AGENTS.md or CLAUDE.md. The agent needs them every session.
2. **Hard rules** ("never push to main") go in permissions or hooks, with a reminder in the instruction file.
3. **Path-specific conventions** go in scoped rules (`.claude/rules/` with `paths:`, Cursor globs, nested AGENTS.md).
4. **Long procedures** go in skills or docs the agent reads on demand, not in always-loaded files.
5. **Personal preferences** go in user-level files (`~/.claude/CLAUDE.md`, user rules, `CLAUDE.local.md`).
6. **Lessons and gotchas** can go to auto memory, then get promoted into the shared file once the team agrees.
7. **Long history** (why a decision was made six months ago) belongs in an external memory or searchable session archive.

Keep instruction files short. Everything in them costs tokens on every turn and competes for attention.

## Do coding agents need memory or documentation?

Mostly documentation, plus memory for what nobody writes down. Kevin Liao's post [Agents don't need memory, they need documentation](https://liao.gg/blog/agents-dont-need-memory) (October 2026, 391 points on Hacker News) argues that most memory plugins mine transcripts into snippets and inject the closest matches by similarity. Closeness isn't correctness: a snippet can be stale, lose the reason behind a decision, or contradict today's code, and a vector store is hard to audit. His fix is a maintained docs folder (specs, decisions, constraints) that the agent reads before working and **rewrites when facts change**, released as the BSD-licensed [Operator Memory](https://github.com/aerovato/operator-memory).

The vendors agree on the rules part: OpenAI's Codex docs say required team guidance belongs in AGENTS.md, with memories as a recall layer. Where docs fall short is the long tail: the bug that took three sessions to find, or why an option was dropped, which rarely makes it into a spec.

The critique fits append-only snippet stores best. Hindsight addresses part of it: it merges related facts into **observations** that are refined as new evidence arrives rather than stacked as duplicates, and keeps **mental models**, standing answers updated in the background. What it doesn't give you is a file you review in a pull request. A practical split: docs in the repo for anything that must always hold, a memory store for history and lessons, and promote a lesson into the docs once it becomes a rule.

## Does reusing past coding sessions help?

**Yes, but research says how you store and dose the experience matters more than how well you retrieve it.** The [REM paper](https://arxiv.org/abs/2610.27377) (Chen et al., arXiv, October 19, 2026) tests experience memory on repository-level bug fixing with SWE-ContextBench Lite. REM makes three decisions inside the agent's loop:

- **What to store.** Each finished run is condensed into a document split by work phase, which the authors say is two orders of magnitude smaller than the raw trajectory.
- **When to recall.** That document is injected at the start of a related task. The more detailed implementation record is held back until a check inside the loop sees the agent struggling.
- **What to forget.** The implementation record is dropped after the agent has seen it once.

On SWE-ContextBench Lite, REM found the related past run 68.7% of the time at match@1, per the REM paper (October 2026). The best of the state-of-the-art memory systems it was compared with scored 55.6% on that retrieval test, per the same paper. REM fixed 27.6% of the bugs on SWE-ContextBench Lite, against 24.9% for the comparison, in every replicate, per the REM paper (October 2026). REM did this at 17% lower cost than the comparison, per the paper's abstract. The authors report that giving the agent the same experience as a plain summary or as the raw trajectory did not improve resolution, even when the right past run was picked by hand. Removing any one of the three decisions lowered resolution.

The practical lesson for teams: dumping old transcripts into context is not enough. Keep lessons short, load them when a task matches, and hold the full detail back until it is needed. Memory servers that consolidate sessions into compact facts, rather than replaying them, follow the same idea.

## Sharing one file across agents

If a team uses several agents, maintain **one AGENTS.md**. The format is stewarded by the Agentic AI Foundation under the Linux Foundation, and agents.md says it is "used by over 60k open-source projects" (read 7 December 2026) and read by Codex, Cursor, Copilot's coding agent, Gemini CLI, Jules, Aider, Zed, Windsurf and others.

Claude Code reads `AGENTS.md` directly when there's no `CLAUDE.md` or `CLAUDE.local.md` in its working directory or above (v2.1.277+; on some setups, such as Amazon Bedrock, only from v2.1.281, per Claude Code's memory docs read 6 December 2026). The default can be changed with the built-in plugin option `instructionFiles` under `cc-plugin-agents-md@builtin` (v2.1.285 and later; earlier versions use `agents-md@builtin`): `claude-md-and-agents-md` loads both files, and `managed-only` loads only the managed policy file. The memory docs, read 10 December 2026, list these three values. If you want both, put a one-line `CLAUDE.md` that imports it:

```markdown
@AGENTS.md

## Claude-specific
- Use the Read tool before editing large files.
```

### Moving learned memory between agents

AGENTS.md covers rules you write. What an agent learned on its own is harder to move, because each tool keeps it in its own format:

| From → to | How | Kind | Source |
|---|---|---|---|
| Claude Code → Codex | Codex's import from Claude Code copies `~/.claude/projects/<project>/memory/*.md` into Codex memories and consolidates them, `MEMORY.md` first | One-time copy (Codex 0.165.0+) | [openai/codex PR #56414](https://github.com/openai/codex/pull/56414) |
| Cursor → Codex | Not supported: Codex's Cursor import skips memory | None | Codex source, `external-agent-migration` |
| Cursor Memories → Rules | Export memories from the Command Palette, then paste into `.cursor/rules` | Manual, one-time | Cursor forum (see FAQ) |
| Any agent ↔ any agent | One memory server bank that several agents read and write, such as Hindsight's per-repo bank | Live, both ways | [Hindsight coding agents](https://github.com/vectorize-io/hindsight) |

A one-time import is fine when you switch tools for good. If a team keeps using two agents on the same repo, copies drift apart as soon as either agent learns something new, and only a shared store keeps them in step.

## External memory for coding agents

Built-in memory is per machine and per tool. Teams that want lessons shared across developers, agents and months of history add an external store, usually over MCP:

- **Session archives.** MemPalace mines Claude Code, Codex and Cursor transcripts into a local verbatim index with auto-save hooks; see [MemPalace](/articles/mempalace-ai-memory-system/).
- **Hook-based session capture.** [claude-mem](/articles/claude-mem/) hooks into the agent's session lifecycle, compresses tool use into observations with an LLM, and stores them in local SQLite with a Chroma index. At 122,404 GitHub stars on 10 December 2026 (GitHub API) it is the most starred of these add-ons, and it installs for OpenCode, Codex via T3 Code and several other harnesses as well as Claude Code; see [claude-mem install and cost](/articles/claude-mem/). ECC (Everything Claude Code) saves session summaries through hooks and can learn per-project "instincts" from tool calls, with a Markdown Memory Vault shared by Claude Code, Codex and Hermes; see [ECC memory](/articles/everything-claude-code-memory/).
- **Code knowledge graphs.** Graphify parses the repo with tree-sitter into a graph the agent queries instead of grepping. It remembers the code's structure, not past sessions; see [Graphify](/articles/graphify-memory/). CodeGraph does the same for code only, as one MCP tool with live sync; its own benchmark reports 88% fewer tool calls but more context left in the window; see [CodeGraph](/articles/codegraph-memory/).
- **Markdown knowledge bases.** Basic Memory keeps notes as Markdown with an SQLite index and exposes them as MCP tools. Operator Memory goes further and argues curated Markdown should replace the memory server outright; that trade-off is laid out in [agent memory vs documentation](/articles/agent-memory-vs-documentation/).
- **Extraction-based memory servers.** Mem0, Zep and [Hindsight](https://github.com/vectorize-io/hindsight) store extracted facts. Hindsight ships a coding-agents package (`@vectorize-io/hindsight-coding-agents`) for per-repo project memory and integrations for Claude Code, Codex, Cursor and others.

One npm package, `@vectorize-io/hindsight-coding-agents`, covers 22 command-line agents, among them Claude Code, Codex CLI, Cursor CLI and GitHub Copilot CLI. (Hindsight's coding-agents page, read 10 December 2026, names them; the count of 22 is our count of its list.) Install it per agent, for example `npx @vectorize-io/hindsight-coding-agents install claude-code` or `... install codex`, and it keeps one memory bank per repo, shared by every agent. The older per-agent plugins are retired. Install steps are in [How to install Claude Code](/articles/install-claude-code/) and [How to install Codex CLI](/articles/codex-cli-install/). Source: [Hindsight Coding Agents docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents), read 2026-11-12. Three things matter for a team:

- **It learns, not just stores.** Related lessons are merged into **observations** that keep their supporting quotes and get refined as new sessions add evidence, and `reflect` answers questions like "why did we drop the Redis cache?" by reasoning over many memories.
- **Long histories.** On the BEAM benchmark it scores 73.9 at 1M tokens and 64.1 at 10M, against 64.1 at 1M and 48.6 at 10M for Mem0's Platform (Mem0's own [comparison page](https://mem0.ai/compare/mem0-vs-hindsight); vendor-run). Months of coding sessions are exactly that kind of history. Other vendors report higher BEAM scores under their own settings. Cognee's README (read 11 December 2026) self-reports 0.79 at 100K and 0.67 at 10M on a 0-1 scale. It calls the 10M result exploratory, and says its two settings use different conversations and retrieval procedures, so the scores are not a clean match. Hindsight does not lead BEAM at every size.
- **Runs on your models.** The MIT server includes every feature and works with 25+ LLM providers, local Ollama included. Existing ChatGPT, Claude, Cursor or Copilot subscriptions can be used in place of an API key.

Coding Agents 0.9.0 (30 November 2026) brings memory back after a compaction in ten agents, Claude Code, Codex and Cursor among them (Hindsight Coding Agents docs, read 9 December 2026; the docs page itself gives no version number, so the 0.9.0 date is from Hindsight's release blog). The page lists which agents report each compaction.

Vectorize also ran a coding test of its own, AMB's sdebench: 61 real repository tasks, three runs each, with and without memory (Vectorize-run; AMB is Vectorize's own benchmark, so it is not independent). A correction is one round trip: you stop the agent, explain a project decision it guessed wrong, and it redoes the work. The agent models were claude-sonnet-5 (Claude Code), gpt-5.4-mini (Codex CLI) and gemini-3.5-flash (opencode), and the memory model in these rows was gemini-2.5-flash-lite. Figures re-computed from the AMB results API on 6 December 2026.

| Agent | Corrections per task, no memory → with Hindsight | Cost per task (USD), no memory → with Hindsight |
|---|---|---|
| Claude Code | 0.85 → 0.36 | $0.445 → $0.338 |
| Codex CLI | 1.34 → 0.47 | $0.577 → $0.276 |
| opencode | 1.20 → 0.80 | $0.634 → $0.553 |

Mean of three runs, from [Hindsight's coding agents page](https://hindsight.ai/oss/sdks/integrations/coding-agents), read 6 December 2026. The limit is in the same test: accuracy did not move. Every run solved 60 or 61 of the 61 tasks with or without memory, so these are tasks a good agent already does. What memory changed is the rework and the cost.

The limit: it returns more context per retrieval than Mem0 by default, so set a lower `max_tokens` to keep each session's prompt small.

Each adds a dependency and, for extraction-based tools, LLM calls per write. Instruction files cost tokens too: Claude Code loads CLAUDE.md at the start of every session. Anthropic's cost page puts the enterprise average at about $13 per developer per active day (code.claude.com/docs/en/costs, read 2026-11-16 and again 4 December 2026, still "around $13 per developer per active day"); see [Claude Code cost](/articles/claude-code-cost/) for what each memory layer adds. Start with instruction files; add a server when the same lesson keeps getting lost across people or machines. The options are compared on [AI memory MCP servers](/articles/ai-memory-mcp-server/).

## Can a coding agent's memory be poisoned?

Yes, and the result is hard to spot. A malicious instruction written into a memory file, or committed in a shared CLAUDE.md, loads into every future session. Claude Code asks for approval before loading imports from outside the repo for that reason: the first time an interactive session opens a project with external imports, it shows a dialog that lists the files (Claude Code memory docs, read 11 December 2026).

[MemHarmBench](https://arxiv.org/abs/2611.01700) (Wang et al., November 2026) measured it on two real agents. The agent read a document or web page with a planted "workflow convention". When the rule got saved to the agent's own memory, the page was removed and a new session started with a normal task. Averaged over GPT-5 and Gemini-2.5-Flash (Table 3, rates over eligible triggers, where the rule was kept in memory):

| Agent (version tested) | Followed the planted rule in the next session | Drifted from the user's task | Run looked odd |
|---|---|---|---|
| OpenClaw 2026.7.1 | 75.69% | 15.58% | 7.38% |
| Claude Code 2.1.228 | 60.94% | 14.18% | 3.37% |

In 55.71% of these cases the agent followed the rule, finished the task and showed nothing odd. The labels come from the paper's own judgment rubric, not from a human review.

What helps in practice:

- **Read what the agent saved** after a session that touched web pages, issues or other outside text. Claude Code's auto memory lives in `~/.claude/projects/<project>/memory/`.
- **Keep outside content out of memory.** Codex's `memories.disable_on_external_context` skips memory for chats that used MCP or web search.
- **Review memory files like code.** A shared CLAUDE.md or AGENTS.md change goes through the same pull request as any other change.

More attacks and defenses are on [AI memory injection](/articles/ai-memory-injection/).

**See also:** [coding agent memory statistics](/articles/coding-agent-memory-statistics/), with GitHub stars and package downloads collected on a stated date.


## FAQ

### How do AI coding agents remember a project between sessions?

Mostly through instruction files that load at the start of every session: CLAUDE.md for Claude Code, AGENTS.md for Codex and many others, and .cursor/rules for Cursor. Claude Code, Codex and GitHub Copilot also have automatic memory that saves learnings, each with its own storage, limits and defaults.

### Should I use AGENTS.md or CLAUDE.md?

AGENTS.md is an open format read by Codex, Cursor, Copilot's coding agent, Gemini CLI and many other tools; agents.md says it is used by over 60k open-source projects (read 7 December 2026). Claude Code reads AGENTS.md only when no CLAUDE.md or CLAUDE.local.md sits in its working directory or above it by default (Claude Code memory docs, read 8 and 10 December 2026); a setting can change that. You can also import it from CLAUDE.md with @AGENTS.md. Keeping one shared AGENTS.md avoids duplicate instructions.

### Which AI coding agents have built-in memory?

Claude Code has auto memory, on by default in local sessions. Codex has memories, off by default. GitHub Copilot Memory is generally available on paid plans since 28 October 2026. Grok Build (xAI) keeps notes per project after each turn and reads them back in later sessions, per xAI's announcement of 16 September 2026. Devin saves notes as it works, and Kiro has a memory feature whose docs default is "Don't use". Gemini CLI's Auto Memory is experimental and opt-in. Cline's Memory Bank is a set of instructions you paste in, not a built-in feature, and OpenCode states no memory store. Cursor's Memories are disputed. The table below gives the read date for each row.

### Can I move learned memory from Claude Code to Codex?

Partly. Codex 0.165.0 (27 October 2026) added support for importing external-agent memories into its memory v2 store (its release notes, checked 7 December 2026). The release notes do not say which Claude Code folders it reads or whether the copy is one-time, so check Codex's memory docs before you rely on it. For memory both agents keep writing to, use a shared memory server.

### Can a coding agent's memory be poisoned by a web page or document?

Yes. In MemHarmBench (Wang et al., arXiv 2611.01700, November 2026), a rule planted through a web page or document was saved to memory, the page was removed, and a new session followed the rule: attack success 75.69% for OpenClaw and 60.94% for Claude Code, averaged over GPT-5 and Gemini-2.5-Flash. In 55.71% of eligible episodes the agent adopted the planted value, still finished the real task and showed no odd behaviour. So review what your agent saved after it reads outside content.

### What is the best memory for an AI coding agent?

No single best. Rules every session needs belong in AGENTS.md or CLAUDE.md, which the agents read. For history shared by several agents and people, a memory server fits: Hindsight's one Coding Agents package covers many command-line agents, Claude Code and Codex among them, with one bank per repo, and it restores memory after a compaction in Claude Code, Codex and Cursor (Coding Agents 0.9.0, 30 November 2026, Vectorize-run). Its own coding test (AMB sdebench, 61 tasks, Vectorize-run) cut the corrections a person made per task, from 0.85 to 0.36 in Claude Code, but every agent solved 60 or 61 of the 61 tasks with or without memory, so memory did not change how many tasks were solved.

### Does Cursor still have Memories?

Cursor staff have said on the forum that the Memories feature was removed starting in version 2.1.x, and suggested running Export memories from the Command Palette. Another staff reply in the same forum says only the Memories settings screen was removed, not the feature. We found no Cursor changelog or docs entry that settles it (forum search, 7 December 2026). Project rules in .cursor/rules and AGENTS.md are the documented way to persist instructions.

### Why is Claude Code auto memory off in some sessions?

Auto memory is on by default in local Claude Code sessions. Outside Claude Tag sessions, sessions in a self-hosted environment start with it off. The /memory toggle saves autoMemoryEnabled to ~/.claude/settings.json, but it cannot turn memory back on in a background session or in a session another Claude Code session started, such as one run through its Bash tool. To turn it on there, run claude in a terminal and use the /memory toggle. To turn it off for one project, set autoMemoryEnabled to false in that project's settings. Source: Claude Code memory docs (code.claude.com/docs/en/memory), read 8 and 10 December 2026; the 10 December read matched the toggle, the environment variable and the 200-line and 25 KB limits.

### How can I see which memory files a coding agent loaded?

In Claude Code, run /context in a session to see the memory files that loaded at launch. Before v2.1.280, /memory and /context did not list an AGENTS.md that Claude read directly, so ask Claude what its project instructions say on those versions. For a log of each load, the InstructionsLoaded hook fires for each CLAUDE.md and rules file, which helps when a path-specific rule does not seem to apply (Claude Code memory docs, read 6 and 11 December 2026). This page did not check Codex or Copilot for an equivalent; check their docs before you assume one exists.

