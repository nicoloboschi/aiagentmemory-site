# AI Chat App Memory Statistics (November 2026)

> GitHub stars, forks, license and last push for eight open-source AI chat apps (Open WebUI, LibreChat, LobeChat, AnythingLLM, Jan and more), with whether each has built-in memory, collected 28 Nov 2026.

Source: https://aiagentmemory.org/articles/ai-chat-app-memory-statistics/ · Updated 2026-11-28 · aiagentmemory.org


**Short answer:** on 28 November 2026, **Open WebUI** is the most-starred of eight open-source AI chat apps we checked, at 159,730 stars. Five of the eight describe a memory feature in their own docs or README: **Open WebUI**, **LibreChat**, **LobeChat**, **AnythingLLM** and **Jan**. We did not confirm one for **Cherry Studio**, **SillyTavern** or **Khoj** from their own docs.

These are the chat apps people run themselves, not agent frameworks. Their memory is usually a short list of facts about the user, not a full memory server. For the wider market, see [AI agent memory statistics](/articles/agent-memory-statistics/). For agents that run on a server, see [open-source personal AI agent statistics](/articles/personal-ai-agent-statistics/).

## Apps, with stars and license

Collected 2026-11-28 20:19 UTC from the GitHub REST API. Stars and forks are for the whole repository. No PyPI or npm package counts apply to these apps, so those columns are empty.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Open WebUI | open-webui/open-webui | 159,730 | 23,175 | 2023-10-06 | 2026-11-27 | NOASSERTION | - | - |
| 2 | LobeChat | lobehub/lobehub | 86,227 | 16,370 | 2023-05-21 | 2026-11-28 | NOASSERTION | - | - |
| 3 | AnythingLLM | Mintplex-Labs/anything-llm | 68,727 | 7,775 | 2023-06-04 | 2026-11-24 | MIT | - | - |
| 4 | Cherry Studio | CherryHQ/cherry-studio | 53,943 | 5,274 | 2024-05-24 | 2026-11-28 | AGPL-3.0 | - | - |
| 5 | LibreChat | LibreChat-AI/LibreChat | 47,619 | 9,828 | 2023-02-12 | 2026-11-28 | MIT | - | - |
| 6 | Jan | janhq/jan | 46,262 | 3,286 | 2023-08-17 | 2026-11-23 | NOASSERTION | - | - |
| 7 | Khoj | khoj-ai/khoj | 38,271 | 2,567 | 2021-08-16 | 2026-08-02 | AGPL-3.0 | - | - |
| 8 | SillyTavern | SillyTavern/SillyTavern | 36,183 | 6,776 | 2023-02-09 | 2026-11-22 | AGPL-3.0 | - | - |

Notes:

- **NOASSERTION** means GitHub did not detect a standard license file. Check each project's LICENSE file before you rely on the license.
- **Khoj**'s last push was 2 August 2026, the oldest in the table. The others pushed within the last few weeks.

## Built-in memory, from each app's own docs

| App | Built-in memory? | What it does, in its own words or docs | Source read 2026-11-28 |
|---|---|---|---|
| Open WebUI | **Yes** | Stores snippets about you in its database and indexes them in vector storage. With Native Tool Calling, the model manages the memory itself. The slim image needs an embedding engine and PostgreSQL with pgvector for memory. | [docs, Memory & Personalization](https://docs.openwebui.com/features/chat-conversations/memory) |
| LibreChat | **Yes** | A small key/value store of facts about you, added to every new message. It is not a search over old chats. The model gets `set_memory` and `delete_memory` tools. Agents can keep shared or agent-only memory. An admin can enable a background memory agent. | [docs, User Memory](https://www.librechat.ai/docs/features/memory) |
| LobeChat | **Yes** | Lists "Structured memories you can review, edit and delete" in its README feature table. | [README](https://github.com/lobehub/lobehub) and its memory docs page |
| AnythingLLM | **Yes** | Lists "Automatic & User Managed Memories" in its README, so the LLM can remember facts about you or your workspace. | [README](https://github.com/Mintplex-Labs/anything-llm) and its memories docs page |
| Jan | **Yes, in its agent feature** | The agent writes durable notes to a file store under its data folder, with a root `MEMORY.md` index and one file per note. Memory is about projects between sessions, not the chat itself. | [docs, Agent memory](https://www.jan.ai/docs/agent/memory) |
| Cherry Studio | **Not confirmed** | We did not find a memory section in its docs during this check. The docs index we tried returned 404. | Not confirmed |
| SillyTavern | **Partly** | Ships a Summarize extension and a Chat Vectorization option in Vector Storage. Its docs describe summaries, not a memory store. Community extensions add more. | [docs, Summarize](https://docs.sillytavern.app/extensions/summarize/) |
| Khoj | **Not confirmed** | Its docs site returned 404 for the memory page we tried. A third-party mirror of its API docs lists a memories endpoint, but we did not open the official docs. | Not confirmed |

Two points on the table:

- **"Yes" means the app says so.** We did not test the features. An app can have a memory feature that is off by default, so check the setting before you rely on it.
- **Tables built from search snippets are not used here.** The Cherry Studio and Khoj answers stay "not confirmed" because we could not open their own pages this run.

## Where Hindsight fits

We found no direct Hindsight integration for these eight apps. Hindsight runs as an MCP server, so an app that connects to MCP servers may be able to use it. Check each app's MCP support first. For the full list of ways to connect Hindsight, see [Hindsight's integrations](https://github.com/vectorize-io/hindsight).

Hindsight's limits still apply: it is a server you run or pay for, every write calls an LLM, and recall returns more context by default. Set `max_tokens` lower if you need a smaller prompt. Its published scores (LongMemEval S 94.6, BEAM 1M 73.9) are from Vectorize, which makes Hindsight.

## Methodology

- **Stars, forks, created, last push, license:** GitHub REST API, collected 2026-11-28 20:19 UTC.
- **Built-in memory:** each app's own docs or README, read on 2026-11-28. Where the docs were not reachable, the answer is "not confirmed", not "no".
- **LM Studio:** excluded. Its app is closed source, so it has no GitHub star count.
- **Not measured:** how many people use each memory feature.

## Update history

- **2026-11-28:** first version. Eight apps, collected 20:19 UTC.
- **Next update:** 2026-12-12, same list, with a dated "update" section.

## Frequently asked questions

**Which open-source AI chat apps have built-in memory?**
Open WebUI, LibreChat, LobeChat, AnythingLLM and Jan each describe a memory feature in their own docs or README. For Cherry Studio, SillyTavern and Khoj we did not confirm a memory feature from their own docs. SillyTavern has summary and vector tools, which are not the same as a memory store.

**Which chat app has the most stars?**
Open WebUI, at 159,730 on 28 November 2026. LobeChat is next at 86,227, then AnythingLLM at 68,727.

**Is LM Studio open source?**
No. Its app is closed source, so it is not in the table.

**Does Hindsight work with these apps?**
We found no direct integration for these eight. Hindsight runs as an MCP server, so check each app's MCP support first.


## FAQ

### Which open-source AI chat apps have built-in memory?

Open WebUI, LibreChat, LobeChat, AnythingLLM and Jan each describe a memory feature in their own docs or README, read 28 November 2026. For Cherry Studio, SillyTavern and Khoj we did not confirm a memory feature from their own docs. SillyTavern has built-in summary and vector tools, which are not the same as a memory store.

### Which AI chat app has the most GitHub stars?

Open WebUI, at 159,730 stars on 28 November 2026. LobeChat is next at 86,227, then AnythingLLM at 68,727. Stars count the whole repository and measure interest, not quality.

### Is LM Studio open source?

No. Its app is closed source, so it has no GitHub star count and is not in this table. We did not check its memory features for this page.

### Does Hindsight work with these chat apps?

We found no direct Hindsight integration for these eight apps. Hindsight runs as an MCP server, so an app that connects to MCP servers may be able to use it. Check each app's MCP support first.

