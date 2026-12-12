# LLM Context Window Comparison: Largest Models (2026)

> Which LLM has the largest context window? A sourced comparison of context window sizes by model and provider as of 12 December 2026, with long-context pricing.

Source: https://aiagentmemory.org/articles/context-window-llm-ranking/ · Updated 2026-12-12 · aiagentmemory.org


**Which LLM has the largest context window?** As of 12 December 2026, Meta's open-weight **Llama 4 Scout** advertises the most, at 10M tokens. Among hosted APIs, the ceiling is about **1M tokens**: OpenAI's GPT-6 family lists 1.05M, and current Claude, Gemini 3.x and DeepSeek V4 models list 1M. xAI's newest model, grok-4.7, lists 500K. Max output ranges from 64K to 384K.

The rest of this page is a sourced LLM context window comparison: hosted models, open-weight models, what long prompts cost, and why the biggest number isn't always the one to pick. If you want the basics first, read [what the context window of an LLM is](/articles/context-window-of-an-llm/).

## Which LLM has the largest context window?

**The largest advertised context window belongs to Llama 4 Scout at 10M tokens (open weights, model card read 7 December 2026). Among hosted APIs, the top is about 1.05M tokens, the OpenAI GPT-6 models checked on 6 December 2026, followed by a large group at 1M.** The group at 1M includes the flagship models from OpenAI, Anthropic, Google and DeepSeek, plus several open-weight models such as Kimi K3, GLM-5.3 and MiniMax-M3. xAI's grok-4.7 is smaller, at 500K.

Two cautions apply to any context window ranking:

- **Advertised is not effective.** The listed size is the most the API accepts, not the most the model reads well. More on this below.
- **Tokens aren't equal across models.** Each provider has its own tokenizer. Anthropic's docs give no word count for a window. A third-party guide (Fast.io, not Anthropic) estimates 1M tokens is about 555K words on Opus 4.8 and about 750K on Sonnet 4.6, because newer Claude models use a tokenizer that makes more tokens from the same text.

## Context window comparison table: hosted APIs

The OpenAI and Google rows were checked on 6 December 2026 against each provider's model page (context window and max output). The Anthropic, DeepSeek and xAI rows were checked on 7 December 2026 against those providers' own docs. The OpenAI, Anthropic, Gemini 3.1 Pro, DeepSeek and xAI rows were read again on 8 December 2026, and all matched. The Anthropic rows come from platform.claude.com; the xAI rows from docs.grok.com, which docs.x.ai now redirects to.

| Provider | Model (API ID) | Context window | Max output | Source |
|---|---|---|---|---|
| OpenAI | GPT-6.2 Astra (`gpt-6.2-astra`) | 1,050,000 | 128,000 | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-astra) |
| OpenAI | GPT-6.1 Terra (`gpt-6.1-terra`) | 1,050,000 | 128,000 | [OpenAI models](https://developers.openai.com/api/docs/models) |
| OpenAI | GPT-6.2 Sol (`gpt-6.2-sol`) | 1,050,000 (922,000 max input) | 128,000 | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol) |
| OpenAI | GPT-6 Luna (`gpt-6-luna`) | 1,050,000 | 128,000 | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6-luna) |
| Anthropic | Claude Fable 5.2 (`claude-fable-5-2`) | 1M | 128K | [Anthropic models](https://platform.claude.com/docs/en/models/overview) |
| Anthropic | Claude Opus 5.5 (`claude-opus-5-5`) | 1M | 128K | [Anthropic models](https://platform.claude.com/docs/en/models/overview) |
| Anthropic | Claude Sonnet 5.5 (`claude-sonnet-5-5`) | 1M | 128K | [Anthropic models](https://platform.claude.com/docs/en/models/overview) |
| Anthropic | Claude Haiku 5.5 (`claude-haiku-5-5`) | 1M | 128K | [Anthropic models](https://platform.claude.com/docs/en/models/overview) |
| Google | Gemini 3.1 Pro (`gemini-3.1-pro-preview`) | 1,048,576 | 65,536 | [Gemini model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.1-pro-preview) |
| Google | Gemini 3.8 Flash (`gemini-3.8-flash`) | 1,048,576 | 65,536 | [Gemini model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.8-flash) |
| Google | Gemini 3.5 Flash-Lite (`gemini-3.5-flash-lite`) | 1,048,576 | 65,536 | [Gemini model page](https://ai.google.dev/gemini-api/docs/models/gemini-3.5-flash-lite), read 10 December 2026 |
| Google | Gemini 4 Carbon (`gemini-4-carbon`) | 1,048,576 | 65,536 (1,048,576 with long decode) | [Gemini 4 Carbon page](https://aistudio.google.com/docs/models/gemini-4-carbon), read 11 December 2026; the page's only date is "Latest update: November 2026" |
| DeepSeek | `deepseek-v4-pro` | 1M | 384K | [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/) |
| DeepSeek | `deepseek-flash` | 1M | 384K | [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/), read 10 December 2026 |
| xAI | `grok-4.3` | 1M | not stated | [xAI models](https://docs.grok.com/docs/models), read 12 December 2026 (maximum prompt length 1,000,000) |
| xAI | `grok-4.5`, `grok-4.6`, `grok-4.7` | 500K | not stated | [xAI models](https://docs.grok.com/docs/models), read 12 December 2026 (maximum prompt length 500,000 for each) |
| Anthropic | All other Claude models | 200K | see each model's page | [Anthropic context windows](https://platform.claude.com/docs/en/build-with-claude/context-windows) |

*OpenAI rows: checked 6 December 2026 and re-read 8 December (window, max output and prices unchanged). Google rows: window checked 6 December; Gemini 3.1 Pro's long-prompt price and the 3.8 Flash prices re-read 8 December. Anthropic, DeepSeek and xAI rows: checked 7 December 2026 and the Anthropic models page and DeepSeek and xAI prices re-read 8 December; all match. Model lineups change every few months; confirm on the provider page before you depend on a number.*

*Re-read 10 December 2026: the windows of GPT-6.2 Astra and GPT-6 Luna (1,050,000 each); GPT-6.2 Sol's window, output limit and prices (922,000 max input, 128,000 out, $2 in / $10 out, and the 272K rule); Google's Gemini 3.5 Flash-Lite, 3.8 Flash and 3.1 Pro model pages (1,048,576 in, 65,536 out) and Gemini 3.1 Pro's prices ($2 / $12, or $4 / $18 over 200K); Anthropic's pricing page (Fable 5.2 $8 / $40, Opus 5.5 $4 / $20, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 up to 100K prompt tokens); Gemini's pricing page (Gemini 3.5 Flash-Lite $0.30 in / $2.50 out; Gemini 3.8 Flash $0.75 / $3.75 to 31 December 2026, $1.50 / $7.50 from 1 January 2027); DeepSeek's pricing page (deepseek-flash 1M context, 384K maximum output, DeepSeek-V4.1-Flash-1017, cache-miss prices off-peak and peak); and xAI's models page (grok-4.7, 500K, $2 / $6). All match the table. xAI's grok-4.3 is not on that models page today, so its 1M figure stays as checked on 7 December. Re-read 9 December 2026: the Anthropic context-window docs (1M window for the 5.x models, and the 200K line for all other Claude models) and Gemini 3.1 Pro's limits and long-prompt price.*

*Re-read 12 December 2026, from each vendor's own page: Anthropic's pricing page (Haiku 5.5 at $0.10 per 1M input tokens for prompts up to 100,000 tokens, with the higher long-prompt price above that; the 1M window at standard pricing for the other 5.x models), DeepSeek's pricing page (deepseek-flash: 1M context, 384K maximum output, $0.15 cache-miss input off-peak and $0.30 at peak; deepseek-v4-pro $0.66 and $1.32 cache-miss input, $1.98 output off-peak) and xAI's models page (maximum prompt length: grok-4.3 1,000,000; grok-4.5, grok-4.6 and grok-4.7 500,000; grok-4.7's long-prompt price $4 / $12 above 200,000 tokens). All match the table after the grok-4.3 and grok-4.5/4.6 rows were corrected: the 10 December note that grok-4.3 was missing from that page was wrong, it is listed.*

*Re-read 11 December 2026, from each vendor's own page: Anthropic's models overview (1M tokens for Fable 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5) and its pricing page (Haiku 5.5 $0.10 per 1M input tokens up to 100,000 prompt tokens and $0.50 above; Fable 5.2 $8 / $40; Opus 5.5 $4 / $20); OpenAI's GPT-6 Luna page (1,050,000 context window); DeepSeek's pricing page (deepseek-flash: 1M context, maximum output 384K, $0.15 cache-miss input off-peak and $0.30 at peak; deepseek-v4-pro: $0.66 and $1.32 cache-miss input, the same peak rule); xAI's models page (grok-4.7: 500K context, $2 in / $6 out). Open-weight cards and configs read the same day: Llama 4 Scout's card (10M), DeepSeek-V4.1-Flash's card (MIT, up to 1M tokens), and Kimi K3's and GLM-5.3's config.json (1,048,576). Gemini's model pages (Gemini 3.5 Flash-Lite, 3.8 Flash and 3.1 Pro: 1,048,576 tokens in, 65,536 out) and its pricing page (Gemini 3.5 Flash-Lite $0.30 / $2.50; Gemini 3.8 Flash $0.75 / $3.75 through 31 December 2026 and $1.50 / $7.50 from 1 January 2027; Gemini 3.1 Pro $2 / $12, or $4 / $18 over 200K) were read again by curl on 11 December 2026, and all match the table. Re-read 12 December 2026: the OpenAI GPT-6.2 Astra model page (1,050,000 context window, 922,000 max input), which matches the table. GPT-6.2 Sol was not re-read today; its 8 and 10 December reads stand.*

A few things stand out:

- **1M is the new default for newer Claude models.** Anthropic's context-window docs (read 9 December 2026) list the 1M models as Fable 5.x, Mythos 5.x, Opus 5.5 down to 4.6, Sonnet 5.5, 5 and 4.6, and Haiku 5.5. They say "Other Claude models have a 200k-token context window." The docs also list Claude Mythos 5.x at 1M; it is not in the table because we did not check its access or prices. Haiku 5.5 is the only one with a higher price for long prompts (over 100,000 tokens). The same docs say 1M is the default for those models: no beta header is needed, and long-context requests bill at standard pricing except on Haiku 5.5 (re-read 11 December 2026).
- **OpenAI's window includes output.** All four GPT-6 models in the table allow up to 922,000 input tokens, leaving room for their 128,000-token output (OpenAI model pages, 8 December 2026).
- **DeepSeek allows the longest output** in this list, at up to 384K tokens.
- **xAI's newest model has a smaller window.** grok-4.7 lists 500K on xAI's models page (read 12 December 2026), as do grok-4.5 and grok-4.6. grok-4.3 lists 1M on the same page, so xAI's largest window in the table is 1M.

## Cheapest models with a 1M-token window: price per 1M tokens

Sorted by input price. Each row is from the provider's own pricing page, read on the date given (Anthropic and DeepSeek on 10 December 2026, Gemini on 11 December 2026; the Haiku 5.5 row was re-read on 11 December 2026 on Anthropic's pricing page, which still gives $0.10 per 1M input tokens up to 100,000 prompt tokens and $0.50 above). Only models with a 1M-token window in the tables above are here.

| Model (window) | Input per 1M | Output per 1M | Price changes with prompt length or time | Source |
|---|---|---|---|---|
| Claude Haiku 5.5 (1M) | $0.10 up to 100K-token prompts; $0.50 above | $0.50; $2.50 above 100K | Yes, above 100,000 tokens | [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), 11 Dec |
| DeepSeek deepseek-flash (1M) | $0.15 off-peak; $0.30 at peak | $0.60 off-peak; $1.20 at peak | Peak hours cost double | [DeepSeek pricing](https://api-docs.deepseek.com/quick_start/pricing/), 10 Dec |
| Gemini 3.5 Flash-Lite (1,048,576) | $0.30 | $2.50 | No | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), 11 Dec |
| Gemini 3.8 Flash (1,048,576) | $0.75 through 31 Dec 2026; $1.50 from 1 Jan 2027 | $3.75; $7.50 from 1 Jan 2027 | Yes, on 1 January 2027 | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), 11 Dec |
| Claude Sonnet 5.5 (1M) | $2 | $10 | No: standard price across the 1M window | [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), 10 Dec |
| Gemini 3.1 Pro (1,048,576) | $2; $4 over 200K | $12; $18 over 200K | Yes, over 200K tokens | [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing), 11 Dec |
| OpenAI GPT-6.2 Sol (1,050,000) | $2; over 272K input tokens, 2x | $10 | Yes, over 272K input tokens | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-sol), 10 Dec |
| Claude Opus 5.5 (1M) | $4 | $20 | No | [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), 10 Dec |
| Claude Fable 5.2 (1M) | $8 | $40 | No | [Anthropic pricing](https://platform.claude.com/docs/en/about-claude/pricing), 10 Dec |
| OpenAI GPT-6.2 Astra (1,050,000) | $8 | $40 | Yes, over 272K input tokens | [OpenAI model page](https://developers.openai.com/api/docs/models/gpt-6.2-astra), 8 Dec |

*Read the vendor page for the current rule: prices change, and the long-prompt rule decides the cost of a full window. Gemini 3.5 Flash-Lite's Google page lists one input price and no length tier.*

## Open-weight models with the largest context windows

Open-weight models publish their limits in the model card. These numbers come from the official Hugging Face cards and `config.json` files.

| Model | Context window | License | Source |
|---|---|---|---|
| Llama 4 Scout (109B total, 17B active) | 10M | Llama 4 Community License | [Hugging Face card](https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E-Instruct) |
| Llama 4 Maverick (400B total, 17B active) | 1M | Llama 4 Community License | same card |
| Kimi K3 (2.8T total, 104B active) | 1M | Kimi K3 License | [Hugging Face card](https://huggingface.co/moonshotai/Kimi-K3) |
| DeepSeek-V4.1-Flash | up to 1M | MIT | [Hugging Face card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash) |
| GLM-5.3 | 1,048,576 (config) | GLM-5.3 license | [Hugging Face card](https://huggingface.co/zai-org/GLM-5.3) |
| MiniMax-M3 (~428B total, ~23B active) | 1M | MiniMax community license | [Hugging Face card](https://huggingface.co/MiniMaxAI/MiniMax-M3) |
| Qwen3.6-27B, Qwen3.8-27B | 262,144 native, ~1M with YaRN | Apache 2.0 | [Hugging Face card](https://huggingface.co/Qwen/Qwen3.8-27B) |
| Mistral Small 4, Medium 3.5, Large 3 | 256K | Apache 2.0 / modified MIT | [Hugging Face card](https://huggingface.co/mistralai/Mistral-Small-4-119B-2603) |
| Gemma 4 (12B, 31B, 26B MoE) | 256K | Apache 2.0 | [Hugging Face card](https://huggingface.co/google/gemma-4-31B-it) |
| gpt-oss-120b, gpt-oss-20b | 131,072 | Apache 2.0 | [Hugging Face card](https://huggingface.co/openai/gpt-oss-120b) |

*Checked 7 December 2026 against the model cards (Llama 4 Scout and Kimi K3 re-read 8 December 2026): Llama 4 Scout (card only; the repo is gated), Kimi K3, MiniMax-M3, DeepSeek-V4.1-Flash, Mistral Small 4 and Gemma 4 31B. GLM-5.3, gpt-oss-120b and Qwen3.8-27B were read from their config.json files that day, since their cards state no window or a different one (the GLM-5.3 config says 1,048,576; gpt-oss-120b says 131,072; Qwen3.8-27B's config says 262,144 native, and its card says it extends to 1M). Llama 4 Maverick, Mistral Medium 3.5 and Large 3 were not re-read this time. Re-read 10 December 2026 from each config.json: DeepSeek-V4.1-Flash, Kimi K3, MiniMax-M3 and GLM-5.3 (1,048,576), Qwen3.8-27B and Gemma 4 31B (262,144), gpt-oss-120b (131,072), all as the table says. Mistral Small 4's config lists 1,048,576 while its card says 256k; the table follows the card. Llama 4 Scout's config is gated and could not be read.*

Running these at full length takes a lot of GPU memory, mostly for the KV cache. The details, plus Ollama and llama.cpp settings, are in our guide to the [largest context window open-source LLMs](/articles/largest-context-window-llm-open-source/).

## Long-context pricing: what a full window costs

Some providers charge a higher rate once a prompt passes a size threshold. This changes the real cost of "using the whole window" more than the headline price does.

| Provider and model | Standard price (input / output per 1M tokens) | Long-context rule |
|---|---|---|
| OpenAI GPT-6.2 Sol | $2 / $10 | Over 272K input tokens: 2x input and cache rates, 1.5x output (checked 8 Dec on the model page) |
| OpenAI GPT-6.2 Astra | $8 / $40 | Same 272K rule (model page checked 8 Dec) |
| Google Gemini 3.1 Pro (preview; Google pricing and model pages re-read 11 December 2026) | $2 / $12 | Over 200K tokens: $4 / $18 |
| Google Gemini 3.8 Flash | $0.75 / $3.75 through Dec 31, 2026; $1.50 / $7.50 from Jan 1, 2027 | No separate long-context tier listed |
| Anthropic Claude Opus 5.5 | $4 / $20 | Standard pricing across the 1M window |
| Anthropic Claude Sonnet 5.5 | $2 / $10 | Standard pricing across the 1M window (Anthropic pricing page, read 10 December 2026: no prompt-length tier) |
| Anthropic Claude Haiku 5.5 | $0.10 / $0.50 up to 100K-token prompts | Prompts over 100,000 tokens: $0.50 / $2.50 (Anthropic pricing, read 11 December 2026) |
| xAI grok-4.3 | $1.25 / $2.50 | At or above 200K tokens: $2.50 / $5.00 |
| xAI grok-4.7 | $2 / $6 | At or above 200K tokens: $4 / $12 |
| DeepSeek deepseek-v4-pro | $0.66 / $1.98 (off-peak, cache miss) | No length tier; peak hours cost double |

*Prices: the OpenAI rows were checked on 6 December 2026; the Anthropic, DeepSeek and xAI rows on 7 December 2026 (Haiku 5.5 is the price from $0.10 / $0.50 up to 100K prompt tokens); Gemini 3.8 Flash's prices were read on 7 December 2026 from Google's pricing page (it redirects to aistudio.google.com/docs/pricing), and its window (1,048,576 in, 65,536 out) on Google's model page the same day. Sources: [OpenAI](https://developers.openai.com/api/docs/models/gpt-6.2-sol), [Gemini pricing](https://ai.google.dev/gemini-api/docs/pricing), [Anthropic](https://platform.claude.com/docs/en/build-with-claude/context-windows), [xAI](https://docs.x.ai/docs/models), [DeepSeek](https://api-docs.deepseek.com/quick_start/pricing/).*

A worked example: a single 500K-token prompt to GPT-6.2 Sol crosses the 272K line, so input costs $4 per million instead of $2. That's $2.00 of input for one call. An agent that resends that context on 20 turns spends $40 on input alone, before output. Prompt caching cuts this a lot, but cached tokens still fill the window.

## Bigger isn't always better: advertised vs effective context

A context window ranking by size says nothing about how well each model reads at that length. Independent benchmarks keep finding a gap:

- **RULER** tested 17 models that all claimed at least 32K tokens; only half performed well at 32K ([Hsieh et al., 2024](https://arxiv.org/abs/2404.06654)).
- **NoLiMa** tested 13 models that claim at least 128K tokens; at 32K, 11 of them fell below 50% of their short-context scores ([Modarressi et al., 2025](https://arxiv.org/abs/2502.05167)).

Those studies predate the current 1M-token models, and newer models handle length better. Anthropic's context-window docs (read 11 December 2026) link to its context engineering guide for why long contexts degrade and how to design around it. The research and the fixes are covered in [context window limitations and solutions](/articles/context-window-limitations-solutions/).

The practical takeaway: pick a model by how it performs at the length you'll actually use, not by the ceiling.

## How to check a model's context window yourself

Lists like this one go stale. Here's where to find the current number:

1. **Anthropic:** the Models API returns `max_input_tokens` and `max_tokens` for every model.
2. **OpenAI:** each model page lists context window, max input and max output.
3. **Google:** each Gemini model page lists the input and output token limits.
4. **DeepSeek and xAI:** the pricing pages list context length next to price.
5. **Open-weight models:** read the model card, then check `max_position_embeddings` in `config.json`.

For open models, a short script reads the config straight from Hugging Face:

```python
import json
import urllib.request

def context_length(repo: str):
    url = f"https://huggingface.co/{repo}/raw/main/config.json"
    with urllib.request.urlopen(url) as resp:
        cfg = json.load(resp)
    cfg = cfg.get("text_config", cfg)  # multimodal models nest the text settings
    return cfg.get("max_position_embeddings"), cfg.get("rope_scaling")

for repo in ["Qwen/Qwen3.6-27B", "openai/gpt-oss-120b", "zai-org/GLM-5.3"]:
    print(repo, context_length(repo))
# Qwen/Qwen3.6-27B (262144, None)
# openai/gpt-oss-120b (131072, {... 'rope_type': 'yarn' ...})
# zai-org/GLM-5.3 (1048576, None)
```

Treat the config value as a hint and the model card as the authority. Qwen3-8B's config says 40,960, while its card says 32,768 natively and 131,072 with YaRN. Gated models such as Llama 4 require a Hugging Face login to read the config.

## Choosing a model by context needs

- **Under 128K tokens** (most chat and RAG apps): almost any current model fits. Choose on quality and price.
- **128K to 1M tokens** (whole codebases, long contracts, long agent runs): any current Claude, GPT-6, Gemini 3.x or DeepSeek V4 model (grok-4.7 has 500K). Check the long-context price tier.
- **Over 1M tokens:** only Llama 4 Scout advertises it, and you host it yourself. Usually it's cheaper and more accurate to retrieve the relevant parts instead; see [techniques for extending an LLM's context window](/articles/extending-llm-context-window/).
- **Running locally:** the limit is your GPU memory, not the model card.
- **Agents whose history keeps growing:** no window holds months of sessions. An external memory layer such as [Hindsight](https://github.com/vectorize-io/hindsight) (MIT, full server open source) or Mem0 stores facts outside the model and sends back only the relevant ones.
  - **Win (Vectorize's own AMB runs, labelled "Run on AMB" on its benchmark page):** Hindsight reports 73.9 on BEAM 1M and 64.1 on BEAM 10M. On Mem0's comparison page, the same tests give Hindsight 73.9 against Mem0's 64.1 at 1M, and 64.1 against 48.6 at 10M. That page is Mem0's, not an independent test. Other vendors report higher BEAM scores under their own settings, Cognee and past.dev among them.
  - **Limit:** Hindsight sends more context per question. Mem0's measurement puts it at about 27K tokens per retrieval on BEAM 10M, against under 7K for Mem0, so it uses more of the window, not less. By default, writes also call an LLM.
  - **Documents, not only memories:** since v1.3.0 (24 November 2026), a Hindsight knowledge bank stores PDFs and other files as passages. No LLM reads them at ingest, and search returns results within a token budget. Vectorize's own test (LegalBench-RAG mini, 87.2, ranked first) is labelled Vectorize-run; it is not an independent test. Limit: a knowledge bank does not learn about people or connect chats; that is the memory bank's job.
  - See [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).


## FAQ

### Which LLM has the largest context window?

The largest advertised window is Meta's Llama 4 Scout at 10M tokens (model card read 7 December 2026), but it's an open-weight model you run yourself. Among hosted APIs, the top is about 1.05M: as of 6 December 2026, OpenAI's GPT-6.2 Astra, GPT-6.1 Terra, GPT-6.2 Sol and GPT-6 Luna each list 1,050,000 tokens, and Anthropic's Claude 5.x models list 1M (checked 7 December). Gemini 3.x models list 1,048,576, and Google's Gemini 4 Carbon lists the same (model page read 11 December 2026). xAI's grok-4.3 lists 1M (xAI models page, read 12 December 2026), and DeepSeek V4 lists 1M (checked 7 December).

### Is there an LLM with a 2 million token context window?

None of the official model pages we checked on 6 December 2026 lists a 2M-token window for a current hosted model. The hosted ceiling is about 1.05M tokens, and only Llama 4 Scout (10M, self-hosted) goes higher.

### What open-weight LLMs have a 1 million token context window, and what do they cost?

Open weights with 1M tokens or more include Llama 4 Scout (10M), Kimi K3, MiniMax-M3, DeepSeek-V4.1-Flash (MIT, up to 1M) and GLM-5.3 (1,048,576 in its config). Downloading the weights is free, but running a full window takes a lot of GPU memory. Hosted, DeepSeek's API prices deepseek-flash at $0.15 per 1M input tokens off-peak and $0.30 at peak (pricing page read 7 December 2026). We did not check hosted prices for the other open models.

### Does a bigger context window mean a better model?

No. Benchmarks such as RULER and NoLiMa show accuracy dropping well before models reach their advertised limits. Some providers also charge more per token once a prompt passes a threshold such as 200K or 272K tokens.

### What is the cheapest LLM with a 1 million token context window?

Claude Haiku 5.5, at $0.10 per 1M input tokens for prompts up to 100,000 tokens (Anthropic pricing page, read 11 December 2026). Above 100,000 tokens its input price is $0.50, and then DeepSeek's deepseek-flash ($0.15 off-peak, $0.30 at peak) and Gemini 3.5 Flash-Lite ($0.30) cost less. Those are the cheapest 1M-window models we checked; GPT-6 Luna's price was not in our check.

### What does an open-weight 1M-token model cost through an API?

DeepSeek's API model deepseek-flash has a 1M window. Its pricing page (read 10 December 2026) lists $0.15 per 1M input tokens on a cache miss off-peak and $0.30 at peak, and $0.60 and $1.20 per 1M output tokens. Off-peak rates are half the peak rates. Peak hours are 01:00 to 04:00 and 06:00 to 10:00 UTC, Monday to Friday, excluding Chinese public holidays. The page names the model version as DeepSeek-V4.1-Flash-1017, the same family as the MIT-licensed open weights in the table above. The open weights are free to download; the hosted price is the API price.

