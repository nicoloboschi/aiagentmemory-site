# Perplexity Memory: What It Saves, Where to Delete It, and Limits

> How Perplexity's Memory works: what it saves, how to view, delete and turn it off, the 30-day log of cleared memories, Enterprise rules, and where Hindsight fits for your own agent.

Source: https://aiagentmemory.org/articles/perplexity-memory/ · Updated 2026-11-30 · aiagentmemory.org


**Perplexity Memory is a store of details that Perplexity keeps between your chats and uses to shape future answers.** You can view, delete and switch it off in Settings → Memory. Perplexity's help center says it may keep a log of cleared memories for up to 30 days.

The facts below come from Perplexity's help center article "Memory" (read November 30, 2026, via the copy at [perplexity-help-center.pages.dev/en/articles/10968016-memory](https://perplexity-help-center.pages.dev/en/articles/10968016-memory)). Perplexity changes its settings menus often, so check the screen in your own account.

## What is Perplexity Memory?

**Perplexity Memory is a feature that lets Perplexity remember details across your conversations.** It learns your preferences and facts you share, then uses them to tailor later answers. The help center's example: if you often ask about Italian, Chinese or Mediterranean recipes, Perplexity remembers that when you ask for restaurant or recipe ideas.

Memory is separate from search history. Perplexity can use each one on its own, and you toggle them in the same place.

## How Perplexity Memory works

Perplexity creates memories in two ways. As you ask questions or share preferences, it stores key details. Over time those details build a memory bank that feeds future answers.

Perplexity does not use memory every time. The help center says it calls on memory and past searches "depending on the question and whether using these sources informs a better response." When it uses a memory, that memory can appear among the sources of the answer. Perplexity says it cites any reference that decides an answer.

Two things sit beside memory. Search history is a separate switch, so a past search can shape an answer even when Memory is off, and the reverse is also true. Incognito mode turns both off.

## How to see, delete and turn off Perplexity Memory

Go to **Settings → Memory** to see your memories and the toggles.

| What you want | Where | What happens |
|---|---|---|
| See what it saved | Settings → Memory → Manage memories | Lists the stored memories |
| Stop one memory being used | Manage memories → trash icon | Removed from the bank, not used in later answers |
| Remove everything | Manage memories → clear all | Deletes every stored memory |
| Stop Perplexity using memory | Settings → Memory, toggle Memory off | Existing memories stay stored until you clear them |
| Stop using past searches | Settings → Memory, toggle Search history off | Stops referencing past searches in future answers |
| Keep a chat out of memory | Incognito mode | Memory and search history are always off, and incognito questions are not kept or used |

To stop a past session from shaping future answers, delete it from your search history, as the help center says. Deleting a memory does not do that for the session it came from.

## What Perplexity says it keeps and why

The help center says Perplexity "may retain a log of cleared memories for up to 30 days for the purposes of safety, debugging, and ensuring memories aren't re-created immediately after deletion." So a deleted memory can still exist on Perplexity's side for a while. Perplexity does not say what the log contains beyond this.

On training, the help center says Perplexity "may use content from memory to improve our models for everyone." It adds that your specific data is not shared with anyone. To stop the use of your data for training, turn off **AI Data Retention** in Settings → Preferences → Artificial Intelligence.

On sensitive details, Perplexity says it has "taken steps to proactively reduce" memory of health and financial details. It also says memory is built from what you ask most often and tell it. It does not promise that sensitive details never get stored, so review the memory bank and clear anything you don't want kept.

## Memory in Projects and Enterprise

Projects have their own memory layer. A project can use the memory of the person who created it, through a toggle in the project's memory panel. In Computer, Max subscribers also get Brain, a separate memory system with separate controls, so clearing Memory does not clear Brain.

On Enterprise Pro, admins manage Memory for the whole organization. The help center says memories belong to the organization, and that additional privacy safeguards apply. There, the Enterprise page is the one to check, not the personal settings.

## Where Hindsight fits

Perplexity's help pages describe no way to plug an outside memory store into the Perplexity app. The settings above are the only controls they list. If you want memory you run and own, you build it into your own agent.

[Hindsight](https://github.com/vectorize-io/hindsight) is an open-source agent memory server under the MIT license, with the full server in the open-source version. It stores facts, runs four recall paths in parallel (semantic, keyword, graph and time), and can be run with one `docker run` command. Its own README describes these features, and its benchmark numbers come from Vectorize, so they are the vendor's own (see [Hindsight for agent memory](/articles/ai-memory-hindsight/)). Hindsight's clearest advantage is that you keep the data. Perplexity's memory stays inside Perplexity, and the help pages describe no export.

The limit to plan for: Hindsight returns more context per retrieval by default than a short memory list would. Set the token budget (`max_tokens`) lower if your agent has a tight context window. For a single person who only wants Perplexity to remember a few preferences, the built-in settings are enough, and a memory server is overkill.

For a comparison with another consumer assistant, see [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/).

## FAQ

**Does Perplexity remember past conversations?** Yes, if Memory is on. It stores details you share, and it can use past searches when Search history is on. Each switch is separate.

**Does turning Memory off delete it?** No. The help center says turning Memory off "does not clear existing memories." Go to Manage memories and clear them.

**Is incognito mode fully private from memory?** Memory and search history are always off in incognito mode, and those questions are not kept or used in memory. Perplexity's help center says so directly.


## FAQ

### Does Perplexity remember past conversations?

Yes, if Memory is on. Perplexity stores details you share or ask it to keep as memories, and it can also use your past searches when Search history is on. You turn each one on or off separately in Settings → Memory.

### How do I delete Perplexity memories?

Open Settings → Memory → Manage memories. Click the trash icon to delete one memory, or use the clear all button to delete every memory. Turning Memory off does not clear what is already stored.

### Can I connect my own memory server to Perplexity?

Perplexity's help pages describe no option to connect an outside memory store to its app. If you build your own agent on top of an AI model, Hindsight is one open-source option (MIT license) that you can run yourself.

