# Hermes Agent Release Notes: Memory Changes (v0.22 to v1.0.2, 2026)

> Hermes Agent stable releases from v0.22.0 (14 Oct 2026) to v1.0.2 (11 Dec 2026), with every memory-related change: ByteRover and RetainDB moved to Hermes Labs plugins, the memory provider move to catalog plugins. Updated with each release.

Source: https://aiagentmemory.org/articles/hermes-agent-release-notes-memory/ · Updated 2026-12-12 · aiagentmemory.org


## What changed in Hermes Agent memory, release by release

This page tracks the stable Hermes Agent releases that touch memory, from v0.22.0 (14 October 2026) to v1.0.2 (11 December 2026). It was read from the GitHub releases API on 11 and 12 December 2026. Canary builds, which are test builds, are skipped. Each release's notes were searched for the word "memory". Releases with no hit are listed below, so you can see they were checked.

| Version | Published (UTC) | Memory change | Where it is |
|---|---|---|---|
| v1.0.2 | 11 Dec 2026 (08:05; release says 10 Dec) | `hermes import` restores files a memory provider keeps outside the profile, only under the paths that provider declares, and keeps an exact undo point for each file `--keep-host` replaces. The rest is desktop builds and fixes. | Release notes |
| v1.0.1 | 11 Dec 2026 (00:41; release says 10 Dec) | No memory change: the word "memory" does not appear in its notes. It is a patch that rolls up about 311 PRs; the curated notes are promised with v1.1.0. | Release notes |
| v1.0.0 | 8 Dec 2026 | ByteRover and RetainDB moved out of core into Hermes Labs plugins. Install with `hermes plugins install byterover` or `retaindb`. Existing users are switched over with a one-time notice. Providers now get the model, the previous message and whether a session was resumed. Idle compaction arrives with `compression.idle_compact_after_seconds`; the notes say idle chats are compacted in the background, and the example config says the compaction runs when a session resumes after that many idle seconds, before the first reply. | Release notes; plugin-catalog entries at the v1.0.0 tag |
| v0.23.6 | 2 Dec 2026 | "The ByteRover and RetainDB memory providers are removed." This was the only memory line in its notes. The v1.0.0 entry above brings both back as Labs plugins. | Release notes |
| v0.23.2 | 16 Nov 2026 | UI fix only: a reply that streamed beside a memory tool call no longer leaves the Stop button on. | Release notes |
| v0.23.0 | 5 Nov 2026 | Kanban worker turns are no longer saved as your memories. (The notes' other "memory" lines are about RAM, not agent memory.) | Release notes |
| v0.22.2 | 15 Oct 2026 | Kumiho Memory moved to the memory shelf of the plugin catalog. qdrant-memory re-pinned to 0.2.1. | Release notes |
| v0.22.0 | 14 Oct 2026 | Memory providers moved to catalog plugins: Honcho, Supermemory, Hindsight, Mem0, OpenViking and Holographic. Existing users are migrated on update or first start, with data intact. The notes say "ByteRover and RetainDB remain bundled." | Release notes |

## Releases with no memory line

Searched for "memory" in the notes and found no line about memory behavior in v0.22.3 to v0.22.7 (21 Oct to 3 Nov 2026), v0.23.1, v0.23.3, v0.23.4 and v0.23.5 (10 Nov to 28 Nov 2026). Those notes may still change memory in ways they do not write down, so check the diff of any release you depend on.

## Where Hindsight fits

Hindsight is not named in these notes. It is a catalog plugin that Hermes has offered since v0.22.0, installed with `hermes plugins install hindsight`. For its install steps and its minimum Hermes version, see [Hermes Agent](/articles/hermes-agent/). For what Hindsight stores and where it leads or trails the built-in memory, see [Hermes memory vs Hindsight](/articles/hermes-memory-vs-hindsight/).

## How this page is kept current

Each run reads the newest stable release from the GitHub releases API (`api.github.com/repos/NousResearch/hermes-agent/releases`), skips canaries, and searches its notes for memory terms. A new row is added for any release with a memory change. For the full memory guide, see [Hermes Agent memory](/articles/hermes-agent-memory/).


## FAQ

### What changed in Hermes Agent memory in v1.0.0?

Hermes Agent v1.0.0 (8 December 2026) moved the ByteRover and RetainDB memory providers out of core into Hermes Labs plugins, installed with hermes plugins install byterover or retaindb. Existing users are switched over with a one-time notice. Nous builds these plugins but does not support them. The same release adds idle compaction, set with compression.idle_compact_after_seconds (0 is off).

### Did Hermes Agent remove its memory providers?

Partly. Hermes v0.23.6 (2 December 2026) removed the ByteRover and RetainDB folders from the core repo. Hermes v1.0.0 (8 December 2026) brought both back as Hermes Labs plugins, so they can still be installed by name. The other memory providers (Honcho, Mem0, Hindsight, Holographic and others) have been catalog plugins since v0.22.0.

