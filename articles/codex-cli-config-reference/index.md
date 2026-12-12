# Codex CLI Config Reference: config.toml Keys (2026)

> Where Codex CLI reads config.toml, which file wins, and the main keys people change: model, approval_policy, sandbox_mode, web_search, memories and MCP. Taken from OpenAI's config reference, checked 11 December 2026, with the config changes in releases 0.171.0 to 0.177.3 (checked 12 December 2026).

Source: https://aiagentmemory.org/articles/codex-cli-config-reference/ · Updated 2026-12-12 · aiagentmemory.org


**Codex CLI reads its settings from `config.toml`.** The main file is `~/.codex/config.toml`. Set a key there and every project uses it. Put a `.codex/config.toml` in a repo to change one project only. This page lists the keys people change most, their allowed values and defaults, using OpenAI's configuration reference (checked 2026-11-10, and re-read 4 to 10 December 2026 for the rows, memory keys, feature flags and precedence below). Built-in memories are one key group; the [Codex memory guide](/articles/codex-memory/) covers how they behave.

## What is the Codex CLI config file?

The Codex CLI config file is a TOML file that sets the model, approval rules, sandbox, web search, memories, MCP servers and lifecycle hooks. OpenAI's Config basics page says you copy only the keys you need into the file. Keys you leave out keep their built-in value, so a short file is normal.

## A minimal config.toml

Save this as `~/.codex/config.toml` to start. Each key is in the reference table below, and any key you leave out keeps its built-in value:

```toml
approval_policy = "on-request"   # Codex stops to ask before a command runs
sandbox_mode = "workspace-write" # commands may write inside the workspace
web_search = "cached"            # OpenAI's index, no live web access

[features]
memories = true                  # off by default; turns on Codex memories
```

## Where Codex reads config, in order

Codex resolves each value from the first place that sets it, highest first (from OpenAI's Config basics page):

| Rank | Source | Notes |
|---|---|---|
| 1 | Command-line `--config` overrides | Wins over everything else |
| 2 | Project `.codex/config.toml` | Closest to your folder wins; trusted projects only |
| 3 | Profile file from `--profile` | `~/.codex/<name>.config.toml` |
| 4 | User `~/.codex/config.toml` | Your defaults |
| 5 | Cloud-managed defaults | Only when your workspace delivers them |
| 6 | System `/etc/codex/config.toml` | Unix only, if present |
| 7 | Built-in defaults | The value used when nothing above sets the key |

An untrusted project skips its `.codex/` files, including project hooks and rules. User and system config still load.

## Key settings and their values

These are the keys from OpenAI's reference that people change most. Defaults are as the reference states them; where it gives none, the table says so.

| Key | Allowed values | What it does |
|---|---|---|
| `model` | model name, e.g. `gpt-6.2-sol` | The model for the session. The reference gives an example, not a default (example read 11 Dec 2026). |
| `review_model` | model name | Model for `/review`. Defaults to the session model. |
| `model_provider` | id from `model_providers` | Default `openai`. Built-in ids `openai`, `ollama` and `lmstudio` cannot be overridden. For running Codex on local models through Ollama, see [codex ollama](/articles/codex-ollama/). |
| `model_context_window` | number | Context tokens for the active model. |
| `approval_policy` | `on-request`, `never`, or a `granular` table | When Codex stops to ask before running a command. `untrusted` is unsupported; `on-failure` is deprecated. |
| `approvals_reviewer` | `user` or `auto_review` | Who answers the approval prompts that `on-request` or a granular policy raises. Default `user`; `auto_review` hands them to a reviewer subagent. Does not change what the sandbox allows (reference, read 11 Dec 2026). |
| `sandbox_mode` | `read-only`, `workspace-write`, `danger-full-access` | What commands may touch on disk and network. |
| `sandbox_workspace_write.network_access` | true or false | Allows outbound network inside the workspace sandbox. |
| `default_permissions` | `:read-only`, `:workspace`, `:danger-full-access`, or a custom name | Named permission profile. Do not combine it with `sandbox_mode`. |
| `windows.sandbox` | `mxc`, `elevated`, `unelevated` | Windows only: the sandbox that runs commands. `mxc` is the native one; `elevated` and `unelevated` are legacy setups. Explicit `mxc` fails when MXC is unavailable (reference, read 8 Dec 2026). The managed key `windows.allowed_sandbox_implementations` (admin setups only) is where Codex prefers `elevated` when both legacy modes are allowed and none is selected. |
| `web_search` | `disabled`, `cached`, `indexed`, `live` | Default `cached`. Full-access sandboxes default to `live`. |
| `model_reasoning_effort` | `low` to `ultra`, depending on model | Levels depend on the model and client. |
| `project_doc_max_bytes` | number | Largest `AGENTS.md` read into project instructions. |
| `project_doc_fallback_filenames` | array of strings | Other file names to try when `AGENTS.md` is missing. |
| `model_auto_compact_token_limit` | number | Token count that triggers automatic history compaction. Unset uses the model's own default. |
| `model_auto_compact_token_limit_scope` | `total` or `body_after_prefix` | Whether the auto-compaction limit counts the full active context (`total`, the default) or only growth after the carried compaction-window prefix (`body_after_prefix`). |
| `model_post_turn_compact_threshold_percent` | integer, 0 to 100 | Compacts history after a final response once active context reaches this share of the usable context window. Unset or 0 turns turn-end compaction off. The usual auto-compaction limits still apply. |
| `sandbox_workspace_write.writable_roots` | array of strings | Extra folders the agent may write to when `sandbox_mode` is `workspace-write`. |
| `oss_provider` | `lmstudio` or `ollama` | Local provider used by `--oss`. Unset, Codex asks. |
| `analytics.enabled` | true or false | `false` turns off the built-in metrics exporter for this machine or profile. |
| `check_for_update_on_startup` | true or false | Checks for updates at start. Set `false` only when updates are managed centrally. |
| `notify` | array of strings | Command run for notifications; it gets a JSON payload. |
| `file_opener` | `vscode`, `vscode-insiders`, `windsurf`, `cursor`, `none` | App used to open citations from Codex output. Default `vscode`. |
| `history.persistence` | `save-all` or `none` | Whether session transcripts are saved to `history.jsonl`. |
| `history.max_bytes` | number | Caps the history file size; the oldest entries go first. |
| `tool_output_token_limit` | number | Token budget for each stored tool output in history. |
| `model_verbosity` | `low`, `medium`, `high` | Verbosity override for GPT-5 models. Unset uses the model's own default. |
| `hide_agent_reasoning` | true or false | Hides reasoning events in the TUI and in `codex exec`. |
| `show_raw_agent_reasoning` | true or false | Shows raw reasoning text when the model sends it. |
| `features.memories` | true or false | Turns on Codex memories. Off by default. |
| `memories.use_memories` | true or false | When false, old memories are not injected into new sessions. Default true. |
| `memories.generate_memories` | true or false | When false, new threads are not used to make memories. Default true. |
| `mcp_servers` | table | One table per MCP server, named by id (`[mcp_servers.<id>]`), with its `command` or `url`. `enabled = false` turns one server off without deleting it. An admin's `requirements.toml` can allowlist servers; that is for managed setups only. |
| `hooks` | table | Lifecycle hooks inline in the file. The reference lists 14 events: `PreModelRequest`, `PostModelRequest`, `PreToolUse`, `PermissionRequest`, `PostToolUse`, `PreCompact`, `PostCompact`, `SessionStart`, `SessionEnd`, `SubagentStart`, `SubagentStop`, `UserPromptSubmit`, `Stop` and `Interrupt`. Command and MCP tool hooks run; prompt and agent hooks are parsed but skipped. |

## Defaults at a glance

The keys below have a default that OpenAI's reference or its AGENTS.md guide states (read 8 December 2026). Keys not listed either have no stated default or are unset until you set them.

| Key | Default | Source |
|---|---|---|
| `model_provider` | `openai` | Configuration reference |
| `web_search` | `cached` (an OpenAI-maintained index, no live pages); `live` under a full-access sandbox | Configuration reference |
| `file_opener` | `vscode` | Configuration reference |
| `project_doc_max_bytes` | 32 KiB for all AGENTS.md files together | Codex AGENTS.md guide |
| `oss_provider` | Unset: Codex asks which local provider to use with `--oss` | Configuration reference |
| `model_auto_compact_token_limit` | Unset: the model's own default | Configuration reference |
| `features.memories` | Off | Configuration reference |
| `features.multi_agent`, `features.goals`, `features.shell_tool` | On (stable) | Configuration reference |
| `features.view_image` | On | Configuration reference |
| `features.prevent_idle_sleep` | Off (experimental) | Configuration reference |
| `memories.use_memories`, `memories.generate_memories` | On, once `features.memories` is on | Configuration reference |

## Feature flags under `[features]`

The `[features]` table turns on or off parts of Codex. OpenAI's reference copy read on 11 December 2026 names 63 distinct `features.*` keys (counted by script in its Markdown copy, sub-keys included, the `features` table itself and the `<name>` placeholder left out). The 45 counted on 10 December did not match that copy, and earlier counts (68 on 8 December, 62 on 9 December) did not reproduce either, so do not quote any of them. These are the ones people ask about. The seven flags checked on 11 December (hooks, memories, multi_agent, prefer_mxc, view_image, personality, web_search) match the descriptions in the table:

| Flag | Type | What it does |
|---|---|---|
| `features.multi_agent` | true or false | Multi-agent tools (`spawn_agent`, `send_input`, `resume_agent`, `wait_agent`, `close_agent`). Stable, on by default. |
| `features.hooks` | true or false | Loads lifecycle hooks from `hooks.json` or inline `[hooks]`. `features.codex_hooks` is a deprecated alias. |
| `features.goals` | true or false | Persisted goals and automatic continuation. Stable, on by default. |
| `features.apps` | true or false | App (connector) integrations. Stable, on by default. Their traffic is not controlled by the sandboxed-command network proxy. |
| `features.shell_tool` | true or false | Command execution tools. Stable, on by default. |
| `features.unified_exec` | true or false | Resumable command execution. Stable on all platforms; user opt-outs are ignored. |
| `features.fast_mode` | true or false | Fast mode controls that the active model advertises. Stable, on by default. |
| `features.ultrafast_mode` | true or false | Ultrafast mode controls that the active model advertises. Stable, on by default. Separate from `features.fast_mode`. |
| `features.prefer_mxc` | true or false | Windows: use MXC for local commands when the device and policy allow it, otherwise keep your legacy `windows.sandbox` setup. Disabled by default in the standalone CLI; the desktop app can turn it on through rollout configuration (reference, 10 Dec 2026). |
| `features.view_image` | true or false | Built-in `view_image` tool for opening local images. Defaults to true. |
| `features.prevent_idle_sleep` | true or false | Keeps the machine awake while a turn runs. Experimental, off by default. |
| `features.web_search` | true or false | Deprecated legacy toggle. Use the top-level `web_search` key. |
| `features.personality` | true or false | Removed. Accepted for compatibility and ignored. |

Memories have their own flag, `features.memories`, covered below.

## Memory keys

Codex memories are on a separate switch, `features.memories`, which is off by default. The `memories` table sets how they work. The reference does not say in so many words that these keys do nothing while the switch is off; test that on your own install. The reference lists these defaults:

| Key | Default in the reference (read 8 Dec 2026) | What it does |
|---|---|---|
| `memories.version` | `v2` for a new home; `v1` if `$CODEX_HOME/memories/` exists | Which local memory store runs |
| `memories.generate_memories` | true | When false, new threads are not stored as memory inputs |
| `memories.use_memories` | true | When false, existing memories are not injected |
| `memories.min_rollout_idle_hours` | 6 (clamped 1 to 48) | Idle time before a thread can become a memory |
| `memories.max_rollout_age_days` | 30 (clamped 0 to 90) | Oldest threads considered |
| `memories.max_rollouts_per_startup` | 16 (capped at 128) | Candidates processed per startup pass |
| `memories.max_unused_days` | 30 (clamped 0 to 365) | Memories unused this long drop out of consolidation |
| `memories.max_raw_memories_for_consolidation` | 256 (capped at 4096) | Recent raw memories kept for the global pass |
| `memories.min_rate_limit_remaining_percent` | 25 (clamped 0 to 100) | Generation waits until this much of the rate limit is left |
| `memories.disable_on_external_context` | false | When true, threads that used MCP, web search or tool search stay out (old alias: `no_memories_if_mcp_or_web_search`) |
| `memories.consolidation_service_tier` | default (Standard) | Service tier for the global pass |
| `memories.dual_write` | not stated | With v1 selected, writes both stores; with v2 selected, only v2 is written |
| `memories.extract_model` | no default given | Optional model override for per-thread memory extraction |
| `memories.consolidation_model` | no default given | Optional model override for the global consolidation pass |

Checked against OpenAI's config reference on 4, 5, 6, 7, 8 and 9 December 2026: the defaults above still match. The 8 December read re-checked `web_search`, `analytics.enabled`, `oss_provider`, `history.persistence` and the memory keys, and added the two compaction keys. The reference text confirms that with v1 selected, `memories.dual_write` writes both stores, and with v2 selected only v2 is written. The live reference, read again on 11 December 2026, gives the same clamp ranges as the table: `memories.max_unused_days` 0 to 365, `memories.min_rollout_idle_hours` 1 to 48, `memories.max_rollout_age_days` 0 to 90, and `memories.consolidation_service_tier` defaults to `default` (Standard).
The memory extraction and consolidation models can be set with `memories.extract_model` and `memories.consolidation_model`, both listed in the reference on 11 December 2026 with no default given. Codex's own source picks `gpt-6-luna` and `gpt-6.1-terra` when they are unset; see [Codex memory](/articles/codex-memory/).

## Config changes in recent releases

Codex ships a stable release every few days, and some keys appear first in its release notes. This table lists the config-related lines in the stable releases from 0.171.0 to 0.177.3, read from the GitHub releases API on 12 December 2026. Pre-release builds such as 0.178.0-alpha.3 (11 December) are left out. Of these, only `tui.max_conversation_width` is in OpenAI's configuration reference copy (read 10 December). Check the reference again before you rely on the others.

| Release (date) | Change | Where |
|---|---|---|
| 0.177.3 (11 Dec 2026, 23:26 UTC) | Notes: GPT-6.3 Astra is the default model in the bundled catalog (also on Amazon Bedrock and Google Vertex AI); no config key named. Hides Persistent reasoning options on Bedrock and Vertex AI, and Fast mode on Vertex AI only (release notes, read 12 Dec) | Bundled model catalog; release notes (#67276) |
| 0.177.1 (11 Dec 2026, 05:52 UTC) | Patch release; its release page has a changelog link only, no notes | — |
| 0.177.0 (11 Dec 2026) | No config key in its feature or fix notes | — |
| 0.176.0 (10 Dec 2026) | Approval requests now go to you by default; automatic review is still set with `approvals_reviewer` | `config.toml` (#66480) |
| 0.175.0 (9 Dec 2026) | `tui.max_conversation_width` limits the width of conversations and the prompt box on wide terminals | `config.toml` (#65216) |
| 0.175.0 (9 Dec 2026) | `-c` / `--config` is deprecated and limited to legacy keys; other settings need a dedicated flag or `config.toml` | Command line (#65357) |
| 0.175.0 (9 Dec 2026) | Agent plugins can declare hooks in `plugin.json`, using the same approval flow as other hooks | `plugin.json` (#65316) |
| 0.174.0 (4 Dec 2026) | `features.tui_workspace` docks the task list beside a full-screen conversation on wide terminals | `[features]` |
| 0.173.0 (2 Dec 2026) | `features.daemon_updates = false` blocks scheduled and manual daemon updates | Managed `requirements.toml` or MDM policy (admins) |
| 0.172.0 (24 Nov 2026) | An approval reviewer can be set for each connected app tool | `config.toml` |
| 0.171.0 (20 Nov 2026) | The bundled Memory session hook is trusted without saved hashes; the notes do not say what the hook does | Memory (#62112) |

Older changes to the memory keys, such as the default memory models and the consolidation service tier, are in [Codex memory](/articles/codex-memory/#what-changed-in-october-to-december-2026).

## Custom model providers

Use `[model_providers.<id>]` to point Codex at another API. The main fields are `base_url`, `env_key` (the variable that holds the key), `wire_api` (only `responses` is supported), and retry settings. `request_max_retries` defaults to 4 and `stream_idle_timeout_ms` to 300000.

## Limits of this reference

- The reference is long (read as one page on 9 December 2026). This page covers only the keys above. Search the full page for anything else.
- Some keys are for managed or enterprise setups (`requirements.toml`, Work Cloud). They are not part of a personal config.
- Earlier third-party guides list keys that OpenAI's reference no longer names. Trust the reference.

## Where Hindsight fits

Codex's own memories keep short notes that the model writes from past threads. They are local and simple to switch off. Hindsight is a separate memory server that you run or host. It plugs into Codex through its Coding Agents package (`npx @vectorize-io/hindsight-coding-agents install codex`), which also covers Claude Code, Cursor, Copilot and other CLI agents with one memory bank per repo ([docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents)).

- **Where it leads:** on the BEAM 10M benchmark, Hindsight scored 64.1 against 48.6 for Mem0. Both figures are on Mem0's own comparison page, so they are vendor-run, not independent. Hindsight's own site reports LongMemEval S at 94.6 (a Vectorize-run AMB result).
- **Not the top at every size:** Cognee's README self-reports 0.67 on BEAM 10M ("exploratory"; on a 0 to 1 scale, so 67 on the 0 to 100 scale used here), which is above Hindsight's 64.1. So Hindsight does not lead BEAM at every size.
- **Config it writes:** `npx @vectorize-io/hindsight-coding-agents install codex` adds three hooks to `~/.codex/hooks.json` and an `[mcp_servers]` entry to `config.toml`. The hooks need `features.hooks = true` (the reference's name; `features.codex_hooks` is its deprecated alias). Hindsight's install page does not say where that flag is set, so check the file after install.
- **Open source:** the full server is MIT-licensed, including graph recall, consolidation and mental models. You can self-host it with Docker.
- **Codex memory after a compaction:** Coding Agents 0.9.0 (30 November 2026) brings Codex memory back after the context is compacted, and `sessionContext` pins pages and mental models at session start (Hindsight's release notes; Vectorize-run, not independent).
- **Limits:** by default Hindsight's writes call an LLM, so they cost more than Codex's built-in memories. Its recall returns more context per query by default: about 27K tokens per retrieval on BEAM 10M, against under 7K for Mem0 by Mem0's measurement (the gap is 3.6x to 6.5x across Mem0's benchmarks). Set the token budget lower if that is too much.

For a Codex-only setup with a small rule set, the built-in memories are enough. For long histories across tools, see [Hindsight's memory guide](/articles/ai-memory-hindsight/) and [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). For how the other coding agents keep memory, and the same Hindsight package for each, see [AI coding agent memory](/articles/ai-coding-agent-memory/).

## Related pages

- [Codex memory: AGENTS.md, memories and add-ons](/articles/codex-memory/) explains how the memory keys act at runtime.
- [Claude Code settings](/articles/claude-code-settings/) is the same kind of reference for Claude Code.
- [How to install Codex CLI](/articles/codex-cli-install/) covers the install commands for macOS, Windows and Linux, and sign-in.

## Sources

- OpenAI, [Codex configuration reference](https://developers.openai.com/codex/config-reference), read 2026-11-10 and 2026-12-08. On 2026-12-09 that URL redirects to [learn.chatgpt.com/docs/config-file/config-reference](https://learn.chatgpt.com/docs/config-file/config-reference), Re-read 10 December: a script checked every backticked key in the body against the reference text, and all appear except `features.tui_workspace` (release notes only). On 10 December the memories section was fetched again as text (learn.chatgpt.com config-reference Markdown): the defaults 6 hours, 16 chats, 30 days, 30 days, 256 and 25% are the same as in the table above. The memory defaults above match its values; the `features.*` defaults were read from a page summary, not verbatim, so re-check them before you quote one. On 11 December 2026 a script read the reference's `key:` list (514 entries) and checked every top-level, `[features]` and `[memories]` key named in the tables above: all exist, and `approvals_reviewer`, `memories.extract_model` and `memories.consolidation_model` were missing from the tables and are now added. The custom-provider defaults (`request_max_retries` 4, `stream_idle_timeout_ms` 300000) match the reference's `model_providers.<id>.*` entries. On 11 December 2026 the Markdown copy (learn.chatgpt.com/docs/config-file/config-reference.md) was downloaded again and searched: the memory defaults (6, 16, 30), `project_doc_max_bytes` (still no default given) and `tui.max_conversation_width` match; `features.tui_workspace` and `features.daemon_updates` are still absent.
- OpenAI, [Codex config basics](https://developers.openai.com/codex/config-basic), read 2026-11-10; precedence list and Windows sandbox section (`[windows]`, `prefer_mxc`) re-read 2026-12-08.
- OpenAI, [Codex AGENTS.md guide](https://developers.openai.com/codex/guides/agents-md), read 2026-12-08 (32 KiB default).
- OpenAI, [Codex release notes](https://github.com/openai/codex/releases), stable releases 0.171.0 to 0.175.0, read 9 December 2026 (GitHub release list). The config lines in the table above are quoted from those notes.
- Hindsight: [Coding Agents docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents) read 2026-11-12, and the Coding Agents 0.9.0 release (30 November 2026) from Hindsight's blog. BEAM and token figures from Mem0's [Hindsight comparison](https://mem0.ai/compare/mem0-vs-hindsight), re-read 2026-12-04.


## FAQ

### Where is the Codex CLI config file?

Your personal settings live in ~/.codex/config.toml. A project can add .codex/config.toml files, but Codex loads them only when you trust the project. On Unix, /etc/codex/config.toml is the system file.

### Which Codex config setting wins?

Command-line --config overrides win first, then project files (closest to the working folder wins), then a --profile file, then ~/.codex/config.toml, then cloud-managed defaults, then the system file. Check the precedence list in OpenAI's Config basics page before you debug a value.

### How do I turn on Codex memories?

Set features.memories = true under the [features] table in config.toml. It is off by default. Codex then uses memories.generate_memories and memories.use_memories, both on by default once the feature is on.

### What are the safe Codex approval and sandbox settings?

approval_policy accepts on-request or never, plus a granular table. sandbox_mode accepts read-only, workspace-write or danger-full-access. untrusted is no longer supported, and on-failure is deprecated.

### What is the default web search setting in Codex?

web_search defaults to cached: an OpenAI-maintained index with no live web access. live allows unrestricted retrieval, indexed allows outside access only when the search index gates it, and disabled removes the tool. A full-access sandbox such as --yolo defaults to live (OpenAI's configuration reference, read 8 December 2026).

### Which Codex config keys changed in the latest releases?

In Codex 0.176.0 (10 December 2026), approval requests go straight to you by default, and automatic review is set with approvals_reviewer. Codex 0.177.0 (11 December) lists no config key in its notes, and 0.177.1 (same day, a patch) has no notes at all. Before that, in 0.175.0 (9 December 2026), tui.max_conversation_width sets the width of the conversation on wide terminals, and -c / --config is deprecated for every key except the legacy ones, so put other settings in config.toml. Release 0.174.0 (4 December) added features.tui_workspace, and 0.173.0 (2 December) added features.daemon_updates = false for managed setups. The OpenAI reference copy read on 10 December has tui.max_conversation_width, but not features.tui_workspace or features.daemon_updates, so those two come from the release notes only. The full dated list is below.

### How long can an AGENTS.md file be in Codex?

All the AGENTS.md files Codex reads together are capped at project_doc_max_bytes, which is 32 KiB by default. Codex stops adding files once the total reaches the cap. Raise the limit in config.toml or split the guidance into nested folders (OpenAI's AGENTS.md guide, read 8 December 2026).

### Which lifecycle hooks can I set in Codex config.toml?

Put them in an inline [hooks] table or in hooks.json, with features.hooks turned on. The reference lists 14 events: PreModelRequest, PostModelRequest, PreToolUse, PermissionRequest, PostToolUse, PreCompact, PostCompact, SessionStart, SessionEnd, SubagentStart, SubagentStop, UserPromptSubmit, Stop and Interrupt. Command and MCP tool hooks run; prompt and agent hook handlers are parsed but skipped. Checked against OpenAI's configuration reference on 9 December 2026.

### Which config.toml keys make Codex CLI use Ollama?

Set oss_provider = "ollama" to make codex --oss use a local Ollama server. The reference reserves the built-in provider ids openai, ollama and lmstudio, so you cannot redefine them under [model_providers]. Full setup steps are in Codex with Ollama (OpenAI's configuration reference, read 8 December 2026).

### What are the default Codex memory limits in config.toml?

In OpenAI's config reference (read 9 December 2026): a chat must sit idle 6 hours before it can become a memory (allowed 1 to 48), chats older than 30 days are skipped (allowed 0 to 90), each startup pass handles 16 chats (capped at 128), memories unused for 30 days drop out (allowed 0 to 365), and generation waits until 25% of the rate limit is left. The Codex source at rust-v0.175.0 (read 9 December) and at rust-v0.177.3 (read 12 December) sets two of these lower (2 chats per pass, 10 days), so the reference and the code disagree. We could not tell which one a running Codex uses; the Codex memory guide has the detail.

### How do I pick the Windows sandbox in Codex CLI?

Set windows.sandbox under [windows] in config.toml to mxc, elevated or unelevated. OpenAI's config basics page (read 8 December 2026) suggests `[windows] sandbox = "elevated"` as the legacy fallback, with `[features] prefer_mxc = true` so Codex picks MXC when it is available. Use unelevated only when elevated setup is unavailable and your organization's policy allows it.

### Does Hindsight work with Codex CLI memory?

Yes, as an add-on. Hindsight's Coding Agents package installs into Codex with npx @vectorize-io/hindsight-coding-agents install codex and keeps one memory bank per repo. Since Coding Agents 0.9.0 (30 November 2026), Codex memory comes back after a compaction. Hindsight's benchmarks are its own runs, not independent tests.

