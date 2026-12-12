# Codex Memory: AGENTS.md, Memories and Add-ons

> How OpenAI Codex memory works, checked 12 Dec 2026 against Codex 0.177.3: AGENTS.md 32 KiB limit, memories and their default limits, how to erase a chat's memory, config keys, Claude Code import, and Hindsight with measured coding results.

Source: https://aiagentmemory.org/articles/codex-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Codex memory** is two built-in layers. **AGENTS.md files** hold instructions you write, and Codex loads them at the start of every run. **Codex memories**, off by default, turn useful context from past chats into local files under `~/.codex/memories_v2/` (older setups: `memories/`). For memory that is searchable, shared across agents or kept on a server, add a hook-based plugin such as Hindsight.

[Codex](https://github.com/openai/codex) is OpenAI's coding agent for the terminal, IDE and ChatGPT desktop app. Each session starts with an empty context window, so anything Codex should know must come back in from a file or a tool. Facts below come from OpenAI's [Codex memories docs](https://learn.chatgpt.com/docs/customization/memories) and [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md), checked 13 October 2026 and again on 7 December 2026, and from the Codex source and release notes up to 0.177.1. The newest stable release is 0.177.3 (11 December 2026, 23:26 UTC, from the GitHub releases API read 12 December); 0.177.1 (11 December, 05:52 UTC), 0.177.0 (00:32 UTC), 0.176.1 (04:46 UTC) and 0.176.0 (10 December) came before it. On 12 December the source at tag `rust-v0.177.3` was read again: the six memory defaults and the two default models are the same as in 0.177.1, and the 0.177.3 notes name no memory change (they make GPT-6.3 Astra the default model in the bundled catalog). The 0.177.1 and 0.176.1 release pages carry only a changelog link, no notes. On 11 December the source at tag `rust-v0.177.1` was read again (it matches 0.177.0 on every value below): `DEFAULT_MEMORIES_MAX_ROLLOUTS_PER_STARTUP` is 2 and `DEFAULT_MEMORIES_MAX_ROLLOUT_AGE_DAYS` is 10 in `codex-rs/config/src/types.rs`, and the extraction and consolidation defaults are `gpt-6-luna` and `gpt-6.1-terra` in `codex-rs/model-provider/src/provider.rs`. So the code still differs from the reference table below. Its release notes name no change to Codex memories. The notes for 0.167.1 to 0.174.0 (read 4, 7 and 9 December) have one memory line, in 0.171.0: the bundled Memory session hook is trusted without saved hashes (row in the table below); the notes do not say what that hook does. The newest prerelease on 11 December was `rust-v0.178.0-alpha.3` (11 Dec, 03:19 UTC, GitHub release list); its source was not read, and prereleases are not used here. OpenAI's memories page was read again on 7, 9 and 11 December 2026 (its Markdown copy at learn.chatgpt.com/docs/customization/memories.md): the delete, `/memories`, storage and tool-assisted-chat wording below matches it, and it names no numeric limits. The 9 December read added the `dual_write` and fresh-profile wording in the table and the migration paragraph. For Claude Code, Cursor and Copilot, see [AI coding agent memory](/articles/ai-coding-agent-memory/). For the two tools side by side (instruction files, defaults, skill folders), see [Claude Code vs Codex](/articles/claude-code-vs-codex/), and for Cursor's rules see [Codex vs Cursor](/articles/codex-vs-cursor/).

## What is Codex memory?

**Codex memory is what Codex carries into a new session so it does not start from zero: AGENTS.md instruction files that you write and commit, and generated memory files that Codex builds in the background from eligible past chats. Instructions are rules; memories are a recall layer that may or may not be there.**

OpenAI draws the line plainly: "Keep required team guidance in `AGENTS.md` or checked-in documentation," and "treat memories as a helpful recall layer, not as the only source for rules that must always apply."

| | AGENTS.md | Codex memories |
|---|---|---|
| Who writes it | You | Codex, in the background |
| Where | `~/.codex/AGENTS.md` plus files in your repo | `~/.codex/memories_v2/` (older setups: `memories/`) |
| Default | Always read if present | Off |
| Edit by hand? | Yes, it's the point | No: OpenAI calls it "generated state" |
| Shared with the team | Yes, via git | No, local to one machine |
| Size limit | 32 KiB combined (`project_doc_max_bytes`) | None published |

## How Codex loads AGENTS.md

Codex rebuilds its instruction chain on every run:

1. **Global file.** In the Codex home (`~/.codex`, or `CODEX_HOME`), Codex reads `AGENTS.override.md` if it exists, else `AGENTS.md`. Only the first non-empty file counts at this level.
2. **Project files.** From the project root (usually the git root) down to the current directory, Codex checks each directory for `AGENTS.override.md`, then `AGENTS.md`, then any names in `project_doc_fallback_filenames`. It takes at most one file per directory.
3. **Merge.** Files join root-first, separated by blank lines. Files closer to your working directory come later, so they win on conflicts.
4. **Cap.** Empty files are skipped, and Codex stops adding files once the total reaches `project_doc_max_bytes`, 32 KiB by default.

To use another file name, set `project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]` in `~/.codex/config.toml` and restart. To see what loaded, the guide suggests asking Codex directly: `codex --ask-for-approval never "Summarize the current instructions."` For a step-by-step guide to writing the file, see [Codex AGENTS.md](/articles/codex-agents-md/).

AGENTS.md is an open format that Cursor, Copilot's coding agent, Gemini CLI and others read too, so one file can serve several agents. Claude Code reads it when there is no CLAUDE.md; details in [Claude Code memory](/articles/claude-code-memory/).

## How Codex memories work

Codex memories are off by default. Turn them on in either place:

- **ChatGPT desktop app:** Settings > Personalization > **Enable Codex memories** (per machine).
- **CLI config:** in `~/.codex/config.toml`:

```toml
[features]
memories = true
```

Once on, Codex turns eligible past chats into files under `~/.codex/memories_v2/` (older setups: `memories/`): summaries, durable entries, recent inputs and supporting evidence. Generation runs **in the background**, not at the end of each chat. Codex waits until a chat has been idle long enough, skips active or short-lived sessions, and skips a pass when your remaining rate limit is below a threshold. Secrets are redacted from generated fields, though the docs still say "Don't store secrets in memories." During the v1-to-v2 migration, the docs add, a new local chat with memories on can read `memories/` and write to both folders, even on a fresh profile; the desktop app checks both folders.

The `/memories` command (desktop app and CLI) sets, for the current chat only, whether it can use existing memories and whether it can feed new ones. To wipe everything on one machine, open **Settings > Personalization** in the desktop app and select **Delete Codex memories**, then confirm. It also clears Computer History on that machine, when that feature is there.

### Memory config keys

| Key | What it controls |
|---|---|
| `memories.generate_memories` | Whether new chats can become memory inputs |
| `memories.use_memories` | Whether existing memories are injected into new sessions |
| `memories.disable_on_external_context` | When `true`, keeps chats that used MCP tools, web search or tool search out of memory. Default `false`. The older name `memories.no_memories_if_mcp_or_web_search` is still accepted. The desktop app's switch for this is Allow memories from tool-assisted chats |
| `memories.min_rate_limit_remaining_percent` | Minimum rate limit left before generation starts |
| `memories.extract_model` | Model for per-chat extraction; `gpt-6-luna` by default since 0.167.0 (was `gpt-5.6-luna`). OpenAI's config reference names the key but not this default; the default comes from Codex's source |
| `memories.consolidation_model` | Model for the global consolidation pass; `gpt-6.1-terra` by default since 0.167.0 (was `gpt-5.6-terra`). Same source note as above |
| `memories.consolidation_service_tier` | Service tier for the consolidation pass, `"default"` (Standard) unless set; since 0.166.0 |

For every other `config.toml` key, with its allowed values and where the file is read from, see the [Codex CLI config reference](/articles/codex-cli-config-reference/).

OpenAI's memories page ([read 11 Dec 2026](https://learn.chatgpt.com/docs/customization/memories)) says that during the migration, a new local chat with memories on can read from `memories/` and write to both folders, even on a fresh profile. Setting `memories.dual_write = false` keeps even a fresh profile on v1.

### Default limits (read 6, 7, 9, 10 and 11 December 2026)

The two sources disagree on two numbers. OpenAI's [config reference](https://learn.chatgpt.com/docs/config-file/config-reference), read 6, 7 and 9 December, gives the defaults in its text. The Codex source, `codex-rs/config/src/types.rs` at tag `rust-v0.177.1` (the newest stable release, 11 December 2026, read 11 December), sets the same six values as the table below. So the two sources still differ, and we could not settle which one a running Codex uses. On 11 December 2026 we downloaded `types.rs` at that tag and matched the six numeric defaults in the source column against it (6, 2, 10, 30, 256 and 25): all six match. OpenAI's memories page names none of these numbers.

| Key | OpenAI config reference | Codex source, rust-v0.177.1 | What it means |
|---|---|---|---|
| `min_rollout_idle_hours` | 6 (clamped 1 to 48) | 6 | A chat must sit idle this long before it can become a memory |
| `max_rollouts_per_startup` | 16 (capped at 128) | 2 | Past chats processed per pass |
| `max_rollout_age_days` | 30 (clamped 0 to 90) | 10 | Chats older than this are not used |
| `max_unused_days` | 30 (clamped 0 to 365) | 30 | A memory unused this long drops out of consolidation |
| `max_raw_memories_for_consolidation` | 256 (capped at 4096) | 256 | Recent raw memories kept for the global pass |
| `min_rate_limit_remaining_percent` | 25 (clamped 0 to 100) | 25 | Generation is skipped if less than this share of your rate limit is left |
| `dedicated_tools` | not listed | Named in the source, default off | When true, the model gets dedicated memory tools |
| `memories.version` | v2 for a fresh home, v1 if `~/.codex/memories/` already exists; `memories.dual_write = false` also keeps a fresh home on v1 (OpenAI's memories page, read 9 Dec) | not checked | Picks the memory pipeline: `v1` or `v2` (see below) |

So with defaults, a busy week of chats can take several passes to show up in memory: 16 chats per pass at most in the reference, 2 in the source, and each chat must be idle for at least six hours.

### What changed in October to December 2026

| Version (date) | Memory change | Source |
|---|---|---|
| 0.177.3 (11 Dec, 23:26 UTC) | Stable. Notes: GPT-6.3 Astra becomes the default model in the bundled catalog; no memory change. Memory defaults in its source unchanged ([rust-v0.177.3 release](https://github.com/openai/codex/releases/tag/rust-v0.177.3), read 12 Dec) |
| 0.177.1 (11 Dec, 05:52 UTC) | Stable patch. Its release page has a changelog link only; the memory defaults in its source match 0.177.0 | [rust-v0.177.1 release](https://github.com/openai/codex/releases/tag/rust-v0.177.1), GitHub releases API, read 11 Dec |
| 0.177.0 (11 Dec, 00:32 UTC) | Stable release. Its notes have no memory change; the one compaction fix sends queued steering messages in the first request after auto-compaction | [rust-v0.177.0 release](https://github.com/openai/codex/releases/tag/rust-v0.177.0), GitHub releases API, read 11 Dec |
| 0.176.0 (10 Dec, 19:55 UTC) | No memory change in the notes; only compaction items (web search instructions, a retry policy, audio history size) | [0.176.0 release](https://github.com/openai/codex/releases/tag/rust-v0.176.0), read 10 Dec |
| 0.171.0 (20 Nov) | The bundled Memory session hook is trusted without saved hashes ([PR #62112](https://github.com/openai/codex/pull/62112)); the release notes do not say what the hook does | Release notes, read 9 Dec |
| 0.167.0 (6 Nov) | Default memory models move to `gpt-6-luna` (extraction) and `gpt-6.1-terra` (consolidation), from `gpt-5.6-luna` and `gpt-5.6-terra` | [PR #58091](https://github.com/openai/codex/pull/58091) |
| 0.167.0 (6 Nov) | Context-size estimates now count retained output from failed responses and responses with no usage data, so automatic compaction isn't delayed | [PR #58404](https://github.com/openai/codex/pull/58404) |
| 0.166.0 (29 Oct) | Consolidation gets its own service tier (Standard by default) instead of inheriting the session's | [PR #57568](https://github.com/openai/codex/pull/57568) |
| 0.166.0 (29 Oct) | Memory baseline snapshots capped at 10 MiB per file and rebuilt when broken, without losing memory files | [PR #57240](https://github.com/openai/codex/pull/57240) |
| 0.166.0 (29 Oct) | Resumed and forked chats no longer count reasoning tokens twice, so they don't compact too early | [PR #57839](https://github.com/openai/codex/pull/57839) |
| 0.165.0 (27 Oct) | v2 is the default pipeline for profiles with no v1 memory folder | [PR #56211](https://github.com/openai/codex/pull/56211) |
| 0.165.0 (27 Oct) | Claude Code memory files can be imported into v2 | [PR #56414](https://github.com/openai/codex/pull/56414) |
| 0.165.0 (27 Oct) | Imports and consolidation lock the memory folder, so they can't half-overwrite each other | [PR #56462](https://github.com/openai/codex/pull/56462) |
| 0.164.0 (23 Oct) | v2 pipeline added behind `memories.version`, with `dual_write` | [PR #55262](https://github.com/openai/codex/pull/55262) |
| 0.163.0 (15 Oct) | Memory reads run in parallel with other read-only tools | [PR #52245](https://github.com/openai/codex/pull/52245) |

- **Newer default models for memory (0.167.0).** The models Codex picks when you don't set `memories.extract_model` or `memories.consolidation_model` are constants in `codex-rs/model-provider/src/provider.rs`. 0.167.0 moves per-chat extraction from `gpt-5.6-luna` to `gpt-6-luna` and the global consolidation pass from `gpt-5.6-terra` to `gpt-6.1-terra`, "when the provider does not require a backend-specific model ID" ([PR #58091](https://github.com/openai/codex/pull/58091), merged 29 October). Extraction and consolidation use different models, so the two config keys matter separately.
- **Compaction counts failed responses too (0.167.0).** Output kept from a failed response, or from one that came back without token usage, used to be left out of the context estimate, so automatic compaction could run late while reasoning piled up. Codex now tracks the point in history that the last usable usage report covered and estimates everything added after it ([PR #58404](https://github.com/openai/codex/pull/58404)). Like the 0.166.0 resume fix below, this is about the context window, not memory files.
- **Consolidation stops using your fast tier (0.166.0).** Before, the background consolidation pass ran on the same service tier as the chat that started it, so a session on a priority ("fast") tier also ran consolidation on it. Now `memories.consolidation_service_tier` sets it apart, and it defaults to `"default"`, the Standard tier. Set it to `"flex"` or `"priority"` to change that; `"fast"` is read as `"priority"` ([PR #57568](https://github.com/openai/codex/pull/57568)).
- **Safer memory snapshots (0.166.0).** Codex keeps a baseline snapshot of the memory folder to see what changed since the last consolidation. Baseline files are now capped at 10 MiB, oversized files are skipped, and a missing, outdated or broken baseline is replaced by an empty one, so existing memory files count as new input to consolidation instead of being treated as already processed. A cross-process lock stops two Codex processes from updating the baseline at once ([PR #57240](https://github.com/openai/codex/pull/57240)).
- **Less early compaction after resume (0.166.0).** Resuming or forking a chat used to lose a flag that said the token count already included reasoning. Codex then counted reasoning twice and could compact the context too early. The flag is now saved with the chat ([PR #57839](https://github.com/openai/codex/pull/57839)). This is about the context window, not memories, but it means a resumed chat keeps more of its history.
- **v2 is now the default for new users (0.165.0).** If memories are on and `~/.codex/memories/` does not exist, Codex picks v2 and runs only the v2 pipeline. Anyone who already has a v1 memory folder stays on v1, and an explicit `memories.version` or `memories.dual_write = false` still wins ([PR #56211](https://github.com/openai/codex/pull/56211)). The v2 store lives in `~/.codex/memories_v2/`.
- **Import from Claude Code (0.165.0).** Codex's import from Claude Code now covers memory: it copies every Markdown file in `~/.claude/projects/<project>/memory/` into Codex memories, then queues a consolidation pass that reads each project's `MEMORY.md` first and keeps the other files as detail to read when needed ([PR #56414](https://github.com/openai/codex/pull/56414), source in `codex-rs/external-agent-migration`). Only Claude Code is a memory source; the Cursor import skips memory. It is a one-time copy, so the two tools still keep separate memories afterwards.
- **No more half-finished imports (0.165.0).** Imports and consolidation share a lock on the memory folder. An import that hits a running consolidation returns a "busy, retry" error instead of writing part of its files ([PR #56462](https://github.com/openai/codex/pull/56462)).
- **A second memory pipeline (v2, 0.164.0).** `memories.version` selects `v1` or `v2`. With `memories.dual_write = true` and v1 selected, Codex builds both, so v2 memories are ready when you switch; once v2 is selected, only v2 runs ([PR #55262](https://github.com/openai/codex/pull/55262), in 0.164.0). OpenAI hasn't documented what v2 does differently.
- **Bounded extraction input.** Extraction reads a chat newest-first and keeps up to 8 MiB of cleaned items, skipping malformed records and any record over 1 MiB ([PR #53940](https://github.com/openai/codex/pull/53940)). Very long chats lose their oldest part, not their newest.
- **14-day retention** for memory extension resources, up from 7 days, before pruning ([PR #54033](https://github.com/openai/codex/pull/54033)).
- **Parallel memory reads.** Since 0.163.0, memory listing, reading and searching run in parallel with other read-only tools such as skill reads and conversation-history search ([PR #52245](https://github.com/openai/codex/pull/52245)).

The extract-then-consolidate design is the same pattern described in [memory consolidation AI agents](/articles/memory-consolidation-ai-agents/), run locally on your own rate limit.

## Limits of Codex's built-in memory

The built-in layers cover rules and a light personal recall. They leave gaps that show up on long projects:

- **Search belongs to the model, not to you.** Codex can list, read and search its memories with internal tools, but you get no query of your own to ask "what did we decide about the cache last month?"
- **One machine, one agent.** The store is local to the machine, and Claude Code or Cursor on the same repo can't read it. Codex can import Claude Code's memory files once, but nothing flows back and the two drift apart after that.
- **Slow and partial by design.** With defaults, a chat waits 6 idle hours, at most 16 chats (reference) or 2 (source) are processed per pass, and chats older than 30 days (reference) or 10 days (source) are not used (see the table above).
- **Opt-in exclusions.** With `disable_on_external_context` on, chats that used MCP or web search never become memories.
- **Instructions are capped.** AGENTS.md past 32 KiB gets cut unless you raise the limit, and every byte costs tokens on every run.

Can Codex just search the raw history instead? A small October 2026 study, [MemoryTax](https://arxiv.org/abs/2610.29823) (Peng, Shanghai Jiao Tong University), gave Codex 0.159.2 one LoCoMo conversation as a file and asked 152 questions. With Claude Opus 5.5 driving it, Codex scored 98% ($25.41 for the run); with GPT-4o-mini it scored 28%: it opened the file for about three questions in four and otherwise answered from the question alone. The paper's own limits: one conversation, one run per cell, and a GPT-4o-mini judge. Checked 6 December 2026 against the paper (arXiv 2610.29823, by Zedong Peng, Shanghai Jiao Tong University): the 98%, $25.41 and 28% figures are in its section 3 and 5. It tests chat recall, not coding work, so it says little about remembering project decisions across weeks.

## Adding long-term memory to Codex

Codex CLI supports hooks and MCP servers, so external memory plugs in without changing how you work.

| | Codex memories | Hindsight | agentmemory |
|---|---|---|---|
| How it captures | Background pass over idle chats | Hooks: recall before each prompt, retain at stop | Its Codex plugin registers 6 lifecycle hooks and 17 skills (its README, read 6 Dec) |
| Where data lives | `~/.codex/memories_v2/` (older setups: `memories/`) | Hindsight Cloud, your own server or a local daemon | Local files, or Redis |
| Shared with other agents | No | Yes: one bank per repo, shared by Claude Code, Codex, Cursor CLI and others | Claude Code, Cursor, Gemini CLI and others |
| Search | Not exposed | Semantic + keyword + graph + time-range, reranked | BM25 + vector + graph, fused |
| License | Part of Codex | MIT | Apache 2.0 |
| Install | `memories = true` | `npx @vectorize-io/hindsight-coding-agents install codex` | `codex plugin marketplace add rohitg00/agentmemory`, then `codex plugin add agentmemory@agentmemory` |

[agentmemory](/articles/agentmemory/) is the light option: free, local, no LLM key. General MCP memory servers also work, listed in [AI memory MCP servers](/articles/ai-memory-mcp-server/).

## Where Hindsight fits

**[Hindsight](https://github.com/vectorize-io/hindsight)** is an MIT-licensed memory server from Vectorize. Its [Coding Agents integration](https://hindsight.vectorize.io/sdks/integrations/coding-agents) installs for Codex with one command. The installer adds three hooks to `~/.codex/hooks.json` and an MCP server entry to `config.toml`; Hindsight's docs say Codex needs `codex_hooks = true`; in OpenAI's config reference that flag sits under `[features]`, and is now called `features.hooks`, with `codex_hooks` kept as a deprecated alias, so either name works. It asks where memory should live: Hindsight Cloud, a self-hosted server, or a local `hindsight-embed` daemon on `127.0.0.1:9077`.

What it adds over Codex memories:

- **One memory per repo, across agents.** The default bank is `coding-agent::{gitProject}`, so Codex, Claude Code, Cursor CLI, Copilot CLI and 18 other supported agents share what they learn on the same repo. Unlike Codex 0.165.0's one-time import of Claude Code memory, the bank stays shared as both agents keep working.
- **Consolidation with evidence.** Retained sessions become facts with time and entities, then **observations**: beliefs with supporting quotes that are refined as new sessions add evidence.
- **Reasoned answers.** The package can inject a `reflect` answer before each prompt (its docs list an automatic session reflect with a 15-second default timeout), and the agent can call `hindsight_reflect` to answer "why did we drop Redis?" from many memories.
- **Long-history data.** It reports LongMemEval 94.6 and BEAM 10M 64.1 on its own site (Vectorize-run, on Vectorize's AMB harness); Mem0's own comparison page lists Mem0 at 48.6 on BEAM 10M. All of these are vendor-run numbers. Cognee's README self-reports 0.67 on BEAM 10M (67 on a 0 to 100 scale, "exploratory"), so Hindsight does not lead BEAM at every size.
- **Fewer corrections on coding tasks (Vectorize-run).** On AMB's sdebench, 61 real repository tasks with three runs each, Codex CLI (gpt-5.4-mini) needed 1.34 corrections per task without memory and 0.47 with Hindsight. Its agent cost per task fell from $0.577 to $0.276. Every run solved 60 or 61 of the 61 tasks either way, so memory did not change the success rate. The memory model was gemini-2.5-flash-lite. AMB is Vectorize's own benchmark, so this is their result, not an independent one. Source: Hindsight's Coding Agents page (read 6 December 2026); figures from Vectorize's AMB results API.
- **Model freedom.** 25+ LLM providers, including local ones (Ollama, LM Studio, llama.cpp). To run Codex CLI itself on a local model, see [codex ollama](/articles/codex-ollama/).
- **Memory comes back after compaction (package 0.9.0, 30 November 2026).** When Codex compacts a long chat, the hooks bring the relevant memories back, so the agent does not lose them. `sessionContext` can pin chosen pages or mental models at the start of each session. Vectorize's release notes say the hooks also stay fast when the server is slow or down, with lower hook time limits. Source: [What's new in Hindsight Coding Agents 0.9.0](https://hindsight.ai/oss/blog/2026/11/30/coding-agents-090), Hindsight blog, 30 November 2026 (checked 9 and 10 December 2026).

The limits: by default each retain calls an LLM, so writes cost more than Codex's built-in pass. The local daemon is used only if you pick that mode at install. The coding-benchmark dollar figures are agent costs. The benchmark lists memory cost on its own line: in its Gemma row, about $0.13 a task to store (ingest) and about $0.003 a task to query. The Codex row above (gemini-2.5-flash-lite) has no memory-cost figure in the source, so read the source before you quote a total. Memory did not raise the pass rate in that test. Recall injects context on every prompt, so set a lower `max_tokens` if you want each prompt smaller. For a solo developer whose AGENTS.md already holds what matters, it's more than you need. Comparisons with Mem0 are in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).

## How to choose

| If you need | Use |
|---|---|
| Rules every session must follow | AGENTS.md, committed to the repo |
| Light personal recall on one machine | Codex memories (`memories = true`) |
| Free, local session memory, no LLM key | agentmemory |
| Memory shared by Codex, Claude Code and other agents on a repo, with search and reasoning | Hindsight |
| Memory for a non-coding agent you build | See [how to give AI agents memory](/articles/ai-agent-long-term-memory/) |

Start with AGENTS.md. Turn on memories if you want Codex to pick up your habits. Add a memory server when the project outlives what a 32 KiB file and a background summary can hold, or when more than one agent works on the same code.


## FAQ

### Does OpenAI Codex have memory?

Yes, in two layers. AGENTS.md files hold instructions you write, and Codex loads them at the start of every run. Codex memories, off by default, turn useful context from past chats into local files under ~/.codex/memories_v2/ (older setups: memories/) that Codex can bring into later sessions.

### Is Codex memory the same as ChatGPT memory?

No. ChatGPT on the web uses ChatGPT memory, managed under Settings > Personalization in ChatGPT. Local Codex clients (the ChatGPT desktop app, the Codex CLI and the IDE extension) use a separate local memory store on one machine, with their own controls: Enable Codex memories, /memories and Delete Codex memories. The IDE extension uses the store of the Codex host it is connected to (OpenAI's memories page, read 11 December 2026). ChatGPT Work uses the account's memory settings and no local Codex store. On macOS, Computer History can feed the same desktop store, and Delete Codex memories also clears it on that machine. OpenAI's memories page, read 10 December 2026.

### How do I turn on Codex memories?

In the ChatGPT desktop app, open Settings > Personalization and turn on Enable Codex memories. In the CLI, add memories = true under [features] in ~/.codex/config.toml. The /memories command then controls, per chat, whether the chat uses or feeds memories.

### How do I use Codex memories?

Turn them on first: in the ChatGPT desktop app, Settings > Personalization > Enable Codex memories, or memories = true under [features] in config.toml. After that, Codex builds memories in the background from chats that have sat idle for 6 hours (default), and skips a pass when less than 25% of your rate limit is left. New sessions load existing memories unless memories.use_memories is false. Type /memories in a chat to choose whether that chat uses memories and whether it feeds new ones. Checked against OpenAI's memories page and config reference on 9 December 2026.

### Why don't my Codex memories update right away?

By default a chat must sit idle for 6 hours before it can become a memory, and generation pauses when less than 25% of your rate limit is left. Each pass takes up to 16 chats, according to OpenAI's config reference (max_rollouts_per_startup), but only 2 in the Codex source at rust-v0.177.1 (the newest stable release, read 11 December). Chats older than 30 days are skipped by the reference, 10 days in the source (max_rollout_age_days). We could not tell which one a running Codex uses, so measure it on your own chats. You can change all of these with the memories keys in config.toml. Checked 11 December 2026.

### Can Codex import Claude Code's memory?

Yes, since Codex 0.165.0 (27 October 2026). Codex's import from Claude Code copies the Markdown files in each ~/.claude/projects/<project>/memory/ folder into Codex memories and queues a consolidation pass that turns MEMORY.md into Codex memory entries. Cursor is not a supported memory source. It is a one-time copy, not a live sync. OpenAI's docs do not mention the import; this comes from Codex's own pull request #56414, checked 8 December 2026.

### Does Codex memory consolidation run on my fast (priority) tier?

Not since Codex 0.166.0 (29 October 2026). Consolidation used to inherit the chat's service tier. Now memories.consolidation_service_tier sets it and defaults to the Standard tier ("default"). Set it to "priority" (or "fast") or "flex" in config.toml to change it.

### Which model does Codex use to build memories?

Since Codex 0.167.0 (6 November 2026) the defaults are gpt-6-luna for per-chat extraction and gpt-6.1-terra for the global consolidation pass, when the provider does not need a backend-specific model ID. Before that they were gpt-5.6-luna and gpt-5.6-terra. memories.extract_model and memories.consolidation_model in config.toml override them.

### Can I add long-term memory to Codex beyond its built-in memories?

Yes. Hook-based memory servers plug into Codex CLI. Hindsight installs with npx @vectorize-io/hindsight-coding-agents install codex and keeps one memory bank per repository, shared with Claude Code and other agents. agentmemory (rohitg00) installs as a Codex plugin and runs locally.

### Does turning on Codex memories use more tokens?

Yes, in two places, but OpenAI gives no token count. Each chat that becomes a memory gets a model call (gpt-6-luna by default), and the global pass uses a second model (gpt-6.1-terra by default). Both run in the background and use your rate limit, and generation pauses when less than 25% is left. Memories Codex loads into a new session also take room in its context window. What costs tokens on every run is your AGENTS.md: Codex loads it each time, and it is cut at 32 KiB unless you raise the limit. Measure the rest on your own chats.

### How do I stop Codex from using or saving memories for one chat?

Type /memories in that chat, in the Codex CLI or the ChatGPT desktop app. It sets two things for that chat only: whether it can use existing memories, and whether it can feed new ones. Your global setting does not change. To turn memories off everywhere, clear Enable Codex memories in the desktop app, or set memories = false under [features] in config.toml. OpenAI's memories page does not say that either step deletes the chat itself.

### How do I erase a Codex chat and its memory?

Memory and chat are separate. To wipe the memories on one machine, open Settings > Personalization in the ChatGPT desktop app and select Delete Codex memories, then confirm. To keep one chat out of memory, type /memories in it and turn off feeding new memories. OpenAI's memories page does not say that deleting memories removes a chat's transcript, so do not assume it does. Checked 7 December 2026 against that page.

### How do I delete Codex memories?

In the ChatGPT desktop app, open Settings > Personalization and select Delete Codex memories, then confirm. It resets the memory store of that one machine. On that machine it also clears Computer History, when that feature is there. OpenAI's memories page gives this reset only for the desktop app; for the CLI it names no delete command, so do not assume one.

### Does agent memory work with Codex?

Yes, in two ways. Codex's built-in memories stay on one machine, and only Codex reads them. A hook-based plugin such as Hindsight, installed with npx @vectorize-io/hindsight-coding-agents install codex, keeps one memory bank per repository that Codex, Claude Code and other agents can share. agentmemory installs as a Codex plugin and runs locally. Checked 6 December 2026.

### What does the /memories command do in Codex?

It controls memory for the current chat only: whether that chat can use existing memories, and whether it can feed new ones. The ChatGPT desktop app and the Codex terminal interface both have it. Checked against OpenAI's memories page on 6 December 2026.

### How big can Codex AGENTS.md be?

Codex stops adding AGENTS.md files once their combined size reaches project_doc_max_bytes, which is 32 KiB (32,768 bytes) by default. To allow more, raise that key in config.toml. Files are joined from the root down, with blank lines between them. Source: OpenAI's AGENTS.md guide, read 6 December 2026.

### How do I check which AGENTS.md files Codex loaded?

Start Codex in the folder you work in and ask it: codex --ask-for-approval never "List the instruction sources you loaded." OpenAI's AGENTS.md guide expects it to name the global file first, then the repo-root AGENTS.md, then any closer override. Codex rebuilds this chain on every run, so restart it in the target folder rather than clearing a cache. If nothing loads, check that codex status shows the workspace root you expect. Checked 8 December 2026 against OpenAI's AGENTS.md guide.

### Where are Codex memory files stored?

Under your Codex home folder, which is ~/.codex by default. On Windows that is the .codex folder in your user profile, for example C:\Users\<you>\.codex, unless CODEX_HOME points somewhere else. A fresh home uses memories_v2/; an existing memories/ folder stays in use. The ChatGPT desktop app checks both folders. OpenAI's memories page gives ~/.codex and names no Windows path or memory.md file, so check the folder on your own machine. OpenAI calls these files generated state: you can read them when troubleshooting, but don't use hand edits as your main control. Codex redacts secrets from the generated fields, and you should still review them before you share your Codex home. Checked 7 December 2026.

### Do MCP tools or web search keep a Codex chat out of memory?

Not by default. The key memories.disable_on_external_context defaults to false, so a chat that used MCP tools, web search or tool search can still become a memory. Set it to true in config.toml to keep those chats out. In the ChatGPT desktop app the switch is Allow memories from tool-assisted chats, under Settings > Personalization; the docs do not say which way that switch starts. Checked 7 December 2026 against OpenAI's memories page and config reference.

