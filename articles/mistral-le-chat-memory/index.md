# Mistral Le Chat Memory: Controls, Deletion and Limits

> How Mistral's Memories work in Le Chat: how it saves, how to view, edit, delete and turn it off, what is kept and for how long, and where Hindsight fits for your own agent.

Source: https://aiagentmemory.org/articles/mistral-le-chat-memory/ · Updated 2026-11-30 · aiagentmemory.org


**Le Chat Memories is Mistral's feature for saving details you share in chat, so later chats can use them.** You can view, edit, delete and turn it off. Mistral's docs now call it a legacy feature in the Chat tab, with Knowledge as the replacement.

The facts below come from Mistral's documentation page "Memories" (read November 30, 2026). Mistral moves its product names around, so the page's own labels may differ from what you see in your account.

## What is Le Chat Memory?

**Le Chat Memory is a store of facts about you that Mistral's assistant recalls when they are relevant to a new conversation.** The docs describe it as a way to keep "key details about you, such as your preferences, interests, and working context," so you don't repeat yourself in every chat.

Mistral's docs also say Memories "only stores information you've explicitly included in your prompts." It does not infer details you did not type. The page also says the assistant is "designed not to remember sensitive data such as social security numbers or banking information."

## Is Le Chat Memory being replaced?

Yes. Mistral's docs say Memories "is a legacy Chat feature." The Chat tab is being removed in stages. Enterprise organizations may still have it during a six-month migration window. The docs name **Knowledge** as the equivalent. Knowledge stores a broader range of information and is part of the newer unified experience.

If you are on a plan where Memories is gone, look for Knowledge instead. Mistral's docs say Knowledge is "available in the unified experience." Check your own account, since the rollout is staged.

## How Le Chat Memory saves details

There are two ways a detail gets saved:

1. **Explicit saving.** You ask for it. Examples from the docs: "Remember that I prefer concise answers" or "Remember that I work with TypeScript."
2. **Automatic saving.** Mistral says Le Chat "may also pick up useful details from your conversations on its own." If you mention a recurring preference or context, it may store it to improve later answers.

Automatic saving is the part to watch. A detail can get stored without you asking, so review the list now and then.

## How to turn it on, view, edit, delete and turn off

Mistral's docs give these steps:

| What you want | Where or how | What happens |
|---|---|---|
| Turn it on | Chat tab, Enable Memories pop-up on first login, or Intelligence menu → Memories tab → toggle | A confirmation shows once it is active |
| See what it saved | Memories tab | Lists everything, newest first |
| Change one | Pencil icon next to a memory | Edit it in the popup, then confirm |
| Delete one | Trash icon next to a memory | Confirm to delete |
| Delete everything | Three dots at the top right → Clear all Memories | Irreversible |
| Delete by chat | Ask in a conversation, for example "Forget that I mentioned my location." | Removes the named memory |
| Turn it off | Memories tab, toggle off | Stops saving, but stored memories stay |

The one step people miss is the order. Turning Memories off does not delete what is stored. Click **Clear all Memories** first if you want the data gone.

## What Mistral keeps, and for how long

The docs say these things:

- Memories are private to your account and are "never shared with or sold to anyone."
- Memories are stored "for the duration of your subscription."
- On Free, Pro, Student and Team plans, prompts that include Memories "may be used to train our models." You can opt out in your account settings.
- On Enterprise plans, data is opted out of model training by default.
- Mistral says it does not use Memories data for advertising, ad profiles or data selling.

These terms come from the docs page as read on November 30, 2026. Check the current page before you rely on them, since the feature is being replaced.

## Where Hindsight fits

Le Chat's Memories have no export or API in the docs. You see them and delete them in the app. If you want memory that you own and can query from your own code, you run a memory server and connect your agent to it.

[Hindsight](https://github.com/vectorize-io/hindsight) is an open-source memory server under the MIT license, and the full server is in the open-source version. It stores facts with their time and entities, and recall runs four strategies in parallel before a reranker trims the result. You can run it with one `docker run` command, and it can use many model providers, including local ones such as Ollama. Its benchmark numbers come from Vectorize, so they are the vendor's own, not independent results.

The limit to plan for: Hindsight is a server you run or pay to host. It returns more context per retrieval by default than a short memory list, so set `max_tokens` lower if your agent needs a small budget. If you only want Le Chat to remember a few preferences, the built-in Memories feature is enough, and a memory server is overkill.

For the same question about a different consumer assistant, see [ChatGPT memory vs Hindsight](/articles/chatgpt-memory-vs-hindsight/).

## FAQ

**Does Le Chat remember things about me?** Yes, once you turn Memories on. It saves what you ask it to keep, and it may pick up recurring preferences from your chats.

**How do I delete Le Chat memories?** Open the Memories tab. Use the trash icon for one, or the three dots and Clear all Memories for everything. Clear them before you turn the feature off.

**Is Le Chat Memories being replaced?** Mistral's docs call it a legacy feature and name Knowledge as the equivalent. The Chat tab is being removed in stages.


## FAQ

### Does Le Chat remember things about me?

Yes, once you turn on Memories. Le Chat can save details you ask it to keep, and it may also pick up recurring preferences from your chats. Mistral says it stores only what you put in your prompts and is designed not to keep sensitive data such as social security or banking numbers.

### How do I delete Le Chat memories?

Open the Memories tab, click the trash icon to delete one, or click the three dots and choose Clear all Memories to delete all of them. Turning Memories off does not delete what is stored, so clear them first.

### Is Le Chat Memories being replaced?

Yes. Mistral's docs call Memories a legacy Chat feature and point to Knowledge as the equivalent. The Chat tab is being removed in steps, and Enterprise organizations may keep access during a six-month migration window.

