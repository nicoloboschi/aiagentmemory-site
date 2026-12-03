# Kiro Memory: How Kiro Remembers, Where Files Live (2026)

> How Kiro remembers across chats: its Memory feature, access levels, the ~/.kiro folder, sync, steering files, and where Hindsight fits. Kiro docs read 2026-12-03.

Source: https://aiagentmemory.org/articles/kiro-memory/ · Updated 2026-12-03 · aiagentmemory.org


**Short answer:** Kiro has its own memory. It saves short notes from past work and recalls them in later chats. The notes live in `~/.kiro/` on your machine. You can view them, delete them, export them or turn the feature off. If a rule must always apply, put it in a steering file instead. Hindsight's installer does not list Kiro, but a Hindsight bank can still reach it through Strands Stash (see below).

This page covers Kiro's own memory. For the same question on other coding agents, see [AI coding agent memory](/articles/ai-coding-agent-memory/) and [Claude Code memory](/articles/claude-code-memory/).

Sources, all read 3 December 2026: [Kiro memory docs](https://kiro.dev/docs/memory/), [Kiro steering docs](https://kiro.dev/docs/steering/), and Hindsight's [coding agents page](https://hindsight.vectorize.io/sdks/integrations/coding-agents) and [Strands Stash post](https://hindsight.ai/oss/blog/2026/12/01/strands-stash).

## How Kiro's memory works

Each memory is a record with a title, a description and content. It is not a copy of a past chat. Kiro creates or refines a memory while it works, and it can pull a matching one into a later session. The memory docs list the kinds of thing it keeps: repository commands and conventions, corrections, debugging findings, approaches already ruled out, and how you like to work.

| Setting | What it does | Version |
|---|---|---|
| Use and create new memories | Uses memories and creates new ones automatically or when you ask | IDE 1.5.11 and later |
| Use but don't create | Uses existing memories, never creates, updates or deletes them | IDE 1.5.11 and later |
| Don't use (default) | Neither uses nor changes memories | All versions |

Before IDE 1.5.11 the menu had four levels. Kiro's docs name them differently, so check the name your version shows.

## Where the files live

| Memory type | Location on your machine |
|---|---|
| Local-only memories | `~/.kiro/memories/` |
| Synced memories | `~/.kiro/identities/<user>/memories/` |

Memories are kept per user account, not per project. The IDE and the CLI on the same machine share them. Kiro can add or change memories only in a workspace you trust. In an untrusted workspace it can still read them.

## Review, delete, sync and export

- **Review:** in the IDE, open the Memories icon in the activity bar. The list can be filtered by type (preference or fact) and by repository.
- **Delete:** right-click a row, or open it and choose Delete. You can delete even with "Use but don't create" set.
- **Sync:** off by default. When you turn it on, your memories follow you to other devices you sign in to and to Kiro Web. Turning it on in the CLI turns it on everywhere on the account.
- **Export and import:** Kiro exports memories to a `.jsonl` file (`kiro-memories.jsonl`), and it can import a file from another assistant, such as Claude Code or Codex. Both work even when memory is off.

## Steering is separate

Steering files are rules you write. Workspace steering lives in `.kiro/steering/` in the project. Global steering lives in `~/.kiro/steering/` and applies to every project. Kiro's steering docs list AGENTS.md support on the IDE, CLI, Web and mobile surfaces. Use steering for rules that must always hold, and memory for things Kiro learns on its own.

## Where Hindsight fits

[Hindsight](https://github.com/vectorize-io/hindsight) has an installer for 22 coding agents, and Kiro is not on its list (checked 3 December 2026). Two routes are left:

- **Strands Stash** (`pipx install hindsight-stash`) mounts one Hindsight bank as a folder: `pages/` holds knowledge pages, and `memories/` holds observations grouped by topic. Kiro can read the folder with ls, cat and grep, and `stash search` finds pages by meaning. It needs a Hindsight Cloud key or your own server.
- **Limit:** we have not tested Strands Stash with Kiro. Kiro keeps its own memory too, so decide which one holds your facts before you turn both on, or the two will overlap.

Hindsight is the stronger choice when the memory must be shared across several agents or stored on your own server. Kiro's built-in memory is simpler: local memory needs no server, and only sync needs a Kiro account. Try it first.


## FAQ

### How does Kiro remember things?

Kiro's Memory feature saves records with a title, a description and content, taken from past work, and recalls the relevant ones in later chats. A record is a note, not a copy of the conversation. Turn it on or off with an access level in the Memories view.

### Where does Kiro store its memory?

On your machine, in ~/.kiro/memories/ for local-only memories, and in ~/.kiro/identities/<user>/memories/ for memories that sync to your Kiro account. Memories are kept per user account, not per project, and the IDE and CLI share them.

### Can Hindsight be the memory for Kiro?

Not with Hindsight's installer. Its Coding Agents package does not list Kiro (checked 3 December 2026). A Hindsight bank can still reach Kiro through the Strands Stash plugin, which mounts the bank as a folder that Kiro can read with ls, cat and grep. We have not tested that setup with Kiro.

### What is the difference between Kiro memory and steering?

Memory is what Kiro learns and recalls on its own. Steering is a set of rules you write in .kiro/steering/ or ~/.kiro/steering/, which Kiro follows every time. Kiro's docs say that if a rule must always apply, write it in steering.

