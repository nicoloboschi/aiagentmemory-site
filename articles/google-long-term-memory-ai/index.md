# Gemini AI Long-Term Memory: Does It Remember Past Chats?

> Yes, if Memory is on: Gemini uses past chats for 18+ users with a personal Google Account and Keep Activity on. How to turn it off, delete chats, or see its Memory summary.

Source: https://aiagentmemory.org/articles/gemini-ai-long-term-memory/ · Updated 2026-12-12 · aiagentmemory.org


**As of 12 December 2026, yes, if Memory is on.** Gemini AI can use details from your **past chats** to personalize answers, and it keeps the facts you ask it to **remember**. Past-chat memory needs you to be 18 or older, signed in with a personal Google Account, and **Keep Activity** on. You switch it in Gemini's personalization settings and erase it by deleting chats.

For a long time there was no list of saved memories to scroll through and prune, unlike ChatGPT or Claude. That has started to change: Google's help pages now describe a **Memory summary** you can view, edit and delete, with a change history. It works in the web and mobile apps. Google's Memory summary help page names no excluded countries (read 11 December 2026). For the separate "Remember that..." feature, the limits are stricter: that one needs a Google AI plan and is US-only, per Google's memory management page. Checked 11 December 2026: Google's past-chats page was re-opened and still says 18 or over, Keep Activity on, and not in Live chats. Re-checked 12 December 2026: the same page does not say whether Memory is on by default (new FAQ), and the release notes' newest entry is still 17 November. Each other Google page is dated where it is cited. The newest Gemini release note is 17 November 2026 (no memory change). Google's pages differ slightly by device and region, which is noted where it matters.

## Does Gemini have long-term memory?

**Yes. Gemini can remember across conversations in two ways. Memory of past chats lets it pull relevant details from your earlier Gemini conversations. Saved details are facts you ask it to remember, like "I'm vegetarian." Both are tied to your Google Account activity, and you control them through personalization settings and Gemini Apps Activity.**

Google launched past-chat personalization on 13 August 2025, [per its blog post](https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls/). It started with Gemini 2.5 Pro in select countries for users over 18, and the same announcement added Temporary Chats and renamed "Gemini Apps Activity" to "Keep Activity."

| Feature | What it does | Who gets it (read 11 Dec 2026) |
|---|---|---|
| **Memory of past chats** | Uses details from earlier chats in new answers | 18+, personal account, Keep Activity on |
| **"Remember that..."** | Stores specific facts you state | Google AI plan required; US only for now |
| **Memory summary** | A page that shows what Gemini understands about you, with edit, delete and a change history | Web and mobile app, 18+, personal account, Memory and History on; Google's help page names no country list (11 Dec 2026) |
| **Instructions** | Rules applied to every chat, like "start with a short summary" | All users |
| **Temporary chat** | A chat that isn't used for memory | All users |

## How Gemini's memory from past chats works

When Memory is on, Gemini can reference relevant earlier conversations to tailor a reply. Google's [past-chats help page](https://support.google.com/gemini/answer/16598469?hl=en) lists the requirements:

- Be 18 or over.
- Sign in with a **personal** Google Account. It "isn't available when you sign in to a work, school, or supervised Google Account."
- Have **Keep Activity** on. Without it, the feature is off.

The same page lists where it works (read 11 December 2026):

| Where you use Gemini | Memory of past chats |
|---|---|
| Mobile app, and web app at gemini.google.com | Yes |
| Gemini in macOS and in Windows | Yes |
| Gemini in Chrome, in countries where it is available | Yes |
| Gemini on your smartwatch | Yes |
| Live chats (voice) | Conflicting: the past-chats page says no; the Live help page says yes (see below) |

The past-chats page says it is "not available in certain features, like Live chats." Google's [Gemini Live help page](https://support.google.com/gemini/answer/15274899), read 10 December 2026, says Gemini "can use memories of your past chats" in Live, and that this "is only available in English in the US." The past-chats page still lists Live chats as an exception, so the two pages disagree; check both before you rely on either. In a text chat you can also ask Gemini to reference a past Live conversation.

To check whether a reply drew on your history, ask: **"Did you use any info from past chats?"** An earlier read of the iPhone version of this help page said the feature isn't offered in the EEA, Switzerland or the UK and needs Gemini set to English. The desktop page we could read on 7 December does not say that, so check the page for your device and region.

## Asking Gemini to remember specific facts

You can also tell Gemini directly: "Remember that I am vegetarian." To fix a fact, correct it in chat: "Actually, my daughter is 8, not 7," and Gemini says it will update its memory.

This narrower feature has stricter rules. Google's [memory management page](https://support.google.com/gemini/answer/16598625?hl=en) says you need a **Google AI plan**, and that for now it's **only available in the US**. Instructions are open to everyone. Add them under **Personal context > Your instructions for Gemini**, where you can edit, delete or switch them off. Google's page also says remembered items and instructions are **kept for at most 18 months**, then removed. You can add them again.

## Gemini's Memory summary: see, edit and delete what it knows

**Gemini now has a Memory summary: one page that shows what Gemini Apps "understands about you", which you can edit and prune by prompting, with a Memory history that records when each item was added or changed.** It's described on Google's [Memory summary help page](https://support.google.com/gemini/answer/18617127?hl=en) (read on 11 December 2026; Google gives no launch date on the page).

| | Memory summary |
|---|---|
| Where | Settings > **Personal Intelligence** > **Memory summary** (web and mobile app; Google's memory summary page, read 11 Dec 2026, says "only available in the Gemini mobile app and the Gemini web app") |
| What it shows | A summary of what Gemini has learned about you from chats and saved facts |
| Quick check | Ask Gemini "What do you know about me?" in a chat |
| Edit | Prompt it: "Add to my memory that I speak Japanese", "Remove my old phone number from your memory". Gemini may ask a follow-up question if the request is ambiguous |
| History | **Memory history** (top right) lists when information was added or modified |
| Who gets it | 18+, personal account, Memory and History on; web and mobile app only. The help page (read 11 Dec 2026) names no plan or country limit |
| Off switch | Memory toggle under Personal Intelligence; off stops Gemini from learning about you |

Two things to note. The summary is edited by prompting, not by ticking items in a list, so it sits between ChatGPT's editable memory list and Gemini's old "just delete the chat" model. And it is not the same gate as "Remember that...", which needs a Google AI plan and is US-only. If the summary isn't open to you, the [deletion steps below](#how-to-turn-gemini-memory-on-off-or-delete-it) are still the way to remove something. If you build your own agent, the open-source [Hindsight](https://github.com/vectorize-io/hindsight) server keeps memories in PostgreSQL on a server you run. Each observation (a belief built from many facts) carries the quotes it came from and a proof count, the number of facts behind it, so you can check what the agent believes about a user.

## Can you import memory from ChatGPT or Claude into Gemini?

**Yes. Since 26 March 2026, Gemini can import both your memories and your chat history from other AI apps, per [Google's announcement](https://blog.google/innovation-and-ai/products/gemini-app/switch-to-gemini-app/) (dated 26 March 2026, read 5 December 2026).** The same post renamed the "past chats" feature to "memory." Google doesn't name the source apps; it says "other AI apps."

Google's import page (read 11 December 2026) says compatibility and availability vary, the import is for users 18+, and it requires personalization in Gemini to be on. There are two separate imports, described on that [import page](https://gemini.google/import-memory/):

- **Memories.** Copy Gemini's suggested prompt into your old AI app, let it write a summary of your preferences and context, then paste that summary into Gemini's import settings. It's a text summary, not a file transfer, so it carries only what the old app chooses to write.
- **Chat history.** Request a data export from your old provider, then upload the ZIP under **Chat history import** in Gemini's settings. Google's limit is 5 GB per ZIP. Only the text of chats comes across; images and files generated in the old app, and project files, are not included. Imported chats show up in the chat list with an import icon, and you can delete one chat or a whole ZIP's worth at once.

Who gets it: personal accounts of users 18 and over, with personalization on. Google's post says business, Enterprise and under-18 accounts aren't supported, and it wasn't yet available in the EEA, the UK or Switzerland at launch.

## Gemini memory vs skills vs instructions

**Memory decides what Gemini knows about you. Skills decide how it does a repeated task. Instructions apply to every chat.** Since 30 September 2026, Gemini has **skills**: saved sets of instructions for a task, per [Gemini's release notes](https://gemini.google/release-notes/). Gemini "can now help you build custom skills from your chats" and runs a skill on its own when your prompt matches it. You can also stack skills, for example a writing-style skill plus a brand-guidelines skill.

Skills will replace **Gems**. Google says it "will automatically migrate your Gems into skills when Gems go away." This matters for memory because Google's past-chats help page says memory of past chats is "not available in certain features, like Live chats." Google hasn't said yet whether memory will work inside skills. On 13 October 2026 Google added a **Customize** item to the left menu, where you manage skills and 40+ connected apps.

| | Memory | Skills | Instructions |
|---|---|---|---|
| What it holds | Details from past chats and facts you asked it to remember | Steps for one kind of task | Rules for every reply |
| How it's created | Automatically from chats, or "Remember that..." | You write it, or Gemini drafts it from your chats | You write it |
| When it's used | When Gemini judges a past detail relevant | When your prompt matches the skill | Always |
| Who gets it (Dec 2026) | 18+, personal account, Keep Activity on | 18+, rolling out globally | All users |
| How to remove it | Delete the chats in Gemini Apps Activity | Delete the skill | Edit or delete the instruction |

A skill is closer to procedural memory (how to do something) and the memory feature is closer to [episodic memory](/articles/episodic-memory-in-ai-agents/) (what happened). Agent memory systems keep both kinds too.

## How to turn Gemini memory on, off or delete it

Google's pages use two labels for the same area, **Personal context** and **Personal Intelligence**, depending on device and version. The steps:

1. **Mobile app:** tap Menu, then your profile picture, then **Personal context** (or Settings > Personal Intelligence).
2. **Web app:** open Menu, then **Settings**, then **Personal context**.
3. Switch **Memory** on or off.
4. To remove what Gemini knows, open [Gemini Apps Activity](https://myactivity.google.com/product/gemini) and **delete every chat** that contains the information. Where Memory summary is available, you can instead open **Memory summary** and ask Gemini to remove the item (see above).
5. For information that came from a connected Google app, delete those chats **and** disconnect the app. Google says doing only one isn't enough.

Expect a lag. Google notes "a short delay before Gemini stops using" a deleted chat for personalization. It also warns that asking Gemini to forget or avoid a topic "doesn't always work perfectly," which is why deleting chats is the reliable route.

### Temporary chats

A **Temporary Chat** doesn't appear in your recent chats or in Gemini Apps Activity, isn't used to personalize later answers, and isn't used to train Google's models. Google's privacy hub (read 5 December 2026) says temporary chats are still kept with your account for about two months, used to respond and for safety, and that they are not used to train models with human reviewers. Use one when you don't want something to become memory.

## Gemini's context window by plan

**Memory** is what carries between chats. The **context window** is how much Gemini can read inside one chat, including uploaded files. Google's [limits page](https://support.google.com/gemini/answer/16275805?hl=en) lists:

| Plan | Context window in the Gemini app |
|---|---|
| No AI plan (free) | 32K tokens |
| Google AI Plus | 128K tokens |
| Google AI Pro and AI Ultra | 1 million tokens |

Ultra doesn't raise the window over Pro; it raises usage limits. When a chat or file goes past the window, Google says answers may miss content or connections. The Gemini API has its own per-model limits, and the [context window guide](/articles/context-window-of-an-llm/) explains why long windows don't replace memory.

## Google's long-term memory for developers

The app's memory isn't available through the Gemini API, which is stateless: each request only sees what you send. Developers who want an agent to remember users on Google's stack have three options. Each row is from Google's own docs, read 12 December 2026:

| Option | What it does | Source |
|---|---|---|
| ADK session state | Values with a `user:` prefix are shared across all sessions of one user in the same app; `app:` values are shared across all users and sessions | [ADK state docs](https://adk.dev/sessions/state/) |
| ADK memory service | Searchable long-term memory, separate from session state. The Python ADK ships three: `InMemoryMemoryService`, `VertexAiMemoryBankService` and `VertexAiRagMemoryService` | [ADK memory docs](https://adk.dev/sessions/memory/) |
| Memory Bank on Google's Agent Platform | An LLM extracts the important parts of your events and merges them with existing memories. Your app uploads events and retrieves memories later. You pick a regional or multi-regional location (such as `us` or `eu`); CMEK is not available on the `global` endpoint. See also our [Vertex AI Agent Engine Memory Bank](/articles/vertex-ai-agent-engine-memory-bank/) page | [Memory Bank docs](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank) |

Outside Google's stack:

- **An open-source memory server** if you want to self-host or switch models later. [Hindsight](https://github.com/vectorize-io/hindsight) (MIT) has a Google ADK integration and works with 25+ LLM providers, including local ones through Ollama, LM Studio and llama.cpp. Its strengths here: the open-source server stores memory in PostgreSQL that you run, and each consolidated observation keeps the quotes it came from and a count of the facts behind it, so you can audit what the agent believes. Its limits: by default it calls an LLM on every write, so it costs more than a simple chatbot needs (the `chunks` retain mode skips that call, and consolidation can be turned off), and by default it returns more context per retrieval than Mem0. Mem0's comparison page (re-read 10 December 2026, same figures) measured 23.9K to 43.6K tokens per Hindsight retrieval, against under 7K for Mem0; set `max_tokens` lower to cap it. Its benchmark result for long histories: 73.9 on BEAM 1M against Mem0's 64.1. Vectorize ran the Hindsight number, and Mem0 ran its own.

People searching "Google long-term memory AI" often mean Google Research's **Titans** architecture, which adds a learned memory module inside the model. That's research, not a product feature; the [parametric memory guide](/articles/llm-parametric-memory/) covers it.

## How Gemini's memory compares with other chatbots

Gemini's memory is tied to your account activity rather than a separate memory store. Each company's own help page describes its version (Google's pages read 11 December 2026; ChatGPT's and Claude's read 7 December 2026):

| | Gemini | ChatGPT | Claude |
|---|---|---|---|
| What it keeps | Details from past chats (Keep Activity on) and facts you ask it to remember ([Google](https://support.google.com/gemini/answer/16598469?hl=en)) | Saved memories, a memory summary, and what it learns from chats ([OpenAI](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)) | Memory topics you can read and edit, saved as you chat ([Anthropic](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context)) |
| View and edit | Memory summary on web and mobile (18+, personal account); you edit it by prompting | Memory summary and saved memories; controls "can vary by plan, region, platform, and workspace settings" | Memory panel: read, edit, pause or reset |
| Deleting a chat | "A short delay before Gemini stops using" the chat | "Deleting a chat alone does not necessarily delete a separate saved memory" | Memory from the chat stays; you delete those entries yourself |

That makes Gemini simple to wipe (delete chats) but, for most users, hard to inspect. The Memory summary is the fix, on web and mobile. ChatGPT and Claude both show what they've saved and let you edit single items. For the other two side by side, see [Claude AI long-term memory](/articles/claude-ai-long-term-memory/) and the [best chatbot for memory](/articles/best-chatbot-for-memory/) comparison. For Microsoft's assistant, see [Microsoft Copilot memory](/articles/microsoft-copilot-memory/).


## FAQ

### Does Gemini remember across chats?

Yes, if Memory is on. Gemini can use details from your past chats to personalize answers when you're 18 or older, signed in with a personal Google Account, and have Keep Activity on. Gemini Live (voice) can use it too, in English and only in the US, per Google's Gemini Live help page (read 10 December 2026). But Google's past-chats page (read 11 December 2026) lists Live chats among the features where it is not available, so the two pages disagree. You can ask Gemini 'Did you use any info from past chats?' to check.

### Is Gemini memory on by default?

Google's past-chats page (read 12 December 2026) does not say whether Memory starts on or off, so check the switch yourself: on the web, Menu, Settings, Personal context; on mobile, Menu, your profile picture, Personal context. Past-chat memory also needs a personal Google Account, age 18 or over, and Keep Activity on. When Memory is on, Google says Gemini may suggest topics or tools based on previous conversations.

### How do I make Gemini remember past chats?

Check the three requirements: 18 or older, a personal Google Account, and Keep Activity on. Then turn Memory on under Personal context (mobile: Menu, your profile picture, Personal context; web: Menu, Settings, Personal context). For one fact, say 'Remember that I am vegetarian.' Saved facts need a Google AI plan and are US-only, per Google's memory management page (read 11 December 2026).

### Does Gemini memory need a paid plan?

No, not for memory of past chats or the Memory summary. Google's past-chats page lists only age 18+, a personal Google Account and Keep Activity on (read 11 December 2026), and its Memory summary page lists a personal account, age 18+, History on and Memory on (read 11 December 2026). The paid plan is needed only for 'Remember that...' saved facts, which is also US-only. Google's memory management page says all users can add instructions.

### How do I make Gemini stop remembering past chats?

Turn Memory off under Personal context, and delete the chats that hold the information in Gemini Apps Activity (myactivity.google.com/product/gemini). Asking Gemini to forget a topic is not enough: Google says instructions to forget or avoid topics 'doesn't always work perfectly.' For one conversation you don't want kept as memory, start a Temporary Chat.

### What is a Temporary Chat in Gemini and does it feed memory?

A Temporary Chat does not appear in your recent chats or in Gemini Apps Activity, and is not used to personalize later answers. Google's privacy hub (read 5 December 2026) says temporary chats are still kept with your account for about two months, for responses, safety and support, and that they are not used to train models with human reviewers.

### Can I tell Gemini to memorize something for later?

Yes, by saying so in a chat, for example 'Remember that I am vegetarian.' Google's memory management page (read 11 December 2026) says this needs a personal Google Account, being 18 or over, and a Google AI plan, and that it is only available in the US. Remembered items and instructions last at most 18 months, then are removed, and you can add them again. To check what Gemini now holds, ask 'What do you know about me?' or open the Memory summary where you have it.

### How do I store info in Gemini to recall later if Memory isn't open to me?

Use Instructions. Under Personal context, open Your instructions for Gemini and add the rule or standing fact you want every chat to follow. Google's memory management page (read 11 December 2026) says instructions are open to everyone, and you can edit, delete or switch them off there. You write them yourself; Gemini does not draft them from your chats. Instructions apply to every reply, so keep them short.

### Do Gems keep memory of past chats in long chats?

Google's past-chats page does not say Gems use memory of past chats, and it lists only Live chats as an exception. Gems are being replaced by skills: Google's release notes (dated 30 September 2026, re-read 9 December) say skills will replace Gems and existing Gems will be migrated into skills. Google's Live help page (read 10 December 2026) says Gems can't be used with Gemini Live. For a long Gem chat, the limit is the context window: 32K tokens with no AI plan, 128K with Google AI Plus, 1 million with Google AI Pro or Ultra.

### Can I see what Gemini remembers about me?

Yes, on the Gemini web and mobile apps, if you are 18 or older with a personal account, and Memory and History are on. Google's Memory summary help page (read 11 December 2026) names no country list. Google's help page describes a Memory summary under Settings > Personal Intelligence > Memory summary. It shows what Gemini understands about you; you add, fix or remove items by prompting ('Remove my old phone number from your memory'), and a Memory history view lists when each item was added or changed. Asking 'What do you know about me?' in a chat shows the same summary. If the summary isn't open to you, deleting chats is still the control.

### How do I make Gemini forget something?

If you have the Memory summary (web or mobile app), open it and ask Gemini to remove the item. Otherwise delete every chat that contains the information in Gemini Apps Activity (myactivity.google.com/product/gemini). Google says instructions to forget a topic 'doesn't always work perfectly,' and there may be a short delay before deleted chats stop being used. For details from a connected app, delete the chats and also disconnect the app.

### Can I import my ChatGPT or Claude memory into Gemini?

Yes, since March 2026. For memories, paste Gemini's suggested prompt into your old AI app and paste the summary it writes into Gemini's import settings. For chat history, upload your old provider's data-export ZIP (up to 5 GB) under Chat history import; only chat text comes across. Personal accounts, 18+; not available at launch in the EEA, UK or Switzerland.

### What is Gemini's context window in the app?

Per Google's Gemini Apps limits page (read 11 December 2026), it's 32K tokens without an AI plan, 128K tokens with Google AI Plus, and 1 million tokens with Google AI Pro or Ultra. Files you upload count toward that window: Google says a file must be 'read' to be used, and a chat or file past the window can lead to answers that miss content.

### What's the difference between Gemini memory and Gemini skills?

Memory holds details about you from past chats and facts you asked Gemini to remember. Skills (launched 30 September 2026) are saved instructions for one kind of task, which Gemini can draft from your chats and runs when a prompt matches. Skills will replace Gems, and Google will migrate existing Gems automatically. Google's past-chats page says memory of past chats is not available in certain features, like Live chats.

