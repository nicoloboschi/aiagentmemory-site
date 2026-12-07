# Hermes Agent Memory Provider Statistics (December 2026)

> GitHub stars, license, last push and PyPI/npm downloads for seven Hermes Agent memory providers (Mem0, Hindsight, OpenViking, Supermemory, Memori, Honcho, Holographic), collected 6 Dec 2026, with what the Hermes docs say about each.

Source: https://aiagentmemory.org/articles/hermes-memory-provider-statistics/ · Updated 2026-12-07 · aiagentmemory.org


**Short answer:** on 6 December 2026, **Mem0** has the most GitHub stars and PyPI downloads of the seven Hermes memory providers we could measure. **Hindsight** is second on stars and has the second-most PyPI downloads. Stars and downloads show how many people use a project. They do not show which provider remembers best.

Hermes Agent runs one external memory provider at a time, next to its built-in `MEMORY.md` and `USER.md` files. The providers and their install commands come from the [Hermes memory providers docs](https://hermes-agent.nousresearch.com/docs/user-guide/features/memory-providers), read 29 November 2026. For the setup and the built-in files, see [Hermes Agent memory](/articles/hermes-agent-memory/).

## Providers, with stars and downloads

Collected 2026-12-06 09:50 UTC from the GitHub REST API, pypistats.org (last month) and api.npmjs.org (last month). Stars and forks are for the whole repository. Downloads are for the client library each provider's Hermes plugin uses, one library per provider.

| # | Project | Repository | Stars | Forks | Created | Last push | License | PyPI/month | npm/month |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Mem0 | mem0ai/mem0 | 70,111 | 8,369 | 2023-06-20 | 2026-12-04 | Apache-2.0 | 2,205,785 | 987,747 |
| 2 | Hindsight | hindsightai/hindsight | 65,185 | 7,476 | 2025-10-30 | 2026-12-05 | MIT | 1,040,970 | 288,511 |
| 3 | OpenViking | volcengine/OpenViking | 43,253 | 3,635 | 2026-01-05 | 2026-12-06 | AGPL-3.0 | 422,566 | - |
| 4 | Supermemory | supermemoryai/supermemory | 32,083 | 2,809 | 2024-02-27 | 2026-12-06 | MIT | 201,132 | 980,210 |
| 5 | Memori | MemoriLabs/Memori | 18,122 | 4,272 | 2025-07-24 | 2026-10-03 | NOASSERTION | 18,320 | - |
| 6 | Honcho | plastic-labs/honcho | 8,400 | 1,025 | 2023-09-10 | 2026-12-04 | AGPL-3.0 | 265,219 | 124,069 |
| 7 | Holographic | itpartypattaya/hermes-plugin-holographic | 52 | 21 | 2026-10-10 | 2026-12-05 | MIT | - | - |

Notes on the rows:

- **Holographic** has only its plugin repository, not a memory library, so its 52 stars measure the plugin alone. It has no PyPI or npm package to count.
- **Memori** has no license GitHub can detect (shown as NOASSERTION). Its last push was on 3 October 2026, the oldest in the table.
- **OpenViking** and **Honcho** are AGPL-3.0, which matters if you plan to modify and host them. Hermes installs OpenViking from the plugin catalog, and its repository holds the Hermes plugin under `examples/hermes-plugin`.
- The PyPI and npm names are the client packages: `mem0ai` (Python and npm), `hindsight-client` and `@vectorize-io/hindsight-client`, `supermemory`, `memori`, `honcho-ai` and `@honcho-ai/sdk`, `openviking`.

## How each one installs in Hermes

Per the Hermes docs (read 29 November 2026), these install from the plugin catalog with the same command:

```bash
hermes plugins install honcho
hermes plugins install openviking
hermes plugins install mem0
hermes plugins install hindsight
hermes plugins install holographic
hermes plugins install supermemory
```

Memori is different. The docs say it uses an external `hermes-memori` installer and a Memori API key, so it does not use `hermes plugins install`.

## Where Hindsight fits

[Hindsight](https://github.com/vectorize-io/hindsight) is MIT-licensed, and its full server is in the open-source release, so you can run the whole memory store on your own machine. Its Hermes plugin is listed in the Hermes catalog, and Hindsight's Hermes integration page describes it ([Hindsight Hermes integration](https://hindsight.vectorize.io/sdks/integrations/hermes)). Its plugin reached 2.0.0 on 26 November 2026, according to Hindsight's own release notes. The release adds per-chat settings, a date on every recalled memory, a mental model or page in the system prompt, and a save before Hermes compresses the context. Two defaults changed: cron runs no longer recall memory automatically, and cloud mode needs an API key.

What the numbers show, with who ran each one:

- **DolphinBench** (a benchmark run by Mem0's team, not independent): with Hermes and GPT-5.6-Luna, Hindsight scored 69.50% and Hermes's built-in memory 65.67%. Hindsight cost $84.65 against $61.48 and took 55.31 s median per task against 44.35 s. Details on the [Hermes built-in memory vs Hindsight page](/articles/hermes-memory-vs-hindsight/).
- **BEAM** (Hindsight's own figures): 73.9 at 1M tokens and 64.1 at 10M. Mem0's comparison page shows 64.1 and 48.6 for Mem0 on the same two sizes. Both sets of numbers are vendor-run, so read them as claims, not as independent results. Other vendors publish higher BEAM scores under their own settings.

Limits to weigh:

- Hindsight's Hermes plugin returns more context per turn than the built-in files. It caps recall at 4,096 tokens by default (`recall_max_tokens`). Hermes prefetches memory every turn, so lower that cap if prompt cost matters.
- Each write calls an LLM to extract facts, so writes cost more than a local file store.
- Built-in memory is enough for many setups. If `MEMORY.md` and `USER.md` already hold what the agent needs, skip the provider.

## Other providers in one line each

- **Mem0** is the most-downloaded library in the table. Its own benchmark page is the source for the Mem0 numbers in [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/).
- **Honcho** models the user over time. See [Honcho LLM memory](/articles/honcho-llm-memory/).
- **OpenViking** is a context database with a filesystem-style layout. See [OpenViking agent memory](/articles/openviking-agent-memory/).
- **Supermemory** is a hosted or self-hosted fact store. See [Supermemory alternatives](/articles/supermemory-alternatives/).
- **Holographic** is a local SQLite store. See [holographic memory for AI agents](/articles/holographic-memory-ai-agent/).

## Related

- [Hermes Agent memory](/articles/hermes-agent-memory/): the built-in files and the provider rules.
- [Hermes built-in memory vs Hindsight](/articles/hermes-memory-vs-hindsight/): the head-to-head with the DolphinBench rows.
- [Hermes Agent plugins](/articles/hermes-agent-plugins/): how providers install and update.
- [Hermes Agent install guide](/articles/hermes-agent/): install, setup, gateway and the Hindsight plugin steps for [hermes agent](/articles/hermes-agent/).
- [Agent memory statistics](/articles/agent-memory-statistics/): the same kind of table for the wider market.


## FAQ

### Which memory provider has the most adoption for Hermes Agent?

Mem0 has the most GitHub stars (70,111) and the most PyPI downloads (2.21 million last month) of the seven providers we measured, collected 6 December 2026. Hindsight is second on stars (65,185) and has about 1.04 million PyPI and 289,000 npm downloads a month. Stars and downloads measure adoption, not how well a provider remembers.

### Which Hermes memory providers did we leave out of the table, and why?

RetainDB and ByteRover. Both are Hermes Labs plugins, and the repository that holds them (NousResearch/hermes-labs-plugins) also holds other plugins, so its star count does not belong to either provider. Hermes v0.23.6 (2 December 2026) removed the byterover and retaindb folders from its repo, and its release notes say both providers are removed; the Hermes docs read the same day still list them as catalog plugins. Mnemosyne is a catalog provider that Hermes does not ship, so we did not measure it either.

### Does the Hermes documentation recommend a memory provider?

No. The Hermes memory provider docs list the providers and say what each does, but they do not name a best one. Only one external provider can be active at a time, next to the built-in MEMORY.md and USER.md files.

### How do I switch or turn off the Hermes memory provider?

Run hermes memory setup for the interactive picker, or set it directly with hermes config set memory.provider followed by the name, for example mem0. hermes memory status shows which provider is active, and hermes memory off turns the external one off. The built-in MEMORY.md and USER.md files keep working either way (Hermes memory provider docs, read 6 December 2026).

### Is Hindsight the best memory provider for Hermes?

It is a strong option for long histories. On DolphinBench, a benchmark run by Mem0's team, Hindsight scored 69.50% with Hermes and GPT-5.6-Luna against 65.67% for Hermes's built-in memory, at a higher cost and speed cost. Hindsight's own BEAM numbers are also vendor-run. Its Hermes plugin returns more context per turn than the built-in files, and each write calls an LLM.

