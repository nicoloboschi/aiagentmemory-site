# Microsoft Copilot Memory (2026): What It Saves and How to Delete It

> Microsoft Copilot saves memories from your chats by default. Where to view, delete and turn off Copilot memory, from Microsoft's own support page (read 5 Dec 2026).

Source: https://aiagentmemory.org/articles/microsoft-copilot-memory/ · Updated 2026-12-05 · aiagentmemory.org


Microsoft Copilot saves memories from your chats by default, and you can view, delete or turn them off. This page follows Microsoft's own support page, "Manage memory in Microsoft Copilot", which we read on 5 December 2026.

## Short answer

- **What it saves:** details Copilot infers from your chats, such as your job role, tasks you do often, or skills you want to build. It can also use Microsoft 365 work data, usage signals and profile information when memory is on, per the page.
- **Default:** saving is On by default.
- **View and delete:** Chat settings, then Personalization, then Saved memories, then Manage saved memories. Delete one memory, or use Delete all memories.
- **Turn off:** move the Saved memories toggle to Off. Old memories stay until you delete them.

## How it works, per Microsoft

| Question | What Microsoft's page says (read 5 Dec 2026) |
|---|---|
| What gets saved | Memories inferred from chats, and anything you ask Copilot to remember |
| Saved by default? | Yes, "Saving memories is On by default in Microsoft Copilot" |
| How you add one | Copilot asks if it should save something, or you say "Copilot, remember that..." and it shows "Memory updated" |
| Editing | Copilot merges related memories, updates outdated ones, or removes one when you ask |
| View and delete | Settings and more, Chat settings, Personalization, Saved memories, Manage saved memories |
| Turn off | Saved memories toggle to Off; this does not delete what is already saved |
| Plan limits | Not stated on the page |

The page's steps are written for an account signed in with a Microsoft 365 account. Microsoft has changed the Memory settings page before, so the menu names you see may differ.

## What this means for you

If you only want Copilot to stop using old chats, delete the saved memories and turn the toggle off. Deleting a chat is a separate step. The page covers saved memories. For what Copilot remembers from earlier chats, the page links to a separate article on turning off personalization based on chat history.

## Hindsight for your own agent

Hindsight is not a Microsoft Copilot feature, and you cannot plug it into Copilot's built-in memory. If you build your own agent, Hindsight is an open-source memory server:

- **License:** MIT, with the full server included. Self-hosting is free, and you run the server and its Postgres database yourself.
- **Result:** Hindsight reports 73.9 on BEAM 1M, against 64.1 for Mem0 on Mem0's own comparison page. Both numbers come from vendor-run tests, not independent ones.
- **Limit:** Hindsight's own figures are its own tests. Read [the best AI agent memory comparison](/articles/best-ai-memory-framework/) for the full picture across systems.

## Related pages

- [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/)
- [gemini ai long term memory](/articles/gemini-ai-long-term-memory/)
- [claude ai long-term memory](/articles/claude-ai-long-term-memory/)
- [github copilot memory](/articles/github-copilot-memory/): GitHub's coding assistant has its own memory, a separate product from Microsoft's consumer Copilot

## Sources

- Microsoft Support, "Manage memory in Microsoft Copilot" (read 5 Dec 2026): https://support.microsoft.com/topic/b3231eae-9e60-4b3c-ac58-81fddbe56279
- Hindsight (MIT license, self-hosting): https://github.com/vectorize-io/hindsight
- BEAM 1M 64.1 for Mem0 and 73.9 for Hindsight: Mem0's comparison page, https://mem0.ai/compare/mem0-vs-hindsight (vendor-run; Hindsight's 73.9 is also Hindsight's own figure)


## FAQ

### Does Microsoft Copilot remember past chats?

It saves memories from your chats. Microsoft's support page says saving memories is On by default in Microsoft Copilot. Copilot may ask if it should save something important, and you can ask it directly to remember a fact. Saved memories are used as context in later responses.

### How do I see what Microsoft Copilot remembers?

Microsoft's page gives this path for an account signed in with a Microsoft 365 account: open Settings and more, then Chat settings, then Personalization, then the Saved memories tile and Manage saved memories. Microsoft's pages say the menu names can change, so check the screen you have.

### How do I delete a Copilot memory?

Open Saved memories and select Delete next to one memory, or select Delete all memories to remove all of them. Microsoft's page also says you can tell Copilot to forget something in the chat, and that it removes a memory when you ask.

### Does turning off Copilot memory delete what it saved?

No. Microsoft's page says turning off the Saved memories toggle stops new saving but does not remove memories that are already saved. You have to delete those one by one or use Delete all memories.

### Does Microsoft Copilot memory have a plan limit?

Not stated on the support page we read on 5 December 2026. It does not list which plans or regions get Copilot memory, or a memory count limit.

### Can I use Hindsight for memory in a Copilot-style assistant?

Hindsight is not a built-in Copilot feature. If you build your own agent, Hindsight is an open-source memory server under the MIT license, and you can self-host it. It reports 73.9 on BEAM 1M in its own runs. That is a vendor-run score, not an independent one.

