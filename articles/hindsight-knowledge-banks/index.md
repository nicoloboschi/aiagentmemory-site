# Hindsight Knowledge Banks: Documents Next to Agent Memory

> Hindsight knowledge banks store PDFs, files and media as written, with no LLM at ingest. Vectorize-run search and support-agent results, costs, and the limit.

Source: https://aiagentmemory.org/articles/hindsight-knowledge-banks/ · Updated 2026-12-01 · aiagentmemory.org


**A Hindsight knowledge bank** stores documents as written and searches them by meaning and by keyword, with no LLM reading them on the way in. Link it to a memory bank and one reflect call reads both, with the documents as the reference when the two disagree. Knowledge banks shipped in Hindsight v1.3.0 on 24 November 2026. In Vectorize's own benchmarks they rank first on two document tests and second on a third. They are not a replacement for memory.

## What is a knowledge bank?

A knowledge bank is the document side of Hindsight. A memory bank learns from conversations: it pulls out facts, people and dates, then folds them into observations. A knowledge bank keeps the source material as it is. It takes PDFs (one passage per page, with the page image and its text), Office files, spreadsheets, images, and short audio and video clips. Search combines meaning and rare-keyword matching, with an optional reranker and a token budget for the answer.

## Memory bank vs knowledge bank

| | Memory bank | Knowledge bank |
|---|---|---|
| What it holds | Facts pulled from conversations, people, dates, observations | Passages from files, kept as written |
| LLM at ingest | Yes: retain and consolidation call an LLM | No: only an embedding model |
| Learns over time | Yes, updates observations when new facts arrive | No |
| Good for | Who a user is, what they decided, what changed | Manuals, contracts, reference files, media |
| Open-source storage | Postgres | Postgres (same database) |

Both kinds can be linked. Linking lets a single reflect call read the memory and the documents together.

## Search results (Vectorize-run)

All numbers below come from Vectorize's own Agent Memory Benchmark harness, November 2026. Other systems' scores are the ones they published.

- **LegalBench-RAG mini** (776 questions over 714 contracts, NDAs, M&A agreements and privacy policies): **87.2**, ranked first.
- **ATM-Bench** (one person's 3,759 photos, 533 videos and 6,742 emails, with 1,013 questions): a knowledge bank finds **93.1%** of the evidence in its top 10 results. Vectorize says that is above every entry on the ATM-Bench leaderboard, but it has not submitted there yet, so no official rank exists.
- **ViDoRe V3** (enterprise PDFs): **second**, 1.5 points behind Mixedbread, which uses its reranker.

## Support-agent result (Vectorize-run)

Vectorize built a support agent on Nextcloud manuals and 260 chats. Gemma 4 26B wrote the answers and judged them. Each setup ran once.

| Setup | Correct answers |
|---|---|
| Memory bank with linked knowledge bank | 85% |
| Everything in the memory bank | 75% |
| Everything in documents | 71% |

On questions that needed a memory and a document together, the linked setup scored 83% against 61% for memory alone.

**Cost to fill.** The memory-only setup cost $0.95 in LLM calls. With the manuals in a knowledge bank and only the chats in memory, it cost $0.34, and it scored higher. The saving comes from the manuals never going through an LLM.

**Search price.** On Hindsight Cloud, a search costs $4.50 per 1,000 with reranking included. Mixedbread lists $7.50 per 1,000 with its reranker. On your own server you pay only for the models you call.

## Where knowledge banks fit

- **Support and internal help:** the manuals and policies go in a knowledge bank, and the customer history goes in a memory bank.
- **Contracts and compliance:** the agent finds the clause, and the memory keeps what the team already decided about it.
- **Personal archives:** photos, videos and emails searched by meaning, as in the ATM-Bench result above.

## Limits

- **A knowledge bank does not learn about people.** It does not connect chats or build a profile. Use a memory bank for that.
- **Vectorize's results are its own.** The benchmarks use its harness and its judges. Check them on your own documents before you rely on the ranking.
- **One run per setup** on the support benchmark. The gap of 10 points is large, but it is one run.
- **Open source stores knowledge banks in Postgres.** Enterprise can put them on Memlake, Hindsight's object-storage engine, see [Hindsight Memlake](/articles/hindsight-memlake/).
- **It is still a memory system first.** If you only need document search with no memory, a plain RAG stack is simpler. See [RAG vs agent memory](/articles/rag-vs-agent-memory/).

## FAQ

Answers to the common questions are in the FAQ above. Source: [Hindsight knowledge banks](https://hindsight.vectorize.io/blog/2026/11/24/knowledge-banks), Vectorize blog, 24 November 2026. Code and project: [github.com/vectorize-io/hindsight](https://github.com/vectorize-io/hindsight). For the wider picture, see [AI memory with Hindsight](/articles/ai-memory-hindsight/).


## FAQ

### What is a Hindsight knowledge bank?

A knowledge bank is a Hindsight store for documents such as PDFs, Office files, spreadsheets, images, audio and video. Hindsight keeps them as written and searches them by meaning and by keyword. Unlike a memory bank, no LLM reads them when they are added, so filling one costs only the embedding model. It shipped in Hindsight v1.3.0 on 24 November 2026 and is on by default.

### Should I put my documents in a knowledge bank or in agent memory?

Put facts about people, chats and decisions in a memory bank, and put manuals, contracts and reference files in a knowledge bank. Vectorize's support-agent benchmark scored 85% with both linked, 75% with everything in memory and 71% with everything in documents. The benchmark is Vectorize's own, run once per setup.

### Can a knowledge bank learn about a person over time?

No. A knowledge bank holds passages and does not learn about people or connect chats. That job belongs to the memory bank, so link the two when your agent needs both.

