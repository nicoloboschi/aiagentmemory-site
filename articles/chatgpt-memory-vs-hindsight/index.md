# ChatGPT Memory vs Hindsight (December 2026)

> ChatGPT memory (saved memories, chat history, memory summary) vs Hindsight, an open-source memory server for your own agent. What OpenAI's Memory FAQ says (read 2026-12-09), what Hindsight stores, the limits of each, and which one fits.

Source: https://aiagentmemory.org/articles/chatgpt-memory-vs-hindsight/ · Updated 2026-12-12 · aiagentmemory.org


**Short answer (checked 12 December 2026):** ChatGPT memory is for you as a ChatGPT user. It works with no setup, and you manage it in the app. Hindsight is for an agent you build. It is a memory server your code calls, you control where the data lives, and you can run it yourself. If you only use ChatGPT, keep ChatGPT memory. If you build an agent that must remember things across its own sessions, look at Hindsight.

Sources: OpenAI's [Memory in ChatGPT help page](https://help.openai.com/en/articles/8590148-memory-faq) (read 2026-11-29, again 5 and 6 December, and on 8, 9, 10, 11 and 12 December 2026 via the Jina reader (12 December: the wording of the deletion, temporary-chat, training and Dot rules is unchanged); on 11 December the temporary-chat section adds the Unpersonalized choice; on 10 December it adds the Dot note and the Improved Memory wording; the deletion rules, temporary-chat rule and Regulated Workspace default still match), OpenAI's [Projects in ChatGPT help page](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) (read 6 and 12 December 2026), and the [Hindsight README](https://github.com/vectorize-io/hindsight) and [docs](https://hindsight.vectorize.io/) (checked in October and November 2026; the Hindsight coding-agents and Hermes pages were re-read 2026-11-29).

For a side-by-side of the main systems, see [best AI agent memory](/articles/best-ai-memory-framework/) (checked 10 December 2026).

## What each one is

| | ChatGPT memory | Hindsight |
|---|---|---|
| **What it is** | A feature of the ChatGPT app | An open-source memory server (MIT) |
| **Who uses it** | You, in ChatGPT | Your own agent or app, through its API, MCP server or SDKs |
| **Setup** | Turn it on in Settings, Personalization, Memory | Run a server (one `docker run` from the README) or sign up for Hindsight Cloud, then connect your agent |
| **What it remembers from** | Past chats, saved memories, custom instructions, saved files, connected apps such as Gmail (depends on plan and region) | Whatever your agent sends it with `retain`: facts, experiences, observations, mental models |
| **How it is read back** | ChatGPT chooses what is relevant to each reply | Your agent calls `recall` (semantic, keyword, graph and time search) or `reflect` (a reasoned answer) |
| **Documents** | Files in Library or Space can feed memory, per OpenAI's Memory help page | Knowledge banks (since Hindsight v1.3.0, 24 November 2026) keep PDFs and Office files as written and are kept apart from memory; on Cloud, a search costs $2 per 1,000, or $4.50 with reranking (hindsight.ai/pricing, re-read 12 Dec 2026) |
| **Where data lives** | OpenAI's service | Your machine or server, or Hindsight Cloud |
| **Review and delete** | Memory settings, memory summary, Sources panel | Through the API, the web UI, or by deleting the bank |
| **Cost** | Part of ChatGPT; memory features vary by plan and region (OpenAI's Memory help page, read 9 Dec 2026) | Self-hosting is free (MIT). Cloud is usage-based: $5 of free credit for new accounts, then retain $10 and recall $0.75 per 1M tokens (hindsight.ai/pricing, re-read 12 Dec 2026). Retain calls an LLM; recall uses embedding and rerank models; reflect calls an LLM and is billed per call |

## Checked numbers (12 December 2026)

| Item | Value | Source, read 10 Dec 2026 |
|---|---|---|
| Hindsight free credit | $5 for new accounts | hindsight.ai/pricing, re-read 12 Dec 2026 |
| Hindsight retain | $10 per 1M tokens | hindsight.ai/pricing |
| Hindsight recall | $0.75 per 1M tokens | hindsight.ai/pricing |
| Hindsight reflect | $0.05 per call | hindsight.ai/pricing |
| Hindsight storage | Memories free for 30 days, then $0.25 per 1M tokens a month | hindsight.ai/pricing |
| Hindsight knowledge banks (documents) | Search $2 per 1,000 ($0.002 a search), or $4.50 per 1,000 with the optional reranking; ingest $0.25 per 1M tokens; storage $0.10 per 1M tokens a month after the first 30 days | hindsight.ai/pricing, re-read 12 Dec 2026 (the reranked price also matches the knowledge-bank post of 24 Nov 2026) |
| Hindsight self-hosting | Free, MIT, no usage limits and no telemetry, per its pricing FAQ | hindsight.ai/pricing |
| ChatGPT memory price | No separate price on the help page; features depend on plan and region | OpenAI Memory help page |
| Deleted saved memories | OpenAI may keep logs for up to 30 days for safety and debugging | OpenAI Memory help page |
| Turning off Reference chat history | Information from past chats is scheduled for deletion within 30 days; the chats stay | OpenAI Memory help page |
| Training on your data | Personal accounts: only while "Improve the model for everyone" is on | OpenAI Memory help page |

## What OpenAI's help page says

The Memory help page is clear on the points that matter for comparison:

- **Scope.** ChatGPT decides which available information is relevant to each reply. Memory does not keep every detail from every conversation.
- **Sources.** Memory can draw on past chats, saved memories, custom instructions, files in Library or Space, and connected apps.
- **Control.** You can correct or delete a saved memory, mark a source as relevant or not, and turn off Reference chat history or Reference saved memories. Turning off Reference chat history schedules the information remembered from past chats for deletion from OpenAI's systems within 30 days; the chats themselves stay in your history.
- **Sources panel.** When a reply uses personal context, Sources can show the past chat, saved memory, file or email behind it. You can mark a source relevant or not, or pick "Don't mention this again", which cuts future references but does not delete the source. Sources are not shown on a shared link (read 9 December 2026 with the Jina reader).
- **Two memory styles.** The page describes Improved Memory, which keeps a broader summary of relevant context, and legacy saved memories, which are a list of single items. Where the option exists you can switch between them.
- **Deletion.** Deleting a chat does not automatically delete the separate saved memory made from it. You have to delete the memory and the chat, and remove the information from other sources too. "Delete and turn off memory" removes what the summary shows and turns Memory off, but it does not delete past chats. OpenAI may keep logs of deleted saved memories for up to 30 days.
- **Separate memory.** The same help page says OpenAI's Dot product has its own memory, which stays on even when Memory is turned off in ChatGPT. With Memory off, the dot stops taking new memories from your ChatGPT chats and files. In ChatGPT Work and Codex cloud, the only chats the dot can refer to are the ones it started for you (help page, read 11 December 2026).
- **Temporary chats.** They do not create or update memories. Before one starts, you can choose Unpersonalized, which keeps existing memories and custom instructions out of it. Saving a temporary chat turns it into a regular chat that follows your personalization settings.
- **Training.** For personal accounts, OpenAI may use chats and remembered information to improve models while "Improve the model for everyone" is on. You can turn it off in Data controls.
- **Workspaces.** In ChatGPT for Healthcare and in ChatGPT Enterprise with a Regulated Workspace, improved memory is off by default and is not covered by the BAA.

The page does not describe an API that lets your own program read or write ChatGPT's memory. We found none, so the comparison treats ChatGPT memory as closed to your own code. A DEV Community post (read 9 December 2026) says OpenAI opened a "Memory API" to research partners, the Berkman Klein Center and the EFF, for a privacy audit. The post links no OpenAI page for it, so we do not count the claim. We searched again on 8 and 11 December 2026 and found no OpenAI developer document for it: the search results were consumer help pages and news about the consumer product. A news report (Neowin) describes the newer memory system as built on a "dreaming" background process, with no API mentioned. The results were developer forum threads that ask whether memory will reach the API, with no OpenAI reply that it will, and vendor blogs that claim an endpoint we could not confirm on OpenAI's site. So this is the likely answer, not a confirmed one, and it is worth checking OpenAI's API changelog before you build on it.

The other direction exists. A third-party memory store can be added to ChatGPT as an app, so ChatGPT reads and writes that store, not the reverse. Supermemory lists such an app. We did not open its setup pages for this page, so treat it as unverified.

## What Hindsight does that ChatGPT memory does not

- **Your own agent.** Hindsight has Python, Node/TypeScript, Go and CLI clients, an MCP server, and an LLM wrapper (`pip install hindsight-litellm`). `wrap_openai()` and `wrap_anthropic()` recall before each call and retain after it, so an app that calls the OpenAI or Anthropic API gets memory without rewriting its calls.
- **Models you already pay for.** Its README (checked 8 December 2026) lists 25+ LLM providers, including local Ollama, LM Studio and llama.cpp, and existing ChatGPT, Claude, Cursor and Copilot subscriptions that work without an API key. ChatGPT memory works only inside ChatGPT.
- **Open models.** In Hindsight's own paper (arXiv 2512.12818, vendor-run), a 20B open-source model went from 39% to 83.6% on LongMemEval with Hindsight, against a full-context baseline on that same model. ChatGPT memory works only inside ChatGPT, so a 20B model is an option only with a server like Hindsight.
- **Your data.** The server is MIT-licensed and the full server is in the open-source release. You can run it with Docker or pip, on local models through Ollama, LM Studio or llama.cpp.
- **Export.** Hindsight can export a whole bank (facts, observations, mental models, bank settings) to a transfer archive and import it on another server. Import re-embeds the facts with no LLM extraction. The archive is Hindsight's own format, not a standard. The ChatGPT memory help page describes no export.
- **Coding agents.** One npm package, `@vectorize-io/hindsight-coding-agents`, installs memory into 22 CLI agents, Codex CLI and Claude Code among them (Hindsight's coding-agents page, read 12 Nov 2026). OpenAI's Memory help page describes no link between ChatGPT memory and those tools.
- **Facts that change.** Consolidation refines an observation instead of overwriting it, and each observation keeps a proof count, the number of facts behind it. Consolidation runs after each retain and can be turned off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`.
- **Structure you can query.** Hindsight extracts facts, times, entities and relations, and builds observations and mental models. `reflect` answers a question by reasoning over the bank. Since v1.3.2 (GitHub release, 10 December 2026) mental models have hybrid search, and an MCP tool, `search_mental_models`, lets an assistant query them directly.
- **Memory defense.** An opt-in scan checks each retained item against 45 secret and PII patterns and redacts or blocks a match before it is stored. It is off until you turn it on per bank. Hindsight's docs say the open-source version has it, but its pricing page lists it under Enterprise (both read 10 December 2026). ChatGPT memory has no equivalent setting that its help page describes.

## What ChatGPT memory does that Hindsight does not

- **Zero setup.** It is already on in your ChatGPT account, with a memory summary you can read.
- **Built-in sources.** It reads your past ChatGPT chats, files and connected apps without you wiring anything.
- **Good for personal use.** Preferences, names and recurring tasks in ChatGPT just work.

Hindsight is not a chat app. You build the agent that calls it, so it does not replace ChatGPT.

## Limits to know

- **ChatGPT memory:** no export or API to your own code in the help page; memory is decided by ChatGPT; deleting a chat is not enough to forget something.
- **Hindsight:** you run the server or pay for Cloud; each write calls an LLM, which costs money, consolidation after each retain does too, and reflect does too; recall returns more context by default (Mem0's own measurement: 23.9K to 43.6K tokens against under 7K, so set `max_tokens` lower if prompts grow); it publishes no compliance certifications, so ask Vectorize for a BAA or SOC 2 report before you put regulated data in it; we found no benchmark that compares the two, so there is no accuracy number to set side by side.

## Use both: copy facts from ChatGPT into a Hindsight bank

If you chat in ChatGPT and your own agent should also know the same facts, the two do not sync. Copy the facts yourself. The Python SDK (`pip install hindsight-client`; its docs, read 9 December 2026) has a `retain` call to store a fact and a `recall` call to read it back:

```python
from hindsight_client import Hindsight

client = Hindsight(base_url="http://localhost:8888")  # self-hosted server, default port
client.retain(bank_id="my-agent", content="Ana is allergic to peanuts and lives in Lisbon.")
result = client.recall(bank_id="my-agent", query="What should I avoid in a snack?")
for item in result.results:
    print(item.text)
```

The `retain` and `recall` calls match Hindsight's retain and recall API docs (read 11 December 2026), where `recall` returns `response.results` with a `text` field, and the self-hosted API listens on port 8888 (Hindsight's README, read the same day). We did not run this snippet. Two things to know before you use it. Retain's default mode (concise) extracts facts with an LLM, so one line can become several stored facts, and each call costs model tokens. Recall returns up to a token budget you can set with `max_tokens`. For a one-time copy of many facts, Hindsight's batch retain is the path its docs recommend (retain docs, read 9 December 2026).

## Verdict

- **Use ChatGPT memory** if you use ChatGPT yourself and want it to know your preferences.
- **Use Hindsight** if you build an agent or app and need its memory in a store you control and readable by your code.
- **Use both** if you chat in ChatGPT and your own agent should also remember the same work. The help page describes no export, so you would copy the facts you want shared into the Hindsight bank yourself.

## Related

- [How to find ChatGPT memory](/articles/how-to-find-chatgpt-memory/): where the setting is and how to review it.
- [Best chatbot for memory](/articles/best-chatbot-for-memory/): how the main chat apps compare.
- [Hindsight AI memory](/articles/ai-memory-hindsight/): how Hindsight stores and recalls.
- [claude ai long-term memory](/articles/claude-ai-long-term-memory/): how Claude's chat memory works, and how it compares with ChatGPT's, from both companies' help pages.


## FAQ

### Is ChatGPT memory the same as Hindsight?

No. ChatGPT memory is built into the ChatGPT app. It remembers details from your chats and connected sources, and you review and delete it there. Hindsight is a memory server you run or buy, and your own agent calls it. It is for building an agent that keeps its own memory.

### Can I use ChatGPT's memory in my own agent?

No public API for it was found. OpenAI's Memory help page describes memory inside ChatGPT only, and searches on 8 and 11 December 2026 found no OpenAI developer document for reading or writing it. Forum threads ask for one with no OpenAI answer. To give your own agent memory, use a separate memory store such as Hindsight.

### What are the limits of ChatGPT memory?

Memory does not keep every detail from every chat, and ChatGPT decides what is relevant. Temporary chats do not create memories. Deleting a chat does not delete the saved memory made from it, so you must delete both. In ChatGPT Enterprise with a Regulated Workspace, improved memory is off by default.

### Can I keep one ChatGPT chat out of memory?

Yes, for a chat you start now. Start a temporary chat and choose Unpersonalized before the first message, so it does not use existing memories or custom instructions. Temporary chats never create or update memories. If you save one later, it becomes a regular chat and follows your personalization settings. Source: OpenAI's Memory help page, read 11 December 2026 through the Jina reader.

### What is the difference between ChatGPT saved memories and chat history?

They are two controls. Reference chat history lets ChatGPT use relevant information from past chats. Reference saved memories covers the memory items and summary ChatGPT keeps. Turning off saved memories also turns off chat history, but turning off chat history does not delete saved memories. Turning chat history off schedules the information remembered from past chats for deletion within 30 days, and the chats stay in your history. OpenAI's Memory help page, read 10 December 2026 through the Jina reader; the control names depend on your version.

### Can ChatGPT keep memory separate for each project?

Yes. In a ChatGPT project you can choose project-only memory, which limits what the project's chats can reference: they can use other chats in the same project, but not chats outside it, and chats outside cannot reference it. You pick it when you create the project and can change it later in the project's settings. Shared projects always use it. In a Regulated Workspace, members must first choose improved memory. Availability depends on plan and workspace, per OpenAI's Projects in ChatGPT help page (read 6 and 12 December 2026; the project-only memory text is unchanged).

### What does ChatGPT remember about me, and how do I see it?

Open Settings, then Personalization, then Memory. Depending on your version you will see a memory summary, saved memories and the Reference toggles. You can also ask ChatGPT what it remembers. The summary is a high-level view and may leave out details, so check the saved memories too. Where each control is and how to delete an item is on the How to find ChatGPT memory page. Read 5 December 2026 from OpenAI's help page.

### When should I use Hindsight instead of ChatGPT memory?

When your own agent or app needs memory it controls: its own data store, its own model, and the option to self-host. Hindsight is MIT-licensed and the full server is in the open-source release. The cost is that you run it, or pay for Hindsight Cloud, and you pay for the model calls: retain calls an LLM, and reflect does too.

### Does ChatGPT update old memories when facts change?

Yes, in OpenAI's view. The Memory help page (read 10 December 2026) says Improved Memory 'continually updates a broader summary of relevant context'. Its regulated-workspace section says improved memory 'can use context from past chats to keep its memory current'. OpenAI's ['Dreaming: Better memory for a more helpful ChatGPT' post](https://openai.com/index/chatgpt-memory-dreaming/) lists three memory goals, one of them 'stay current over time'. OpenAI's page dates the post 4 June 2026 (checked 11 December 2026). It says the update is live for Plus and Pro users in the US, with other countries and Free and Go users to follow. Neither source gives a rule for each kind of fact, so check the memory summary in your settings to see what is kept.

### Can I move my ChatGPT memory into Hindsight?

No import tool exists for it, and OpenAI's Memory help page describes no export. You copy the facts you want by hand, with Hindsight's retain call (Python SDK, pip install hindsight-client). Retain uses an LLM to extract facts by default, so each copied item costs model tokens. The section 'Use both' below has the code. We did not run that code here.

### How much does ChatGPT memory cost compared with Hindsight?

ChatGPT memory has no separate price: it comes with your ChatGPT plan, and OpenAI's Memory help page (read 11 December 2026) lists no fee for it, only that features vary by plan and region. Hindsight is free to self-host under MIT. Hindsight Cloud is pay as you go: retain $10 and recall $0.75 per 1M tokens, reflect $0.05 per call, with $5 of free credit for new accounts (hindsight.ai/pricing, re-read 12 December 2026). Retain calls an LLM, so your own model bill is on top.

### Does ChatGPT memory train OpenAI's models?

Only if you leave 'Improve the model for everyone' on. For personal accounts, OpenAI may use chats and remembered information to improve its models while that setting is on, and you can turn it off in Data controls. By default OpenAI does not use content from ChatGPT Business, Enterprise, Edu or ChatGPT for Healthcare workspaces for training. OpenAI's Memory help page, read 9 December 2026.

