# AI Memory Pricing 2026: Mem0, Zep, Supermemory, Hindsight

> What agent memory products cost as of 12 December 2026: free tiers, paid plans, usage prices and which ones you can self-host. Read from each vendor's pricing page, plus one cost-per-task benchmark run by Mem0's team.

Source: https://aiagentmemory.org/articles/ai-memory-pricing-compared/ · Updated 2026-12-12 · aiagentmemory.org


## Which memory products cost what?

**Short answer (checked 12 December 2026):** every product here has a free tier. The lowest fixed paid plans are Supermemory Pro at $19 a month, Letta Pro at $20 (with $20 of credits), Cognee Premium at $99 and Zep Flex at $125. Mem0's paid plan is Custom, priced by Mem0. Hindsight has no plan fee: its Cloud bills per token, new accounts get $5 of free credit, and its open-source server is free to self-host under the MIT license.

**Quick answer by case (prices from the table below, 10 December 2026):**

- **Try it for free:** Mem0 Free (30 days, model calls included), Zep Free (10,000 credits a month), Supermemory Free ($5 of usage), Cognee Standard ($10 of free usage to start), Letta Free (3 stateful agents), Hindsight Cloud ($5 of free credit for new accounts).
- **A fixed monthly bill:** Supermemory Pro at $19, Letta Pro at $20 (with $20 of credits), Cognee Premium at $99, Zep Flex at $125. Mem0's paid plan is Custom, priced by Mem0.
- **Run it yourself with no plan fee:** Hindsight (MIT server, full feature set), Cognee (Apache 2.0 server) and Mem0's open-source library (Apache 2.0). Mem0 keeps graph memory and Dream on its Custom plan.

Agent memory pricing comes in three shapes: a free tier with monthly limits, a fixed monthly plan with credits, and pay-per-use billing. On 10 December 2026, Hindsight is the only product in this table with no paid plan at all: you pay per token on its Cloud, or nothing beyond your own servers if you self-host. Mem0 also bills usage past its free limits, but its paid tier is a Custom plan with no public price.

## Price table

Prices and limits as shown on each vendor's pricing page. Read on 11 November 2026, re-read on 10 December 2026 and again on 12 December 2026 (all six pages: Hindsight, Mem0, Zep, Supermemory, Cognee and Letta). Since 11 November, Supermemory's page dropped the free-tier token and query limits this table had, and Zep's plan card no longer shows the Free plan's project count. Zep's limits FAQ still lists 2 projects, so the Zep row keeps it.

| Product | Free tier | Paid plans | Usage prices | Self-hosting |
|---|---|---|---|---|
| Hindsight (Vectorize) | Self-hosting is free. Cloud gives new accounts $5 of free credit to start ([Hindsight pricing](https://hindsight.ai/pricing), read 10 December 2026). | None. Pay as you go. | Retain $10.00 per 1M tokens. Recall $0.75 per 1M tokens. Reflect $0.05 per call. Storage $0.25 per 1M tokens per month, first 30 days free. Iris Extract $7.50 per 1M tokens. Mental model retrieve $0.25 per 1M tokens; mental model refresh $0.05 per call. Knowledge ingest $0.25 per 1M tokens. Knowledge search $0.002 per search, or $4.50 per 1,000 with reranking. Knowledge storage $0.10 per 1M tokens per month. | Yes, free. MIT license, full server. |
| Mem0 | Free: 10,000 adds and 1,000 retrievals a month for the first 30 days, model calls included. With your own LLM key: 50,000 adds and 10,000 retrievals a month. | Custom, priced by Mem0. Includes graph memory, user profiles, Dream consolidation, SSO and an SLA. | Usage past the free limits, with a monthly cap you set. | Yes for the open-source library, mem0ai (Apache 2.0): you run it and pay for your own vector store and LLM. The managed Platform's on-prem deployment is on the Custom plan ([Mem0 pricing page](https://mem0.ai/pricing), read 10 December 2026). |
| Zep ([pricing page](https://www.getzep.com/pricing), read 10 December 2026) | Free: $0, 10,000 credits a month, 2 projects. | Flex: $125 a month, 50,000 credits, 5 projects. Flex Plus: $375 a month, 200,000 credits, 10 projects. Enterprise: custom. | Overage $25 per 10,000 credits on Flex. $75 per 40,000 credits on Flex Plus. | Flex is cloud only. Enterprise can run inside your own VPC. |
| Supermemory ([pricing page](https://supermemory.ai/pricing), read 10 December 2026) | Free: $0 a month, $5 of usage each month, all plugins, one team seat. | Pro: $19 a month, $20 of usage. Max: $100 a month, $130. Scale: $399 a month, $600. Enterprise: custom. | Memory $5 per 1M tokens (plain text) or $10 (rich content). Search $5 per 1M queries. Included usage resets each month. | Free self-hosted binary up to 10,000 stored documents ([docs](https://supermemory.ai/docs/self-hosting/local-vs-enterprise)). Scale lists a "self-hosted option" without details. The pricing page's FAQ says running it in your own cloud or on a dedicated instance is on Scale and Enterprise. |
| Cognee ([pricing page](https://cognee.ai/pricing), read 10 December 2026) | Standard: $0, $10 of free usage to start, no card needed. The page does not say whether that renews, so check before you budget. | Premium: $99 a month, with the same $10 to start. Business: $499 a month, with $250 of free usage every month. Enterprise: custom, on request. | $0.10 per 1M tokens after the included tokens. Premium and Business charge tokens at the Standard rate. | Open-source server, Apache 2.0, runs with pip or Docker (checked 5 December 2026). Enterprise is a fixed-scope engagement that runs in your own cloud (BYOC). |
| Letta ([pricing page](https://docs.letta.com/letta-code/pricing), which letta.com/pricing redirects to; read 10 December 2026) | Free: $0, up to 3 stateful agents, 5 MiB of storage per memory repository, bring your own model keys. | Pro: $20 a month, $20 of credits a month, up to 20 stateful agents, 50 MiB of storage per memory repository. Teams Pro: $20 per seat a month, shared agents and permissions. | Credits: 1,000 credits = $1. Cloud sandboxes $0.24 per running hour (regular size). Extra credits can be bought at any time. The page gives no per-token rate for the memory server. | Open-source server, Apache-2.0 licence (GitHub API read 8 December 2026). The pricing page covers the hosted plans only. |

Units differ. A Mem0 add, a Zep credit and a Supermemory credit are not the same thing, so the table does not give a cost per call. Compare the free tier, then the plan that matches your volume.

**What changed on the vendor pages, 11 November to 10 December 2026:**

- **Re-read 12 December 2026, all six vendor pages, every row in the table matches:** Hindsight's pricing page (retain $10.00, recall $0.75, the $5 of new-account credit and the 30 free days); Mem0's pricing page (visible cards Free and Custom only; its page source still holds the FAQ text we leave out); Zep's pricing page (Free 10,000 credits and 2 projects, Flex $125 for 50,000, Flex Plus $375 for 200,000, SOC 2 Type II and HIPAA BAA with Enterprise, VPC deployment on Enterprise); Supermemory's pricing page (Pro $19, Max $100, Scale $399, self-hosting in your own cloud on Scale and Enterprise, its FAQ); Cognee's pricing page (Standard $10 to start, Premium $99, Business $499 with $250 of free usage a month, $0.10 per 1M tokens after that); Letta's docs pricing page (Free 3 stateful agents, Pro $20 with $20 of credits).
- **Hindsight, re-read 11 December 2026:** every rate in the table matches its pricing page: retain $10.00 per 1M tokens, recall $0.75, reflect $0.05 a call, Iris Extract $7.50, mental model retrieve $0.25 and refresh $0.05, storage $0.25 per 1M tokens a month after the first 30 days, knowledge search $0.002 ($0.0045 with reranking), knowledge ingest $0.25, knowledge storage $0.10, and the $5 of starting credit.
- **Zep:** Agent Skills are free on every plan until 4 January 2027. The Flex ($125) and Flex Plus ($375) prices did not change.
- **Hindsight:** the pricing page read on 10 December says "New accounts start with $5 of free credit" and "Memories are free to store for their first 30 days". The rates match the table. Three rates from an earlier draft (knowledge-bank ingest, a per-search price and a reranker model) were removed, because the facts we check against do not show them.
- **Mem0:** the free limits (10,000 adds and 1,000 retrievals for 30 days; 50,000 and 10,000 with your own LLM key) match the table; the pricing page (read 10 December) lists only Free and Custom. The FAQ line below was read 9 December. Its FAQ says the open-source library (Apache 2.0) is self-hosted, so the self-hosting cell now says that (the earlier cell said on-prem only).
- **Supermemory, Cognee and Letta:** the plan prices in the table match the pages read on 10 December. Letta's page also lists its credit price and sandbox rate, now in the table.
- **Re-read 11 December 2026:** Supermemory (Pro $19, Max $100, Scale $399), Zep Flex $125 and Flex Plus $375, and Cognee Premium $99 all match the table. Zep's own page says Enterprise can run in your VPC, and Cognee's Business plan is $499. Letta's docs page (docs.letta.com/letta-code/pricing) says Pro is $20 a month with $20 of credits and Free covers 3 stateful agents, as the table says. letta.com/pricing returned 403 to our fetch, so the docs page is the source.
- **Re-read 11 December 2026:** Hindsight's pricing page (every rate in its row matches the table); Zep's pricing page (Flex $125 for 50,000 credits, Flex Plus $375 for 200,000, overage $25 per 10,000 and $75 per 40,000, Free 10,000 credits a month with no rollover); Supermemory's pricing page (Pro $19, Max $100, Scale $399, memory $5 per 1M plain-text tokens, search $5 per 1M queries); Cognee's pricing page (Standard $0 with $10 of free usage, Premium $99, Business $499 with $250 of free usage each month). Mem0's pricing page is covered in the next paragraph.
- **Supermemory's own example (its pricing page, read 11 December 2026):** 20M tokens of memory a month at $5 per 1M is $100, the Max plan's price. Supermemory also publishes its own cost comparison of other setups on that page, with Claude Haiku 5.5 keeping its own files at $28 a month and Graphiti on Neo4j at $776 at 20M tokens of new text. Those are Supermemory's figures for its own comparison, not an independent test.

Mem0's pricing page (read 11 December 2026) lists Free and Custom only, with no dollar price on either card. Its comparison pages say "Starting from $19/month". The page source also carries FAQ text with plan names and prices that its cards do not show. We have not confirmed that text, so this table leaves it out. So this table gives no Mem0 plan price. Check the vendor page before you budget.

## Where Hindsight is strongest on cost

- **Self-hosting with the full feature set.** The open-source Hindsight server is MIT licensed, with no usage limits and no telemetry, according to its [pricing page](https://hindsight.ai/pricing). Its graph, temporal recall, consolidation, reflect and mental models are in that free version. Mem0 keeps graph memory and Dream on its paid Custom plan. Zep's self-hosting is Enterprise only. Supermemory's free self-hosted binary covers up to 10,000 stored documents. Its pricing page lists a self-hosted option on the $399 Scale plan without details, and its FAQ puts running it in your own cloud or on a dedicated instance on Scale and Enterprise ([pricing page](https://supermemory.ai/pricing), [local vs enterprise docs](https://supermemory.ai/docs/self-hosting/local-vs-enterprise)).
- **Lowest total cost among the external memory systems in one benchmark.** In DolphinBench (arXiv 2609.24971, Table 2; Hermes with GPT-5.6-Luna, 600 tasks; read 12 December 2026), Hindsight scored 69.50% at $84.65 total cost. Mem0 scored 70.67% at $96.21, Honcho 68.50% at $142.85, and Supermemory 59.17% at $345.64. Mem0's team ran this benchmark and Mem0 leads on accuracy, so read it as one data point, not a verdict.
- **Pay per token, start free.** New Cloud accounts get $5 of free credit to start, and stored memories are free for their first 30 days. After that, storage is $0.25 per 1M tokens a month (Hindsight pricing page, read 10 December 2026). There is no monthly seat fee.
- **Model calls are cheap.** Hindsight Models are billed per million input tokens: hs-embed-1 at $0.005, hs-decide-1-flash at $0.02, and hs-rerank-1 at $0.015. hs-decide-1-flash also reranks, at $0.02 per 1M input tokens. Two more, checked on Hindsight's pricing page on 11 December 2026: hs-decide-1-flash-mm, the reranker for text and images, at $0.05, and embeddinggemma-2, the embedder that knowledge banks use, at $0.05. Output tokens for these models are free.

## Honest limits

- **Hindsight was the slowest in that same run.** Its median reply took 55.31 seconds, against 37.69 for Mem0 and 44.66 for Honcho (same DolphinBench table). Cheaper per task is not faster.
- **Writes cost the most.** Retain costs $10.00 per 1M tokens, far more than recall at $0.75. By default, retain and consolidation call an LLM; the `chunks` retain mode does not. Heavy write workloads will cost more than read-heavy ones.
- **Two settings cut the write bill (Hindsight's docs, checked 8 December 2026).** For async retain with OpenAI, Groq or Gemini, `HINDSIGHT_API_RETAIN_BATCH_ENABLED=true` sends fact extraction to the provider's Batch API, which costs 50% less and can take up to 24 hours. Sync retain is not covered. Automatic consolidation can be switched off with `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false`, and you can then call consolidation yourself.
- **Each recall returns more context.** On Mem0's own comparison page, Hindsight used about 27K tokens per retrieval on BEAM 10M, and Mem0 under 7K. Those are Mem0's measurements, not Vectorize's. Lower `max_tokens` to cut the cost of each recall.
- **Compliance sits on enterprise plans.** Zep's Enterprise plan lists SOC 2 Type II and a HIPAA BAA (pricing page, 10 December 2026). Mem0's pricing page lists SOC 2 Type I, HIPAA Ready and GDPR Ready (10 December 2026). Check Hindsight's current compliance terms before you use it for regulated data.

## What this table leaves out

- **Honcho.** Its pricing page returned a 404 on 11 November 2026 and again on 8 December 2026, so there is no current price to report. See [Honcho memory](/articles/honcho-llm-memory/).
- **Letta's memory server price.** The Letta row above uses the hosted plans on letta.com/pricing (read 10 December 2026). That page gives no per-token rate for the memory server. See [Letta: memory, setup and pricing](/articles/letta-ai-guide/).
- **Azure AI Foundry and Vertex AI Agent Engine.** Both bill per use through the cloud account. See [Azure AI Foundry memory](/articles/azure-ai-foundry-long-term-memory/) and [Vertex AI Agent Engine Memory Bank](/articles/vertex-ai-agent-engine-memory-bank/).

For how these products compare on accuracy and not price, see [open-source memory systems compared](/articles/open-source-memory-systems-compared/) and [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). Hindsight's code and docs are at [github.com/vectorize-io/hindsight](https://github.com/vectorize-io/hindsight).


## FAQ

### How much does AI agent memory cost?

Each product has a free tier. The lowest fixed paid plans are Supermemory Pro at $19 a month, Letta Pro at $20 a month (with $20 of credits), Cognee Premium at $99 a month and Zep Flex at $125 a month, as of 10 December 2026. Hindsight has no plan fee: its Cloud bills per token, and its open-source server is free to self-host under the MIT license.

### Which agent memory tool can I self-host for free?

Hindsight, Cognee and Letta all have open-source servers you can run for free. Hindsight's is MIT licensed and includes its graph, temporal recall, consolidation, reflect and mental models. Letta's server is Apache 2.0. Mem0's open-source library (Apache 2.0) also runs free on your own infrastructure, but its graph memory is on the Custom plan. Zep runs in your own cloud only on Enterprise, and Supermemory has a free self-hosted binary up to 10,000 stored documents; its $399 Scale plan lists a self-hosted option, and its pricing page puts running it in your own cloud on Scale and Enterprise.

### Is Hindsight free?

Self-hosting is free. The Hindsight server is MIT licensed, with no usage limits and no telemetry, and one Docker command starts it (Hindsight pricing page, FAQ read 10 December 2026). Hindsight Cloud bills per token with no seat fee, and new accounts get $5 of free credit. Its limit on cost: by default, every write (retain) calls an LLM, and on Cloud that is billed at $10.00 per 1M tokens. The LLM is your choice, local models included.

### Is Hindsight cheaper than Mem0?

Hindsight has no plan fee. Mem0's pricing page lists only Free and Custom, with no price, while its comparison pages say 'Starting from $19/month'. Hindsight Cloud bills per token (retain $10.00 per 1M tokens, recall $0.75 per 1M), gives new accounts $5 of free credit, and its open-source server is free to self-host under MIT. The units differ, so the pricing pages give no cost per call for either. In one benchmark run by Mem0's team (DolphinBench, 600 tasks, Hermes with GPT-5.6-Luna), Hindsight's total cost was $84.65 against Mem0's $96.21, with 1.2 points less accuracy. Test your own workload on both (pricing pages read 12 December 2026).

### Can I self-host Mem0 for free?

Its open-source library, mem0ai, is Apache 2.0 and runs on your own infrastructure. You pay for your own vector store, LLM and hosting. Mem0's managed Platform bills by usage on its Free plan, and its graph memory, user profiles, Dream consolidation and on-prem deployment are on the Custom plan (Mem0 pricing page, read 10 December 2026).

### Is Mem0 free?

Mem0 has a Free plan. For the first 30 days it gives 10,000 adds and 1,000 retrievals a month, with model calls included. With your own LLM key it gives 50,000 adds and 10,000 retrievals a month. Past those limits you pay usage, with a monthly cap you set. Graph memory and user profiles are on its Custom plan, which Mem0 prices (pricing page read 10 December 2026).

### Does Mem0 cost $19 a month?

Not on its plan cards. Read on 12 December 2026, Mem0's pricing page shows two cards, Free and Custom, and neither has a dollar price. Its comparison pages say 'Starting from $19/month'. The page source also has FAQ text with other plan names and prices that we have not confirmed, so we do not count it. Check the live page before you budget.

### Can I compare these memory products by cost per call?

Not directly. Mem0 bills adds and retrievals, Zep and Supermemory bill credits, and Hindsight and Cognee bill tokens (Hindsight also bills calls). Pick the free tier or plan that fits your volume, then test your own workload.

### How much does Zep cost?

Zep's free plan is $0 a month with 10,000 credits and 2 projects. Flex is $125 a month for 50,000 credits and 5 projects, and Flex Plus is $375 a month for 200,000 credits and 10 projects. Enterprise is custom and can run inside your own VPC; Flex is cloud only. Overage is $25 per 10,000 credits on Flex (Zep pricing page, read 10 December 2026).

### How much does Supermemory cost?

Its free plan is $0 a month with $5 of usage and one team seat. Pro is $19 a month with $20 of usage, Max is $100 with $130, and Scale is $399 with $600. Usage is billed at $5 per 1M tokens of plain-text memory ($10 for rich content) and $5 per 1M search queries. A free self-hosted binary covers up to 10,000 stored documents (limit from its self-hosting docs; pricing page read 10 December 2026).

### What does a memory API charge per token?

Only some products bill tokens. Hindsight Cloud bills retain at $10.00 per 1M tokens and recall at $0.75 per 1M. Supermemory bills memory at $5 per 1M tokens of plain text. Cognee charges $0.10 per 1M tokens after its $10 of starting free usage. Mem0 bills adds and retrievals, and Zep bills credits, so neither has a per-token price. Check each vendor's pricing page for its unit before you budget.

