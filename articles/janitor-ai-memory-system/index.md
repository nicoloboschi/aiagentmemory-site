# Janitor AI Memory: 8K to 9K Tokens on JLLM (2026)

> Free JLLM holds about 8,000 to 9,000 tokens; the oldest messages drop first and a new chat starts empty. Keep bot tokens under 1,500 (checked 12 Dec 2026).

Source: https://aiagentmemory.org/articles/janitor-llm-memory/ · Updated 2026-12-12 · aiagentmemory.org


**Janitor LLM memory** is how much of a roleplay chat the bot can see at once. On Janitor AI's free model, **JanitorLLM (JLLM)**, that's a context window of roughly **8,000 to 9,000 tokens**, shared between the bot's permanent definition, your **Chat Memory** note and the most recent messages. Anything older silently drops out, which is why bots forget.

The fix isn't a hidden setting. It's managing that token budget: keep definitions lean, keep a short Chat Memory note, and refresh it with summaries. This page explains how each part works, using Janitor's [help center](https://help.janitorai.com/en/) and [changelog](https://janitorai.com/news/changelog/). Checked 11 December 2026: the help center's tokens article still gives 8,000 to 9,000 tokens, "under 1,500" permanent tokens and the 2,000 "thin ice" line (article dated 11/08/2026); the chat memory guide still says "around 8k-9k tokens"; and the changelog's newest entry is 4 December (custom bios, no memory change).

## What is Janitor LLM memory?

**Janitor AI's memory is its context window: the fixed number of tokens the model reads for each reply. Permanent tokens (the character's personality, scenario, advanced prompts and your Chat Memory) are sent every time. Temporary tokens, your chat messages, fill what's left, and the oldest messages are dropped first when space runs out.**

JLLM is the free model built into Janitor. The help center describes it as "the default model used in Janitor unless you've hooked up an external one via API." Its [tokens guide](https://help.janitorai.com/en/article/tokens-your-ais-memory-budget-brmwx3/) calls the context a token "wallet" of about 8,000 to 9,000 tokens. When it's full, the bot "quietly starts forgetting the oldest parts of the chat," with "no warnings, no errors."

For a rough size, OpenAI's token guide says one token is about three-quarters of a word ([OpenAI help page](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them), read 5 December 2026). So 9,000 tokens is roughly 6,700 words for everything combined. Janitor says counts vary by model, so check the exact count on the character page.

## Permanent vs temporary tokens

This split explains most "my bot forgot" complaints.

| Token type | What counts | Sent when |
|---|---|---|
| **Permanent** | Personality/prompt, scenario, advanced prompts, Chat Memory | Every single message |
| **Temporary** | Your messages and the bot's replies | Until pushed out by newer ones |

Every permanent token you add is one less token for recent chat. Janitor's guide says most well-made bots work best with **under 1,500 permanent tokens**, and past 2,000 you're "skating on thin ice." Its example of a bad setup is a 3,000-token character file, which leaves very little room for the actual conversation.

Tokens aren't words. "hello" is 1 token, "can't" is 2, "unbelievable" is 3. Counts vary by model, so Janitor suggests checking the count on the character page rather than trusting online counters.

## How Janitor AI's Chat Memory works

**Chat Memory** is a text box attached to one chat, opened from that chat's memory panel. Janitor adds it to the prompt as permanent tokens. It isn't part of the character, so other chats with the same bot don't share it. Branching a chat copies its memory over.

You fill it in three ways:

- **Write it yourself.** Short facts you want the bot to keep.
- **Summarize.** Generate a summary into the box. The "summarize since last update" option adds only what happened since the last summary, and it now works for handwritten memory too.
- **Ask in chat.** Janitor's [memory guide](https://help.janitorai.com/en/article/chat-memory-context-management-9oivt3/) suggests a `<system>` prompt that includes "pause chat|roleplay" so the model answers out of character with a recap you can paste in.

### The August 2026 memory changes

In August 2026 Janitor tested a context-saving change with a small group, and it leaked to everyone. Per the [19 August changelog](https://janitorai.com/news/changelog#20260819135602), once a memory was saved, the messages it covered stopped being sent with the prompt. Bots had less real conversation to work with and got vaguer.

What Janitor changed:

- A new **"memory replaces old messages"** toggle in the chat memory panel, on web and app. **Off** (the default) adds memory on top of the conversation and removes nothing. **On** drops covered messages to save context.
- **Auto-summarizing** only runs when that toggle is on, and has its own off switch.
- A failed summary no longer blanks your existing memory, and blank memories can't be saved.
- Model reasoning text no longer leaks into the memory box.

A day later, Janitor found that deleting a message covered by memory also cleared the memory. It fixed that and restored memory on about **15,000 chats**, except memories made after 18 August that had been overwritten ([20 August entry](https://janitorai.com/news/changelog#20260820023555)).

### April to June 2026: model changes

Janitor's changelog, read on 8 December 2026, has these JLLM entries. None of them gives a new context size.

- **20 April:** JLLM's base model moved to "a new architecture." Janitor warns that "writing style, pacing, and personality might feel a bit different."
- **23 April:** "long chats and context fixed": long chats no longer fail with "unk" errors. Janitor does not say how much context was added.
- **12 May:** "JLLM Improvements," with no details given.
- **26 June:** a beta model, **jllm-short**, for Janitor+ users, with "notably shorter replies." It started on web only, with the app to follow, and it is turned on in Janitor+ settings.
- **28 June:** JLLM and the free model were redeployed "with some updates to help repetition and stuttering."

The newest changelog entry, 4 December 2026, is about custom character bios, not memory.

### October 2026: chat list summaries and renaming

The [27 October changelog](https://janitorai.com/news/changelog/) redesigned "my chats" on web (the app gets it later). Two parts help with long stories:

- **Rename any chat**, so you can tell long roleplays apart.
- **Short chat summaries**, turned on in settings and **off by default**.

The entry describes these as part of the chat list. It doesn't say they change what the bot reads, so the Chat Memory box is still the one place that carries facts into replies. No changelog entry between 20 August and 30 October changed JLLM's context or how Chat Memory works.

## Janitor memory and context changes in 2026, dated

Janitor's [changelog](https://janitorai.com/news/changelog/), read 12 December 2026. Only the entries that touch memory or context are listed. None gives a new context size except the January test note.

| Date (2026) | Change | What it means for memory |
|---|---|---|
| 26 Jan | A new FP8 quantized JLLM was tested at 16,384 tokens | A test, not a guaranteed limit; the help center still says 8K-9K |
| 23 Apr | "Long chats and context fixed": long chats stop failing with "unk" errors | Janitor gives no new size |
| 12 May | "JLLM Improvements" | No details given |
| 19 Aug | A chat memory test "leaked" to every user; memory is back to normal | "Memory replaces old messages" is now opt-in and off by default |
| 20 Aug | Deleting a message that memory covered also cleared the memory; fixed, and memory restored on about 15,000 chats. Also fixed: long memories that failed to summarize with a "context exceeds the limit" error (20 August entry, read 11 Dec 2026) | Memories made after 18 August that had been overwritten are not restored |
| 27 Oct | Chat list redesign: rename chats, short chat summaries (off by default) | Summaries do not change what the bot reads |
| 1 Nov | JLLM replies failing or timing out on the regular model; Janitor says it is "moving things around" | No context change; the changelog gives no cause or fix date |
| 4 Dec | Custom character bio layouts (newest entry) | No memory change |

## What to put in Chat Memory

Janitor's help center gives a six-part template. Use short bullets, not prose:

- **Environment:** where you are, in short phrases.
- **Relationship Dynamic:** key facts about you and `{{char}}`.
- **Current Plot Points:** what's happening now, with action verbs.
- **`{{char}}` notes:** concrete facts that aren't personality, such as inventory.
- **`{{user}}` notes:** stable facts about your persona, such as appearance or gear.
- **Important Past Events:** big events that still matter.

Its tips: keep one verb tense, because switching "confuses the model's understanding of time." List facts, not scenes. Describe what the character *is*, not what they *do*. Treat memory like "your best set of post-it notes, not a giant wiki." Overfilling it makes the model forget or misread the key details.

## How to make Janitor AI memory better

1. **Trim the bot's permanent tokens.** Aim for under 1,500. Remove repeated information across personality and scenario fields.
2. **Keep Chat Memory short and current.** Bullets only. Delete events that no longer matter.
3. **Refresh it with summaries** every so often, using "summarize since last update" or an out-of-character recap.
4. **Decide on the replace toggle.** Leave "memory replaces old messages" off for the most faithful replies; turn it on only in very long chats where you'd rather keep more history summarized.
5. **Start a new chat when it degrades.** If the bot repeats itself or loses the plot, the help center suggests a fresh chat that carries over only the essentials.
6. **Consider more context.** Janitor+ includes '5x more context for better memory', per [Janitor's subscription FAQ](https://help.janitorai.com/en/article/faq-subscription-janitorai-1o8ccf2/) (updated 25 June 2026, read 12 December 2026), but gives no token figure. A proxy to an external model uses that model's own window.
7. **Use scripts for lore.** Janitor's help center describes scripts as "sticky notes that appear just for the current message": an entry loads when its keywords appear in the chat, so it is not sent with every message the way permanent tokens are. Both sides of the chat can trigger it by default; set the depth to 1 if only you should (What Are Scripts, read 7 December 2026).
8. **Try shorter replies if the bot runs long.** Janitor+ users on web can turn on the jllm-short beta in Janitor+ settings (26 June 2026 changelog). Bot replies count as temporary tokens, so shorter replies leave more of the window for your chat.

## Janitor AI context window: JLLM, Janitor+ and proxies (checked 5, 7 and 11 December 2026)

| Setup | Context, per Janitor | Notes |
|---|---|---|
| Free JLLM | About 8K-9K tokens | Help center (8,000 to 9,000); the subscription FAQ says "around 9k tokens" (FAQ updated 25 June 2026, read 11 Dec 2026) |
| Janitor+ | '5x more context for better memory' (Janitor's subscription FAQ, 25 June 2026 update, read 11 Dec 2026) | No token figure in Janitor's pages; 5x the free window would be about 45K (our arithmetic) |
| Proxy to DeepSeek (external model) | 1 million tokens for deepseek-v4-pro and deepseek-flash ([DeepSeek pricing page](https://api-docs.deepseek.com/quick_start/pricing), read 7 Dec 2026) | Janitor's pages we read do not say whether it caps a proxy's window |
| Proxy (any external model) | Set by that model and its provider | Janitor's proxy guides are listed in its help center; the pages we could open do not give a figure |

In January 2026 Janitor's changelog said a new FP8 version of JLLM would be tested at 16,384 tokens of context. Treat that as a test note, not a guaranteed limit; the help center still states 8K-9K.

## Janitor AI next to AI Dungeon (help pages read 10 December 2026)

AI Dungeon, the roleplay app from Latitude, is the one roleplay app whose memory help page we could read this run. It takes a different approach: the app writes the memory itself.

| | Janitor AI (JLLM) | AI Dungeon |
|---|---|---|
| What holds facts | One Chat Memory box per chat | A Memory Bank of stored details, plus a Story Summary |
| Who writes it | You, or the summarize option | The app: a summary of every six actions, and a Story Summary updated every 15 actions |
| When it is sent | Every message, as permanent tokens | Memory Bank entries are inserted when they are relevant to your current action |
| Can you edit it | Yes, the box is yours | Yes: you can add and curate the Story Summary by hand |
| What drops out | The oldest messages, when the window is full. Covered messages are removed only if the "memory replaces old messages" toggle is on (off by default since 19 August 2026) | The Story Summary "may remove parts of your recent story context" once it has summarized them (the help page's own warning) |
| Stated limit | About 8K-9K tokens on free JLLM | The model's context length, plus tier limits in AI Dungeon |

Sources: Janitor's [tokens article](https://help.janitorai.com/en/article/tokens-your-ais-memory-budget-brmwx3/) and [changelog](https://janitorai.com/news/changelog/) (19 August 2026); [AI Dungeon's Memory System page](https://help.aidungeon.com/faq/the-memory-system), read 10 December 2026. Character.AI's memory help page sat behind a bot check and could not be read this run, so it is not in the table.

## Why Janitor bots forget, compared with other apps

Janitor's model is the simplest kind of chatbot memory: a fixed window plus one note you manage yourself. The limit is the one in the [context window guide](/articles/context-window-of-an-llm/): what doesn't fit in the prompt doesn't exist for the model. For the general reasons chatbots lose track, see [why AI memory is so bad](/articles/why-is-ai-memory-so-bad/). The next section compares it with AI Dungeon. Our [best chatbot for memory](/articles/best-chatbot-for-memory/) page covers more roleplay apps.

If you build your own roleplay bot instead, [Hindsight](https://github.com/vectorize-io/hindsight), an MIT-licensed open-source memory server, can do the note-keeping for you. Its strengths for this job:

- It keeps **observations**: beliefs built from many facts, each with the quotes it came from and a count of how many facts back it. When the story changes, they are refined, not overwritten.
- It runs fully local, with Ollama, LM Studio or llama.cpp as the model.
- Long histories are where its numbers lead: on BEAM it scores 73.9 at 1M tokens and 64.1 at 10M, against 64.1 and 48.6 for Mem0 Platform. Both sets of figures are from Mem0's own comparison page, which is vendor-run; Hindsight's own rows are Vectorize-run AMB results, so they are not independent. Other vendors self-report higher BEAM scores under their own settings: Cognee's README lists 0.79 at 100K and 0.67 at 10M, on a 0-1 scale (checked 11 December 2026), so Hindsight does not lead BEAM at every size. We found no roleplay benchmark for either.

Its limits:

- By default, every write calls an LLM: fact extraction on retain, then background consolidation. Two settings change that. Retain's `chunks` mode skips the LLM call and extracts no facts, and consolidation can be turned off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`. Even so, it costs more per message than a note you type yourself.
- By default it returns more context per retrieval than Mem0 does: by Mem0's own figures, 23.9K tokens against 6.7K on LongMemEval, or 3.6x to 6.5x across its benchmark cards (Mem0's comparison page, vendor-run). Set `max_tokens` lower to keep recall short.
- We found no Janitor AI integration in Hindsight's README (read 8 December 2026). You would wire it into your own bot with its client libraries (Python, Node/TS, Go or CLI).

The build is covered in [how to add memory to a chatbot](/articles/how-to-add-memory-to-chatbot/).


## FAQ

### What is Janitor LLM memory?

It is the context window of the model Janitor AI runs for a chat: the fixed number of tokens it reads for each reply. On the free JanitorLLM (JLLM) that is about 8,000 to 9,000 tokens, shared by the bot's permanent definition, your Chat Memory note and the newest messages. The oldest messages drop out first, with no warning (Janitor's tokens article, dated 11 August 2026, read 12 December 2026).

### What is JLLM on Janitor AI?

JLLM is JanitorLLM, the free model built into Janitor AI. Janitor's help center calls it the default model unless you connect an external one by API. Its context is about 8,000 to 9,000 tokens (help center read 6 December 2026). A January 2026 changelog note mentions an FP8 version tested at 16,384 tokens; that was a test, not a guaranteed limit.

### How much memory does Janitor AI have?

Janitor's help center puts the free JanitorLLM (JLLM) context at around 8,000 to 9,000 tokens. That budget holds the bot's permanent definition, your Chat Memory and recent messages together. Janitor+ includes '5x more context for better memory' (Janitor's subscription FAQ, updated 25 June 2026, read 11 December 2026), but that FAQ gives no token figure for Janitor+. Five times the free window would be about 45,000 tokens; that is our arithmetic, not a Janitor number. With a proxy, the limit is the external model's own window.

### How do I make Janitor AI remember things?

Use the Chat Memory box in the chat's memory panel. Keep it to short bullet facts (setting, relationship, current plot, key past events), refresh it with the summarize option or an out-of-character recap prompt, and keep the bot's permanent tokens under about 1,500 so more recent chat fits in context.

### What changed with Janitor AI chat memory in August 2026?

A test where saved memory replaced the old messages it covered reached all users by mistake, and some memory text was lost or hidden. Janitor's 19 August 2026 changelog made that behavior an opt-in toggle, 'memory replaces old messages', off by default. Auto-summarizing now only runs when that toggle is on, and Janitor later restored memory on about 15,000 affected chats.

### Does Janitor AI remember other chats with the same bot?

No. Chat Memory belongs to one chat, not to the character, so a new chat with the same bot starts with an empty memory. Branching a chat copies its memory into the branch. To carry facts into a new chat, paste a short recap into its Chat Memory box.

### How long can DeepSeek remember a chat in Janitor AI?

It depends on the model. On the free JanitorLLM the window is about 8,000 to 9,000 tokens. If you connect DeepSeek through a proxy, the window is the model's own: DeepSeek's pricing page lists a 1 million token context for its current models, deepseek-v4-pro and deepseek-flash (read 7 December 2026). Janitor's help center does not say whether it caps what a proxy sends, so test a long chat before you rely on it.

### How many words should Janitor AI Chat Memory be?

Janitor gives no word count. It gives a token budget instead: keep the bot's permanent part, including Chat Memory, under about 1,500 tokens. Past 2,000, the help center says you are 'already skating on thin ice' (article dated 11 August 2026, read 12 December 2026). Its help center asks for a few short bullets under six headings, not prose, and says Chat Memory should be like 'your best set of post-it notes, not a giant wiki.'

### How do I cut the tokens a Janitor AI bot uses?

Janitor has no setting that clears tokens. You cut what counts: keep the personality, scenario and advanced prompts under about 1,500 tokens together, remove facts repeated across fields, keep Chat Memory to short bullets, move lore into Scripts, and start a new chat with only the essentials when the bot slips.

### Can I summarize a Janitor AI chat?

Yes. In the chat's memory panel you can generate a summary into Chat Memory, or use 'summarize since last update' to add only what happened since the last one. The changelog says that option now also works if you typed your own memory. You can also ask in chat with a <system> prompt that pauses the roleplay, as Janitor's memory guide shows. Janitor's 27 October update added short chat summaries to the chat list, off by default; they don't change what the bot reads.

### Is there a thinking meter on the Janitor+ text box?

We found none. Janitor's help center and changelog, both read on 6 December 2026, mention no thinking meter. The only thinking control in the changelog is a 'Show Thinking' toggle, added 23 January 2026 in Generation Settings, that shows or hides the model's thinking process. It is on by default. The changelog does not say whether it is limited to Janitor+.

### Can I carry a summary into a new Janitor AI chat so the bot keeps the plot?

Yes, by hand. A new chat starts with an empty Chat Memory box, so summarize the old chat first, with the summarize option in its memory panel or an out-of-character recap. Then paste the summary into the new chat's Chat Memory box. Keep it to short bullets on the current plot, because every permanent token is sent with each message.

### Does Janitor AI have a memory cataloguer or summarizer?

Its built-in summarizer is the summarize option in each chat's memory panel. We found no feature called a memory cataloguer in Janitor's help center or changelog, both read on 6 December 2026. Third-party prompts or scripts that do that job were not checked.

### When should I start a new Janitor AI chat?

Start a new chat when the bot repeats itself, loses the plot or forgets key facts, as Janitor's help center suggests. Before you switch, use the summarize option or an out-of-character recap so the essentials are in Chat Memory. The new chat starts with an empty memory, so only what you paste into its Chat Memory box carries over.

