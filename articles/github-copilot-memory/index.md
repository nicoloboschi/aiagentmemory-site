# GitHub Copilot Memory: What It Stores and Where

> How GitHub Copilot Memory works after its October 2026 GA: repository facts, user preferences, voting and the 90-day expiry, the ten surfaces, including VS Code and Copilot Chat, Copilot dreaming, bulk import, and how to manage or replace it.

Source: https://aiagentmemory.org/articles/github-copilot-memory/ · Updated 2026-12-11 · aiagentmemory.org


**Yes, on paid Copilot plans.** Copilot Memory became generally available on 28 October 2026. It saves repository facts and your personal preferences, and a memory expires after 90 days unless it gets an upvote. Personal preferences are on by default on Pro, Pro+ and Max; on Business and Enterprise an admin has to turn them on. The VS Code default is disputed: GitHub's docs say off, VS Code's own memory page says on (both read 8 December 2026).

**Copilot Memory** is GitHub's automatic memory for Copilot's agentic features. It saves two things as Copilot works: **repository facts** (conventions, architecture decisions, build commands) and **user preferences**. Each fact stores citations to the code that supports it, Copilot revalidates those citations before using the fact, votes on whether it still holds, and anything that goes 90 days without an upvote expires.

It became **generally available on paid Copilot plans on 28 October 2026**, per GitHub's [changelog](https://github.blog/changelog/2026-10-28-github-intelligence-puts-your-code-context-and-history-to-work/), which lists the places it works (Copilot CLI, VS Code, the cloud agent, code review, Slack, Teams and GitHub Mobile) and introduces [Copilot dreaming](#copilot-dreaming-memory-curation-in-the-background) in public preview. Every fact below comes from GitHub's [Copilot Memory docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory), its how-to pages and that changelog, read on 9 November 2026. Re-checked on 10 December 2026: GitHub's Copilot Memory concepts page, read directly, still gives the 90-day default, the ten surfaces, the VS Code row ("Off. Enable the local setting") and the default table (user preferences enabled for Copilot Pro, Pro+ and Max). The changelog entries in the table below were read the same day. Re-checked on 9 December 2026 (GitHub's concepts, dreaming and personal-account pages, read by a second reader): the 90-day default, the ten surfaces and the plan table are unchanged; the dreaming page says dreaming is disabled by default, for personal memories and for personally owned repositories; GitHub's concepts page and personal-account page both say the VS Code setting is off by default. VS Code's own memory page did not open this run, so the VS Code entry stays disputed. The January 2026 engineering post was re-read for the evaluation figures. Re-checked on 6 December 2026: the docs give the same 90-day default and 7 to 180 day range, the same export limits, and now list ten surfaces. Re-checked on 8 December 2026 (GitHub's concepts page and dreaming page): the 90-day default, the 7 to 180 day range for repository facts, user preferences not configurable, the ten surfaces, the plan table (on for Pro, Pro+ and Max; off for Business and Enterprise until an owner enables it), the CLI commands, and no price for Copilot Memory itself; the dreaming page names GPT-6.1 Sol, excludes Copilot Pro and bills AI credits on every run. Re-checked on 7 December 2026: the same 90-day default, 7 to 180 day range, ten surfaces, SDK note (no list, edit or delete API) and app note (no in-app switch; the project Memory setting is separate). Re-checked on 5 December 2026: the docs still give a 90-day default and a 7 to 180 day setting for repository facts, and user preferences are not configurable. The how-to pages on creating and managing memories were read that day as well, and the examples and the "where to see memories" steps below come from them. Two numbers changed since this page was first written in October: the expiry went from 28 days to 90, the surface list went from four to eight, and on 6 December the docs listed ten. For how other agents handle the same problem, see [AI coding agent memory](/articles/ai-coding-agent-memory/).

## Numbers checked 6, 8, 10 and 11 December 2026

| Fact | Figure | Source (read 6, 8, 10 and 11 December 2026) |
|---|---|---|
| Expiry for a memory (default) | 90 days from creation or last upvote | GitHub's Copilot Memory concepts page |
| Expiry for repository facts (admin setting) | 7 to 180 days; the shorter of an org and enterprise setting applies | same |
| Expiry for user preferences | 90 days, not configurable | same |
| Surfaces that can use Copilot Memory | 10, listed on the concepts page | same |
| User preferences by plan | On for Copilot Pro, Pro+ and Max; off for Business and Enterprise until an organization enables it | same, plan table |
| VS Code default for chat.copilot.memory.enabled | Disputed: off (GitHub's per-surface table), on (VS Code's memory page) | both read 8 December 2026 |
| Export reuse (admins) | Reusable for two hours | Managing Copilot Memory for administrators |
| New exports (admins) | 10 an hour per enterprise or organization; reused exports don't count | same |

## Dated changes in 2026

GitHub's changelog entries for Copilot Memory, read on 10 December 2026. Dates are the day GitHub published each entry (UTC in the changelog). Entries are GitHub's own announcements, not independent tests.

| Date (2026) | What changed | Stage |
|---|---|---|
| 4 March | On by default for Copilot Pro and Pro+ | Public preview |
| 15 May | User preferences for Pro and Pro+ | Early access |
| 26 May | More controls for deletion, scope and the Copilot CLI | Changelog entry |
| 2 June | User preferences for Business and Enterprise, with admin controls | Public preview |
| 11 August | Copilot memory in GitHub Copilot for JetBrains | Changelog entry |
| 25 September | Agentic autofix uses Copilot Memory | Public preview |
| 28 October | Generally available on paid plans; Copilot dreaming in public preview | Generally available |

Sources: GitHub changelog entries at github.blog/changelog, 4 March, 15 May, 2 June, 26 May, 11 August, 25 September and the 28 October post. The 90-day default and the 7 to 180 day range are from the concepts page above, not from the changelog.

## What is Copilot Memory?

**Copilot Memory is a managed store of short, specific notes that Copilot writes about your repositories and about how you work. Copilot captures them while it does normal work, attaches citations to supporting code or to your own words, checks those citations against the current branch before reusing a note, upvotes or downvotes it on the result, and expires anything that goes 90 days without an upvote. You don't edit the notes by hand, though you can bulk-import prepared ones from the CLI.**

That design answers the usual complaint about agent memory: notes that were true once and quietly rot. GitHub's answer is to make every repository fact point at the code that justifies it, then recheck it. The docs are careful about the limit: the citation check is "a judgment Copilot makes, rather than a guarantee enforced by the system", so a rule you need followed every time belongs in custom instructions, not in memory.

## The two kinds of memory

| | Repository facts | User preferences |
|---|---|---|
| Example | "Build runs through `make ci`", a layering rule, an architecture decision | How you like Copilot to work with you, stated or implied |
| Who can use it | Everyone with read access to the repository who can use Copilot Memory, in that repository only | Only you, across all your repositories (and anyone who views a shared agent session where it appears) |
| Who can create it | Only users with **write access** to the repository | You |
| Who can delete it | Users with write access and user preferences enabled on their account | You; on Business and Enterprise, also an org or enterprise admin |
| Citations | Links to supporting code, revalidated against the current branch | May include direct quotes of what you said |
| Used in code review and autofix? | Yes | **No** |
| Expiry | 90 days without an upvote; admins can set 7 to 180 days | 90 days without an upvote, not configurable |
| Ownership on Business/Enterprise | The repository | Your billing entity (the org or enterprise that licenses you) |

Three details matter in practice. Repository facts can also come out of **pull requests closed without merging**, so a rejected approach can still teach Copilot something, which is why validation against the live codebase exists. Facts are **not pooled across an organization's repositories**, and forking a repository does not copy its memories to the fork. And if you hold Copilot licences from several organizations, you must pick a **default billing entity** in account settings before any memory is created at all; preferences stay owned by the entity that was active when they were made, and Copilot stops retrieving them if you move to a different licence.

Copilot also refuses to store some things. Per the docs, memories are scanned for secrets (tokens, keys, credentials) and rejected if one is found, memories containing recognized model-control tokens can be rejected as a prompt-injection defence, and Copilot is instructed not to store sensitive personal information or short-lived task instructions. How that compares with other systems is on [memory poisoning in AI agents](/articles/ai-memory-injection/).

## Where Copilot Memory works, and where it doesn't

GitHub's docs, read 6 December 2026, list ten surfaces: the **GitHub Copilot app**, **Copilot CLI**, **Copilot Chat**, **Copilot in Visual Studio Code**, **Copilot code review**, **Copilot cloud agent** (the agent that works on an issue and opens a pull request, including sessions started from Slack or Teams), **agentic autofix**, **Copilot in GitHub Mobile**, **Copilot in Slack** and **Copilot in Microsoft Teams**. The VS Code entry works through its own local setting, covered below. This page's first version listed eight and left out Copilot Chat. Until October the list was four items long and the IDE was not on it.

A memory captured by one surface can be used by another: something the cloud agent learns about database connections can inform code review later. Scope narrows per surface. All surfaces read repository facts; code review and agentic autofix **never apply user preferences**, so a personal preference won't change how your pull requests are reviewed. Some surfaces add a local switch that can only restrict, never override, your GitHub settings and policies:

| Surface | Local default | How to change it |
|---|---|---|
| Copilot CLI, interactive | On, follows your GitHub settings | `/memory off`, `/memory on`, or `"memory": false` in CLI user settings |
| Copilot CLI, programmatic (`copilot -p`) | **Off** | `--enable-memory` on each run |
| Visual Studio Code | **Disputed:** GitHub's table says off until you enable the local setting; VS Code's memory page says on by default (both read 8 Dec 2026) | `chat.copilot.memory.enabled` in VS Code settings |
| GitHub Copilot app | Follows your GitHub settings, where enabled for your account | No in-app toggle |
| Cloud agent, code review, autofix | Follow your GitHub and repository settings | Personal, repository and org settings |

Two things about the VS Code entry. GitHub's table lists VS Code as off until you enable the local setting, even when your GitHub settings allow memory. VS Code's own memory page says cloud memory is on by default there, with a check that the setting is on. We could not settle which one your version follows, so look at the setting. And it is separate from VS Code's own memory tool for local memory files, which keeps working either way. The Copilot app's project **Memory** setting is also a different feature: it stores per-project preferences across tasks, not the shared facts described here.

In the Copilot app and in interactive CLI sessions, Copilot can ask you to approve storing a memory. The cloud agent and code review don't ask. In the CLI only the root agent can call `store_memory` or `vote_memory`; subagents can read memories but not change them. Applications on the Copilot SDK can turn memory on when they create or resume a session, but the SDK has no API to list, edit or delete memories.

## Instruction files: the part that works in your editor

Copilot in VS Code reads persistent context from files in the repository and in your home directory. From the [VS Code custom instructions docs](https://code.visualstudio.com/docs/copilot/customization/custom-instructions):

- `AGENTS.md` at the repository root, enabled by `chat.useAgentsMdFile`. Nested `AGENTS.md` files are experimental and off by default (`chat.useNestedAgentsMdFiles`).
- `.github/copilot-instructions.md`, read by the Local harness when `github.copilot.chat.codeGeneration.useInstructionFiles` is on.
- `*.instructions.md` files under `.github/instructions/`, searched recursively, each able to declare an `applyTo` glob or a `description` so it loads only when relevant.
- `CLAUDE.md` at the root or in `.claude/`, plus `.claude/rules`, enabled by `chat.useClaudeMdFile`. `CLAUDE.local.md` stays local.
- Personal files: `~/.copilot/copilot-instructions.md` and `~/.copilot/instructions`.
- Organization-wide instructions from GitHub org settings, discovered when `github.copilot.chat.organizationInstructions.enabled` is set.

The docs are explicit that these sources are **additive** and that you should not rely on file order or precedence, because it differs by harness. If two files disagree, fix the files. This is procedural memory you own and review in a pull request, which is the opposite trade-off from the automatic store. Those two models are compared in [agent memory vs documentation](/articles/agent-memory-vs-documentation/). GitHub's own guidance, in the Copilot Memory docs, is to put rules that must always hold (a security requirement, a mandatory review step) in custom instructions and let memory carry "the accumulated detail that would otherwise make an instructions file long". Since October, [dreaming](#copilot-dreaming-memory-curation-in-the-background) can also propose edits to these files as pull requests.

## How memories are reinforced and expire

**Every memory carries an internal vote count and an expiry date. Copilot upvotes a memory it can validate and downvotes one it finds wrong or outdated; upvoted memories are more likely to be included in a prompt, and an upvote resets the memory's 90-day expiry clock.** Retrieval alone resets nothing. Votes are not displayed, but the settings pages list memories in vote order, so a memory sliding down the list is being downvoted.

| Rule | Repository facts | User preferences |
|---|---|---|
| Default expiry | 90 days from creation or last upvote | 90 days from creation or last upvote |
| Configurable | Yes: 7 to 180 days, set by an enterprise or organization owner | No, always the default |
| Org and enterprise both set a value | The shorter one applies | n/a |
| Changing the period | Doesn't re-date stored facts; each adopts the new period at its next upvote | n/a |
| Downvoted past a threshold | Hidden from the list, no longer used, deleted after a period of disuse | Same |
| "Forget this" in a prompt | Downvotes, does not delete; delete it in settings | Same |

Per the docs read on 9 November 2026, the default expiry period for Copilot Memory is 90 days; the public-preview docs and the March 2026 changelog said 28 days. For a team, the practical reading is that a build command Copilot keeps confirming lives for as long as the project does, while a decision nobody has acted on in three months quietly disappears, which is also how [memory decay](/articles/ai-memory-decay/) is meant to work. If your compliance rules need facts gone sooner, an organization owner can set repository retention down to 7 days under Copilot settings > Memory retention; that lever does not exist for personal preferences.

## How to turn it on, off and clean it up

1. **Check your own switch.** Profile picture > **Copilot settings** > Features > **Copilot Memory**, then Enabled or Disabled. It controls user preferences only. It is on by default on Pro, Pro+ and Max.
2. **Business and Enterprise plans need a policy first.** An admin enables user preferences; individual users can then opt out. Repository facts are a separate control: an organization's **Repository access** setting defaults to **All repositories**, so facts can be on while preferences are off, and vice versa. With licences from several orgs, the most restrictive policy wins.
3. **Review your preferences** at [github.com/settings/copilot/memory](https://github.com/settings/copilot/memory) and delete any you don't want. Memories Copilot has learned not to use are hidden from the list but may still be stored until they expire.
4. **Review repository facts** under Repository Settings > Copilot > Memory. Anyone with write access and preferences enabled on their account can read and delete them.
5. **Switch it off per repository.** A repository admin can disable repository facts in the repository's Copilot settings. After that, facts are neither saved nor read; existing facts are kept rather than deleted, and user preferences are untouched.
6. **In Copilot CLI**, use `/memory show`, `/memory on` and `/memory off`. The opt-out is saved per machine and survives changes to your GitHub setting. Non-interactive runs (`copilot -p "..."`) have memory off unless you pass `--enable-memory`. Turning memory off mid-conversation doesn't remove memories already in that conversation's context; start a new session.
7. **In VS Code**, check that `chat.copilot.memory.enabled` is on. GitHub's table says it is off until you enable the local setting; VS Code's memory page says Copilot Memory is on by default there. Check the setting rather than trust either default.
8. **Import memories in bulk** with `copilot memories import FILE --dry-run`, then without the flag. The file is JSONL, one object per line with `type`, `version`, `scope` (user, or a repository by host/owner/name), `subject`, `fact`, `reason` and `citations`. Conflicts fail per record unless you pass `--on-conflict skip`; rerunning a whole file after a partial failure can create duplicates. The import counts as approval, so no per-memory prompt, but secret scanning and permission checks still run.
9. **Admins on Business and Enterprise** can export preferences as JSONL or delete them, in bulk or per user. Exports are reusable for two hours, and new ones are capped at 10 an hour per enterprise or organization.

Since the [May 2026 changelog](https://github.blog/changelog/2026-05-26-copilot-memory-has-more-controls-for-deletion-scope-and-the-copilot-cli/), the `store_memory` permission prompt also says which kind of entry it is about to write: a user preference visible only to you, or a repository fact visible to every contributor. Read that prompt before approving, because the second one is a shared write. Memories that end up in a model's context count toward token usage and so toward AI credits.

## Copilot dreaming: memory curation in the background

**Copilot dreaming is a scheduled background job, in public preview since 28 October 2026, that reads your synced Copilot sessions and pull request review feedback and then curates memory: it adds, updates and deletes memories without asking, and proposes changes to checked-in instruction and skill files as pull requests.** GitHub's framing is that it "updates context, not the underlying AI model". You don't need a Copilot conversation open for it to run, and you can't start a run or edit its schedule, prompt or model.

| Dream type | What it reads | What it changes |
|---|---|---|
| Personal memory curation | Your eligible synced sessions and personal memories | Your personal memories; no instruction or skill files |
| Repository customization | Eligible repository sessions, code, memories and guidance | Repository memories directly; `.github/copilot-instructions.md`, `.github/instructions/**`, `.github/agents/**`, `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `REVIEW.md` and `.github/skills/**` via pull requests |
| Code review customization | Feedback on merged pull requests and current code | Internal guidance for future Copilot code reviews, no pull request |

Four constraints from the [dreaming docs](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-dreaming):

- **Opt-in at two levels.** The dreaming docs (read 9 December 2026) say dreaming is disabled by default, for personal memories and for personally owned repositories. Session syncing, which it needs, is on by default for Copilot CLI and the app. Individuals turn personal dreaming on under Copilot settings (hidden unless Copilot Memory is on) and repository dreaming per personally owned repository. In organizations an admin sets a policy (**Let organizations decide**, **Enabled everywhere**, **Disabled everywhere**), and members must still enable personal dreaming themselves. Removing a repository from Copilot Memory's repository selection turns off both memory and dreaming for it.
- **Model and plan.** The initial preview requires GPT-6.1 Sol to be allowed by policy, is not available on Copilot Pro, and does not support GitHub Enterprise Cloud with data residency (GitHub's Copilot Dreaming docs, read 6 December 2026). Code review customization doesn't yet support self-hosted runners.
- **Session syncing.** Personal and repository dreams need your CLI and Copilot app sessions synced to GitHub, which is on by default but gated by the org policy "Store local sessions in the Cloud" (at least **View from cloud**) and by `remoteExport` in `~/.copilot/settings.json`.
- **Cost.** Every run bills AI credits, including runs that change nothing and runs over inactive repositories. GitHub tells admins to set spending budgets before widening coverage, and notes there is no separate budget for dreaming itself.

Turning dreaming off stops future runs but does not undo its edits, close its pull requests or restore memories it deleted. Run results are visible only in the Copilot app's **Dreaming** tab, and that view is "not a complete activity history". Compared with the schemes on [memory consolidation for AI agents](/articles/memory-consolidation-ai-agents/), dreaming is unusual in that its output includes edits to the human-owned instruction files, not only to the machine-written store; Anthropic's take on the same idea is on [Claude dreaming](/articles/claude-dreaming-agent-memory/).

## Copilot Memory next to other coding agents

| Agent | Automatic memory | Default | Scope | Expiry |
|---|---|---|---|---|
| **GitHub Copilot** | Copilot Memory: repository facts + user preferences, citation-checked and voted | On for Pro, Pro+ and Max; admin policy for orgs; VS Code off until enabled | Server-side, shared per repository | 90 days without an upvote (7 to 180 for repository facts) |
| **Claude Code** | Auto memory in `~/.claude/projects/<project>/memory/` | On for local sessions | Machine-local | None; you prune it |
| **Codex** | Memories in `~/.codex/memories_v2/` (older setups: `memories/`) | Opt-in: `[features] memories = true` | Machine-local | Not stated on OpenAI's memories page (6 Dec 2026) |
| **Kiro** | Memory: notes carried from one chat session to the next | "Don't use" (the docs' default level; read 8 Dec 2026) | Machine-local (`~/.kiro/memories/`), or synced to your identity | Not stated |
| **Devin** | Memory: Markdown notes Devin saves as it works, in a git repository (`MEMORY.md` is the entry file) | On by default; an admin can change it for the organization (Devin's memory docs, read 9 Dec 2026) | Personal, per organization | Not stated |
| **Grok Build** (xAI) | Notes per project, plus a global set for preferences, written after each completed turn (xAI, 16 Sep 2026) | Not stated in the announcement | Per project; the announcement does not say whether notes are shared with a team | Not stated |

Copilot is the only one of these whose automatic memory is documented as **shared across a team by default**, **validated against the code** and, with dreaming on, curated by a scheduled job. Grok Build's announcement says nothing about sharing its notes or checking them against code. Its limits are different ones: the editor needs an opt-in setting, user preferences follow your billing entity rather than you, and the notes are short facts, not a searchable history of how a feature was built. Details per tool are in [Claude Code memory](/articles/claude-code-memory/), [Codex memory](/articles/codex-memory/), [Kiro memory](/articles/kiro-memory/) and [Devin memory](/articles/devin-memory/).

## When to add an external memory server

Copilot Memory covers the "what is true about this repo right now" layer. Teams usually reach for something else for two other jobs: **long history** (why a decision was made eight months ago) and **memory shared across tools**, when some developers use Copilot, others Claude Code or Codex.

[Hindsight](https://github.com/vectorize-io/hindsight) is one option, and it fits this reader for a specific reason: one package, `@vectorize-io/hindsight-coding-agents`, installs for GitHub Copilot CLI and other command-line agents, including Claude Code, Codex and Cursor. It keeps one memory bank per repository, shared by every agent on the team (Hindsight Coding Agents docs, read 12 November and 8 December 2026). Its coding-agents page (read 10 December 2026) lists GitHub Copilot CLI among the 22 agents it installs into. Its install name is `copilot-cli`: `npx @vectorize-io/hindsight-coding-agents install copilot-cli`. The hooks go in `~/.copilot/hooks/` and the MCP entry in `mcp-config.json`. `install all` covers every agent at once. Three things separate it here:

- **It consolidates instead of appending.** Related lessons merge into **observations**: beliefs that keep their supporting quotes and a proof count, refined as new sessions add evidence. `reflect` reasons over many memories to answer a question like "why did we drop the Redis cache?" Mental models are standing answers kept current in the background, so reading one is a database read. Hindsight's docs say consolidation runs "in the background" and give no schedule beyond that, so you can't tell when a merge happens.
- **Long histories are its biggest lead.** On the BEAM benchmark it scores **73.9 at 1M tokens against Mem0 Platform's 64.1**, and **64.1 at 10M against 48.6**. Those figures come from Mem0's own [comparison page](https://mem0.ai/compare/mem0-vs-hindsight), so they are not Hindsight's marketing. Mem0's page is vendor-run, and Hindsight's own rows are Vectorize-run AMB results, so neither is an independent audit. Other vendors report higher BEAM scores under their own settings: Cognee's README lists 0.79 at 100K and 0.67 at 10M on a 0-1 scale, so Hindsight does not lead BEAM at every size.
- **It can run on your Copilot subscription.** The MIT-licensed server includes every feature, including graph and temporal recall, and works with 25+ LLM providers, local Ollama included, or an existing Copilot, Claude or ChatGPT subscription instead of an API key.
- **Its coding-agent results are Vectorize's own, and they are not about Copilot.** In Hindsight's coding-agent benchmark (AMB sdebench: 61 repository tasks, three runs each, agents Claude Code, Codex CLI and opencode), memory did not change how many tasks were solved (60 to 61 of 61 either way), but corrections per task fell: Claude Code 0.85 to 0.36, Codex CLI 1.34 to 0.47, opencode 1.20 to 0.80 (Hindsight's coding-agents page, read 6 December 2026). Vectorize ran it, so it is not an independent test, and no Copilot run is published.

Three honest limits before you add it. It returns more context per retrieval than Mem0 by default: by Mem0's own figures, 23.9K to 43.6K tokens per retrieval against 6.7K, or 3.6x to 6.5x, so set a lower `max_tokens` if session prompts matter to you. Every write calls an LLM (retain and consolidation), so each saved lesson costs model calls. And it publishes **no compliance certifications**, which is a real gap next to a GitHub-managed feature if your code is covered by an audit. The token figures are from Mem0's comparison page, which is vendor-run. More in [Hindsight AI memory](/articles/ai-memory-hindsight/).


## FAQ

### What is GitHub Copilot memory?

GitHub's automatic memory for Copilot's agent features. It saves two kinds of note as Copilot works: repository facts (for example, a build command or a layering rule) and your personal preferences. A note expires after 90 days unless Copilot upvotes it. It became generally available on paid plans on 28 October 2026 (GitHub's changelog, read 9 December 2026).

### Does GitHub Copilot remember previous sessions?

Yes, on paid plans. Copilot Memory, generally available since 28 October 2026, saves repository facts and personal preferences automatically and reuses them in the Copilot app, Copilot CLI, Copilot Chat, VS Code, Copilot cloud agent, code review, agentic autofix, GitHub Mobile, Slack and Teams. The VS Code default is disputed: GitHub's docs say the chat.copilot.memory.enabled setting is off until you turn it on, while VS Code's own memory page says Copilot Memory is on by default there (both read 7 December 2026). Check the setting in your version.

### Is Copilot Memory on in VS Code by default?

The two vendor pages disagree. GitHub's Copilot Memory docs (read 8 December 2026) list Visual Studio Code as Off until you enable the local setting in their per-surface table. VS Code's own memory page (read 8 December 2026) says Copilot Memory is on by default in VS Code and only asks you to check that the setting is on, and that a setting you turned off stays off. Look at the setting in your own VS Code. VS Code's separate local store, chat.copilot.memory.local.enabled, is off by default: VS Code's settings reference (read 9 December 2026) lists it as experimental with default false. That reference does not list chat.copilot.memory.enabled, and VS Code's own Copilot Memory page could not be opened that day, so the cloud default stays open.

### What is repository memory in GitHub Copilot?

Repository memory is the set of repository facts Copilot keeps about one repository, such as its build command or a layering rule. Only users with write access can create them. Anyone with read access who can use Copilot Memory gets them in that repository, but only users with write access can see and delete them in the repository's settings. Facts are not pooled across an organization's repositories, and forking a repository does not copy them (GitHub's Copilot Memory docs, read 6 December 2026).

### How long does Copilot Memory keep a memory?

90 days by default, counted from when the memory was created or last upvoted by Copilot. Merely retrieving a memory does not reset the clock. Enterprise and organization owners can set the retention of repository facts anywhere from 7 to 180 days; user preferences always use the default. Downvoted memories stop being used and are deleted after a period of disuse.

### Does Copilot Memory work in every Copilot harness?

GitHub's Copilot Memory docs do not use the word 'harness', so we can't say which harness is meant. They list ten surfaces that can use Copilot Memory: the Copilot app, Copilot CLI, Copilot Chat, Copilot in VS Code, code review, the cloud agent, agentic autofix, Copilot in GitHub Mobile, Slack and Teams. The VS Code entry depends on its own setting, and code review and autofix never use personal preferences (GitHub's Copilot Memory docs, read 7 December 2026).

### Where do I delete Copilot memories?

Your own preferences are at github.com/settings/copilot/memory. Repository facts are under Repository Settings > Copilot > Memory, where a user with write access can delete them and an admin can switch Memory off for the repository. In Copilot CLI, /memory show, /memory on and /memory off control it per machine; non-interactive runs need --enable-memory. Asking Copilot to forget something only downvotes the memory, it does not delete it.

### What is Copilot dreaming?

A public-preview background job, announced 28 October 2026, that reviews your synced Copilot sessions and pull request feedback, then adds, updates and deletes memories on its own and proposes changes to checked-in instruction and skill files as pull requests. It is off by default, needs GPT-6.1 Sol allowed by policy, is not available on Copilot Pro, and every run spends AI credits, even runs that change nothing.

### How do I use GitHub Copilot Memory?

You don't need a command. Copilot saves memories on its own while it works, and you can ask it to remember something or state a preference. GitHub's docs say a request to remember does not guarantee that it will be stored. In Copilot CLI, /memory show, /memory on and /memory off control the local switch.

### What does the message 'Copilot refers to memory created' mean?

GitHub's Copilot Memory docs do not describe that message, so we can't say what it means. The nearest documented prompt is the approval request: in the Copilot app and in interactive CLI sessions, Copilot can ask you to approve storing a memory before it is saved.

### Where are Copilot memories stored, and where can I see them?

Shared memories are kept in GitHub's managed store, not as files in your repository. Your personal preferences are listed at github.com/settings/copilot/memory. Repository facts are under the repository's Copilot > Memory settings, for people with write access. The Copilot app has no screen for shared memories, and in the CLI /memory show links to the list on GitHub.

### What do Copilot memories look like?

GitHub's docs give these examples. A repository fact: 'this repository uses Vitest for unit tests', or 'api/openapi.gen.go is generated here. Edit openapi.yaml instead.' A user preference: 'Explain your changes before you apply them.'

### What changed in Copilot Memory in 2026?

The default expiry is now 90 days; the public-preview docs said 28. The dated steps, from GitHub's changelog (read 10 December 2026, table above): 4 March, on by default for Pro and Pro+ (public preview); 15 May, user preferences for Pro and Pro+ (early access); 26 May, more controls for deletion, scope and the Copilot CLI; 2 June, user preferences for Business and Enterprise (public preview, with admin controls); 11 August, JetBrains; 25 September, agentic autofix uses it (public preview); 28 October, generally available on paid plans, with dreaming in public preview. The changelog index read that day has no Copilot Memory entry after 28 October. The docs read on 6 December 2026 list ten surfaces, including Copilot Chat and Visual Studio Code.

### Does Copilot CLI have memories?

Yes. In interactive Copilot CLI sessions memory follows your GitHub settings and is on by default; type /memory off or /memory on to change it on that machine. Programmatic runs (copilot -p) have memory off unless you add --enable-memory to each run. GitHub's Copilot Memory docs, read 7 December 2026, list both.

### Does GitHub Copilot Memory cost extra?

The Copilot Memory docs we read on 7 December 2026 list no separate price for it. Memories that go into a model's context count toward token usage, so they can use AI credits, and the cost depends on the model and the tokens used. Copilot dreaming bills AI credits on every run, including runs that change nothing. GitHub's pricing for each model is on its models and pricing page.

### Is there a benchmark or evaluation for GitHub Copilot Memory?

Only GitHub's own internal tests, in its January 2026 engineering post (read 9 December 2026). With memory, code review precision rose 3% and recall 4% on GitHub's evaluation set, and the coding agent's pull request merge rate rose from 83% to 90% in an A/B test. GitHub gives no dataset size or absolute precision. Its test memories were seeded from historical tasks, and GitHub says that set over-represented memories from abandoned or closed branches. These are not independent results, and we found no published third-party benchmark of Copilot Memory.

### Does the Copilot SDK have memory?

Apps built on the Copilot SDK can turn Copilot Memory on when they create or resume a session. The SDK has no API to list, edit or delete memories; those are done in GitHub's settings (GitHub's Copilot Memory docs, read 7 December 2026).

### Where is memory in the GitHub Copilot app?

Shared memories have no screen in the Copilot app, and the app has no setting to turn Copilot Memory on; it depends on whether GitHub has made Copilot Memory available for your account. The app's Memory setting for a project is a different feature: it keeps per-project preferences across tasks. Your own preferences are listed at github.com/settings/copilot/memory, and repository facts are in the repository's Copilot settings (GitHub's Copilot Memory docs, read 7 December 2026).

### Can an admin export or delete a team's Copilot memories?

On Business and Enterprise plans, an admin can export user preferences as JSONL or delete them, in bulk or per user (GitHub's Copilot Memory docs, read 6 December 2026). An export can be reused for two hours, and new exports are capped at 10 an hour per enterprise or organization; reused exports don't count toward the cap (GitHub's admin docs, read 6 December 2026). Repository facts are a separate control: a repository admin can switch them off for one repository, and existing facts are kept, not deleted.

### Can I share Copilot memory with Claude Code or Codex?

Not with Copilot Memory itself. It works only inside the ten Copilot surfaces listed in GitHub's docs (read 6 December 2026). A separate option is Hindsight's coding-agents package, which installs for 22 CLI agents, including GitHub Copilot CLI, Claude Code and Codex CLI. Install Copilot CLI with `npx @vectorize-io/hindsight-coding-agents install copilot-cli`, or every agent with `install all`. It keeps one memory bank per repository, shared by every agent (Hindsight's coding-agents page, read 10 December 2026). Memory can live in Hindsight Cloud, a server you run, or a local daemon. Vectorize ran its coding-agent benchmark, and no run with Copilot is published.

