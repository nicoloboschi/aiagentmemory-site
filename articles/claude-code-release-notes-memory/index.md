# Claude Code Release Notes: Memory and Context Changes (2026)

> Claude Code releases 2.1.311 to 2.1.346 (Oct 26 to Dec 11, 2026) and the changes to CLAUDE.md, MEMORY.md, compaction, transcripts and /context. Updated with each release.

Source: https://aiagentmemory.org/articles/claude-code-release-notes-memory/ · Updated 2026-12-12 · aiagentmemory.org


## What are the Claude Code release notes for memory?

Claude Code's memory is made of files (CLAUDE.md, MEMORY.md, rules) plus compaction, which shortens a long
conversation when it nears the context limit. This page tracks the release notes that change how those parts
behave. It covers the 11 newest GitHub releases, read on 2026-11-13, and skips releases that touch no memory
or context behavior. Read again on 2026-12-05 for v2.1.335 to v2.1.337, on 2026-12-08 for v2.1.339, and on 2026-12-09 for v2.1.340, and on 2026-12-10 for v2.1.341 (published 9 Dec 2026, 20:25 UTC) and v2.1.345 (published 10 Dec 2026, 22:04 UTC).

## Memory-related changes by version

| Version | Date | Change that matters for memory |
|---|---|---|
| 2.1.346 | 2026-12-11 (19:54 UTC) | Context: background MCP tool results over 50,000 characters are now saved to a file to use less context (a tool can raise the limit with `anthropic/maxResultSizeChars`). Fixed: long conversations no longer fail with "Prompt is too long" after a large CLAUDE.md change; after you turn Ultracode off, a compacted conversation no longer keeps starting workflows; after Esc on `/compact`, Claude no longer ignores your next message. No change to auto memory. |
| 2.1.345 | 2026-12-10 (22:04 UTC) | Auto memory: turning it off also stops saving in an open conversation (fixed); Claude can again act on a go-ahead you asked it to remember, such as "always push after you commit", without asking each time (changed). Fixed `CLAUDE.md` not read when a SessionStart hook creates it; fixed high memory use at each prompt in sessions that edit very large files. Versions 2.1.342 to 2.1.344 have no GitHub release entry at read time (10 Dec), so no memory change is claimed for them |
| 2.1.341 | 2026-12-09 | Compaction: `/compact`, auto-compact and `/rewind` now write the summary directly, without a draft first (faster). Fixed compaction failing in conversations with many large images, and "Autocompact is thrashing" in turns that read many large files. Fixed resumed `claude -p` sessions sometimes missing earlier messages. "Fixed memory growing by a gigabyte" in this release is RAM, not the memory files |
| 2.1.340 | 2026-12-08 | Added a warning when `claude -p` can't save its transcript. Skills, commands and agents from a project or plugin no longer load when their frontmatter is over 64 KB; `/status` names the file. "Improved memory use" in this release means RAM, not the memory files |
| 2.1.339 | 2026-12-07 | Windows: a worktree in VS Code now uses the main checkout's trust, auto memory and MCP servers, so servers added in a worktree must be added again. Fixed `CLAUDE.md` imports of Markdown files not loading when a comma or period follows them. Improved memory use in folders with very many files, such as a home folder |
| 2.1.337 | 2026-12-04 | Fixed Claude losing the git branch and status after a compaction in folders where `git status` is slow. Fixed messages from before a compaction disappearing in fullscreen mode after returning from the agents view, `/tui` or a resume. Fixed read-only side chats in the desktop app's Code tab telling Claude that CLAUDE.md and rules files were gone. Fixed cloud sessions losing the messages since the last compaction after an earlier message ran again on a restart |
| 2.1.336 | 2026-12-03 | Added a line that says when automatic compaction gives up. Fixed CLAUDE.md edits being missed by the next message after a `/btw` asked right after resuming in VS Code or Desktop. Fixed the status line's `used_percentage` to count against the auto-compact window, like `/context`. Fixed the one-time auto-compact prompt coming back at each launch when `~/.claude.json` is read-only. Fixed a resumed conversation sometimes missing its last messages after a crash or kill (Anthropic API sessions with no feature flags). Other "memory" lines in the notes are about RAM use, not Claude's memory. |
| 2.1.335 | 2026-12-03 | Fixed `/import` destroying an existing CLAUDE.md that is not saved as UTF-8. Fixed `/memory` not leading to CLAUDE.md files in the VS Code extension: the Memory dialog now has an Instructions row. The "Autocompact is thrashing" error now names instruction files such as CLAUDE.md when they take up most of the context. Fixed a running command's result missing from the transcript when `claude -p` is stopped with SIGTERM. |
| 2.1.334 | 2026-12-01 | Fixed `/compact` and auto-compact sometimes keeping the model's draft notes in front of the conversation summary. Fixed `/context` counting the compact buffer as used space when auto-compact is off. Fixed `/memory` naming `~/.claude/CLAUDE.md` when `CLAUDE_CONFIG_DIR` points elsewhere. Fixed needless auto-compaction after a response hit the output limit. Changed auto-compact's automatic setting to about 400K on most current 1M models; it is rolling out and is on now only for third-party providers or with telemetry off. |
| 2.1.333 | 2026-11-30 | No memory change in the notes. Added REVIEW.md support to `/code-review`: local reviews follow the root REVIEW.md on the default branch. Other items are about plugins (mods), the PowerShell parser, gateway errors and self-hosted runners. |
| 2.1.332 | 2026-11-25 | Fixed CLAUDE.md and rules files being sent to the model a second time, in most cases, after a session moves into a worktree under `.claude/worktrees` or is resumed there. Fixed compaction failing when a summary ran past the output limit: after three cut-off replies, the last try asks for a shorter summary. Fixed turns ending in "Prompt is too long" after repeated auto-compaction failures. |
| 2.1.331 | 2026-11-23 | Fixed `/compact` and auto-compact sometimes losing part of the summary when it quoted certain XML tags. Fixed Stop hooks that read the transcript missing the last reply in Claude Desktop; SubagentStop hooks now wait for it too. |
| 2.1.330 | 2026-11-20 | Fixed link reference definitions being dropped from CLAUDE.md and memory files that contain an HTML comment. Fixed Claude Code freezing for up to several minutes right after compacting a very long conversation. Fixed `/context` undercounting system tools in Code Mode before Claude's first reply. Fixed Code Mode not restoring a file that a script had read after Esc and `/compact`. |
| 2.1.329 | 2026-11-19 | Fixed `/code-review` stopping at a permission prompt, on most models, to look for a `~/.claude/CLAUDE.md` that doesn't exist. Fixed sessions started from a pre-warmed process ignoring the `autoCompactWindow` setting in the project's `.claude/settings.json`. Fixed `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` staying in effect in a running session after it is removed from settings.json. |
| 2.1.328 | 2026-11-19 | Fixed automatic compaction reusing the session's earlier system prompt instead of rebuilding it the way `/compact` does. Fixed a resumed cloud session sometimes losing its compaction summary or recent messages when a message was saved late. Changed `/code-review` on most models to report only bugs and CLAUDE.md violations; run `/simplify` for reuse, simplification and efficiency cleanups. |
| 2.1.327 | 2026-11-17 | Fixed a compaction right after a reply cut at the output token limit losing that reply's tool call and its result. Fixed Edit refusing "File has not been read yet" after a compaction, for unchanged files outside the project that Claude had read in full. Fixed in-process agent teammates on another model compacting at the lead's context limit; they now use their own limit and model. Improved the reminder after compaction about a finished subagent: if its output file can't be read, Claude is told to ask it with `SendMessage`. Fixed `claudeMdExcludes` patterns on Windows not matching a path whose drive letter has the other case. |
| 2.1.326 | 2026-11-16 | Fixed compaction on Bedrock, Vertex and Foundry, and with telemetry turned off, sometimes replying to a message instead of summarizing, or leaving Claude's last reply out of the summary. Changed automatic compaction in plan mode to use the model that answers you (such as Opus with `opusplan`), so it can cost more. Fixed `/memory` opening a read-only file with no warning that changes may not save. Fixed saved memories not listed in the VS Code Memory dialog when the memory folder held symlink loops. |
| 2.1.325 | 2026-11-13 | Fixed recent turns sometimes going missing from a resumed session after Claude Code stopped without a clean exit. Fixed long sessions on many third-party gateways and Foundry failing with a context length error every turn instead of compacting. `CLAUDE_CODE_MAX_CONTEXT_TOKENS` now also sets the window for model IDs that start with `claude-` but are not recognized. |
| 2.1.323 | 2026-11-12 | Fixed running `/compact` again, or after `/context`, summarizing away a message Claude had not answered yet. Fixed subagent transcripts and large tool results being saved apart from the session's transcript after entering a worktree. |
| 2.1.322 | 2026-11-10 | Fast mode on Vertex. No memory change. |
| 2.1.321 | 2026-11-09 | Fixed new messages not saved, and `claude -p` and SDK sessions hanging, when memory ran out while the transcript was read. `claude -p` on Linux now exits 1 (not 0) when an NFS export loses transcript lines. Fixed auto mode losing a background subagent's report when the conversation was compacted. |
| 2.1.319 | 2026-11-06 | `/context` no longer sends its full visual grid to Claude on every later turn. Its table keeps the 10 largest rows per list. `/rename` now warns when the name cannot be saved to the transcript. |
| 2.1.318 | 2026-11-04 | Fixed idle compaction replacing a conversation with a reply that was not a summary. Removed the fix that kept earlier thinking when resuming old conversations (that thinking can now be dropped). |
| 2.1.317 | 2026-11-03 | Fixed "Prompt is too long" after automatic compaction when a very large CLAUDE.md had changed since it was last sent. Fixed very long conversations losing their earlier summary when compaction had to shorten its own request. |
| 2.1.316 | 2026-10-31 | Fixed `/model <id>` not warning when the model is unknown. Auto-compact then assumes a 200K context window. Fixed the SDK not loading the CLAUDE.md of a directory outside the working folder. |
| 2.1.314 | 2026-10-30 | Added idle compaction to VS Code and the Claude Desktop Code tab: a conversation over 200K tokens that sits idle is summarized, and the summary is used on your next message if the prompt cache has expired. Each PreCompact hook's output is now cut at 10,000 characters. |
| 2.1.312 | 2026-10-27 | Fixed Claude overwriting a very large CLAUDE.md, rules file or @-included file after reading only its start. Write now asks Claude to read the whole file or edit it in place. |
| 2.1.311 | 2026-10-26 | Fixed Claude seeing stale MEMORY.md and CLAUDE.md content right after automatic compaction, when those files had been edited earlier in the session. Fixed freezes caused by a very long list item in CLAUDE.md. |

Version 2.1.322 has no memory change. The GitHub list has no release numbered 2.1.313 or 2.1.315.

## What the changes mean in practice

**CLAUDE.md and MEMORY.md after compaction.** Three releases fixed the same problem from different sides:
Claude could see old file content after compaction (2.1.311), a very large CLAUDE.md could cause a
"Prompt is too long" error after compaction (2.1.317), and a large file could be overwritten after only
partly being read (2.1.312). If you keep a long CLAUDE.md, update to 2.1.317 or later.

**Compaction.** Idle compaction is new in 2.1.314. It runs on a conversation left idle past 200K tokens, so
the next message starts from a summary. Two fixes followed in 2.1.317 and 2.1.318 for summaries that were lost
or replaced with a non-summary reply. Compaction is still lossy: a summary keeps what the model judges
important, so facts you need later belong in CLAUDE.md or an outside memory store.

**Transcripts and resume.** Several fixes (2.1.317, 2.1.321) stop sessions from losing transcript lines
when a disk, NFS export or quota runs out. Before 2.1.317 some of these runs exited with code 0, so a script
could not tell the write had failed. Now they print an error and exit 1.

**/context.** The 2.1.319 change keeps `/context` short. It matters if you check how much of the window
your files take up.

## Where Hindsight fits

Claude Code's built-in memory is the files and compaction above. Hindsight is a separate memory server.
Its Claude Code setup is the `@vectorize-io/hindsight-coding-agents` npm package, so Claude Code can save and recall facts outside the context window.
Setup and the plugin's behavior are in [Claude Code memory](/articles/claude-code-memory/).

The release notes do not mention Hindsight. The claims below come from Hindsight's own material, not from
Claude Code's changelog:

- Hindsight scored 94.6 on LongMemEval S and 73.9 on BEAM 1M, both on Vectorize's own site (vendor-run,
  not independent). Mem0's comparison page reports Hindsight at 64.1 on BEAM 10M against Mem0's 48.6, with
  both numbers from Mem0's own page.
- Hindsight's server is MIT-licensed and includes the full feature set. Self-hosting is free.
- The limits matter. Hindsight returns more context per recall than Mem0 by default: about 27K tokens for
  BEAM 10M, against under 7K for Mem0 on the same test (Mem0's measurement). Writes also cost more, because
  retain and consolidation call an LLM. Set `max_tokens` lower if the context is too large for your task.

For a project with a short CLAUDE.md, the built-in files are enough. Hindsight helps more when a project runs
for months and its facts no longer fit in one file. Compare
[Claude Code memory](/articles/claude-code-memory/) and [Codex memory](/articles/codex-memory/) for the other
coding agents.

## How this page is kept current

Each new Claude Code release gets a row in the table, or a note that it has no memory change. Version
numbers and dates come from the GitHub release. Release notes are a summary the vendor writes, so check the
full notes before you rely on a single line here.

Sources: [anthropics/claude-code releases](https://github.com/anthropics/claude-code/releases) (read 2026-11-11);
[Hindsight on GitHub](https://github.com/vectorize-io/hindsight).


## FAQ

### What changed in Claude Code memory recently?

From v2.1.311 to v2.1.330 (October 26 to November 20, 2026), Claude Code fixed stale MEMORY.md and CLAUDE.md content after compaction, stopped overwriting large CLAUDE.md files after reading only part of them, added idle compaction in VS Code and Claude Desktop, and made /context shorter. The table below lists each change with its version.

### Where do I read the Claude Code release notes?

The official notes are on the anthropics/claude-code GitHub releases page. This page copies only the lines that touch memory, compaction, transcripts and context, and gives the version and date for each.

