# Claude Code Memory: CLAUDE.md, Auto Memory and Plugins

> How Claude Code memory works: CLAUDE.md locations and load order, @imports, auto memory and how to turn it off, /memory, plus memory MCP servers, claude-mem and Hindsight.

Source: https://aiagentmemory.org/articles/claude-code-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Claude Code has two built-in memory layers** (checked 12 December 2026). **CLAUDE.md files** hold instructions you write, and Claude Code loads them in full at the start of every session. **Auto memory** holds notes Claude writes for itself in `~/.claude/projects/<project>/memory/`; only the first 200 lines or 25 KB of its `MEMORY.md` index load at start. You manage both with `/memory`. For more than notes, add a memory MCP server or a plugin such as claude-mem or Hindsight. Checked 10 December 2026 against Anthropic's memory docs.

| Number (checked 9-11 Dec 2026) | Value | Source |
|---|---|---|
| Advised length of one CLAUDE.md | Under 200 lines | Claude Code memory docs |
| Largest CLAUDE.md file read | Files over 4 MiB are skipped | Claude Code memory docs |
| CLAUDE.md in a subfolder (loads on demand) | 40,000 characters in a 200K context window; 200,000 in a 1M window on Opus 4.6 and Sonnet 4.6, 150,000 on later models. Applies from Claude Code v2.1.309 (before that, on-demand files were not limited) | Claude Code memory docs, "Claude isn't following my CLAUDE.md" and "My CLAUDE.md is too large" |
| Same limit in a 1M context window | 200,000 characters on Claude Opus 4.6 and Sonnet 4.6; 150,000 on later models | Claude Code memory docs, same section |
| Auto memory index loaded at start | First 200 lines or 25 KB of `MEMORY.md`, whichever comes first | Claude Code memory docs |
| `MEMORY.md` over its limit | The write still succeeds, but Claude gets an error to rewrite the index, because everything past the limit is dropped on the next load | Claude Code memory docs, "How it works" (read 11 Dec 2026) |
| Path-scoped rules, budget per `paths` list | 1,000 expanded glob patterns and 4 MiB; each brace group multiplies the patterns | Claude Code memory docs, "Path-specific rules" (read 11 Dec 2026) |
| Latest Claude Code release read | 2.1.346 (11 Dec 2026, 19:54 UTC; read 12 Dec 2026): no change to auto memory in its notes; it fixes "Prompt is too long" after a large CLAUDE.md change and moves background MCP results over 50,000 characters into a file. Before it, 2.1.345 (10 Dec 2026, 22:04 UTC): turning auto memory off also stops saves in open conversations. Then 2.1.341 (9 Dec, 20:25 UTC; RAM use and faster compaction only), 2.1.340 (8 Dec, 22:05 UTC) and 2.1.339 (7 Dec, 21:23 UTC) | Claude Code GitHub releases API, read 11 Dec 2026 |
| claude-mem GitHub stars | 122,664 (GitHub API, 12 Dec 2026, about 13:50 UTC); 122,582 on 11 Dec (about 16:15 UTC); 122,479 on 10 Dec; 101,326 on 17 Oct 2026 | GitHub API for thedotmack/claude-mem |

Each Claude Code session starts with an empty context window, so anything Claude should know has to come from a file that loads back in. This page covers how Claude Code's built-in memory works, from Anthropic's [Claude Code memory docs](https://code.claude.com/docs/en/memory), then the add-on options and how they compare. Claude Code facts were re-checked on 12 December 2026 against Anthropic's memory docs. For how other coding agents (Cursor, Copilot) handle memory, see [AI coding agent memory](/articles/ai-coding-agent-memory/), or [GitHub Copilot Memory](/articles/github-copilot-memory/) for Copilot's citation-checked repository facts in detail. The Claude chat app at claude.ai has its own, separate memory feature, covered in [Claude AI long-term memory](/articles/claude-ai-long-term-memory/).

## What is Claude Code memory?

**Claude Code memory is the set of files that Claude Code loads into a new session so Claude does not start from zero: CLAUDE.md instruction files that you write and commit, and auto memory notes that Claude writes from your corrections. Both are plain Markdown. Claude reads them as context, not as rules it is forced to obey.**

For the same question about Codex, with its defaults and folders side by side, see [Claude Code vs Codex](/articles/claude-code-vs-codex/). For Cursor's rule files next to these, see [Claude Code vs Cursor](/articles/claude-code-vs-cursor/).

The docs compare the two like this:

| | CLAUDE.md files | Auto memory |
|---|---|---|
| Who writes it | You | Claude |
| What it holds | Instructions and rules | Learnings and patterns |
| Scope | Project, user or organization | One per repository, shared across worktrees |
| What loads | Every file in scope, in full | First 200 lines or 25 KB of `MEMORY.md` |
| Shared with the team | Yes, through git (project files) | No, machine-local |

The docs are clear about one limit: CLAUDE.md is "context, not enforced configuration." If an action must never happen, block it with a PreToolUse hook or a `permissions.deny` rule. Don't rely on a line in CLAUDE.md. The [Claude Code hooks reference](/articles/claude-code-hooks-memory/) lists every event and how each one can save or load memory.

Claude Code changes often. For the memory and compaction fixes in each recent release, see [Claude Code release notes: memory changes](/articles/claude-code-release-notes-memory/).

New to Claude Code? Install it first with the steps in [How to install Claude Code](/articles/install-claude-code/).

## CLAUDE.md files: locations and load order

Skills are a separate thing. They hold task instructions, not facts, and load on demand. See [Claude Code skills: where they live, limits and memory](/articles/claude-code-skills/).

Each CLAUDE.md file loads into context at the start of a session, so its tokens count toward every request. For the numbers and how to trim it, see [Claude Code cost: real spend and what memory adds](/articles/claude-code-cost/). Anthropic's own advice on keeping that file short, and on when to use a hook instead, is in [Claude Code best practices](/articles/claude-code-best-practices/).

Claude Code reads CLAUDE.md from four scopes. They load from the broadest to the most specific, so project instructions appear in context after user instructions:

| Scope | Location | Shared with |
|---|---|---|
| Managed policy | macOS `/Library/Application Support/ClaudeCode/CLAUDE.md`, Linux and WSL `/etc/claude-code/CLAUDE.md`, Windows `C:\Program Files\ClaudeCode\CLAUDE.md` | Everyone on the machine; can't be excluded |
| User | `~/.claude/CLAUDE.md` | Only you, all projects |
| Project | `./CLAUDE.md` or `./.claude/CLAUDE.md` | The team, through git |
| Local | `./CLAUDE.local.md` (add it to `.gitignore`) | Only you, this project |

How the files load:

- **Files above the working directory load at launch.** Run Claude in `foo/bar/` and it reads `foo/CLAUDE.md` and `foo/bar/CLAUDE.md`, plus any `CLAUDE.local.md` next to them.
- **Files are joined, not replaced.** Content runs from the filesystem root down to where you launched, so closer instructions come last. In each directory, `CLAUDE.local.md` comes after `CLAUDE.md`.
- **Files in subdirectories load later**, the first time Claude reads, writes or edits a file in that folder.
- **HTML comments are removed.** A block-level `<!-- note -->` costs no tokens, so you can leave notes for people.
- **Project-root CLAUDE.md survives `/compact`.** Claude Code reads it again from disk after compaction.
- **Compaction writes its summary directly (v2.1.341, 9 December 2026).** `/compact`, auto-compact and `/rewind` no longer write a draft summary first, per the GitHub release notes for v2.1.341 (read 10 December 2026). The same release fixes compaction failing in sessions with many large images.

The docs suggest keeping each file under 200 lines. A file can be up to 4 MiB; anything larger is skipped. CLAUDE.md files in subfolders load later and have a smaller limit of their own: 40,000 characters in a 200K context window (docs, read 10 December 2026). Run `/init` to generate a first CLAUDE.md from your codebase, and `/context` to see which files loaded under **Memory files**. To have Claude check these files for outdated or conflicting lines, run `/doctor prompt-audit` (Claude Code v2.1.283 or later). It proposes edits and changes nothing until you say so.

### Rules in .claude/rules/

For larger projects, put one topic per file in `.claude/rules/` (for example `testing.md` or `api-design.md`). A rule with no front matter loads at launch. A rule with a `paths:` list of globs loads only when Claude works on a matching file:

```markdown
---
paths:
  - "src/api/**/*.ts"
---

- All API endpoints must include input validation
```

Personal rules in `~/.claude/rules/` apply to every project on your machine. In big monorepos, the `claudeMdExcludes` setting skips other teams' CLAUDE.md files by path or glob.

### AGENTS.md

Since v2.1.277, Claude Code reads `AGENTS.md` directly when there is no `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in the working directory or above it. If you have both, it reads only CLAUDE.md by default. Your `~/.claude/CLAUDE.md` and `.claude/rules/` files don't count toward that check, so `AGENTS.md` still loads next to them. To read both, set **Project instructions** to `claude-md-and-agents-md` in `/config`, or put `@AGENTS.md` at the top of your CLAUDE.md. Claude Code does not read `AGENTS.override.md`, which is a Codex file.

### Project instructions setting

Type `/config` and set **Project instructions**. Anthropic's memory docs (read 8 December 2026) list these values:

| Value | What Claude reads |
|---|---|
| `claude-md-or-agents-md` (default) | Your CLAUDE.md files, or your AGENTS.md files when there is no CLAUDE.md or CLAUDE.local.md in the working directory or above it |
| `claude-md-and-agents-md` | CLAUDE.md and AGENTS.md together; a file already loaded through an import is not read twice |
| `claude-md` | CLAUDE.md files only |
| `managed-only` | Only the organization's managed CLAUDE.md and auto memory at launch; your project, local and user CLAUDE.md files, `.claude/rules/` and every AGENTS.md are excluded |

## Imports with @path

A CLAUDE.md can pull in other files with `@path/to/file`:

```markdown
See @README for the project overview and @package.json for npm commands.

# Additional instructions
- git workflow @docs/git-instructions.md
- @~/.claude/my-project-instructions.md
```

The rules for imports, from the docs:

1. Relative paths resolve from the file that contains the import, not from the working directory.
2. Absolute paths and `~/` paths work too.
3. Imported files can import other files, up to **four hops** deep.
4. For a path with spaces, put a backslash before each space (`@Design\ Docs/api.md`). A quoted path is not imported.
5. Imports inside backticks or code blocks are ignored, so `` `@README` `` stays as text.
6. Imports load at launch, so splitting a long file into imports does not save tokens. Use path-scoped rules for that.
7. The first time a project imports a file outside the working directory, Claude Code asks you to approve it. This protects you from files someone else committed to a shared repo.

Importing from your home directory is also the way to share private notes across git worktrees, because a gitignored `CLAUDE.local.md` exists only in the worktree where you created it.

## Claude Code auto memory

**Auto memory** lets Claude save notes for itself as it works, without you writing anything. Each note is a Markdown file with a `type` field in its front matter, one of four types:

- `user`: your role, skills and working preferences
- `feedback`: corrections you gave and approaches you confirmed
- `project`: ongoing work, deadlines and decisions Claude can't learn from the code or git history
- `reference`: where to find outside information, such as an issue tracker or dashboard

Claude skips anything it can work out from the code, such as architecture or file paths, and anything your CLAUDE.md already says. It doesn't save something every session.

### Where auto memory is stored

Each project gets `~/.claude/projects/<project>/memory/`. The `<project>` name comes from the git repository, so all worktrees and subdirectories of one repo share one memory folder. Inside are a `MEMORY.md` index (one line per memory) and one topic file per memory, such as `feedback_testing.md`. Write times go into a `modified` front matter field.

At session start Claude Code loads the first **200 lines or 25 KB** of `MEMORY.md`, whichever comes first. Topic files are not loaded at start; Claude opens them when it needs them. If `MEMORY.md` grows past the limit, Claude Code tells Claude to shorten it, because anything past the limit is dropped on the next load. Anthropic's November 2026 research post on agent memory cites this limit as the reason the top layer of a memory hierarchy must stay small; its offline "dreaming" pass for Managed Agents does that pruning, see [Claude dreaming and Managed Agents memory](/articles/claude-dreaming-agent-memory/).

Auto memory is **machine-local**. It is not shared across machines or cloud sessions (Anthropic's [memory docs](https://code.claude.com/docs/en/memory), read 8 December 2026, re-read 11 December). Memory files are kept when Claude Code cleans up old session transcripts. To move the folder, set `autoMemoryDirectory` in `settings.json` (an absolute path or one starting with `~/`). That setting needs Claude Code v2.1.234 or later, and Claude Code reads it from any settings scope.

### How to turn auto memory on or off

Auto memory is on by default in local sessions. To change it:

- **Everywhere:** open `/memory` and use the auto memory toggle. It saves `autoMemoryEnabled` to `~/.claude/settings.json`.
- **One project:** put `{"autoMemoryEnabled": false}` in that project's settings.
- **By environment:** set `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`.

Which settings file wins, and the other keys you can set, are in [Claude Code settings: files, precedence and key reference](/articles/claude-code-settings/).

The toggle can turn memory off, but not back on, in background sessions or in a session that another Claude Code session started. Run `claude` directly in a terminal to turn it back on.

Two changes in v2.1.345 (GitHub release published 10 Dec 2026, 22:04 UTC, read the same day): turning auto memory off now also stops Claude from saving memories in a conversation that is already open, and Claude can again act on a go-ahead you asked it to remember, such as "always push after you commit", without asking each time.

## The /memory command

`/memory` is the control panel for both systems. It:

- lists your CLAUDE.md, CLAUDE.local.md and other memory files across user and project scopes, including ones that don't exist yet
- opens any file in your editor, creating it first if needed
- toggles auto memory on or off
- opens the auto memory folder so you can read, edit or delete what Claude saved

If you say "remember that the API tests need a local Redis," Claude saves it to auto memory. To put it in CLAUDE.md instead, say "add this to CLAUDE.md," or edit the file through `/memory`. To check what loaded at launch, use `/context`. For the other commands that affect memory and context, such as `/compact` and `/clear`, see [Claude Code commands](/articles/claude-code-commands/).

Recent memory fixes, from the release notes (checked 9 Dec 2026): Claude Code 2.1.340 (8 Dec) has no change to CLAUDE.md, auto memory or compaction in its notes; its only "memory" lines are about RAM use. In Claude Code 2.1.339 (7 Dec) a `CLAUDE.md` import of a Markdown file now loads when a comma or period follows it (before, it was skipped), and in VS Code on Windows a worktree uses the main checkout's auto memory and MCP servers, so servers added in a worktree must be added again. In Claude Code 2.1.335 (3 Dec) the VS Code `/memory` dialog got an Instructions row that opens CLAUDE.md files, and 2.1.336 (3 Dec) fixed CLAUDE.md edits being missed by the next message after a `/btw` in VS Code or Desktop. Version 2.1.337 (4 Dec) fixed read-only side chats in the desktop app telling Claude that CLAUDE.md and rules files were gone. The full version-by-version table is in [Claude Code release notes: memory and context changes](/articles/claude-code-release-notes-memory/).

## Memory from other folders, and checking what loaded

Claude Code's docs (read 8 December 2026) add three things to the load rules:

- **Folders added with `--add-dir` do not bring their CLAUDE.md along by default.** To load them too, set `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`, for example `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config`.
- **An `@path` import of a file outside your working folder** needs your approval the first time. Claude Code asks; the file loads only after you say yes.
- **To see which files loaded and why,** run `/context` for the list at launch. For a log of each load, the `InstructionsLoaded` hook fires for each CLAUDE.md and rules file as it loads. It is the tool for debugging path-specific rules and files in subfolders, which load the first time Claude touches that folder.

## Add-on memory for Claude Code

Built-in memory holds short notes on one machine. It doesn't keep a searchable history of past sessions, and it isn't shared with teammates. Three kinds of add-on fill those gaps.

### Memory MCP servers

Any MCP server can give Claude memory tools. The reference one is the **Knowledge Graph Memory Server** (`@modelcontextprotocol/server-memory`) from the [official MCP servers repo](https://github.com/modelcontextprotocol/servers/tree/main/src/memory). It stores entities, relations and observations in a local JSONL file and gives Claude tools such as `create_entities`, `add_observations` and `search_nodes`. Add it for all your projects:

```bash
claude mcp add --scope user --env MEMORY_FILE_PATH=$HOME/.claude/memory.jsonl \
  memory -- npx -y @modelcontextprotocol/server-memory
```

Set `MEMORY_FILE_PATH`, because the default file sits in the server's own install folder. Claude only uses the graph when it decides to call the tools, so tell it to in CLAUDE.md. For every way to add, scope and check an MCP server, see [Claude Code MCP](/articles/claude-code-mcp/). Other memory servers (Mem0, Basic Memory, Hindsight and more) are compared in [AI memory MCP servers](/articles/ai-memory-mcp-server/).

### claude-mem

**[claude-mem](https://github.com/thedotmack/claude-mem)** is an Apache 2.0 plugin by Alex Newman (GitHub account `thedotmack`), with 122,664 GitHub stars on 12 December 2026 (GitHub API, about 13:50 UTC; 122,582 on 11 December; 122,479 on 10 December; 122,338 on 9 December; 122,217 on 8 December; 101,326 on 17 October). Its README says "a second agent beside it takes notes while it works," and the next session "starts with a short index of what matters, and pulls in the details only when it needs them." Each agent's events run its hooks, so capture is automatic. Our [claude-mem install and cost guide](/articles/claude-mem/) covers setup, the sign-in step and the limits.

How it works, per the README:

- A local worker service (run with Bun) stores sessions, observations and summaries in **SQLite**, with **Chroma** for hybrid semantic and keyword search.
- A `mem-search` skill searches the history in three steps (index, timeline, details), so the agent opens only what it needs, per the README.
- A web viewer ("My Work") shows live work, and `<private>` tags keep content out of storage.
- It installs for Claude Code, Codex, Cursor, OpenCode and 11 more agents. Copilot CLI, Goose, Roo Code, Warp and Zed get memory search only; their sessions do not add to it.

Install it from inside Claude Code with `/plugin marketplace add thedotmack/claude-mem` and `/plugin install claude-mem`, or run `npx claude-mem install`. The `npx` installer asks you to sign in by email link. Choosing the claude-mem observer starts a 30-day free trial on a checkout page that asks for a payment method. To skip sign-in, pass an explicit `--provider` flag or set `CLAUDE_MEM_ONLINE_OPTIN=false`. After sign-in the README (read 7 Dec 2026) has you pick a provider: the claude-mem observer, your own OpenRouter or Gemini key, or your Anthropic plan. With the observer, memory runs off your plan and, when the trial ends, falls back to the Anthropic plan unless you subscribe. Summaries cost model calls, so check which provider you picked. Full detail, including the other agents it installs for and what the hosted observer costs, is on [claude-mem install guide](/articles/claude-mem/).

ECC (Everything Claude Code, 321,081 GitHub stars on 11 December 2026) is a bigger workflow bundle that also carries memory: hooks save and reload session state, `/save-session` writes a full handoff file, and an opt-in Haiku observer turns your tool use into "instincts" with confidence scores. How each layer works and what's off by default is on [Everything Claude Code memory](/articles/everything-claude-code-memory/).

### Hindsight for Claude Code

**[Hindsight](https://github.com/vectorize-io/hindsight)** is an MIT-licensed memory server from Vectorize. Its old Claude Code plugin is retired. Its replacement is the npm package `@vectorize-io/hindsight-coding-agents`, which covers Claude Code and 21 other coding agents. Install it for Claude Code with `npx @vectorize-io/hindsight-coding-agents install claude-code` from your repo folder ([Hindsight Coding Agents docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents), read 2026-11-12). Instead of keeping a log of sessions, it extracts facts, times, entities and relations from what it retains, then merges related facts into **observations**: beliefs with supporting quotes that get refined as new sessions add evidence. Recall runs semantic, keyword, graph and time-range search in parallel and reranks the results. `reflect` reasons over many memories to answer questions like "why did we drop the Redis cache?"

Where it leads, by the numbers:

- **Long histories.** On the BEAM benchmark it scores 73.9 at 1M tokens and 64.1 at 10M. Mem0's Platform scores 64.1 at 1M and 48.6 at 10M. Those figures come from [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight), and all are vendor-run. Other vendors report higher BEAM scores under their own settings (Cognee's README self-reports 0.79 at 100K on a 0-1 scale, so it is not comparable to the 0-100 figures), so this is not a ranking. Months of coding sessions are this kind of history.
- **Everything open source.** Graph and temporal recall, observations, mental models and `reflect` are all in the MIT server, with no paid tier needed.
- **Model choice.** It works with 25+ LLM providers, local Ollama included. Its README says existing subscriptions, Claude's among them, can be used without an API key.
- **Shared memory.** It runs as a server (Docker, pip or Hindsight Cloud), so several machines and agents can use the same memory bank, which built-in auto memory can't do.
- **Memory comes back after compaction (Coding Agents 0.9.0; Hindsight's blog post is dated 30 November 2026; the npm package is at 0.9.1 since 1 December 2026).** When Claude Code compacts a long session, the hooks bring the relevant memories back. `sessionContext` can pin chosen pages or mental models at the start of each session. Vectorize's release notes say the hooks stay fast when the server is slow or down. Source: [What's new in Hindsight Coding Agents 0.9.0](https://hindsight.ai/oss/blog/2026/11/30/coding-agents-090), Hindsight blog, 30 November 2026 (link and facts as recorded on 9 December 2026).
- **Fewer corrections on coding tasks (Vectorize-run).** On AMB's sdebench, 61 real repository tasks with three runs each, Claude Code (claude-sonnet-5) needed 0.85 corrections per task without memory and 0.36 with Hindsight. Its agent cost fell from $0.445 to $0.338 per task. Every run solved 60 or 61 of the 61 tasks either way, so memory did not change the success rate. The memory model was gemini-2.5-flash-lite. AMB is Vectorize's own benchmark, not an independent one. Source: Hindsight's Coding Agents page (read 6 December 2026); figures from Vectorize's AMB results API.

The limits: it returns more context per retrieval than Mem0 by default. On BEAM 10M, Mem0's own figures put Hindsight at about 27K tokens per retrieval and Mem0 at under 7K (across its benchmarks the gap is 3.6x to 6.5x), so set a lower `max_tokens` to keep each prompt small. By default each write calls an LLM, which costs more than a plain log. Memory Defense is the other sourced option for teams that keep credentials in project notes: opt-in per bank, it scans each retain against 45 secret and PII patterns and redacts or blocks the match. Hindsight's pricing page lists it under Enterprise (read 10 December 2026), so check your plan. The scan covers what goes into Hindsight, not the CLAUDE.md and auto memory files on your disk. More on how it works in [Hindsight AI memory](/articles/ai-memory-hindsight/).

## Built-in memory vs claude-mem vs Hindsight

| | CLAUDE.md + auto memory | claude-mem | Hindsight (Coding Agents package) |
|---|---|---|---|
| Ships with Claude Code | Yes | No, plugin | No, npm package + server |
| License | Part of Claude Code | Apache 2.0 | MIT, full server included |
| Who writes memory | You (CLAUDE.md), Claude (auto memory) | Automatic, from hooks on every session | Automatic: extracted facts, consolidated into observations |
| What is stored | Instructions; short typed notes | Tool-use observations and AI-compressed session summaries | Facts, experiences, observations, mental models |
| Storage | Markdown in the repo and `~/.claude/projects/` | Local SQLite + Chroma; optional cloud sync | PostgreSQL (embedded option), local or Hindsight Cloud |
| How it loads | Files at session start; topic notes on demand | Context injected at start; `mem-search` skill on demand | Recall by semantic, keyword, graph and time search |
| Reasoning over memory | No | No | Yes (`reflect`) |
| Shared across machines | Only what you commit to git | Not by default; optional cloud backup to cmem.ai | Yes, through one server or Cloud |
| Extra cost | None | Model calls for summaries | LLM calls per write; more tokens per recall |
| Best for | Rules and conventions every session needs | Searching what Claude did in past sessions | Long project history, team memory, agents that learn |

Sources: [Claude Code memory docs](https://code.claude.com/docs/en/memory), the [claude-mem README](https://github.com/thedotmack/claude-mem), the [Hindsight README](https://github.com/vectorize-io/hindsight).

The one benchmark we found that ran Claude Code with a memory tool is DolphinBench (arXiv 2609.24971, Table 2, read 10 December 2026). Mem0's team made and ran it, so Mem0 leads it. With Claude Sonnet 5 in Claude Code, task accuracy was 26.33% with built-in memory, 32.33% with Mem0 and 35.83% with Honcho. Hindsight was not run in that setup, so this benchmark gives no Hindsight number for Claude Code. Its Hermes rows, where Hindsight was run, are on the [agent memory leaderboard](/articles/agent-memory-leaderboard/).

These layers stack. Keep build commands and hard conventions in CLAUDE.md in every case. Add [claude-mem](/articles/claude-mem/) (install and cost) if you mostly want to look back at what happened in past sessions on one machine. Add Hindsight if the history runs to months, if several people or agents should share what was learned, or if you want the agent to answer "why" questions over that history.

## Claude Code memory vs Codex memory

OpenAI's Codex uses the same two-layer idea with different files:

| | Claude Code | Codex |
|---|---|---|
| Instruction file | `CLAUDE.md` (reads `AGENTS.md` if no CLAUDE.md) | `AGENTS.md`, `AGENTS.override.md`, fallback names |
| Global file | `~/.claude/CLAUDE.md` | `~/.codex/AGENTS.md` (or `AGENTS.override.md`) |
| Size limit | Under 200 lines advised; files over 4 MiB skipped | Capped by `project_doc_max_bytes`: 32 KiB (32,768 bytes) by default, per OpenAI's AGENTS.md guide (read 12 Dec 2026) |
| Automatic memory | Auto memory, **on** by default | Memories, **off** by default |
| Stored in | `~/.claude/projects/<project>/memory/` | `~/.codex/memories_v2/` (older setups: `memories/`) |
| When it writes | During the session | In the background, after a chat has been idle |
| Per-chat control | `/memory` toggle | `/memories` |

Per OpenAI's [Codex memories docs](https://learn.chatgpt.com/docs/customization/memories), you turn memories on with `memories = true` under `[features]` in `config.toml`, or in **Settings > Personalization**. Codex skips short sessions and redacts secrets. Its docs call the memory files "generated state" you shouldn't edit by hand. Claude Code's auto memory files, by contrast, are plain Markdown you are invited to edit. Keep rules that must always apply in the instruction file, not in automatic memory. Codex's instruction chain is described in its [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md). The full breakdown is on [Codex memory](/articles/codex-memory/).

If your team uses both tools, keep one `AGENTS.md` and let Claude Code read it, or import it with `@AGENTS.md`. The two tools' auto memories, by contrast, can't read each other: there is [no standard format for agent memory](/articles/open-agent-memory-format/) yet, so notes both must see belong in a shared file or a shared memory server. Memory files are also an attack surface: a bad instruction committed to a shared CLAUDE.md loads into every session. See [AI memory injection](/articles/ai-memory-injection/).

**See also:** [GitHub Copilot memory](/articles/github-copilot-memory/), for how Copilot keeps repository and personal memories.


## FAQ

### Where does Claude Code store its memory?

Instructions you write live in CLAUDE.md files: ~/.claude/CLAUDE.md for you, ./CLAUDE.md or ./.claude/CLAUDE.md for the project, ./CLAUDE.local.md for private project notes, plus an optional managed policy file. Auto memory, the notes Claude writes itself, lives in ~/.claude/projects/<project>/memory/ with a MEMORY.md index.

### How do I turn off Claude Code auto memory?

Open /memory in a session and use the auto memory toggle, which saves autoMemoryEnabled to ~/.claude/settings.json. For one project, set "autoMemoryEnabled": false in that project's settings. You can also set the environment variable CLAUDE_CODE_DISABLE_AUTO_MEMORY=1.

### Is claude-mem better than Claude Code's built-in memory?

They do different jobs. Built-in auto memory saves a few short notes about your preferences and project. claude-mem records what Claude did in every session, compresses it with an LLM and lets Claude search that history. Many people run both.

### Does Claude Code remember things between sessions?

Not by itself. Each session starts with an empty context window. Claude Code loads your CLAUDE.md files in full every session, and loads the first 200 lines or 25 KB of the auto memory index (MEMORY.md) when auto memory is on. Anything you said only in chat is gone when the session ends. Checked 10 December 2026 on Anthropic's memory docs.

### How do I check which CLAUDE.md files Claude Code loaded?

Run /context all in a session and read the Memory files list: it shows the CLAUDE.md and CLAUDE.local.md files that loaded at launch. A file missing there is invisible to Claude. /memory lists your memory file locations, including user and project CLAUDE.md files that do not exist yet. Anthropic's docs say CLAUDE.md is guidance Claude tries to follow, not enforced configuration, so vague or conflicting lines can still be missed. Checked 10 December 2026 on Anthropic's memory docs.

### Do Claude Code subagents see my auto memory?

A normal subagent starts fresh. Its context is its own prompt, the task message, your CLAUDE.md files, a git status snapshot and any preloaded skills. The subagent docs (checked 11 December 2026) don't list the main conversation's auto memory in that starting context. A fork is the exception: it inherits the whole parent conversation. A subagent can keep its own auto memory folder, turned on with its memory field.

### Why do Claude Code instructions disappear after /compact?

They were probably given only in chat. Anthropic's docs say the project-root CLAUDE.md survives /compact: Claude re-reads it from disk and puts it back into the session. Nested CLAUDE.md files and path-scoped rules load again when needed. Move any instruction you need every time into CLAUDE.md.

### Does Hindsight bring Claude Code memory back after compaction?

Yes, since Hindsight Coding Agents 0.9.0 (npm 27 November 2026; Hindsight's blog post on it is dated 30 November 2026). When Claude Code compacts a long session, the package's hooks bring the relevant memories back. The package is separate from Claude Code's own CLAUDE.md and auto memory, and it needs a Hindsight server, which can be self-hosted (MIT) or Hindsight Cloud. The npm package's latest version is 0.9.1, published 1 December 2026 (npm registry, read 12 December 2026); the compaction behavior above is described in the 0.9.0 notes.

### Can Hindsight keep secrets out of Claude Code memory?

Only for what Hindsight stores. Its Memory Defense option is opt-in per bank: it scans each retain against 45 secret and PII patterns, then redacts the match or blocks the item before storage. Hindsight's pricing page lists Memory Defense under Enterprise (read 10 December 2026). It does not scan your CLAUDE.md files or auto memory notes on disk, so keep API keys out of those files.

### Do Claude Code git worktrees share auto memory?

Yes. The memory folder belongs to the git repository, so all worktrees and subdirectories of one repo use one folder under ~/.claude/projects/. Claude Code 2.1.339 (7 December 2026) fixed a Windows case: in VS Code, a worktree now uses the main checkout's auto memory and MCP servers, so an MCP server you added in a worktree has to be added again. A gitignored CLAUDE.local.md exists only in the worktree where you created it.

### How big can a CLAUDE.md file be before Claude Code ignores part of it?

The limit depends on your context window. With a 200K window it is 40,000 characters per file; with a 1M window it is 200,000 characters on Claude Opus 4.6 and Sonnet 4.6, and 150,000 on later models. Claude Code warns when a file loaded at session start is over the limit. For files that load on demand (CLAUDE.md in a subfolder, its @imports, and rules files), Claude sees only the first part, and the limit applies from v2.1.309. To count yours, run wc -m path/to/CLAUDE.md, then trim the file or move part of it into rules files, which each count on their own. Checked 12 December 2026 against Anthropic's memory docs.

### How do I check my CLAUDE.md for outdated or conflicting instructions?

Run /doctor prompt-audit in a session (Claude Code v2.1.283 or later). Claude checks your CLAUDE.md, CLAUDE.local.md and AGENTS.md files, plus the rules, skills, commands and subagents under .claude/ and ~/.claude/, for instructions written for older models, references to files or commands that don't exist, and files that contradict each other. It returns findings with proposed edits and changes nothing until you ask. Checked 10 December 2026 on Anthropic's memory docs.

