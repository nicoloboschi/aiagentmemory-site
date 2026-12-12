# Grok Bot Memory: How xAI's Bots Remember, and Plugins

> How Grok Bot memory works: what each Bot remembers, what all Bots share, what xAI hasn't documented, and the Hindsight, Supermemory and claude-mem plugins.

Source: https://aiagentmemory.org/articles/grok-bot-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Grok Bot memory** is per Bot. xAI's docs say each Bot keeps its own "stable preferences, important facts, and summaries from its work". Bots share a cloud computer, a skill library and connected apps, but not learned memory. For memory shared across Bots and other tools, you add a plugin such as Hindsight, Supermemory or claude-mem. (Checked 11 December 2026.)

Everything below comes from xAI's [Grok Bot docs](https://docs.grok.com/grok-bot/overview), the [launch post](https://x.ai/news/introducing-grok-bot) and each plugin's own documentation. Checked 9 to 11 December 2026: xAI's Bots page (memory lines, iPhone duplicate rule, Hide from sidebar, import steps, Team Bot and group-chat lines; the page says "Last updated December 9, 2026"), the overview's app list (no Garmin or fitness app), and the Hindsight, Supermemory and claude-mem Grok Bot pages (Hindsight's still says its listing is "in review"). Star counts are from the GitHub API on 11 December 2026, pulled about 16:20 UTC (Hindsight 70,540; claude-mem 122,584). Grok Bot is in beta (launched August 11, 2026), so details may change.

## What is Grok Bot?

**Grok Bot is xAI's always-on agent app. You create named Bots, give each one a job, and they work on a cloud computer with a browser, a filesystem and a terminal, keeping context between conversations.** xAI launched it in beta on August 11, 2026, for SuperGrok and Cursor subscribers.

The launch post describes the memory goal in plain terms: Bots "remember conversations, learn how you like things done, and get sharper the more you work together." The current docs list desktop apps for macOS, Windows and Linux, and mobile apps for iPhone, iPad and Android. The computers the Bots use run in Cursor's cloud.

Grok Bot is a different product from Grok on grok.com. The consumer chatbot's memory feature is a separate thing. Grok Build is a coding agent, and also a separate thing. Grok Build got its own memory on 16 September 2026: after each completed turn it writes notes per project, and `/memory` lists them ([xAI's announcement](https://x.ai/news/grok-build-memory), read 11 December 2026). That announcement covers Grok Build only; it says nothing about Grok Bot memory.

## How Grok Bot memory works

xAI's [Bots page](https://docs.grok.com/grok-bot/bots) is the main source on memory. It says: "A Bot retains stable preferences, important facts, and summaries from its work, which lets it keep a role over time without replaying every prior message."

The docs also tell you how to use it. In a Bot's first message, give it its job, sources and approval boundaries, and ask it to remember them. When you find a lasting preference or rule later, tell the Bot and ask it to remember that too.

xAI is clear about what memory is not. "Memory is not a substitute for an authoritative source." Keep facts that change in the system they come from, and ask the Bot to reopen current data before an important decision. Safety rules belong in approvals, "rather than memory alone".

What xAI does not publish is how memory is stored or searched. The docs don't say whether it's a summary, a file, a search index or a mix. Two outside sources give partial answers:

- **claude-mem's Grok Bot docs** say each Bot has a local data folder under `$HOME/.grok-bot` by default, with a `memory/log/` folder holding monthly `YYYY-MM.md` logs and a `profile.md` that the app owns.
- **RuntimeWire** reverse-engineered Grok Bot desktop 0.39.0 on September 4, 2026. It [found server methods](https://runtimewire.com/article/grok-bot-is-building-server-synced-memory-for-its-ai-coworkers) for storing versioned per-Bot "memory shards" (a profile plus keyed logs) behind a rollout flag named `grok_bot_server_memories`. The report says there's no confirmed call site, and xAI hasn't announced the feature.

## Numbers and gaps, checked 11 December 2026

xAI publishes no memory size, expiry or price. This is what the sources do and do not give.

| What | Figure | Source |
|---|---|---|
| Grok Bot beta launch | 11 August 2026 | xAI's launch post (read 7 December 2026) |
| Bots page date | "Last updated December 9, 2026" (read 11 and 12 December 2026; a 10 December read said December 8) | xAI's Bots page |
| Memory size limit | None published | xAI's Bots page (read 12 December 2026: no size figure in its memory text) |
| How long a memory is kept | None published | same |
| Export of memory | None documented | same |
| Token cost of memory | None published | same |
| Dated work log | Kept; the page gives no limit on how far back | Bots page (read 6 December 2026) |
| Hindsight Grok Bot plugin listing | "Marketplace listing in review"; not in the Grok Bot or Cursor marketplace | Hindsight's Grok Bot page, read 11 December 2026 |
| Hindsight and claude-mem GitHub stars | 70,540 and 122,584 | GitHub API, 11 December 2026 |
| Hindsight BEAM 1M and 10M | 73.9 and 64.1 | Hindsight's own site: Vectorize-run (AMB), not a Grok Bot test |

## What each Bot keeps, and what all Bots share

This is the part that matters most if you run more than one Bot. Learned memory stays with one Bot. Almost everything else is shared across your account.

| Thing | Per Bot or shared | Source |
|---|---|---|
| Learned memory (preferences, facts, work summaries) | Per Bot | Bots page |
| Conversation history | Per Bot | Bots page |
| Routines (when to run a workflow) | Per Bot | Skills, routines and automations page |
| Routine run records | Per routine, last 20 kept | Skills, routines and automations page |
| Private skills (how to do a task) | Shared: "one library shared by all your Bots" | Skills, routines and automations page |
| Cloud computer: files, browser sessions, sign-ins | Shared, owned by your account | Computer and apps page |
| Connected apps (installed as plugins) | Shared: "available to every Bot you run" | Computer and apps page |

Bots pass context to each other through direct messages, group chats and shared files, the docs say. The one native shared memory is the small set of facts about you (name, time zone): when one Bot learns one of them, your other Bots know it too. A note one Bot learned about its work stays with that Bot unless it writes it to a file or tells another Bot. Voice chats draw on the same memory: a Bot can use your earlier calls and your recent chat with it. In a group chat, each Bot keeps its own memory, and everyone in the group can read what your Bot says, so tell your Bot what to keep out of it (xAI's Bots page, read 7 December 2026). For teams on Enterprise, xAI's security FAQ (last updated 23 November 2026, read 7 December 2026) says Auto-review rules do not review memory writes, so an admin's review rules don't cover what a Bot saves.

Two lifecycle rules follow from this. On iPhone, duplicating a Bot copies its profile, settings, enabled skills, routines and avatar, but "not conversation history, learned memory, or attachments" (the Bots page says this for iPhone only). Deleting a Bot erases its profile, conversations, memory, routines and attachments, including the shared facts it saved for your other Bots, and cannot be undone. Files and sign-ins on the shared computer can remain, and "backend retention follows the applicable Cursor terms." To take a Bot off your list and keep its memory, choose "Hide from sidebar". The page says this removes the Bot from the main list without deleting its work or pausing its routines, and that hidden Bots "stay active and keep their history". It now names memory too: "If you may need the work later, or want to keep the Bot's memory, choose Hide from sidebar" (read 10 December 2026; earlier reads named no memory for this step). Deleting your account deletes the memory of all your Bots (xAI's Bots page, read 8 December 2026).

To see, correct or remove a memory, the Bots page says to ask the Bot in chat, because a personal Bot has no memory screen. Examples from the page: "What do you remember about me?", "That's out of date. I moved to Denver." and "Forget that I'm on the launch team." To remove a shared fact completely, ask the Bot that saved it. A [Cursor forum request](https://forum.cursor.com/t/grok-bot-desktop-ios-memory-management/168066) from launch day complained that no settings screen lists memories. That complaint predates the chat-based steps above.

## How the other agent tools keep memory

People compare Grok Bot with the coding and chat tools they already use. Here is how each one handles memory, from its own docs read on 8 December 2026:

| Tool | Writes memory itself | Default | How you see or delete it |
|---|---|---|---|
| **Grok Bot** | Yes: "stable preferences, important facts, and summaries from its work", plus a dated log | Not stated | Ask the Bot in chat; deleting a Bot erases its memory |
| **Claude Code** | Yes, auto memory. Only the first 200 lines or 25 KB of its index load | On in local sessions | The `/memory` toggle |
| **Codex** | Yes, from past chats, after they have been idle | Off: "Local Codex memories are off by default." | `/memories` for the current chat; `memories = true` in config turns it on |
| **GitHub Copilot** | Yes: repository facts and user preferences | On for Pro, Pro+ and Max; Business and Enterprise need an admin to turn it on | Settings > Copilot > Memory on GitHub; `/memory` in the Copilot CLI |
| **Kiro** | Yes: notes carried from one chat session to the next | "Don't use" | The Memories view in the IDE; right-click a memory and choose Delete |
| **Grok Build** (xAI's coding agent, not Grok Bot) | Yes: notes per project, written after each completed turn; `/dream` merges them into topic files | Not stated | `/memory` opens a read-only browser; the files are on disk |

Sources: [xAI Bots page](https://docs.grok.com/grok-bot/bots); [xAI, Memory in Grok Build](https://x.ai/news/grok-build-memory) (16 September 2026, read 11 December 2026); [Claude Code memory](https://code.claude.com/docs/en/memory), read only in part this run, so only the lines above were checked; [Codex memories](https://learn.chatgpt.com/docs/customization/memories?surface=app), the page that developers.openai.com/codex/memories redirects to; [GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory); [Kiro memory](https://kiro.dev/docs/memory/).

xAI's Bots docs do not say how or where Grok Bot memory is stored or searched. For the same comparison across coding agents, see [AI coding agent memory](/articles/ai-coding-agent-memory/).

## Memory plugins for Grok Bot

Three memory tools document a Grok Bot integration. All three work around the same limit: Grok Bot runs no plugin lifecycle hooks. Hindsight's docs say "a plugin's hooks never run", and claude-mem's docs say Grok Bot "has no session-start, file-read, or tool-use hooks". So a plugin can't force a recall before every task. It either gives the Bot skills it has to choose to use, or watches its transcripts from outside.

| | Hindsight | Supermemory | claude-mem |
|---|---|---|---|
| How it connects | MCP server + six skills | Plugin added from its x.ai page + three skills | Local worker that tails Bot transcripts |
| Install | Paste `connect-prompt.md` into a Bot, then OAuth sign-in | "Add to Grok Bot" on its x.ai plugin page, restart | `npx claude-mem install --ide grok-bot` (claude-mem 13.24+; npm 13.23.x rejects it). Pre-selects CMEM Pro as the observer; `--provider host` is the opt-in local one |
| Memory layout | One bank per Bot (`grok-bot::<bot-name>`), `grok-bot::shared` for team knowledge, and `cursor::<project-name>` for Cursor agents | Not stated in its docs | Observations tagged by Bot (`agentId`) |
| Shared memory across Bots | Yes, shared bank and Bot-to-Bot handoffs | Same account, scoping not documented | One local store, tagged by Bot |
| Reads other tools' memory | Yes: Claude Code, ChatGPT, Hermes, OpenClaw banks (read only) | Not documented | Same worker as its other installs, if you run them |
| Where data lives | Hindsight Cloud, or self-hosted (needs public HTTPS MCP with OAuth 2.1) | Supermemory cloud | Storage on your machine (`127.0.0.1`), or a remote worker. The default observer sends observation extraction to cmem.ai; `--provider host` keeps it on your Grok login |
| Open source | Yes, MIT (70,540 GitHub stars, 11 Dec 2026) | Server source not public | Yes (122,584 GitHub stars, 11 Dec 2026) |

Sources: [Hindsight Grok Bot docs](https://hindsight.ai/oss/sdks/integrations/grok-bot) and [launch post](https://hindsight.vectorize.io/blog/2026/10/09/grok-bot-agent-memory) (October 9, 2026); [Supermemory Grok Bot docs](https://supermemory.ai/docs/integrations/grok-bot); [claude-mem Grok Bot docs](https://docs.claude-mem.ai/grok-bot). Star counts from the GitHub API. We found no Grok Bot plugin from Mem0.

**Supermemory** is the simplest install: it's a listed plugin you add from x.ai, then you ask the Bot to sign in. Its three skills are `memory-init` ("learn this codebase and remember it"), `memory-save` and `memory-search`, all triggered by plain requests. Its docs don't say how memories are scoped between Bots.

**claude-mem** suits people who already use it with Claude Code and want Grok Bot work in the same local store. It needs no xAI API key. Its default install is CMEM Pro: the observation step (turning transcripts into short notes) runs on cmem.ai's inference endpoint, not on your machine. Add `--provider host` to run that step on your own Grok login instead; it needs no API key and no Claude CLI. The local worker still keeps sessions on 127.0.0.1 by default (claude-mem's Grok Bot docs, read 7 December 2026). Its docs warn that the observation queue lives in RAM, so restarting a healthy worker drops it. More on the tool in our [claude-mem guide](/articles/claude-mem/).

## Where Hindsight fits

Hindsight is the plugin built most directly for running several Bots. Each Bot writes to its own bank (`grok-bot::<bot-name>`), and all Bots share `grok-bot::shared`, which holds team knowledge, an "About the user" profile and handoff notes tagged `handoff:<receiver>`. The same plugin also keeps a `cursor::<project-name>` bank for what a Cursor agent learns in one project, named after the open workspace folder. Hindsight's Grok Bot page (read 11 December 2026) lists all three banks. A `routine-memory` skill adds a recall and a retain step to each routine, so a scheduled run reads what the last run did. That fills the gap in the table above: native memory doesn't cross Bots, and routines only keep run records.

It's also the only one of the three that reads memory other tools wrote. If Claude Code, ChatGPT, Hermes or OpenClaw already write to Hindsight banks, a Bot can read them. It finds them with `list_banks` and judges which are relevant; nothing maps them in a config file. For how that works in Hermes, see [Hermes Agent memory](/articles/hermes-agent-memory/).

Bots that run for months build long histories, and that is where Hindsight's numbers lead Mem0's. Mem0's own comparison page shows Hindsight at 73.9 against Mem0 Platform's 64.1 on BEAM at 1M tokens, and 64.1 against 48.6 at 10M. The same page shows the two level on LongMemEval: 94.6 for Hindsight against 94.4 for Mem0, a gap of 0.2 points. Hindsight's own site lists its rows as Vectorize-run AMB results, and Mem0's page is vendor-run too, so none of these are independent. Other vendors self-report higher BEAM scores under their own settings, so Hindsight does not lead BEAM at every size. Supermemory's own number is 85.2 with a Gemini-3 setup (81.6 with GPT-4o), as copied in Hindsight's paper. These are benchmark runs, not Grok Bot tests; no one has published a Grok Bot memory benchmark. Hindsight's server is MIT-licensed, with graph, temporal recall and consolidation all in the open-source version ([GitHub](https://github.com/vectorize-io/hindsight)).

The limits, from Hindsight's own docs:

- **Recall isn't guaranteed.** With no hooks, the Bot must choose to run the memory skills.
- **The OAuth grant is broad.** It reaches every bank in the authorized organization. "Read only" for other tools' banks is a rule in the skills, not a server permission.
- **The Bot's name is its bank ID.** Setup won't start while a Bot is still named "Grok Bot". The docs say the name becomes the bank ID, but not what happens to the old bank if the Bot is renamed later, so name it before setup (Hindsight's Grok Bot docs, read 7 December 2026).
- **Bots can't delete memory.** You remove things in the Hindsight dashboard.
- **No marketplace listing yet.** Hindsight's Grok Bot page, read 6 December 2026, says it is "not in the Grok Bot or Cursor marketplace yet", so setup is the pasted prompt, `connect-prompt.md`.
- **Cost.** In its default concise mode, each retain sends the text to an LLM to extract facts (Hindsight's retain docs, read 8 December 2026). The `chunks` mode skips that call but stores no extracted facts. Hindsight also returns more context per recall than Mem0 by default (by Mem0's own figures, 3.6x to 6.5x: 23.9K to 43.6K tokens against 6.7K). Set a lower token budget if that matters.

For a wider view of Hindsight's design, see [Hindsight AI memory](/articles/ai-memory-hindsight/).

## How to give Grok Bots memory that lasts

1. **Name each Bot for its job first.** Plugin memory (and your own sanity) depends on a stable name.
2. **Use the first message well.** Give the Bot its job, sources and approval limits, and ask it to remember them, as xAI's docs advise.
3. **Put shared facts in shared places.** Native memory doesn't cross Bots. Use files in `/workspace` on the shared computer, or a plugin's shared bank.
4. **Save repeatable work as skills.** Skills are already shared by all Bots, so a process saved once is reused by every Bot.
5. **Don't trust memory for live data.** Have the Bot reopen the source for anything that changes, as the docs say.
6. **Pick a plugin by need.** Several Bots plus other tools: Hindsight. Quickest install: Supermemory. Everything local with Claude Code: claude-mem.
7. **Check what's stored.** Ask the Bot what it remembers, and look in the plugin's dashboard, since the docs describe no memory viewer in the app.

For the same question in another agent app, see [Codex memory](/articles/codex-memory/) and [Claude Code memory](/articles/claude-code-memory/).


## FAQ

### What is Grok Bot memory?

Each Bot's own memory. xAI's Bots page (re-read 9 December 2026) says a Bot 'retains stable preferences, important facts, and summaries from its work'. It also says each Bot has its own memory, but a few facts about you, such as your name and time zone, are shared by all your Bots. Memory is not shared natively across Bots; a plugin such as Hindsight adds a shared bank.

### Does Grok Bot have memory?

Yes. xAI's docs say a Bot can retain stable preferences, important facts and summaries from its work. That memory belongs to one Bot: Bots keep separate conversations and learned memory. A few facts about you, such as your name and time zone, are shared by all your Bots. Other context passes between Bots through direct messages, group chats and files on the shared computer.

### Does Grok Bot save memories on its own?

Yes. A Bot decides by itself what is worth keeping, and it doesn't ask first. It often mentions a save in its reply, but not every save shows up in the chat. To be sure it keeps something, ask it to remember, for example 'Remember that I'm out every Friday' (xAI's Bots page, read 6 December 2026).

### Does Grok Bot have a Garmin integration?

We found none. The xAI Bots and overview pages, read 8 December 2026, name no Garmin connection. The overview's integration list (Slack, Notion, Google Drive, Google Calendar, Gmail, Granola and Teams) has no fitness app. The full Connect apps list was not checked. For fitness files, keep the export in the shared computer's workspace and save a short summary in memory. xAI's docs describe memory as preferences, facts and summaries, not files.

### Can I copy a Grok Bot's memory to a new Bot?

No. On iPhone, duplicating a Bot copies its profile, settings, enabled skills, routines and avatar, but not its conversation history, learned memory or attachments. xAI's Bots page states this for iPhone only (re-read 6 December 2026). To carry facts over, save them in a shared place: a file in the shared computer's workspace, or a plugin's shared bank.

### Does a shared Grok Bot template carry its memory?

The Bots page does not list learned memory as part of a shared template. A public template link shows the Bot's identity, description, skills and routines. Adding a template creates a copy on the recipient's account, and the recipient never gets your computer, logins or conversation history (xAI's Bots page, read 11 December 2026). Move facts through a shared file or a plugin's bank instead.

### Can I bring my memory from ChatGPT or Claude into a Grok Bot?

Yes, with a prompt. xAI's Bots page (last updated 9 December 2026, read 11 December 2026) says to open Settings, then General, and choose Start import. Copy the prompt into a chat with your other assistant, paste its answer into the second box, and choose Add to memory. Grok Bot sends it to your primary Bot. The docs describe no file import.

### How do I rebuild a Grok Bot and keep only the important memory?

Duplicating on iPhone carries no learned memory, so move the facts yourself. Ask the old Bot to write its rules and the facts you need to a file on the shared computer, then ask the new Bot to read that file and remember what matters. Ask the Bot to forget anything out of date, with xAI's wording, 'Forget that...'. xAI's docs don't say how memory affects token use, so a shorter memory is the only lever the docs give you.

### Does Grok Bot remember what it did in the past?

Yes, in a dated log. xAI's Bots page says a Bot keeps 'a dated log of what it has worked on with you' as part of its memory (read 6 December 2026). The page gives no limit on how far back that log goes, and it describes no way to export it.

### Do Grok Bots share memory with each other?

Not natively. Each Bot's learned memory is its own, except a few facts about you (name, time zone), and duplicating a Bot does not copy its memory. What all your Bots share is the cloud computer (files, browser sessions, sign-ins), the private skill library and connected apps. Plugins such as Hindsight add a shared memory bank that every Bot can read and write.

### Which memory plugins work with Grok Bot?

Three documented ones as of October 2026: Hindsight (one bank per Bot plus a shared team bank, and read access to memory from Claude Code, ChatGPT, Hermes and OpenClaw), Supermemory (init, save and search skills) and claude-mem (a local worker that watches Bot transcripts). Grok Bot runs no plugin lifecycle hooks, so all three depend on skills or log watching.

### What memory features does Grok Bot have?

Each Bot keeps its own stable preferences, rules you ask it to keep, facts about you and a dated log of its work with you. What a Bot saves in one chat, it remembers in all your chats with it. Logins, cards and contact details belong in the Vault, not in memory. In a voice chat, a Bot can also draw on your earlier calls and your recent chat with it. Reset a conversation and the memory stays; delete the Bot and its memory is deleted (xAI's Bots page, read 8 December 2026).

### Can I see what my Grok Bot remembers?

Personal Bots have no memory screen. xAI's docs say to ask the Bot in chat, for example 'What do you remember about me?'. The docs describe no export of memory. To put facts in, use Settings, General, Start import, then Add to memory.

### Does a Grok Bot's memory use tokens or cost more over time?

xAI's docs don't say how memory affects token use or cost. They do say the point of memory is to keep a role over time 'without replaying every prior message'. Keeping facts short and in the right place is still the safe habit, but no xAI page gives a size limit or a cost. To see what a Bot has stored and trim it, ask 'What do you remember about me?', then tell it what to drop with 'Forget that...'.

### Does resetting a Grok Bot or deleting it erase its memory?

Resetting a conversation does not. xAI's docs (Bots page, read 9 December 2026) say the conversation history starts over while the Bot's memory, files, routines and settings are kept. Deleting a Bot erases its memory, and it also removes the shared facts that Bot saved for your other Bots, plus any template you shared from it. Deleting your whole account deletes the memory of all your Bots. To take a Bot off your list and keep its memory, the docs suggest Hide from sidebar. It removes the Bot from the main list without deleting its work or pausing its routines, and hidden Bots stay active and keep their history (xAI's Bots page, read 10 December 2026, which says to choose it 'if you want to keep the Bot's memory').

### Can a Grok Team Bot remember things for the whole team?

Yes, with limits. A Team Bot can learn things for the whole team, but the owner or a Manager approves what it learns from teammates. It does not save anything about you personally for the team, and what it remembers about working with you stays between you and the Bot. A teammate's Team Bot does not get the facts your own Bots share about you. In a group chat, each Bot keeps its own memory, and everyone in the group can read what your Bot says (xAI's Bots page, read 6 December 2026).

### How do I improve my Grok Bot's memory?

Tell the Bot a lasting rule in chat and ask it to remember, for example 'From now on, never send external messages without approval.' xAI's Bots page (read 12 December 2026) says the Bot keeps lasting rules in its memory, and that personal Bots no longer have a description or a Bot settings page: to change what a Bot does, tell it in chat. Put the Bot's job, sources and approval limits in its first message, and ask it to remember them. Check what it saved with 'What do you remember about me?', and correct stale facts with 'That's out of date.'

### Does claude-mem send Grok Bot memories to a server?

By default, partly. The default install (`npx claude-mem install --ide grok-bot`, claude-mem 13.24 or later) pre-selects CMEM Pro, so the step that turns transcripts into observations runs on cmem.ai's inference endpoint. Storage stays on your machine (127.0.0.1) unless you choose a remote worker. Add `--provider host` to keep the observation step on your own Grok login, with no API key (claude-mem's Grok Bot docs, read 7 December 2026).

### Does Grok Bot memory work in Chinese?

The Bots and overview pages we read on 8 December 2026 are in English and say nothing about memory in Chinese or any other language. They also do not say which language a Bot writes its saved notes in. To see what a Bot kept, ask it in chat, as the docs show: 'What do you remember about me?'

### Does Grok have memories?

Grok on grok.com and in its apps has a separate memory feature. Grok Bot is a different product, and its memory is per Bot, as this page describes. We did not open xAI's help pages for the consumer feature, so this page gives no steps or launch date for it.

