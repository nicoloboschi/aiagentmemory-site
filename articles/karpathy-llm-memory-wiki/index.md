# Obsidian Memory for AI Agents (2026): Karpathy's LLM Wiki

> Obsidian as AI agent memory, checked 12 Dec 2026: a Markdown wiki the agent writes (Karpathy's LLM Wiki), or a sync plugin that cites your notes.

Source: https://aiagentmemory.org/articles/llm-memory-obsidian/ · Updated 2026-12-12 · aiagentmemory.org


**As of 12 December 2026, yes: Obsidian can be an AI agent's memory, in two ways.** Either the agent writes and keeps a folder of linked Markdown notes that you read in Obsidian, or a memory server syncs your vault and answers questions with citations to your notes. The best-known version of the first is **Andrej Karpathy's LLM Wiki**, a gist published on April 4, 2026. You drop sources into a folder, the agent compiles them into wiki pages, and both of you read the wiki instead of re-searching raw documents.

This page explains what Karpathy actually proposed, how to set it up with Obsidian, the tools that help it scale, and when a memory server fits better. The main source is Karpathy's [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f). We re-read it on 12 December 2026, along with Basic Memory's latest release (v1.1.0, 6 December 2026), the Hindsight Obsidian plugin's latest release (0.4.1, 24 November 2026, GitHub API read 9 December) and Hindsight's latest release (v1.3.2, 10 December 2026, GitHub API read 10 December).

## What is Karpathy's LLM Wiki?

**The LLM Wiki is a pattern where an LLM agent incrementally builds and maintains a persistent, interlinked Markdown wiki from source documents you collect. Knowledge is compiled once and kept current, rather than retrieved from raw text on every question. Obsidian is the viewer; the agent does the writing.**

Karpathy's one-line summary in the gist: "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase." He calls the wiki "a persistent, compounding artifact."

The gist is an "idea file," not code. Karpathy says it's deliberately abstract so you can paste it into your own agent and have it build a version for your domain. That's why many slightly different implementations exist.

## The three layers

| Layer | Who writes it | What it holds |
|---|---|---|
| **Raw sources** | You | Articles, papers, transcripts, images. Immutable; the LLM reads but never edits them |
| **The wiki** | The LLM | Summaries, entity and concept pages, comparisons, an overview. "You read it; the LLM writes it." |
| **The schema** | You and the LLM, over time | A config file like `CLAUDE.md` or `AGENTS.md` that sets structure, conventions and workflows |

Two special files keep it navigable:

- **`index.md`**: a catalog of every page with a link and a one-line summary. The agent reads it first when answering a question. Karpathy says this works well at moderate scale without embedding-based RAG.
- **`log.md`**: an append-only record of ingests, queries and lint passes, with greppable headings like `## [2026-04-02] ingest | Article Title`.

## The three operations

1. **Ingest.** Add one source. The agent reads it, discusses takeaways with you, writes a summary page, updates the index, revises related pages and appends to the log. Karpathy says one source may touch 10 to 15 pages, and he prefers ingesting one at a time.
2. **Query.** Ask a question. The agent reads the index and relevant pages and answers with citations. Good answers get filed back into the wiki, so exploration compounds.
3. **Lint.** Periodically, the agent checks for contradictions, stale claims, orphan pages, missing concepts and missing cross-references.

Karpathy's argument for why this works: knowledge bases fail on maintenance, because "the maintenance burden grows faster than the value." LLMs do the bookkeeping at near-zero cost. He links it to Vannevar Bush's 1945 Memex: "The part he couldn't solve was who does the maintenance. The LLM handles that."

## How to set it up with Obsidian

A minimal setup, following the gist:

1. **Create a vault** and add folders: `raw/` for sources, `wiki/` for pages.
2. **Write a schema file** (`CLAUDE.md` or `AGENTS.md`) at the root: page types, naming, link style (`[[wikilinks]]`), what goes in `index.md` and `log.md`, and the ingest, query and lint steps. Tell the agent never to edit `raw/`.
3. **Clip sources** with the Obsidian Web Clipper extension, which saves web articles as Markdown. Karpathy also binds a hotkey to download attachments so images are stored locally.
4. **Run a coding agent in the vault folder.** Claude Code, Codex or any agent that reads and writes files will work, because the schema file is the same kind of instruction file they already load; see [AI coding agent memory](/articles/ai-coding-agent-memory/). For Codex, name the schema file `AGENTS.md` so it loads on every run ([how Codex loads AGENTS.md](/articles/codex-memory/)).
5. **Browse in Obsidian.** Graph view shows hubs and orphan pages. Dataview can build tables from page frontmatter, and Marp turns pages into slides.
6. **Commit to git.** The wiki is a repo of Markdown, so you get history and can review what the agent changed.

Ingest one source, read what changed, correct the schema, repeat. The schema co-evolves with you.

### A small lint script

The lint step can be partly mechanical. This stdlib Python script finds broken `[[wikilinks]]` and orphan pages that nothing links to, which you can hand to the agent as a to-do list:

```python
import re
import sys
from pathlib import Path

LINK = re.compile(r"\[\[([^\]|#]+)")

def lint(wiki_dir: str) -> None:
    pages = {p.stem: p for p in Path(wiki_dir).rglob("*.md")}
    linked = set()
    for name, path in pages.items():
        for target in LINK.findall(path.read_text(encoding="utf-8")):
            target = target.strip()
            linked.add(target)
            if target not in pages:
                print(f"broken link: {name} -> {target}")
    for name in sorted(set(pages) - linked - {"index", "log"}):
        print(f"orphan page: {name}")

if __name__ == "__main__":
    lint(sys.argv[1] if len(sys.argv) > 1 else "wiki")
```

## How the options compare (checked 11 December 2026)

Each row comes from that project's own README, docs or release page. The date in each row says when we read it. Stars for the three GitHub repos are from each repo's GitHub page on 11 December 2026 at about 16:05 UTC (the API was rate-limited that day). Latest releases, read the same day from GitHub's latest-release links: Basic Memory v1.1.0 (6 Dec), qmd v2.9.0 (18 Nov), and Hindsight v1.3.2; the Obsidian plugin is 0.4.1 (24 Nov). Re-read 11 December on the GitHub release pages: Basic Memory v1.1.0, Obsidian plugin 0.4.1 and Hindsight v1.3.2 are still the top releases. GitHub's API was rate-limited that evening, so the star counts stay as read at 16:05 UTC. Re-read 12 December 2026 (GitHub API, about 03:35 UTC): the Basic Memory, qmd and plugin star counts in the table below are from that pull, and the three latest releases are unchanged (Basic Memory v1.1.0, qmd v2.9.0, plugin 0.4.1).

| Option | Who writes the notes | How it finds notes | License, latest release, stars |
|---|---|---|---|
| Karpathy's LLM Wiki (the pattern) | The agent, from sources you put in `raw/` | `index.md` first; a search tool such as qmd past moderate scale | No code: an "idea file" in the gist |
| [Basic Memory](https://github.com/basicmachines-co/basic-memory) | The agent, through MCP tools such as `bm_write` and `bm_edit` | Full-text and vector search on a local SQLite index | AGPL-3.0; v1.1.0 (6 Dec 2026); 4,914 stars (12 Dec 2026), last push 12 Dec 2026 |
| [qmd](https://github.com/tobi/qmd) | Nobody: it is a search tool over your Markdown | BM25 keyword search, vector search and LLM reranking, on your device; `qmd mcp` for MCP | MIT; v2.9.0 (18 Nov 2026); 32,000 stars (12 Dec 2026) |
| [Obsidian CLI](https://obsidian.md/cli) | Any agent that can run a shell command | `obsidian search query="..."` on the running app | Obsidian's own; needs the current Obsidian installer, the Command line interface switch in Settings → General, and the app running (Obsidian's CLI page, read 12 Dec 2026) |
| [Hindsight's Obsidian plugin](https://github.com/vectorize-io/hindsight-obsidian) | You. The vault stays the source; the plugin syncs one way into a Hindsight bank | A chat panel answers with `reflect` and cites the notes it used; beta | Hindsight; plugin release 0.4.1 (24 Nov 2026); repo has 51 stars (GitHub API, 12 Dec 2026); last push 24 Nov 2026 (GitHub API, 10 Dec) |

**Where Hindsight leads here:** the Hindsight server's README says it works with 25+ LLM providers and names Ollama, LM Studio and llama.cpp as fully local ones, so the server and its LLM calls can stay on your own machine (server README, checked 9 December 2026). The plugin's own README names no local provider. Its chat answers cite the source notes.

**Its limits for a vault:** the plugin is in beta; chat conversations are not stored by default, and turning that on creates memory outside your vault; by default each note goes through an LLM extraction step when it is retained, and consolidation runs another LLM pass in the background after each write (Hindsight's docs, checked 8 December 2026), so a large vault costs LLM calls at both steps. We have not tested it on a local model.

**A second option for reference notes.** If the vault is mostly finished reference text (manuals, specs, papers you clipped), a Hindsight knowledge bank can fit better than a memory bank. Hindsight's pricing page (hindsight.ai/pricing, read 7 December 2026) says knowledge banks take PDFs and other files as they are, and the Hindsight blog post on knowledge banks (24 November 2026) says no LLM reads them at ingest. Vectorize's own support-agent test (Vectorize-run, one run per setup) scored 85% with memory plus a linked knowledge bank, 75% with everything in memory and 71% with everything in documents. The same test put the LLM-call cost of filling the store at $0.95 with everything in memory and $0.34 with the manuals in a knowledge bank (Hindsight's blog, 24 November 2026; Vectorize-run). The limit, from the same Hindsight blog post on knowledge banks (24 November 2026): a knowledge bank does not learn about people or connect chats; that is the memory bank's job.

## Scaling past index.md

Karpathy's gist says the index "works surprisingly well at moderate scale (~100 sources, ~hundreds of pages)" without embeddings. Past that, a search tool helps. Options:

- **qmd.** Karpathy mentions [qmd](https://github.com/tobi/qmd), a local Markdown search engine with BM25, vector search and LLM reranking, all on-device. It has a CLI and an MCP server (`qmd mcp`) with tools like `query` and `get`.
- **Obsidian CLI.** Obsidian has an official command-line interface that talks to the running app: `obsidian search query="..."`, `obsidian read`, `obsidian create`. An agent can call it from a shell. Obsidian's help page, read 12 December 2026, says it needs the current Obsidian installer, the Command line interface switch in Settings → General, and the Obsidian app running. Our 6 December read of a web copy said the CLI was in early access; the 12 December page does not say that, so the older copy is superseded.
- **Basic Memory.** An AGPL-3.0 MCP server that stores notes as Markdown with an SQLite index. Point Obsidian at its folder and both see the same files. Version 1.0 (29 October 2026) renamed its MCP tools to `bm_write`, `bm_read`, `bm_search` and so on, so older prompts that call `write_note` need updating. Version 1.1.0 (6 December 2026) split `bm_project` and `bm_schema` into one tool per operation, so prompts that call those need updating too (its release notes). The full list is in [AI memory MCP servers](/articles/ai-memory-mcp-server/#other-memory-mcp-servers-compared).
- **OpenClaw Memory Wiki.** [OpenClaw's](/articles/openclaw-ai-agent-memory/) `memory-wiki` plugin compiles agent knowledge into a vault with structured claims and evidence, and can write Obsidian-friendly Markdown.
- **A memory server over the vault.** Hindsight's [Obsidian plugin](https://github.com/vectorize-io/hindsight/tree/main/hindsight-integrations/obsidian) (beta, installed through BRAT) syncs a vault one way into a Hindsight bank, tags notes by vault, folder and date, and answers questions with citations to the source notes; the vault stays the source of truth. Limits: the README says it is in beta and that chat conversations are not stored by default (turning that on creates memory outside your vault). By default, retain sends each note to an LLM for fact extraction, per Hindsight's retain docs, so syncing a large vault costs LLM calls. The README (checked 7 December 2026) also describes a `hindsight-obsidian-sync` command for running that sync on a headless server, for example a vault kept current by Obsidian Sync.

### Dating notes by last edit (Hindsight v1.2.0)

A vault synced into a memory server has a dating problem: a note written in March and extended in October is one file with one date. Hindsight's plugin used to send every re-synced note with its creation date, so text added months later got the old date, and a relative phrase like "in October" could be read against the wrong year. [Hindsight v1.2.0](https://github.com/vectorize-io/hindsight/releases/tag/v1.2.0) (3 November 2026) fixed this and a sync bug ([PR #5967](https://github.com/vectorize-io/hindsight/pull/5967)):

| Change | Before v1.2.0 | Now |
|---|---|---|
| **Date facts by** setting (CLI: `--timestamp-from created\|updated`) | Notes always dated by creation time | Choose **Last-edit time**: uses the note's frontmatter `updated` / `modified`, else the file's modified time. Default is still creation time, so nothing changes unless you opt in |
| Note deleted or renamed after its server copy was already gone | Sync failed on that note every time; a renamed note was never uploaded | Treated as already deleted; the sync finishes and the new path uploads |

If your notes are journals or running logs that you keep appending to, switch to last-edit time. For notes written once and left alone, the default is fine. The same dating question matters for any memory over notes: see [temporal reasoning in AI memory](/articles/temporal-reasoning-ai-memory/).

More options are compared on [AI memory MCP servers](/articles/ai-memory-mcp-server/).

## Obsidian's AI plugins: which ones remember

Three community plugins put a model next to your notes. They do different jobs, so read the README of the one you try. Each row is from that plugin's own README, read 12 December 2026.

| Plugin | What it does with your notes | Memory | Models | Source |
|---|---|---|---|---|
| [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) | Builds embeddings of your vault on your machine by default. Chat moved to [Smart Chat](https://smartconnections.app/smart-chat/?utm_source=connections-readme), a separate plugin | None named in the README | A local embedding model is built in; cloud and local chat models are in Smart Chat Pro | Its README |
| [Obsidian Copilot](https://github.com/logancyang/obsidian-copilot) | Chat and agents that inspect notes, use tools and create files; Projects add Markdown context | None named in the README | Its own hosted models, your own key, or a local model | Its README |
| [Hindsight's Obsidian plugin](https://github.com/vectorize-io/hindsight/tree/main/hindsight-integrations/obsidian) | Syncs your vault one way into a Hindsight memory bank and answers with citations to the notes (beta) | Yes: a bank of the synced notes; chat is not stored unless you turn that on | A Hindsight server, which can run Ollama, LM Studio or llama.cpp | Plugin README |

If you want the agent to remember facts and conversations across sessions, only the last row names that feature. The first two are for searching and chatting with the notes you already have. Hindsight's plugin has the limits listed above: it is beta, and each synced note can cost a model call.

## LLM wiki vs RAG vs memory servers

| | LLM wiki (Obsidian) | RAG over documents | Agent memory server |
|---|---|---|---|
| **What's stored** | LLM-written pages that synthesize sources | Raw chunks of your documents | Extracted facts, events, entities |
| **When work happens** | At ingest: pages updated once | At query: fragments re-found each time | At write: facts extracted per message |
| **Human-readable** | Yes, browse in Obsidian | Only the source docs | Usually through an API or UI |
| **Best for** | Research, reading, personal knowledge | Large document sets | Chat and agent personalization |
| **Weak spot** | Errors in pages propagate; ingest is slow | No synthesis across sources | Hard to audit by hand |

The wiki pattern shines for one person or a small team building up understanding of a topic. It's a poor fit for remembering thousands of users' preferences, where a memory API is the right tool; see [RAG vs agent memory](/articles/rag-vs-agent-memory/) and [persistent memory in AI](/articles/ai-agent-long-term-memory/).

Anthropic tested the same pattern at scale in November 2026: a wiki that Claude built over 128 offline "dreaming" sessions on a 420M-token corpus took its answers from 13% to 48% of graded criteria on its own, and search plus wiki reached 61% against 53% for search alone, while on a single-document task the wiki gave no gain and grew larger than the sources. The numbers and the limits are in [Claude dreaming and Managed Agents memory](/articles/claude-dreaming-agent-memory/).

## What the sources say, checked 9 to 12 December 2026

| Claim | Where it comes from | Checked |
|---|---|---|
| The pattern is an "idea file" with no code; the agent builds your version | Karpathy's [LLM Wiki gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) (created 4 April 2026) | 9 Dec 2026; quotes and "10-15 wiki pages" re-checked 11 Dec 2026 |
| The quoted lines: "works surprisingly well at moderate scale (~100 sources, ~hundreds of pages)", "the maintenance burden grows faster than the value", "Obsidian is the IDE; the LLM is the programmer" | The same gist, text read in full (raw file); each line matched word for word on 9 Dec, and the three quoted phrases still appear on the gist page on 11 Dec | 9 Dec 2026, 11 Dec 2026 |
| The schema file is `CLAUDE.md` for Claude Code or `AGENTS.md` for Codex | The same gist | 9 Dec 2026 |
| One source may touch 10 to 15 wiki pages on ingest | The same gist ("A single source might touch 10-15 wiki pages") | 9 Dec 2026 |
| The index works at moderate scale, about 100 sources and hundreds of pages | The same gist | 9 Dec 2026 |
| The latest Basic Memory release is v1.1.0 (6 Dec 2026). It has breaking changes from 1.0: `bm_project` and `bm_schema` are split into one tool per operation, and `bm_move` is marked destructive | Its GitHub releases API, `releases/latest` (tag v1.1.0, published 18:01 UTC on 6 Dec), and its "Breaking changes from 1.0.0" list | 8 Dec 2026 (release re-read 9 Dec) |
| Hindsight's latest release is v1.3.2 (10 December 2026); v1.3.1 (2 December) is the one before | [v1.3.2 release notes](https://github.com/hindsightai/hindsight/releases/tag/v1.3.2) (`hindsightai/hindsight`, GitHub releases API read 10 Dec: published 17:25 UTC; the latest-release link still points to v1.3.2 on 11 Dec) | 11 Dec 2026 |
| Basic Memory's latest release is still v1.1.0, and qmd's is still v2.9.0 | GitHub's latest-release links for each repo, read 11 Dec 2026 | 11 Dec 2026 |
| The Obsidian plugin is in beta, one-way sync, chat not stored by default, headless `hindsight-obsidian-sync` command | [Plugin README](https://github.com/vectorize-io/hindsight/tree/main/hindsight-integrations/obsidian) | 8 Dec 2026; re-read 12 Dec 2026 (beta, BRAT, one-way sync, "Remember conversations" off by default, Exclude tags, Date facts by) |
| Exclude tags keeps notes tagged `private` out of the bank; the API URL default is `https://api.hindsight.vectorize.io`, and `http://localhost:8888` for a self-hosted server | The same plugin README, settings table | 10 Dec 2026 |
| Obsidian CLI needs the current installer, the Command line interface switch in Settings → General, and the app running | [obsidian.md/cli](https://obsidian.md/cli) | 10 Dec 2026; re-read 11 and 12 Dec 2026, same text |
| Smart Connections builds local embeddings by default and moved its chat to Smart Chat; Obsidian Copilot runs chat and agents with your own key or a local model; neither README names a memory feature | Their GitHub READMEs, [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) and [Obsidian Copilot](https://github.com/logancyang/obsidian-copilot) | 12 Dec 2026 |

The gist is an idea, not a tool, so none of these rows is a benchmark. The Claude wiki test in the section above is the only measured result on this page.

## Risks to watch

- **Compounding errors.** If the LLM misreads a source, the mistake spreads to every page it touches. Keep `raw/` immutable so you can always check, and lint often.
- **Stale claims.** Pages written early may contradict newer sources. The lint step exists for this.
- **Untrusted sources.** A clipped page with hidden instructions can steer the agent while it edits your wiki. Review diffs before committing, especially for web clips.


## FAQ

### What is Karpathy's LLM Wiki?

It's a pattern Andrej Karpathy published as a GitHub gist on April 4, 2026. Instead of retrieving from raw documents on every question, an LLM agent builds and maintains an interlinked Markdown wiki from your sources. It has three layers: immutable raw sources, the LLM-written wiki, and a schema file such as CLAUDE.md or AGENTS.md.

### How do I use Obsidian as memory for an LLM?

Make the vault the agent's working folder, put source documents in a raw folder the agent never edits, and write a schema file that tells the agent how to ingest sources, update pages, keep index.md and log.md, and lint. Run a coding agent like Claude Code or Codex in that folder and browse the results in Obsidian.

### Is an LLM wiki better than RAG?

It's different. RAG re-finds fragments on every question. A wiki compiles knowledge once and keeps it updated, so cross-references and contradictions are already worked out. Karpathy notes an index file works at moderate scale; past that you add a search tool such as qmd.

### How do I set up Karpathy's LLM wiki in Obsidian?

Create a vault with a raw/ folder for sources the agent never edits and a wiki/ folder it writes. Add a schema file, CLAUDE.md or AGENTS.md, with the page conventions and the ingest, query and lint steps. Then run Claude Code or Codex in the vault folder and browse the results in Obsidian. The gist is an idea file with no code, so you adapt it to your own domain.

### Can Obsidian sync with a memory server?

Yes, through Hindsight's Obsidian plugin. It is in beta and is installed with BRAT. It syncs your vault one way into a Hindsight bank, and chat answers cite the notes they came from. The vault stays the source of truth, and by default each note costs an LLM call when it is retained.

### Which Obsidian memory option should I use?

Pick by who should write the notes. If the agent should write and maintain a wiki, use Karpathy's pattern with a Markdown folder, optionally with Basic Memory (AGPL-3.0, v1.1.0) as the MCP server over it. If the agent only needs to search your notes and answer with citations, use Hindsight's Obsidian plugin (beta, installed with BRAT; latest release 0.4.1, 24 November 2026), which syncs your vault one way into a memory bank. Checked 12 December 2026; these are the options we could confirm in their docs.

### How does a memory server date notes I keep editing?

By default Hindsight's Obsidian plugin dates every note by its creation time, so text added months later gets the old date. Since Hindsight v1.2.0 (3 November 2026) the 'Date facts by' setting can use the last-edit time instead: the note's frontmatter updated or modified field, else the file's modified time. Use it for journals and running logs.

### Does Obsidian have AI memory built in?

Not that an agent can use by itself, as far as we could confirm. Obsidian is a Markdown note app: the agent gets memory from your vault only through a folder it maintains (Karpathy's pattern), a search tool such as qmd or the Obsidian CLI, or a memory server that syncs the vault, such as Hindsight's beta plugin. Obsidian's CLI help page, read 12 December 2026, describes a command line that controls the running app: search, read, create, and daily notes. It is a tool an agent can call. It does not describe a memory feature.

### Is Karpathy's LLM wiki a personal knowledge base?

Yes. The gist calls the pattern 'a pattern for building personal knowledge bases using LLMs.' The LLM writes and keeps the wiki, you add sources to a raw folder, and you read the result in Obsidian. It is an idea file, so you adapt it to your own domain.

### Does Hindsight's Obsidian plugin store my chat conversations?

Not by default. The plugin syncs your vault one way into a Hindsight bank, and its README (checked 9 December 2026) says chat conversations are not stored unless you turn on a setting. That setting creates memory outside your vault, so decide on it per vault.

### Can Obsidian LLM memory run fully local with Ollama?

The wiki pattern can. Any agent that reads and writes files in your vault works with a local model, and the notes never leave your disk. Hindsight's Obsidian plugin needs a Hindsight server, and that server can use local LLM providers: its README says it works with 25+ providers and names Ollama, LM Studio and llama.cpp as fully local (checked 9 December 2026). The plugin's own README names no local model, but it can point at a server you run yourself (API URL http://localhost:8888; checked 10 December 2026). We have not tested the plugin on a local model, so check its note extraction quality on your own vault before you rely on it.

### Can I keep private notes out of Hindsight?

Yes. In the plugin settings, Exclude tags keeps any note whose frontmatter tags include a tag you name, such as private, out of the memory bank, and removes it if it was already synced. Include and exclude folder settings limit what syncs at all. The headless sync command has the same tag filter, --exclude-tag. These are the plugin README's settings, checked 10 December 2026. Hindsight also has an opt-in Memory Defense setting for each bank: it scans every retain against 45 secret and PII patterns and redacts or blocks a match before storage. We did not check whether the plugin's sync goes through that scan, and Hindsight's pricing page lists Memory Defense under Enterprise, so check your plan before you rely on it.

### Which Obsidian plugin puts an LLM in my notes?

Three community plugins do it, each checked from its own README on 12 December 2026. Smart Connections builds embeddings of your vault on your machine by default, and its chat moved to a separate plugin, Smart Chat; its README names no memory feature. Obsidian Copilot runs chat and agents over your vault with your own key or a local model; its README names no memory feature either. Hindsight's plugin syncs notes into a memory bank that answers with citations (beta). Use the first two to search and chat with your notes, and the Hindsight plugin when answers should build on what you saved before.

