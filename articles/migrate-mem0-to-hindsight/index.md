# Migrate Mem0 to Hindsight: Export, Load, What Changes

> Move Mem0 memories to Hindsight (Dec 2026): export with get_all, load with batch retain, the side-by-side API table, what does not carry over, and the LLM cost of the import.

Source: https://aiagentmemory.org/articles/migrate-mem0-to-hindsight/ · Updated 2026-12-12 · aiagentmemory.org


**As of 12 December 2026, there is no official migration tool from Mem0 to Hindsight.** Hindsight's full documentation (read 8 December 2026) does not mention Mem0, and Mem0's documentation index does not mention Hindsight. You export your memories from Mem0 with its `get_all` call, then load them into Hindsight with batch retain. By default each old memory is read again by an LLM, so the import costs model calls, and the facts Hindsight stores are extracted from your old text, not copied as-is. If you need the exact wording, set the bank to `chunks` mode first: it stores the text as-is with no LLM call (see the FAQ below). This page shows the steps, the field mapping, and what does not carry over.

## How to switch from Mem0 to Hindsight in six steps

1. **Export each user's memories** with Mem0's `get_all`, with `show_expired=True` and `latest_only=True` so expired and corrected memories are handled (code in Step 1).
2. **Compare counts.** For a few users, check the number you exported against what your own store holds.
3. **Choose the bank mode.** The default `concise` mode stores facts an LLM extracts from your text. Set `retain_extraction_mode` to `chunks` on the bank if you need the exact wording, which skips the LLM call and keeps no extracted facts.
4. **Load one test user** with `retain_batch`. Set `document_id` to the Mem0 memory id and `timestamp` to `created_at` (Step 3).
5. **Check recall.** Run `recall` on facts you know are stored, and confirm they come back before you go further.
6. **Switch one user at a time.** Point that user's reads and writes at Hindsight and keep Mem0 running until the rest of the import is checked.

## What is Hindsight?

**Hindsight is an open-source agent memory server from Vectorize, released under the MIT license.** It has three operations: retain (store), recall (search) and reflect (reason over memories). Each bank holds its own memories, so you can keep one bank per user, as Mem0's `user_id` scopes memories per user. Facts and API details here come from Hindsight's retain docs, read 3, 6 and 10 December 2026, and the `hindsight-client` package on PyPI (1.3.2 is the current release, read 10 December 2026).

## Mem0 and Hindsight, side by side

Each row comes from the vendor's own docs, read 7 December 2026.

| Step | Mem0 (its docs) | Hindsight (its docs) |
|---|---|---|
| Read raw memories out | `get_all`, paginated with `page` (from 1) and `page_size` (1 to 200, default 100). Returns `count`, `next`, `previous` and `results`. | No export to other products. `transfer/export` moves a whole bank between two Hindsight servers. |
| Expired memories | Hidden by default. `show_expired=True` includes them. | No expiry field on a retain item. Keep the date in `metadata`. |
| Corrected (superseded) memories | Returned by default on `get`, labelled as history. `latest_only: true` returns only the current ones (Mem0 reference, read 12 December 2026; this option appears in the reference's prose, not in its OpenAPI spec). The reference's response schema lists a `replaced_by` field (the ID of the memory that replaced it, or null), though its example response does not show it. Compare the counts with and without `latest_only` on one user to see what it drops. | Hindsight would receive the old text as well as the new. Load only the current ones. |
| Structured export | Memory Export builds data from a Pydantic schema. That is a generated view, not a copy of each memory. | Not offered. |
| Write memories in | Not covered on this page. | `retain_batch(bank_id, items=[...])`, which Hindsight's docs call "the recommended approach". |
| Store text as written | `add(messages, infer=False)` stores each message verbatim, with no LLM step (Direct Import doc, read 8 Dec 2026). | Default mode never stores the text as-is: "The content itself is never stored verbatim" (API reference, read 8 Dec 2026). A bank setting, `retain_extraction_mode`, changes that: `verbatim` keeps the chunk text plus LLM-extracted entities and dates; `chunks` stores chunks as-is with no LLM call and no extracted metadata (retain modes page, read 8 Dec 2026). |
| Same item twice | Direct Import (`infer=False`) drops exact repeats in the same scope, by hash of the text. It does not catch two phrasings of one fact (Mem0 Direct Import doc, read 8 Dec 2026). | The same `document_id` is an upsert by default (`update_mode: "replace"`): the old document and its memories are deleted, then the new content is processed (retain docs, read 8 Dec 2026). `update_mode: "append"` adds the new text to the stored document instead (retain docs, read 10 Dec 2026). A re-run does not duplicate. |
| Open-source `mem0ai` library | `get_all` takes `filters`, `top_k` (default 20) and `show_expired`. It has no `page` argument. | Not applicable. |

## Step 1: Export your memories from Mem0

Mem0's Platform client returns memories with `get_all`. The page is paginated, so loop until there is no `next`. Run the loop once for each `user_id` you have.

```python
from mem0 import MemoryClient

mem0 = MemoryClient(api_key="YOUR_MEM0_API_KEY")

def export_user(user_id):
    page = 1
    while True:
        resp = mem0.get_all(filters={"user_id": user_id}, show_expired=True, latest_only=True, page=page, page_size=50)
        for memory in resp["results"]:
            yield memory
        if not resp.get("next"):
            break
        page += 1
```

Mem0's get-memories reference, read 11 December 2026, is a `POST` to `https://api.mem0.ai/v3/memories/` with `page` and `page_size` as query parameters. `page_size` takes 1 to 200 and defaults to 100. The reference's example response shows each memory with `id`, `memory`, `metadata`, `categories`, `created_at` and `updated_at`, inside an envelope with `count`, `next`, `previous` and `results`. Its example has no `expiration_date` and no `replaced_by` field, though its response schema lists both, so check both on your own export. Two rules from that reference matter here. Entity ids such as `user_id` must sit inside `filters`, which the code does. Expired memories are hidden unless you pass `show_expired=True`, which the code does, so the export keeps them. `page_size` can go up to 200; the 50 above is our choice. The response sample shows an empty `metadata` object, so print a record that has metadata to check its shape before you rely on it.

We read the SDK source too (`mem0/client/main.py` in the `mem0ai` repository on GitHub, 10 December 2026). The client checks only `filters`, `page` and `page_size`, and it sends any other argument, such as `show_expired` and `latest_only`, in the request body unchanged. The code above therefore works as written only if the server accepts those two names, which its reference says it does. Test one user first.

Do not use Mem0's Memory Export for this. Its docs (read 6 December 2026) describe a schema-shaped export: you define a Pydantic schema, and Mem0 builds structured data from the memories. That is a generated profile, not a copy of each memory, so `get_all` is the route for the raw list.

### If you run the open-source Mem0 library

The code above calls Mem0's hosted API. If you run the open-source `mem0ai` library with your own vector store, `get_all` works differently. In the `mem0ai` 2.2.1 wheel on PyPI (read 7 December 2026), `Memory.get_all` takes `filters`, `top_k` and `show_expired`, and it has no `page` argument. `top_k` defaults to 20, so pass a number at least as large as your memory count, or you export only 20 memories per user. Expired memories are hidden there too, so pass `show_expired=True`.

```python
from mem0 import Memory

memory = Memory.from_config(config)  # the same config your app uses
resp = memory.get_all(filters={"user_id": user_id}, top_k=10000, show_expired=True)
for item in resp["results"]:
    print(item["id"], item["memory"])  # check the other keys on one record
```

We did not run this snippet against a live library. Compare the count you export with what your vector store holds before you load anything.

## Step 2: Map the fields

| Mem0 field | Hindsight field | Note |
|---|---|---|
| `memory` (text) | `content` | Only required field in Hindsight. |
| `created_at` | `timestamp` | ISO 8601 in both. Set it, or the import time is used. |
| `id` | `document_id` | Re-sending the same id replaces that document, so re-runs do not duplicate. |
| `user_id` | bank (`bank_id`) | One bank per user keeps the same isolation Mem0 gives per user. |
| metadata | `metadata` | Hindsight stores metadata values as strings, so convert them. A `null` is dropped by Hindsight, so the code sends an empty string instead. |
| (none) | `context` | Optional short label, for example `"mem0 import"`. |

## Step 3: Load into Hindsight with batch retain

Hindsight's docs call batch ingestion "the recommended approach". The method is `retain_batch`, and `hindsight-client` accepts `bank_id`, `items`, `document_id`, `document_tags`, `retain_async` and `operation_id`. The 1.3.2 wheel, the current PyPI release (read 10 December 2026), has the same signature as 1.3.1 (read 7 December 2026). The 50-item chunk size below is our choice. The docs do not set a maximum item count.

```python
from hindsight_client import Hindsight

hs = Hindsight(base_url="http://localhost:8888")  # your Hindsight server

def load_user(user_id):
    batch = []
    for memory in export_user(user_id):
        batch.append({
            "content": memory["memory"],
            "timestamp": memory["created_at"],
            "document_id": memory["id"],
            "context": "mem0 import",
            "metadata": {k: "" if v is None else str(v) for k, v in (memory.get("metadata") or {}).items()},
        })
        if len(batch) == 50:
            hs.retain_batch(bank_id=user_id, items=batch)
            batch = []
    if batch:
        hs.retain_batch(bank_id=user_id, items=batch)

load_user("alice")
```

Check the result with `recall` on a few known facts before you switch your agent over. The import and the `Hindsight(base_url=...)` constructor match Hindsight's README, and `retain_batch(bank_id=..., items=[...])` with a `document_id` per item matches its retain docs (both read 6 December 2026). We did not run this script against a live Mem0 account or Hindsight server, so run it on one test user first.

## If you want a tool that imports for you

Hindsight has no import tool. Cognee's docs describe one for Mem0. You hand a Mem0 export to `cognee.remember()` with `Mem0Source(...)`, and the mode you pick decides how Cognee treats the old data. For Mem0 the default is `re-derive`, which runs Cognee's own extraction. `preserve` stores each memory as a raw item with no LLM calls, and you run `cognify()` later to build the graph. `hybrid` keeps the source's graph and re-processes the raw content (Cognee's migration docs, [docs.cognee.ai/examples/migrate-from-mem0](https://docs.cognee.ai/examples/migrate-from-mem0), read 8 December 2026). That is a different product, so the memories would then live in Cognee, not in Hindsight. If you want them in Hindsight, the steps above are the route.

## What does not carry over

- **The stored text.** By default, retain extracts facts, dates and entities with an LLM. Your memory "Alex prefers vegetarian restaurants" may become a different fact, a linked entity, or part of an observation. Check a sample. Hindsight's API reference (read 8 December 2026) says the content "is never stored verbatim" in default mode. Chunks mode keeps the text but gives up the extracted facts, so pick the mode for the job. Mem0's Direct Import (`infer=False`) stores each message as written, so if you need the exact wording later, keep the original text in your own store too.
- **Mem0's search scores and ranking.** Hindsight ranks results with its own recall, which runs four strategies in parallel and reranks them. The scores do not match.
- **Mem0's filters.** Mem0 filters by `user_id`, `agent_id`, `run_id` and metadata. In this layout, the bank is the scope. Filter on metadata in recall, or rebuild the filter.
- **Expiry dates.** Mem0 returns `expiration_date` on each memory and hides expired ones unless you pass `show_expired=True` (the code above does). The retain item fields in Hindsight's docs have no expiry field, so keep the date in metadata or in your own code.
- **Corrected memories.** Mem0's `get` returns superseded (corrected) memories by default, labelled as history. If you load everything, Hindsight gets the old fact and the new one side by side, which is the stale-fact failure. Mem0's get-memories reference (read 10 December 2026) gives `latest_only: true` to return only the current memories, with superseded and merged ones left out. The export code above passes `latest_only=True`. The reference (re-read 12 December 2026) describes `latest_only: true` in its prose only: its OpenAPI spec has no such field, while `show_expired` is a body field. So check that your SDK version accepts `latest_only=True` before you run the export. We have not run it against a live account. The reference's response schema lists `replaced_by` (the ID of the memory that replaced this one, or null). Count one user's memories with and without `latest_only`; the drop should equal the number of memories with a `replaced_by` ID.
- **Graph links.** The `get_all` reference shows memory text, dates and expiry only, with no relations field. Mem0's graph relations are not in this export. Hindsight's retain extracts entities and relationships from the text it loads, so it builds its own links.
- **Compliance claims.** Mem0's comparison page says Mem0 is SOC 2 (Type 1), HIPAA and GDPR compliant. We found no compliance certification for Hindsight in its docs (12 December 2026). If you need one, ask Hindsight before you move data.

## What it costs

Retain calls an LLM for every item in default mode, so the import is paid work. Consolidation also calls the LLM: by default it runs in the background after each retain, and Hindsight's docs document no schedule or delay for it (observations and retain docs, checked 8 December 2026). To keep the import cheap, set `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false` on the server before the load, then call `POST /v1/default/banks/{bank_id}/consolidate` for each bank once it is done. Chunks mode makes no retain LLM call, according to the retain modes page, but we did not measure what a chunks import costs. On Hindsight Cloud, retain is priced at $10.00 per million tokens, and new accounts start with $5 of free credit (hindsight.ai/pricing, read 8 December 2026; vectorize.io/pricing now redirects there). Self-hosted Hindsight is free under MIT, and you pay your LLM provider for the calls. Estimate the cost from your total memory text before you start. The pricing page does not say how retain tokens are counted, so run one test user first and read the usage in the Hindsight dashboard.

For a large import, Hindsight's retain docs (read 8 December 2026, "Cut Costs 50% with Provider Batch APIs") describe a cheaper path. Set `HINDSIGHT_API_RETAIN_BATCH_ENABLED=true`, send the import with `retain_async=True`, and use OpenAI, Groq or Gemini for the model. The docs say the provider Batch API then cuts fact-extraction cost by 50%, in exchange for a processing window of up to 24 hours. The discount needs async requests and one of those three providers. Hindsight's docs state this; we did not measure the saving on a real import.

## Where Hindsight wins, and where Mem0 does

Both columns are on [Mem0's comparison page](https://mem0.ai/compare/mem0-vs-hindsight), which Mem0 published (read 7 December 2026). Hindsight's own site shows the same 73.9 and 64.1 for BEAM; those are Vectorize's runs. Treat all of these numbers as vendor-reported.

| | Hindsight | Mem0 (Platform) |
|---|---|---|
| LongMemEval | 94.6 | 94.4 |
| LoCoMo | 92 | 92.5 |
| BEAM 1M | **73.9** | 64.1 |
| BEAM 10M | **64.1** | 48.6 |
| Tokens per retrieval, LongMemEval | 23.9K | 6.7K |
| Tokens per retrieval, BEAM 1M | 43.6K | 6.7K |
| Tokens per retrieval, BEAM 10M | about 27K | under 7K |
| Compliance | no certification found in its docs | SOC 2 Type 1, HIPAA, GDPR |

Re-read 12 December 2026 (Mem0's comparison page): the LongMemEval, LoCoMo, BEAM and token figures match the table: LongMemEval 94.4 (Mem0) and 94.6 (Hindsight), LoCoMo 92.5 and 92, BEAM 1M 64.1 and 73.9, BEAM 10M 48.6 and 64.1, and the token cards 6.7K (Mem0) against 23.9K (Hindsight) on LongMemEval and 6.7K against 43.6K on BEAM 1M. On compliance, the page says Mem0 is SOC 2 (Type 1), HIPAA and GDPR compliant, and it has no Hindsight compliance row.

Mem0's page says its memory algorithm "leads across three major memory evaluations: LongMemEval, LoCoMo, and BEAM." Its own table does not show that. Mem0 is ahead only on LoCoMo (92.5 against 92). Hindsight is ahead on LongMemEval (94.6 against 94.4) and on both BEAM scales. Use the table, not the headline.

Hindsight's best lead is long histories. On BEAM 1M and 10M it scores higher than Mem0. That lead is over Mem0 only: past.dev's BEAM page (read 10 December 2026) lists its own system at 90.65 on BEAM 1M and 85.03 on BEAM 10M, both above Hindsight's 73.9 and 64.1, under its own settings. Mem0's page calls its LongMemEval gap "marginal", which is fair. Mem0 leads on LoCoMo and on tokens per retrieval, so a Mem0 switch is not a switch to a better system on every number. Mem0 also leads DolphinBench, the agent-memory benchmark its own team published (arXiv 2609.24971; the paper lists Mem0 as the affiliation, re-read 12 December 2026). With Hermes and GPT-5.6-Luna it scores 70.67% against Hindsight's 69.50%, and Hindsight is cheaper in total ($84.65 against $96.21) but slower at the median (55.31 s against 37.69 s). Hindsight's team disputes the 69.5 figure: its 7 December 2026 post says Mem0's setup let no recall reach the agent. Its own run gives 71.3%, with a different model (Claude Haiku 5.5, not GPT-5.6-Luna). Hindsight also ships its graph, temporal recall, consolidation and mental models in the open-source server under MIT. Mem0 keeps graph memory (entity linking) and Dream (memory consolidation) on its Custom plan, per [Mem0's pricing page](https://mem0.ai/pricing), read 10 December 2026; its Free plan has neither.

The limit: Hindsight returns more context per retrieval by default. Mem0's own measurement shows 43.6K tokens against 6.7K on BEAM 1M. Set `max_tokens` lower if your agent has a small context budget. For a side-by-side view, read [Mem0 vs Hindsight](/articles/mem0-vs-hindsight/). For the Hindsight side in full, read [Hindsight AI memory](/articles/ai-memory-hindsight/).


## FAQ

### Is there an official tool to migrate from Mem0 to Hindsight?

No. Neither Mem0 nor Hindsight has an official import tool or migration guide between them, as of 8 December 2026. You export your memories from Mem0 with its get_all call, then load them into Hindsight with batch retain. Cognee's docs describe a Mem0 import (Mem0Source, read 7 December 2026) if you want a tool that does the load for you.

### Does Mem0's Direct Import move memories out of Mem0?

No. Mem0's Direct Import (docs.mem0.ai, read 11 December 2026) writes messages into Mem0: you call add with infer=False, and Mem0 stores each message as a memory without its extraction step. The docs describe no export to another product. To move memories out, read them with get_all as in Step 1; to load them into Hindsight, use batch retain as in Step 3.

### Are my Mem0 memories copied into Hindsight as they are?

Not by default. Hindsight's retain step splits each item into chunks, has an LLM extract facts, and stores those facts. Your old memories are read again, so the import costs LLM calls and the stored facts can differ from the original text. A bank set to chunks extraction mode is the exception: it stores the text as-is with no LLM call, but keeps no extracted facts (retain modes page, read 8 December 2026).

### Can I keep my Mem0 memories word for word in Hindsight?

Yes, with a bank setting. Set retain_extraction_mode to chunks for the bank, or set HINDSIGHT_API_RETAIN_EXTRACTION_MODE=chunks on the server, and Hindsight stores each chunk as written with no LLM call. Chunks mode stores no extracted facts, entities or dates. The verbatim mode keeps the original chunk text too, but adds LLM-extracted entities and dates. The retain docs describe both modes; we have not run a Mem0 import in either, so test one user first.

### Does a Mem0 export include expired memories?

Not by default. Mem0's get-memories reference, read 11 December 2026, hides memories whose expiration_date has passed. Pass show_expired=True to include them, as the export code on this page does. Keep the expiration_date in metadata, because Hindsight has no expiry field.

### Can I re-run a Mem0 to Hindsight import without duplicates?

Yes, if you pass the Mem0 memory id as document_id. Sending the same document_id again replaces that document, so a second run does not add copies.

### Is Hindsight better than Mem0 for the memories I move?

Hindsight leads on long histories in the numbers Mem0 publishes: BEAM 1M 73.9 against 64.1, and BEAM 10M 64.1 against 48.6, both on Mem0's comparison page. Mem0 leads on LoCoMo (92.5 against 92), on tokens per retrieval (6.7K against 43.6K on BEAM 1M, Mem0's measurement), and it lists SOC 2 Type 1 and HIPAA, which Hindsight does not publish. Mem0's page says it leads all three benchmarks; its own table shows it does not. Mem0 also leads DolphinBench, a benchmark its own team published: 70.67% against Hindsight's 69.50% (arXiv 2609.24971, Table 2, read 12 December 2026). Test both on your own memories before you switch.

### Do I need to re-embed my Mem0 memories when I move them to Hindsight?

No vectors move. Mem0's get_all returns each memory as text with its metadata, dates and ids (its get-memories reference, read 11 December 2026), not the embedding vectors. Hindsight embeds each item with its own embedding model when it retains it. Its default is BAAI/bge-small-en-v1.5, which is English-only; for other languages its docs recommend BAAI/bge-m3, so set that before a non-English import (configuration docs, checked 10 December 2026).

### Do Mem0 search scores carry over to Hindsight?

No. Hindsight ranks results with its own recall, which runs four strategies in parallel and reranks them, so Mem0's scores do not match. After the import, run recall on a few facts you know are stored and check they come back.

### What date does a Mem0 memory get in Hindsight if I skip the timestamp?

The day you import it. Hindsight uses the import time when timestamp is left out, so map created_at to timestamp on every item, as the code above does. For text with no real date, Hindsight's retain docs (read 3 December 2026) say the value "unset" stores it with no time.

### Can I move a whole Hindsight bank to another server instead?

Yes, with Hindsight's own bank transfer, not retain. POST /v1/default/banks/{bank_id}/transfer/export writes the bank to a ZIP with its documents, facts, observations, mental models and bank config. Embeddings and database ids are not included. transfer/import re-embeds with the target bank's model and does no LLM extraction, so it costs no tokens. Use restore for a new bank id on another server, or merge when documents conflict. The archive is Hindsight's own format, not a standard other products read (OpenAPI spec, checked 8 November 2026).

### Can a big Mem0 import run in the background?

Yes. Pass retain_async=True to retain_batch and Hindsight returns an operation_id at once, while the work runs in the background. Set your own operation_id so a retry after a failure does not start the same job twice. Hindsight splits large requests into parts on its side. Its docs do not state a maximum item count, so keep the chunk size you test with.

