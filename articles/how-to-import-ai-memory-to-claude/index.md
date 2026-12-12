# Claude AI Long-Term Memory: How It Works and Settings

> Yes, Claude remembers in two ways: Memory keeps topics you can edit, and chat search looks up past chats. Plans, settings, ChatGPT import and the API.

Source: https://aiagentmemory.org/articles/claude-ai-long-term-memory/ · Updated 2026-12-12 · aiagentmemory.org


**As of 12 December 2026, yes: Claude AI has long-term memory.** It works in two ways. **Memory** saves what you tell it and what it learns as **individual topics** you can edit, and uses them in later chats. **Chat search** lets paid plans look up **past chats** on request. You control both in **Settings > Your Claude** (Settings > Memory in the older layout), where you can view and edit each topic, pause memory or reset it. Check the **Generate memory from chats** toggle there: Anthropic's article, read on 8 December, says memory is on by default for Free, Pro, Max and Ultra.

That covers the chat apps. Developers building on the Claude API get a different tool, and Claude Code has its own memory files. All three are below. Checked 11 December 2026: Anthropic's chat search and memory article (re-opened today; it gives 8 December 2026 for the Team and Enterprise chat-search default and 31 October 2026 for memory), the context window article (read 11 December), and the Claude Code memory docs (10 December: auto memory loads the first 200 lines or 25KB of MEMORY.md). The import article is dated 2 November 2026; the Claude Code paths were checked 1 November 2026.

## Does Claude have long-term memory?

**Yes. Claude has two ways to remember across conversations. Memory saves facts and context as topics you can read and edit, and Claude uses them in new chats. Chat search lets Claude look up relevant past conversations with a retrieval tool call when you refer to earlier work. Both are optional and adjustable in Settings.**

For how any AI memory feature moves facts from a chat into the next prompt, see [how does memory work in AI](/articles/how-ai-memory-works/). The details, per Anthropic's [chat search and memory article](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context):

- **Memory** "saves memory as a set of individual topics as you chat, rather than summarizing conversations after they end." You can also ask Claude directly to remember something.
- **Chat search** works across non-project chats, and within a project for that project's chats. It uses RAG and shows up as a tool call in the conversation. It's on Pro, Max, Ultra, Team and Enterprise, not Free. In most Team and Enterprise organizations created on or after 8 December 2026 (Pacific Time), Anthropic's "Search and reference chats" setting is on by default (memory itself uses the 31 October date below); if it's off for you, turn it on in Settings > Your Claude (the same article, re-read 10 December 2026).
- **Projects** each have their own memory, but it is no longer fully walled off. Inside a project, Claude uses that project's memory *plus* your memory from regular chats (never another project's). New memory is saved to the project, and Claude can reference it outside projects too. To keep a project fully separate, turn off **Use account memory** under Memory on the project's page.
- **Cowork** shares memory with chat when Cowork runs in the cloud. Cowork sessions that run locally on your computer don't use memory (help article, read 8 December 2026).

### What changed since early October 2026

Anthropic's help article shows "Updated this week" as of 1 November 2026. The changes that matter if you followed older guides:

| Before | Now (help center, checked 1 November 2026) |
|---|---|
| Settings > Memory > "Generate memory from chats" | **Settings > Your Claude > "Generate memory from chats"** (the help article's name for the toggle; the old Settings > Memory path still exists in the older layout) |
| Memory on by default for Free, Pro, Max | Same, plus the new **Ultra** plan, on web, Desktop and mobile (mobile needs the latest app) |
| Project memory separate from regular chats | Projects read account memory too; switch off **Use account memory** to isolate one |
| Not in our 8 October check | The chat search toggle also controls whether **Claude Duet** can search past chats. Duet left research preview on 10 December 2026 and is on Pro, Max, Ultra and Team plans ([Claude changelog](https://claude.com/changelog)). The help article (read 11 December 2026) says Duet also uses and adds to your memory |
| Not in our 8 October check | With a custom retention period, it applies to memory (except project memory) when the new unified Claude experience is on |

The new memory experience isn't available to organizations with HIPAA or public-sector agreements, and Claude for Teachers organizations don't start with memory on (the article, read 9 December 2026).

### When memory came to each plan

| Date | Change | Source |
|---|---|---|
| 11 Sep 2025 | Memory for Team and Enterprise; incognito chat for all users | [Anthropic](https://claude.com/blog/memory) |
| 23 Oct 2025 | Memory for Pro and Max | Anthropic |
| 2 Mar 2026 | Memory for the Free plan, plus easier import from other chatbots | [Engadget](https://engadget.com/ai/anthropic-brings-memory-to-claudes-free-plan-220729070.html) |
| 25 Aug 2026 | Memory works across chat and Cowork in the cloud; memory items listed under Settings > Your Claude > Topics | [Anthropic changelog](https://claude.com/changelog/memory-across-chat-and-cowork) (read 9 Dec 2026) |

On Team and Enterprise, owners decide whether memory is available. In most organizations created on or after 31 October 2026 (Pacific Time), memory starts on for each member unless they turned it off before. In older organizations it starts off for each member until they turn it on.

## What Claude remembers, and what it won't

Claude's memory leans toward work. Anthropic's import guide says Claude "may not retain imported personal details unrelated to work."

**Sensitive topics are off by default.** Claude doesn't store personal or sensitive subjects, such as health, race, religion, politics or gender identity, unless you turn on "Include sensitive topics in memory" in Settings > Your Claude. When it declines to save something for that reason, it shows a one-time notice in chat the first time.

**Some things are never saved, even if you ask:** government ID numbers, criminal history, financial account numbers and immigration status. Claude tells you when it can't save something for this reason.

**Deleted chats don't delete memories.** When a conversation is deleted, memory entries generated from it stay. Delete those entries yourself in the memory panel, while memory is on. Anthropic's chat search and memory article, read 8 December 2026, says so.

**Claude tidies its memory in the background.** On Pro, Max and Ultra, Claude now and then reviews your memory. It links related notes, merges duplicates and moves outdated lines under a History heading in the same note. Anthropic says it adds no new facts. Lines it removes are kept for up to 30 days, and you can ask support to restore them within 14 days. A custom data retention period, if your organization sets one, can also delete old entries (project memory is not affected).

**Claude picks which memory to use, message by message.** With memory on, Claude looks for saved topics that match your message and uses them in the reply, with no setup. Anthropic's chat search and memory article says this is rolling out gradually on Pro, Max and Ultra. The article says the automatic lookup does not run in projects, Cowork tasks, shared chats, incognito chats, or chats with memory turned off. Projects keep their own memory rules, described above (read 10 December 2026).

## How to turn Claude memory on, off or reset it

Steps for the current memory experience on web and desktop (Anthropic's help article, read 8 December 2026):

1. Open **Settings > Your Claude** (or **Settings > Memory** in the older Settings layout).
2. Turn **Generate memory from chats** on or off to control memory (the help article's name for the toggle). In the older layout, it is under Settings > Memory.
3. Toggle **Search and reference chats** to control chat search (paid plans).
4. Use the memory panel to read topics, edit them, or tell Claude what to change or remove.
5. To stop memory without deleting it, **pause** it. Existing memory stays, but nothing new is added and nothing is used.
6. To wipe everything, **reset** memory. This "permanently deletes all memories including project memories" and can't be undone.

For a single conversation, two options:

- **Incognito chat** (the ghost icon) isn't saved to chat history, and Claude won't pull information from it when it searches past chats. Anthropic's help page says incognito chats don't contribute to memory. It's on every plan.
- **Memory off for one chat** (the "+" menu, before your first message) keeps the chat in history and searchable but leaves it out of memory.

A few Team and Enterprise organizations still use legacy memory, which lives under Settings > Capabilities instead.

## How to import memory into Claude from ChatGPT or Gemini

Anthropic's [import and export guide](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude) lists three steps (dated 2 November 2026, read 11 December 2026). Memory imports are available on Free, Pro, Max, Ultra, Team and Enterprise plans, on the web and Claude Desktop. Anthropic calls imports "experimental and still in active development", so check what arrived:

1. **Export from the other assistant.** Use Anthropic's suggested prompt, which starts "I'm moving to another service and need to export my data" and asks for one code block of dated entries. Edit it to leave out anything sensitive.
2. **Start the import.** In Claude, open the import flow from Settings > Your Claude (older layout: Settings > Memory).
3. **Paste and add.** Paste the text and click **Add to memory**. Claude stores it as individual entries. Check them in the memory panel, then click **See what Claude learned about you** to start a chat about what it took in.

Limits to know: only memory transfers, not chat history. The article says Claude's memory focuses on work topics, so it may not keep imported personal details unrelated to work. To **export** Claude's memory, ask in a chat: "Write out your memories of me verbatim, exactly as they appear in your memory," and save the result. Memory data is also included in a full account data export.

If you're coming from ChatGPT, the guide on [how to find ChatGPT memory](/articles/how-to-find-chatgpt-memory/) shows where to view what it saved before you export. For a memory your own agent can read and write, see [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/).

## Claude's context window in the apps

Memory and the context window are different things. The **context window** is how much text Claude can read in one conversation; memory is what carries across conversations. The [context window guide](/articles/context-window-of-an-llm/) explains the difference.

Anthropic's [context window article](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans) for paid plans (Pro, Max, Ultra, Team, Enterprise; read 9 December 2026) lists sizes by model in chat:

| Context window | Models (Claude chat, read 9 Dec 2026; the 9 Dec copy changed Haiku 5.5 and Sonnet 4.6 from the 8 Dec copy) |
|---|---|
| 1M tokens | Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5, Haiku 5.5 |
| 500K tokens | Fable 5, Opus 4.8, Opus 4.7, Opus 4.6; Sonnet 4.6 on Team and Enterprise plans only |
| 200K tokens | Other models |

Claude Code and Cowork have their own limits, and they differ from chat. The same help article (read again 11 December 2026) lists them per surface:

| Surface (11 Dec 2026 copy) | 1M tokens | Other sizes and notes |
|---|---|---|
| Chat | Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5, Haiku 5.5 | 500K: Fable 5, Opus 4.8, 4.7, 4.6, Sonnet 4.6 (Team and Enterprise only). Other models 200K |
| Claude Code | Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, Opus 4.8, 4.7, Sonnet 5.5, Sonnet 5, Haiku 5.5 | Opus 4.6 and Sonnet 4.6 reach 1M only with the `[1m]` model name (for example `claude-opus-4-6[1m]`) set with `/model`; on Pro, usage credits must be on. The page gives no size for them without it |
| Cowork | Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, Opus 4.8, 4.7, Sonnet 5.5, Sonnet 5 (which compacts at 500K) | 500K: Haiku 5.5. 200K: Opus 4.6, Sonnet 4.6 (Team and Enterprise only), Haiku 4.5 |

On paid plans with code execution enabled, Claude **automatically summarizes earlier messages** when a chat nears its limit, which "allows conversations to continue indefinitely in most cases" ([Anthropic's context window article](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans), read 9 December 2026). The full history stays available to reference, but these long chats use more of your usage limit.

## Memory for developers: the Claude API and Claude Code

The app memory above isn't exposed through the API. Developers have two separate mechanisms.

### The memory tool in the Claude API

The [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) (read 12 December 2026; the entry type, helper name and example match) lets Claude create, read, edit and delete files in a `/memories` directory across conversations. It runs **client-side**: Claude asks for an operation and your code executes it against storage you control. It's available on all Claude 4 and later models; the tools entry is `{"type": "memory_20250818", "name": "memory"}`. The Python SDK ships a local-filesystem implementation:

```python
import anthropic
from anthropic.tools import BetaLocalFilesystemMemoryTool

client = anthropic.Anthropic()
memory = BetaLocalFilesystemMemoryTool(base_path="./memory")

runner = client.beta.messages.tool_runner(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user",
               "content": "Remember that customer Acme Corp prefers email follow-ups."}],
    tools=[memory],
)
print(runner.until_done().content)
```

If you write your own handler, Anthropic's docs require rejecting any path outside `/memories` to block directory traversal. The tool also pairs with compaction for long-running agents: compaction shrinks the conversation, memory keeps what must survive it. In Claude Code, a local proxy such as [Headroom](/articles/headroom-context-compression/) can also shrink tool outputs before they reach the model, which delays the point where compaction is needed.

### Claude Code memory

[Claude Code](https://code.claude.com/docs/en/memory) uses **CLAUDE.md** files that you write (project, user or organization rules) and **auto memory**, notes Claude writes itself about your preferences, corrections, project context and references. Auto memory lives per repository in `~/.claude/projects/<project>/memory/`, and the first 200 lines or 25KB load at the start of each session. For memory that searches past sessions instead of a capped file, [Hindsight](https://github.com/vectorize-io/hindsight)'s Coding Agents package keeps one memory bank per repo by default, shared by 22 CLI agents including Claude Code. Since 0.9.0, one bank can also serve several repos, with branch-aware memories. Since version 0.9.0 (30 November 2026), memory comes back after a compaction. Its limits: the older Claude Code-only plugin is retired, and memory lives in Hindsight Cloud, a server you run, or a local daemon. See [AI coding agent memory](/articles/ai-coding-agent-memory/). Code-graph tools such as [CodeGraph](/articles/codegraph-memory/) are a different layer: they index the repo's structure so Claude Code finds code without grepping, but they don't remember past sessions. Workflow bundles add their own layer too: [Everything Claude Code (ECC)](/articles/everything-claude-code-memory/) saves session summaries with hooks and can learn small habits ("instincts") from your tool use, though that learning is off by default.

## How Claude's memory compares

Each chatbot keeps memory differently. The table uses each company's own help pages, read on 7 December 2026. Blank cells mean that page did not say.

| | Claude | ChatGPT | Gemini |
|---|---|---|---|
| What it keeps | Memory topics you can read and edit, saved as you chat | Saved memories, a memory summary, and (when on) what it learns from past chats, custom instructions, files and connected apps such as Gmail | Facts and instructions you ask it to keep; memory of past chats when that is on |
| Searches old chats | Yes, on Pro, Max, Ultra, Team and Enterprise ([Anthropic](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)) | Yes, through Reference chat history; plan and region vary ([OpenAI](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)) | Yes, for users 18 or over on a personal account with Keep Activity on. The past-chats page says it is not in Live chats; Google's Live help page says Live can use past chats (English and US only). Both read 8 December 2026 ([Google](https://support.google.com/gemini/answer/16598469?hl=en)) |
| Deleting a chat removes its memory | No. Entries made from it stay until you delete them | Not necessarily: a separate saved memory stays | A deleted chat stops being used after a short delay ([Google](https://support.google.com/gemini/answer/16598469?hl=en)) |
| Keeping one chat out of memory | Incognito chat (all plans), or memory off for that chat | Temporary chat, which creates or updates no memories | Temporary Chat, which is not used to personalize later answers (Google's privacy hub, read 5 December 2026) |
| How long items last | A custom retention period can delete entries | No separate storage limit for chat history | Items you ask it to remember last at most 18 months ([Google](https://support.google.com/gemini/answer/16598625?hl=en)) |
| Where it is on | Free, Pro, Max and Ultra (on by default, per the 8 December help article); owners decide on Team and Enterprise | Varies by plan, region and platform | The "remember" feature is US only |

Claude's strengths in this table are editable topics, per-project memory you can isolate, and the background review of duplicates. ChatGPT reads from more sources. Gemini's "remember" feature has the most limits on who can use it: age, region and a personal account. For the wider comparison, see [best chatbot for memory](/articles/best-chatbot-for-memory/), and [Gemini AI long-term memory](/articles/gemini-ai-long-term-memory/) for Google's version in detail.

If you're building your own assistant on Claude and need memory per end user, the memory tool gives you files, not search or fact extraction. Teams often add a memory layer such as Mem0, Zep, Letta or Hindsight for that. Hindsight's strengths for this:

- **Long histories:** it reports 73.9 on BEAM 1M and 64.1 on BEAM 10M, against Mem0's 64.1 and 48.6 on the same tests, per Mem0's own comparison page. Hindsight's figures are Vectorize-run and Mem0's are Mem0-run; other vendors report higher scores under their own settings.
- `wrap_anthropic()` (the `hindsight-litellm` package) wraps the Anthropic SDK client, so memories are recalled before each call and retained after.
- A Claude Agent SDK package, `hindsight-claude-agent-sdk`, gives retain, recall and reflect as in-process MCP tools.
- Its README lists Claude among the existing subscriptions it can use without an API key.
- Its observations keep the quotes behind them and a count of supporting facts.
- **Memory Defense** is opt-in per bank: it scans each retain against 45 secret and personal-data patterns and either redacts the match or blocks the item before it is stored. The [Hindsight README](https://github.com/vectorize-io/hindsight) describes it, and Hindsight's [pricing page](https://hindsight.ai/pricing) lists it as an Enterprise feature (both read 10 December 2026). It covers what Hindsight stores, not Claude's own memory files, so it doesn't clean up a `/memories` folder you write yourself.

Its limits: by default every write calls an LLM, so each retained turn costs more than the memory tool's plain files. Retain's `chunks` mode stores text with no LLM call, and consolidation can be turned off; the default modes do not. By default it returns more context per retrieval than Mem0: Mem0's comparison page measured 23.9K to 43.6K tokens for Hindsight, against under 7K for Mem0, so set `max_tokens` lower if that matters. Compliance: Hindsight has no published compliance certifications. Mem0's comparison page lists SOC 2 Type 1 and HIPAA for Mem0, so for regulated data, ask Vectorize before you rely on Hindsight. The [AI agent memory guide](/articles/ai-agent-memory-explained/) explains the options.


## FAQ

### Does Claude AI have long-term memory?

Yes. Claude can save memory as individual topics while you chat and use them in later conversations, and paid plans can also search past chats. Anthropic's chat search and memory article (read 8 December 2026) says memory is on by default for Free, Pro, Max and Ultra; check the toggle. On Team and Enterprise, owners decide whether it is available: in most organizations created on or after 31 October 2026 it starts on for each member, in older ones each member turns it on. You can view, edit, pause or reset it in Settings > Your Claude (Settings > Memory in the older layout).

### How is Claude's memory different from ChatGPT's?

Both save facts across chats and let paid users search old chats. Claude keeps memory as topics you can edit, and a deleted chat leaves its memory entries behind. ChatGPT keeps saved memories and a memory summary, and it can reference past chats. Both help pages (read 8 December 2026) say that deleting a chat does not remove the memory made from it: Claude's says it does not, ChatGPT's says it does not necessarily. The side-by-side table is in the section on how Claude's memory compares.

### How do I import my ChatGPT memory into Claude?

Ask your old assistant to list everything it remembers about you (Anthropic provides a prompt), then in Claude go to Settings > Your Claude (older layout: Settings > Memory), open the import flow, paste the text and click Add to memory. Anthropic's import article moves memory only, not chat history. Anthropic's import article (dated 2 November 2026, read 11 December 2026) says memory imports are available on Free, Pro, Max, Ultra, Team and Enterprise plans, on the web and Claude Desktop. It also calls imports 'experimental and still in active development', so Claude may not always keep everything you import. It moves memory only, not chat history, and says Claude's memory focuses on work topics.

### Is Claude's project memory separate from my other chats?

Not fully, by default. Per Anthropic's help center (November 2026), each project has its own memory, but inside a project Claude also uses your memory from regular chats, and it can reference project memory outside projects. It never uses another project's memory. To isolate a project, turn off Use account memory under Memory on the project's page.

### How do I turn off Claude's memory, or keep one chat out of it?

Open Settings > Your Claude and switch off Generate memory from chats. To stop new memory but keep what's saved, pause it instead. For one conversation, use an incognito chat, which isn't saved to memory or history, or turn memory off for that chat from the + menu before your first message (the chat stays in history). Anthropic's help article (read 8 December 2026) says deleting a chat does not delete memory made from it, so delete those memory entries yourself in the memory panel.

### Can I see and edit what Claude remembers?

Yes. Open Settings > Your Claude, select Manage next to Your memory, and the saved items are listed under Topics. Open a topic to read it, use the edit icon to change it, or Delete to remove it. You can also tell Claude in chat to remember, change or forget something. Anthropic's help article (read 11 December 2026) also says Reset memory permanently deletes all memories, project memories included, while Pause memory keeps what is saved and stops new memory.

### How large is Claude's context window?

In the Claude apps on paid plans it depends on the model. Per Anthropic's context window article (re-read 9 December 2026), Fable 5.2, Fable 5.1, Opus 5.5, Opus 5, Sonnet 5.5, Sonnet 5 and Haiku 5.5 have 1M tokens; Fable 5, Opus 4.8, 4.7 and 4.6 have 500K, and Sonnet 4.6 has 500K on Team and Enterprise plans only; other models have 200K. Claude Code and Cowork have their own lists (Cowork gives Opus 4.6 and Haiku 5.5 smaller windows than chat). With code execution on, Claude summarizes older messages in long chats so they can continue. Anthropic's help article was re-read 11 December 2026.

### Does Claude's memory carry into Cowork and Claude Code?

Partly. Cowork shares memory with chat only when it runs in the cloud. Cowork sessions that run locally on your computer don't use memory (Anthropic's chat search and memory article, read 8 December 2026). Claude Code is separate: it reads the CLAUDE.md files you write and its own auto memory notes, not your chat memory. See the Claude Code section of this page; its paths were checked 1 November 2026.

