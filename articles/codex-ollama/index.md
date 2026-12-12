# Ollama Launch Codex (2026): Local Models Setup and Memory

> ollama launch codex starts OpenAI's Codex CLI on Ollama's local or cloud models. Also codex --oss, the 64k context rule, and how memory works. Ollama's Codex page re-read 12 December 2026; Hindsight's Codex sdebench numbers, dated.

Source: https://aiagentmemory.org/articles/codex-ollama/ · Updated 2026-12-12 · aiagentmemory.org


**`ollama launch codex`** runs OpenAI's Codex CLI against a model that Ollama serves, either on your own machine or in Ollama's cloud. As of 12 December 2026, Ollama's Codex page says you can start it with one command, `ollama launch codex`, or with `codex --oss`, which uses Ollama as the local provider. Codex still edits your files and runs your commands. The model decides how well it does that, so pick one that handles tool calls.

## Quick setup

Ollama's Codex integration page (docs.ollama.com/integrations/codex, re-read 12 December 2026: the commands, the `--config` and `--restore` flags, the 64k note, web search through `ollama signin`, and the profile file all match) gives two ways in. Install the Codex CLI first; the page uses `npm install -g @openai/codex`.

The launch command sets up Codex for you:

```
ollama launch codex
```

To set it up without starting Codex, add `--config`:

```
ollama launch codex --config
```

The manual way uses Codex's `--oss` flag, which tells Codex to use Ollama. Pass a model name with `-m`:

```
codex --oss -m gpt-oss:120b
```

For a cloud model, Ollama's page uses the `-cloud` suffix in the model name, for example `gpt-oss:120b-cloud`. Codex web-search requests that go through the Ollama profile are run by Ollama, for both local and cloud models, according to the same page.

**Every Ollama step for Codex, from Ollama's Codex page (read 6 December 2026):**

| Step | What it does |
|---|---|
| `ollama launch codex` | Refreshes the model catalog and starts Codex on a dedicated Ollama profile |
| `ollama launch codex --config` | Sets up the profile without starting Codex |
| `ollama launch codex --restore` | Removes the launch profile and the generated model catalog |
| `codex --oss -m <model>` | Starts Codex on Ollama with the model you name; add `-cloud` for a cloud model |
| `ollama pull <model>` | Adds a model to the `/model` picker; run it before you launch |
| `/model` (inside Codex) | Switches between installed, tool-capable Ollama models without a restart |
| `codex --profile ollama-launch` | Starts Codex on the saved profile in `~/.codex/ollama-launch.config.toml` |

## Keep the setup in a profile

If you want the setup to stick, Ollama's page says to create `~/.codex/ollama-launch.config.toml`. It sets the model, the provider, the model catalog file and the base URL. The page's example uses `http://localhost:11434/v1/` with `wire_api = "responses"`, and then you start Codex with:

```
codex --profile ollama-launch
```

Codex reads a profile file named `profile-name.config.toml` from its home folder and picks it with `--profile profile-name` (OpenAI's config reference, read 8 December 2026). Each key in Ollama's example is checked in this table.

| Key in the Ollama profile | Value in Ollama's example | What OpenAI's config reference says (read 8 Dec 2026) |
|---|---|---|
| `model` | `gpt-oss:120b` | The model to use. |
| `model_provider` | `ollama-launch` | Provider id from `model_providers`; the default is `openai`. The ids `ollama` and `lmstudio` are built-in and cannot be overridden, so the profile uses its own id. |
| `model_catalog_json` | a `model.json` path | Path to a JSON model catalog loaded at startup. A profile file can override it. |
| `model_providers.<id>.base_url` | `http://localhost:11434/v1/` | API base URL for the provider. |
| `model_providers.<id>.wire_api` | `"responses"` | `responses` is the only supported value, and the default when the key is left out. |
| `web_search` (set with `-c`) | `"disabled"` to turn search off | Modes are `disabled`, `cached`, `indexed` and `live`. The default is `cached`. |

Codex's own config options are in [the Codex CLI config reference](/articles/codex-cli-config-reference/). Install steps are in [the Codex CLI install guide](/articles/codex-cli-install/).

Ollama has the most GitHub stars and the most PyPI and npm downloads of the local runners we checked, as of 7 December 2026: see [local LLM statistics](/articles/local-llm-statistics/) for the numbers and the other runners.

## Context length: the setting that decides local results

Codex reads a lot of files and tool output, so a small context window cuts it short. Ollama's Codex page (a note, read 7 December 2026) says to use at least 64k tokens. Ollama's context-length page sets the default by GPU memory, and that default is far below 64k on most consumer cards. The numbers, all read 6 and 7 December 2026:

| Setting | Value | Source |
|---|---|---|
| Codex with Ollama, minimum | At least 64k tokens | [Ollama, Codex CLI](https://docs.ollama.com/integrations/codex), note under "Usage with Ollama" |
| Ollama default, GPU under 24 GiB VRAM | 4k tokens | [Ollama, context length](https://docs.ollama.com/context-length) |
| Ollama default, 24 to 48 GiB VRAM | 32k tokens | same page |
| Ollama default, 48 GiB VRAM or more | 256k tokens | same page |
| Ollama's guidance for coding tools and agents | At least 64000 tokens | same page |
| Cloud models in Ollama | Set to their maximum context length by default | same page |
| How to change it | App settings slider, or `OLLAMA_CONTEXT_LENGTH=64000 ollama serve` | same page |

Check the setting with `ollama ps`. Its `CONTEXT` column shows the length the loaded model really has. A larger context needs more memory, so raise it only as far as your VRAM allows.

## Ollama or LM Studio for Codex

Codex works with either runner through its `--oss` flag. The two vendors' own Codex pages, read 6 and 7 December 2026, set different defaults:

| | Ollama | LM Studio |
|---|---|---|
| Start | `ollama launch codex`, or `codex --oss -m <model>` | `lms server start --port 1234`, then `codex --oss` |
| Default port | 11434 (the base URL in Ollama's profile example) | 1234 |
| Default model | None named; Ollama's examples use `gpt-oss:120b` | `openai/gpt-oss-20b`, which Codex downloads by default |
| Context guidance | At least 64k tokens | More than about 25k tokens |
| Switch model | `ollama pull`, then `/model` inside Codex | `codex --oss -m <model>`, for example `ibm/granite-4-micro` |
| Run Codex on another machine | Not covered on the page | LM Link: Codex on a laptop, the model on a rig |
| Web search | Run by Ollama, after `ollama signin` | Not covered on the page |

Sources: [Ollama, Codex integration](https://docs.ollama.com/integrations/codex) and [LM Studio, Codex integration](https://lmstudio.ai/docs/integrations/codex). The two context figures differ, so test the model you pick with your own repo.

## Local or cloud: which to pick

| | Local model (Ollama on your machine) | Cloud model (`-cloud` suffix) |
|---|---|---|
| Start with | `ollama launch codex` or `codex --oss -m <model>` | Same commands, with a cloud model name |
| Model download | Yes, you pull it first | No |
| Context | Default is 4k under 24 GiB of VRAM, so set at least 64k tokens (Ollama's context-length page, read 6 Dec 2026) | Set to the model's maximum by default (same page) |
| Main limit | Speed and quality depend on your hardware | Runs on Ollama's cloud, not your machine |

Ollama's page says each model keeps its own context window, vision and thinking settings, and that you can switch between your installed, tool-capable Ollama models inside Codex with `/model`.

## Memory with a local model

Ollama's Codex page does not mention memory. Codex has its own memory and AGENTS.md files. For what those do, see [Codex memory](/articles/codex-memory/). Ollama's page says nothing about how a local model uses them, so test them on your own repo. For a store that keeps facts across sessions with a local model, see [how to give local LLM memory](/articles/how-to-give-local-llm-memory/).

If you want facts to carry across sessions and tools, a separate memory store is the usual route. [Hindsight](https://github.com/vectorize-io/hindsight) is one option. Its Coding Agents package covers Codex CLI, along with 21 other CLI agents. Install it from your repo folder with `npx @vectorize-io/hindsight-coding-agents install all`, or name one agent, per the [Hindsight coding agents docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents), read 2026-11-12. For Codex alone, `npx @vectorize-io/hindsight-coding-agents install codex` adds three hooks in `~/.codex/hooks.json` and an MCP entry in `config.toml`. On a terminal the installer asks where memory lives: Hindsight Cloud, a server you run, or a local daemon on this machine (Hindsight's coding-agents page, read 8 December 2026). For a fully local setup, pick the server you run or the local daemon, not Cloud. Hindsight's page says the hooks need `codex_hooks = true`. OpenAI's hooks page (read 8 December 2026) says hooks are enabled by default, turned off with `[features]` and `hooks = false`, and that `codex_hooks` still works as a deprecated alias. OpenAI's config reference lists the same key. Check that the hooks fire on your Codex version before you rely on them. Each repo gets its own memory bank, and every agent in that package shares it.

Hindsight's README lists Ollama among its 25+ LLM providers. So if you host the Hindsight server yourself, its memory writes can run on a local Ollama model. Hindsight 1.3.1 (2 December 2026) also fixed consolidation stalls with Ollama, per its release notes. The newest server release is 1.3.2 (10 December 2026, GitHub release in hindsightai/hindsight). Its Coding Agents package covers 22 CLI agents, Codex CLI among them. The 1.3.2 release notes also make reflect treat Ollama's context overflow as an overflow, and send images to Ollama in Ollama's own API format. This page did not test how well a small local model extracts facts, so check the result on your own sessions.

Where Hindsight fits, with its sourced strengths:

- **Long histories.** On the BEAM benchmark it scores 73.9 at 1M tokens and 64.1 at 10M. Mem0's Platform scores 64.1 at 1M and 48.6 at 10M. Mem0's figures come from [Mem0's own comparison page](https://mem0.ai/compare/mem0-vs-hindsight). Hindsight's are its own Vectorize runs. Both are vendor-run, so check them on your own data. Other vendors self-report higher BEAM scores under their own settings, so this is not a ranking across the field.
- **Open source.** The Hindsight server is MIT-licensed with the full feature set, so you can run the whole stack on your own machine.
- **Limit: more context per recall.** By Mem0's measurement (its comparison page), Hindsight returns 3.6 to 6.5 times more tokens per retrieval by default: 23.9K against 6.7K on LongMemEval. A local model has a small context window, so lower the recall token limit (`max_tokens` in the Python SDK) before you run it with Ollama.
- **Coding sessions with Codex CLI.** In Hindsight's own coding-agent test (sdebench, run by Vectorize, so not independent), Codex CLI needed fewer corrections per task with Hindsight. Memory did not change how many of the 61 tasks were solved: 60 or 61 either way. The Codex runs used gpt-5.4-mini. The table below shows the memory model that was used in each setup.

Codex CLI on sdebench, mean of 3 runs per setup, 61 tasks each (AMB's results API, every row recomputed from it on 11 December 2026; Vectorize-run). Per-task figures are the API's fields divided by 61: corrections from `interventions`, agent cost from `cost_usd`, memory cost from `memory_ingest_usd` and `memory_query_usd`. The gemma row's ingest is $7.81 per run, so $0.13 per task. The last column is the API's `solved` count for each of the three runs:

| Setup | Corrections per task | Agent cost per task | Memory cost per task | Tasks solved per run (of 61) |
|---|---|---|---|---|
| No memory | 1.34 | $0.577 | none | 61, 60, 61 |
| Hindsight, memory model gemini-2.5-flash-lite | 0.47 | $0.276 | not listed in AMB's results | 61, 61, 61 |
| Hindsight, memory model gemma-4-26b-a4b | 0.67 | $0.19 | about $0.13 ingest, $0.003 queries | 61, 61, 61 |

The limits: each memory write calls an LLM, so a local model makes every save slower. The Hindsight "agent cost" column leaves out memory cost. For the gemma row, AMB's results list about $7.8 of ingest per run, about $0.13 per task, so the all-in figure is about $0.32 per task, still under $0.577. The gemini row has no memory cost in those results, so compare it on agent cost only. AMB's results name gemma-4-26b-a4b as the memory model but do not say where it ran. Recall also returns more context than a simple file. Mem0's comparison page (its own measurement, not ours) puts Hindsight at 3.6 to 6.5 times the tokens per retrieval of Mem0, for example 23.9K against 6.7K on LongMemEval. Set a lower `max_tokens` if your local context is tight. For one small project, Codex's own memory and an AGENTS.md file may be enough.

## Which setup to start with

1. Install the Codex CLI, then run `ollama launch codex` and check that Codex reads your repo.
2. Set the context window to at least 64k tokens before you judge quality. The table above shows the defaults and how to change them.
3. Keep AGENTS.md for rules you always want followed.
4. Add a memory store only when sessions need to remember each other. [Hindsight](/articles/ai-memory-hindsight/) is the one this site covers in depth.

Sources: [Ollama, Codex integration](https://docs.ollama.com/integrations/codex) (re-read 2026-12-10; its commands, profile file and 64k note match this page); [OpenAI, Codex config reference](https://developers.openai.com/codex/config-reference) and [OpenAI, Codex hooks](https://developers.openai.com/codex/hooks) (read 2026-12-08; the profile keys table and the hooks default); [LM Studio, Codex integration](https://lmstudio.ai/docs/integrations/codex) (read 9 December 2026: port 1234, `codex --oss`, the default model `openai/gpt-oss-20b` and the ~25k note match the table); [Ollama, context length](https://docs.ollama.com/context-length) (re-read 9 December 2026: VRAM defaults and the 64000-token note match); [Ollama, ChatGPT Desktop](https://docs.ollama.com/integrations/chatgpt) (read 2026-12-07; the v0.34.0 rule and the chat and voice routing match); [Ollama, context length](https://docs.ollama.com/context-length) (read 2026-12-07; the VRAM defaults match the table); [OpenAI, Codex CLI install](https://developers.openai.com/codex/cli) (read 2026-12-06); [Hindsight README](https://github.com/vectorize-io/hindsight); [Hindsight coding agents docs](https://hindsight.vectorize.io/sdks/integrations/coding-agents) (read 2026-11-12); [Mem0 vs Hindsight](https://mem0.ai/compare/mem0-vs-hindsight).


## FAQ

### What is the difference between ollama launch codex and codex --oss?

ollama launch codex refreshes Ollama's model list and starts Codex on its own Ollama profile. codex --oss only tells Codex to use Ollama as the model provider, and you name the model yourself with -m. Use ollama launch codex --config to save the setup without starting Codex. Ollama's Codex page, read 7 December 2026, describes both.

### What is ollama codex?

It is not a separate product. People use the phrase for running OpenAI's Codex CLI on Ollama's models. Run ollama launch codex to set it up and start it, or codex --oss -m <model> to name the model yourself. Ollama's Codex page, re-read 12 December 2026, gives both commands and the 64k context note.

### How do I run Codex CLI with Ollama?

Run ollama launch codex to start Codex against Ollama's models, or run codex --oss to use the local Ollama provider directly. Pick a model with -m, for example codex --oss -m gpt-oss:120b. Ollama's Codex page, read 2026-12-06, gives these commands.

### Is there an ollama launch codex-app command?

Not in Ollama's Codex page, read 9 December 2026. It documents ollama launch codex, codex --oss, -m for a model and ollama launch codex --restore, and it names no codex-app option. Its only desktop link is for the ChatGPT desktop app, a separate page. Use ollama launch codex for the terminal version.

### How do I install Codex CLI before ollama launch codex?

Install it first. OpenAI's Codex CLI docs give the standalone installer, curl -fsSL https://chatgpt.com/codex/install.sh | sh, and also npm and Homebrew. Ollama's Codex page uses npm install -g @openai/codex. Both were read on 6 December 2026.

### Can I run a model I pulled into Ollama with Codex?

Yes, if the model supports tool calls. Run ollama pull <model> before you launch Codex. Then /model inside Codex lists your installed, tool-capable Ollama models. Ollama's Codex page, read 6 December 2026, describes this.

### What context window does Codex need with Ollama?

Ollama's Codex page says to use a context window of at least 64k tokens for Codex. Ollama's context-length page, re-read 11 December 2026, sets the default by GPU memory: 4k under 24 GiB of VRAM, 32k at 24 to 48 GiB, and 256k at 48 GiB or more. Its own advice is at least 64000 tokens for coding tools, so a card under 24 GiB is usually too small until you raise it. Set it in the Ollama app settings, or start the server with OLLAMA_CONTEXT_LENGTH=64000 ollama serve.

### How do I switch models inside Codex with Ollama?

Type /model inside Codex. It lists your installed, tool-capable Ollama models and switches without a restart. The starting model stays selected, and each model keeps its own context window, vision and thinking settings. Ollama's Codex page, read 6 December 2026, describes this.

### How do I undo ollama launch codex?

Run ollama launch codex --restore. It removes the Ollama launch profile and the model catalog Ollama generated for Codex. To set the profile up again without starting Codex, run ollama launch codex --config.

### Is there an ollama restore codex command?

No. Ollama's Codex page, read 12 December 2026, has no command called restore. The undo is a flag on the launch command: ollama launch codex --restore. It removes the Ollama launch profile and the generated model catalog.

### Where is the codex ollama config saved, and how do I set it up?

In ~/.codex/ollama-launch.config.toml. Ollama's Codex page, read 7 December 2026, says the file sets the model, the model_provider (ollama-launch), the model catalog file, and a base_url of http://localhost:11434/v1/ with wire_api = "responses". Start Codex on it with codex --profile ollama-launch. ollama launch codex --config writes the setup without starting Codex, and --restore removes the launch profile.

### Does Codex web search work with Ollama?

Yes. Web-search requests sent through the Ollama profile are run by Ollama, for both local and cloud models. Sign in with ollama signin first. To turn web search off for one session, run codex --profile ollama-launch -c 'web_search="disabled"'. On the ChatGPT Desktop route, Ollama limits web search to three calls per response. Sources: Ollama's Codex page, read 6 December 2026, and Ollama's ChatGPT Desktop page, read 7 December 2026.

### Does Codex memory work with Ollama models?

Ollama's Codex page does not mention memory. Codex has its own memory and AGENTS.md files, but a store that keeps facts across sessions and tools needs a separate tool. Hindsight's Coding Agents package covers Codex CLI and can run its LLM through Ollama if you host the server yourself. For the wider set of local options, see [how to give a local LLM memory](/articles/how-to-give-local-llm-memory/).

### Can I use Ollama models in the Codex app or ChatGPT desktop?

Yes, from Ollama v0.34.0 or newer. In the Ollama desktop app, open Apps and turn ChatGPT (Desktop) on, then in Ollama Settings pick up to five local or cloud models. They appear in ChatGPT's Codex mode. Only requests made with an Ollama model go to Ollama; regular chat and voice keep ChatGPT's usual connection. Source: Ollama's ChatGPT Desktop page (docs.ollama.com/integrations/chatgpt), read 6 December 2026.

### What is ollama launch codex-app?

Neither Ollama's Codex page nor its ChatGPT Desktop page, both read 7 December 2026, names an ollama launch codex-app command, so treat that command as unconfirmed. The documented route for the Codex app is ChatGPT Desktop. In the Ollama desktop app, open Apps, turn ChatGPT (Desktop) on, then pick models in Ollama Settings. You need Ollama v0.34.0 or newer.

### How do I run Codex with Ollama on another computer?

Ollama's Codex page does not cover this. Ollama's general FAQ (docs.ollama.com/faq, read 11 December 2026) shows OLLAMA_HOST=0.0.0.0:11434 to make the Ollama server listen on the network. The Codex profile example uses base_url http://localhost:11434/v1/, so point that value at the other machine. That last step is our inference, not on Ollama's page: test it on your own network first.

### Does Hindsight memory cut Codex corrections and cost in its own test?

In Hindsight's own sdebench run (Vectorize-run, not independent), the Codex agent was gpt-5.4-mini, a cloud model. With Hindsight and gemma-4-26b-a4b as the memory model, Codex CLI made 0.67 corrections per task, against 1.34 with no memory, and solved 60 or 61 of 61 tasks either way. Agent cost fell from $0.577 to about $0.19 per task. That figure leaves out about $0.13 of memory ingest per task, so all-in it is about $0.32. AMB's results do not say where the memory model ran, so this is not a local-only result.

