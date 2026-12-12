# Migrate Zep to Hindsight: Export, Load, What Changes

> Move Zep episodes to Hindsight (Dec 2026): export with Zep's list episodes API, load with batch retain, the side-by-side API table, what does not carry over, and the LLM cost.

Source: https://aiagentmemory.org/articles/migrate-zep-to-hindsight/ · Updated 2026-12-12 · aiagentmemory.org


**There is no official tool to migrate Zep to Hindsight (checked 12 December 2026).** Hindsight's full documentation (read 8 December 2026) does not mention Zep, and Zep's documentation index does not mention Hindsight. You list the episodes of each Zep graph with Zep's API, then load them into Hindsight with batch retain. By default, Hindsight re-reads each episode with an LLM and stores the facts it extracts. Its `chunks` mode stores the text as-is with no LLM call (see the FAQ). Either way it does not copy Zep's graph, its entities or its fact validity dates. This page gives the steps, the side-by-side API table, and what does not carry over.

## How to switch from Zep to Hindsight in six steps

1. **Find each user's graph UUID.** In Zep v4 the graph has its own UUID, not the user's uuid (Step 1).
2. **List the episodes** of that graph with Zep's list episodes call. The script pages through with `next_cursor`.
3. **Sort by `reference_time`.** Zep's guide submits each graph in time order, and the script does not sort.
4. **Choose the bank mode.** The default `concise` mode has an LLM extract facts from each episode. Use `chunks` on the bank if you need the wording as it was, with no LLM call and no extracted facts.
5. **Load one graph** with `retain_batch`, in parts of 50. Set `document_id` to the episode uuid and `timestamp` to `reference_time` (Step 3).
6. **Check recall, then switch.** Run `recall` on episodes you know are stored, and move one user at a time once the results match what you expect.

## What is Hindsight?

**Hindsight is an open-source agent memory server from Vectorize, released under the MIT license.** Its operations are retain (store), recall (search) and reflect (reason over memories). Memories sit in banks. For Zep's user graphs, a bank per user keeps the same separation. The Hindsight facts here come from its retain docs, read 3, 6 and 10 December 2026, and the `hindsight-client` package on PyPI (1.3.2 is the current release, read 10 December 2026).

## Zep and Hindsight, side by side

Each row comes from the vendor's own docs, read 7 December 2026.

| Step | Zep (its docs) | Hindsight (its docs) |
|---|---|---|
| List what you have | `POST /api/v4/graphs/{graph_uuid}/episodes/list`. Query `page_size` (default 50; the reference states no maximum, read 12 December 2026) and `cursor` (Zep's episode reference, read 12 December 2026). The response has `items` and `next_cursor`. Filters can match mentioned node ids (up to 256). | No list call for another product's data. `transfer/export` moves a bank between two Hindsight servers. |
| Chat threads | Episodes added to a thread carry `thread_uuid` (Zep's episode reference, read 6 Dec 2026). | Not applicable. Put the speaker's name in the text. |
| Expired items | The list can return `expired_at` and `wait_status` on an episode. Zep's episode reference shows both as sample fields and does not say when they are set. | Not described in the retain docs we read. |
| Bulk load | `zep-ingest` is "the recommended path for backfills and other bulk imports" (its docs, read 8 Dec 2026). Zep's Mem0-migration guide points to the Batch API, directly or through `zep-ingest`. The Batch API takes up to 50,000 items per batch and up to 350 per `batch.add_items` call (Zep's batch docs, read 11 Dec 2026). | `retain_batch`, which Hindsight's docs call "the recommended approach". No maximum item count is documented. |
| Graph address | The graph UUID, which is not the user's uuid (v3-to-v4 guide, read 8 Dec 2026). | A `bank_id` you name. Our loader uses one bank per graph. |
| Order | Items in a batch are processed in the order added. Zep's guide says to submit each graph in chronological order. | Not stated in the docs we read. Each item's `timestamp` sets the date its facts carry. |
| Same item twice | `zep-ingest` says rerunning the same export creates new episodes, and it has no content-hash deduplication or resume checkpoint (its limitations, read 12 Dec 2026). A failed item shows status `failed`, and a batch can end `partial` (batch docs, read 12 Dec 2026). | The same `document_id` is an upsert: the old document and its memories are deleted, then the new content is processed. A re-run does not duplicate. |
| Timestamps | `zep-ingest` rejects a `created_at` with no timezone offset before any call. If an item has no original time, Zep uses the ingestion time (its Mem0-migration guide, read 11 Dec 2026). | ISO 8601. If `timestamp` is omitted, the import time is used. The value `"unset"` stores text with no time. |

## Step 1: Export the episodes from Zep

In Zep v4, each user has a graph, and the graph has its own UUID. It is not the user's uuid. Zep's v3-to-v4 guide (read 8 December 2026) keeps the user's `uuid` and `graph_uuid` as two separate values, and v4 addresses a graph by its graph UUID. Read the `graph_uuid` from the user record and pass that to the list call. If your app still uses the v3 SDK, v3 `user_id` and `graph_id` values are not v4 addresses, so store the v4 UUIDs first (the same guide, "Migration steps", Step 2). The list episodes endpoint is `POST https://api.getzep.com/api/v4/graphs/{graph_uuid}/episodes/list`. It returns `items`, each with `content`, `created_at`, `reference_time`, `metadata`, and for chat messages `role` and `role_name`. It pages with `next_cursor`, and the request takes `page_size` as a query parameter. Source: Zep's v4 API reference, https://help.getzep.com/v4/sdk-reference/graph/episode/list (read 6 and 8 December 2026; re-read 11 December 2026): the path, `page_size` (default 50, no maximum stated) and `cursor` as query parameters, and `items` and `next_cursor` in the response all match, and the list also takes `order_by` (`created_at` or `uuid`) and `order` (`asc` or `desc`). The same reference lets you filter with `filters.mentioned_node_uuids` (up to 256 node ids), so one request can return a known set of episodes. The script sends an empty filter, which lists the whole graph.

```python
import requests

ZEP_KEY = "YOUR_ZEP_API_KEY"
ZEP_URL = "https://api.getzep.com/api/v4/graphs/{graph}/episodes/list"

def export_graph(graph_uuid):
    cursor = None
    while True:
        params = {"page_size": 50}
        if cursor:
            params["cursor"] = cursor
        resp = requests.post(
            ZEP_URL.format(graph=graph_uuid),
            headers={"Authorization": f"Api-Key {ZEP_KEY}", "Content-Type": "application/json"},
            params=params,
            json={"filters": {}},
            timeout=60,
        )
        resp.raise_for_status()
        body = resp.json()
        for episode in body.get("items", []):
            yield episode
        cursor = body.get("next_cursor")
        if not cursor:
            break
```

The script reads one graph at a time. Keep the list of user uuids you want to move in your own app and pass each one in. The script calls the REST endpoint directly. Zep's SDK list methods return only the first page in Python `.items` and TypeScript `.data`; to use the SDK, iterate the pager, as Zep's episode reference says (read 8 December 2026).

If your chats went into Zep threads, check that the graph export has them. Episodes added to a thread carry a `thread_uuid` field (Zep's v4 reference, read 6 December 2026). We did not test whether the graph list returns every thread message, so count them on one user first. To read the raw messages with their `role` and `name`, use Zep's List thread messages endpoint, `GET https://api.getzep.com/api/v4/threads/{thread_uuid}/messages`, which pages the same way.

Some episodes can carry an `expired_at` time and a `wait_status` field. Zep's episode reference shows both as sample fields, read 7 December 2026, but it does not say when Zep sets them, so this page states no rule. The list call returns these episodes with `expired_at` set, and the script above loads them too. Before a full run, check on one graph what `expired_at` means for your data, then filter on it if you want only the episodes Zep still holds.

## Step 2: Map the fields

| Zep field | Hindsight field | Note |
|---|---|---|
| `content` | `content` | Only required field in Hindsight. For chat messages, put the speaker in the text, for example `role_name: content`. |
| `reference_time` | `timestamp` | ISO 8601. Use the time the memory happened, not the import time. |
| `uuid` | `document_id` | Re-sending the same id replaces that document, so re-runs do not duplicate. |
| graph (user) | bank (`bank_id`) | One bank per user. |
| `metadata` | `metadata` | Hindsight stores metadata values as strings, so convert them. A `null` is dropped by Hindsight, so the code sends an empty string instead. |
| `role`, `role_name` | `context` or text | Zep keeps the sender as fields. Hindsight takes free text, so put the speaker in the content or in `context`. |

## Step 3: Load into Hindsight with batch retain

Hindsight's docs call batch ingestion "the recommended approach". Use `retain_batch`, which in `hindsight-client` accepts `bank_id`, `items`, `document_id`, `document_tags`, `retain_async` and `operation_id` (the 1.3.2 wheel on PyPI, read 10 December 2026, the current release). The 50-item chunk size is ours. Hindsight's docs set no maximum item count.

```python
from hindsight_client import Hindsight

hs = Hindsight(base_url="http://localhost:8888")  # your Hindsight server

def load_user(graph_uuid):
    batch = []
    for ep in export_graph(graph_uuid):
        speaker = f"{ep['role_name']}: " if ep.get("role_name") else ""
        batch.append({
            "content": speaker + ep["content"],
            "timestamp": ep["reference_time"],
            "document_id": ep["uuid"],
            "context": "zep import",
            "metadata": {k: "" if v is None else str(v) for k, v in (ep.get("metadata") or {}).items()},
        })
        if len(batch) == 50:
            hs.retain_batch(bank_id=graph_uuid, items=batch)
            batch = []
    if batch:
        hs.retain_batch(bank_id=graph_uuid, items=batch)
```

Sort the episodes by `reference_time` before the loop if your export is not already in time order. Zep's guide says to submit each graph in chronological order, and the code above does not sort. Zep's list call can sort on the server with `order_by` (`created_at` or `uuid`) and `order` (`asc` or `desc`), per its reference re-read 11 December 2026. Neither option sorts by `reference_time`, so keep the local sort, or pass `order_by=created_at&order=asc` and then check the order on a sample.

The loader gives each episode its own `document_id`, so a re-run replaces each one. Hindsight's retain docs (read 8 December 2026) say a full conversation should be retained as one item, and that items sharing a `document_id` go into one document in request order. If one thread's messages must arrive in parts, a second call with the same `document_id` needs `update_mode: "append"`. The default, `replace`, is an upsert: Hindsight deletes the document and its memories, then inserts the new content, so the first part is lost. With `append`, the new text is added to the stored document, and Hindsight processes only the new part (retain docs, read 10 December 2026). If you can, send the whole thread in one call, which is the simpler route.

The `retain_batch` signature and the item keys above match the `hindsight-client` 1.3.2 wheel on PyPI (read 10 December 2026). The Zep list call matches Zep's episode reference (read 12 December 2026 for the path, page_size default and response fields): a POST, with `page_size` (default 50) and `next_cursor`. We did not run this against a live Zep project or Hindsight server. Check the field names against one real Zep response first, then test one user before a full run.

For a big history, `retain_async=True` returns an `operation_id` at once and the work runs in the background, per Hindsight's docs.

### How the two systems load bulk history

Zep's guide for moving data from Mem0 says to use its Batch API for imports, not the real-time add call. Zep also says to poll the batch with `batch.get`, then check each item with `batch.list_items`, and not to rely on the `ingest.batch.completed` webhook alone, because Zep does not send it when a batch fails. Its guide (help.getzep.com/v4/mem0-to-zep, re-read 11 December 2026) also says to submit each graph's items in chronological order. The limits below are from each vendor's docs, re-read 10 December 2026: the 350 and 50,000 limits, the processing order and the timezone rule all match. Zep's batch-ingestion page was read again on 12 December 2026 (help.getzep.com/v4/adding-batch-data): 350 items per `batch.add_items` call, up to 50,000 per batch, items processed in the order added, and zep-ingest still "the recommended path for historical imports". No change.

Sources, re-read 10 December 2026: [Zep, migrate from Mem0](https://help.getzep.com/v4/mem0-to-zep) (the batch, order and polling steps), [Zep, batch ingestion](https://help.getzep.com/v4/adding-batch-data) (the 350 and 50,000 limits, processing order, and "ontology is not retroactive"), and [Zep, zep-ingest](https://help.getzep.com/v4/zep-ingest) (called "the recommended path for backfills"; the timezone rule). The episode list reference (`page_size` default 50, no maximum stated; `next_cursor`) was re-read on 12 December 2026. The batch docs say nothing about expired episodes being re-added, so this page states no such rule.

| | Zep (v4 Batch API) | Hindsight (`retain_batch`) |
|---|---|---|
| Items per call | Up to 350 per `batch.add_items` call | No maximum item count documented. Our loader sends 50 per call. |
| Items per batch | Up to 50,000 | Not documented. Large requests are split on the server when they pass `HINDSIGHT_API_RETAIN_BATCH_TOKENS`. |
| Timestamps | `zep-ingest` rejects a `created_at` with no timezone offset | `timestamp` in ISO 8601. If omitted, the import time is used. |
| Re-run safety | Not covered in the batch docs we read | Same `document_id` replaces the document |
| What the server does | Zep extracts entities and temporal facts | Retain chunks the text and, in the default modes, an LLM extracts facts. In those modes the content "is never stored verbatim" (retain docs, read 8 Dec 2026). `chunks` mode stores the chunks as-is with no LLM call. |

## What does not carry over

- **Zep's ontology.** Zep says ontology is not retroactive: set it on the graph before you submit episodes (its batch docs, read 10 December 2026). Hindsight has no ontology setting. Its `custom` retain mode takes your own extraction rules instead (its retain modes page, read 8 December 2026).
- **Zep's graph.** Zep builds entities and temporal facts from your episodes. In its default modes Hindsight builds its own facts, entities, observations and mental models from the same text, so the graph will not match. In `chunks` mode it keeps the text instead, with no extracted entities or metadata.
- **Fact validity dates.** Zep tracks when a fact became true or stopped being true. Hindsight stores times from the text and the `timestamp` you send. Check any fact that changed over time with `recall`.
- **Zep's search scores.** Hindsight ranks results with its own recall (four strategies in parallel, then a rerank). Scores do not match.
- **Expired episodes.** Some episodes carry `expired_at`. Decide whether to load them, as Step 1 says.
- **Content policy state.** Zep episodes carry a `content_policy` object (Zep's episode reference, read 7 December 2026). We found no matching setting in Hindsight's docs, so reapply your own policy before you load.

## What it costs

By default, retain calls an LLM for each item, so the import costs model calls. Consolidation adds more: it runs in the background after each retain, and it calls the LLM too. `HINDSIGHT_API_ENABLE_AUTO_CONSOLIDATION=false` turns it off (or per bank), and then you call the consolidate endpoint yourself. In `chunks` mode the retain step makes no LLM call, but consolidation still runs unless you turn it off. Zep prices batch items the same as real-time adds (its batch docs, read 7 December 2026), so both sides bill per item. On Hindsight Cloud, retain is priced at $10.00 per 1M tokens, and new accounts start with $5 of free credit (hindsight.ai/pricing, read 8 December 2026). Self-hosted Hindsight is free under MIT, and you pay your LLM provider. Add up the total episode text before you start.

For a large history, Hindsight's retain docs (read 8 December 2026) describe the same cut as the Mem0 route: `HINDSIGHT_API_RETAIN_BATCH_ENABLED=true` with `retain_async=True` and a model from OpenAI, Groq or Gemini cuts fact-extraction cost by 50%, with up to 24 hours of processing. Zep's batch API bills per item too, so compare both bills on one test graph before you pick a route.

If you want a tool that does the Zep load for you, Cognee's docs describe one. Its `ZepSource` takes an export of a Zep graph and a `mode` setting, like its Mem0 importer (Cognee's migration docs, [docs.cognee.ai/examples/migrate-memory-systems](https://docs.cognee.ai/examples/migrate-memory-systems), read 8 December 2026). The memories then sit in Cognee, not Hindsight.

## Where Hindsight wins, and where Zep does

Hindsight's sourced points come first. The server is open source under MIT, with its graph, temporal recall, consolidation and mental models included. Its published lead on long histories is over Mem0, not Zep (below). Zep's own strengths come next. Zep's README (the Graphiti repository, "Zep vs Graphiti" table, read 8 December 2026) names them. Zep ships built-in users, threads and ingestion for messages and business data, a dashboard with graph view and debug logs, a CLI, SDKs for Python, TypeScript and Go, and SLAs. It runs fully managed or in your cloud (BYOC). Zep's README also claims sub-200ms retrieval at scale; that is Zep's claim, and we did not measure it. Its open-source framework, Graphiti, keeps a validity window on each fact, which is the kind of data this migration does not copy.

- **Open source.** Hindsight's server includes its graph, temporal recall, consolidation and mental models, under MIT.
- **Long histories.** Hindsight's clearest published lead is on BEAM, against Mem0: 73.9 at 1M tokens and 64.1 at 10M, against Mem0's 64.1 and 48.6. Both pairs are on Mem0's comparison page, which Mem0 published (read 7 December 2026). Hindsight's own site shows the same 73.9 and 64.1; those are Vectorize's runs. past.dev's BEAM leaderboard (read 10 December 2026) lists its own system at 90.65 on BEAM 1M and 85.03 on BEAM 10M, both above Hindsight's, so the BEAM lead is over Mem0 only. Hindsight reports 73.9 on BEAM 1M; other vendors self-report higher scores under their own settings. We found no Zep BEAM score on the pages we read, so no BEAM comparison with Zep is made here.
- **LongMemEval S, not like-for-like.** Zep's own paper (arXiv 2501.13956, Table 2, read 10 December 2026) gives the Zep rows below, from Zep's own setup. Its four rows match the page table below. Hindsight's paper lists the Zep GPT-4o and full-context scores in its Table 3, copied from Supermemory's report, which used a GPT-4o judge. Hindsight's own rows, judged by GPT-OSS-120B, are 83.6 with an open 20B model, 89.0 with an open 120B model and 91.4 with Gemini-3 (arXiv 2512.12818, Table 3). The judges differ, so read the gap with that in mind. Hindsight's paper is its own report, not an independent test.

| Zep's paper, Table 2 (LongMemEval S) | Score | Avg. context tokens | Latency (IQR) |
|---|---|---|---|
| Zep, gpt-4o | 71.2% | 1.6k | 2.58 s (0.684 s) |
| Full context, gpt-4o | 60.2% | 115k | 28.9 s (6.01 s) |
| Zep, gpt-4o-mini | 63.8% | 1.6k | 3.20 s (1.31 s) |
| Full context, gpt-4o-mini | 55.4% | 115k | 31.3 s (8.76 s) |

These are Zep's numbers from Zep's run. We did not run either setup. Re-read on 12 December 2026 from the arXiv HTML of 2501.13956: all four rows, including the latencies, match Table 2. The paper's column is "Score", not "accuracy".

The limits: Hindsight returns more context per retrieval by default, so check your token budget and set `max_tokens` lower if your prompt is small. Mem0's comparison page (read 10 December 2026) measures Hindsight at 23.9K tokens per retrieval on LongMemEval, against the 1.6k in Zep's table; that is Mem0's measurement, not ours. Every write calls an LLM, so the import and each new memory cost model calls. Zep's own fact validity dates do not move over.

For the full comparison, read [Zep vs Hindsight](/articles/zep-vs-hindsight/) and [Hindsight AI memory](/articles/ai-memory-hindsight/).


## FAQ

### Is there an official tool to migrate from Zep to Hindsight?

No. Neither Zep nor Hindsight has an official import tool or migration guide to the other, as of 8 December 2026. You list the episodes from each Zep graph with Zep's list episodes API, then load them into Hindsight with batch retain. Cognee's docs describe a ZepSource import if you want a tool to do the load (read 7 December 2026), but the data then lives in Cognee.

### Does Hindsight keep Zep's temporal facts and their validity dates?

Not as Zep stores them. Hindsight's retain step extracts its own facts, times and entities from the text you send. Zep's fact validity intervals are not copied, so check the imported facts with recall before you switch.

### Can I re-run a Zep to Hindsight import without duplicates?

Yes, if you pass the Zep episode uuid as document_id. Sending the same document_id again replaces that document, so a second run does not add copies.

### In what order should I import Zep episodes?

In time order. Zep's own guide for moving data from Mem0 says to submit the items of each graph in chronological order. Zep's batch docs, read 11 December 2026, say items in a batch are processed in the order they were added. The export code on this page does not sort, so sort by reference_time first.

### What if a Zep thread's messages come in more than one batch?

Give the parts the same document_id and send the later parts with update_mode set to append. The default, replace, deletes the document and its memories and inserts the new content, so the earlier part would be lost. With append, Hindsight adds the new text to the stored document and processes only the new part (Hindsight's retain docs, read 10 December 2026). Or send the whole thread in one call.

### Does a Zep import need timezone offsets on the timestamps?

Yes, if you use zep-ingest. Its docs say a created_at with no timezone offset is rejected before any API call, so use a value such as 2025-03-01T10:00:00Z. Hindsight takes ISO 8601 timestamps; the value unset is for text with no date.

### What date does a Zep episode get if it has no created_at?

Set the real date on every item. Zep's guide for moving data from Mem0 (read 11 December 2026) says that if an item has no original time, Zep uses the ingestion time. Hindsight does the same when timestamp is missing (its retain docs, read 10 December 2026). So an undated episode gets the day you loaded it on both sides, and its real date is lost unless you send one.

### Is Hindsight better than Zep for the memories I move?

On LongMemEval S, the numbers are not like-for-like. Zep's own paper (arXiv 2501.13956, Table 2, read 10 December 2026) reports 71.2% for Zep with GPT-4o against 60.2% for full context with GPT-4o. Hindsight's paper lists both in its Table 3, copied from Supermemory's report (GPT-4o judge), and reports its own 83.6 with an open 20B model and 91.4 with Gemini-3, judged by GPT-OSS-120B. Hindsight's strongest claim is long histories, where it leads Mem0 on BEAM. Test both on your own episodes before you switch.

### Can I keep the Zep episode wording as it is in Hindsight?

Yes, with chunks mode. Set retain_extraction_mode to chunks on the bank, or HINDSIGHT_API_RETAIN_EXTRACTION_MODE=chunks on the server. Hindsight then stores the chunks as-is, with no LLM call and no extracted metadata. For the text plus entities and dates, use verbatim, which keeps the chunk text and still calls the LLM for the metadata. Hindsight's retain docs (read 8 December 2026) list five modes: concise (the default), verbose, custom, verbatim and chunks. Test recall on one graph in each mode before you pick one.

### Can a big Zep import run in the background?

Yes. Pass retain_async=True to retain_batch and Hindsight returns an operation_id at once, while the work runs in the background. Set your own operation_id so a retry after a failure does not start the same job twice. Hindsight splits large requests into parts on its side. Its docs do not state a maximum item count, so keep the chunk size you test with.

