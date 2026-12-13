---
title: "I benchmarked hybrid search on my laptop. It wasn't always better."
date: 2026-12-13T23:30:00+05:30
draft: false
tags: ["RAG", "search", "Elasticsearch", "Qdrant", "benchmarks"]
summary: "Measured latency, quality and cost for keyword, vector, hybrid and reranked retrieval on two public datasets. Hybrid lost on finance, the database was the cheapest part of the pipeline, and adding a second engine reduced capacity."
---

The standard advice for retrieval in RAG goes like this: vector search alone isn't enough, so add keyword search (hybrid), then put a reranker on top. I had a long conversation with an AI assistant about it, and it gave me confident latency estimates for every design: hybrid adds 20–40 ms, a reranker adds 50–300 ms, a two-engine setup costs 30–60 ms.

I wanted real numbers. So I built a small lab on my laptop and measured latency, quality, ingestion cost, freshness and throughput for five retrieval designs on two public datasets. Some of the results matched the advice. Several didn't.

The code, raw results and reports are on GitHub: [NishitHada/retrieval-latency-lab](https://github.com/NishitHada/retrieval-latency-lab). It all reruns with Docker and uv.

## TL;DR

- **Hybrid search isn't a free win.** On scientific claims it helped a little. On financial Q&A it made results clearly worse than vector search alone, and tuning the weights only brought it back level.
- **Bigger embedding models didn't change that story much.** A 10x bigger model lifted vector search a lot; tuned hybrid caught up with one model family and edged ahead with another, by about 0.01. Untuned hybrid lost every time.
- **The database was the cheapest part.** Search took 4–9 ms. Embedding the query took 12–107 ms, reranking took 1.3 s, and embedding the documents was 95% of ingestion time.
- **Two engines gave less capacity than one** when I gave both the same CPU budget. My first test said the opposite, because I had accidentally given the two-engine setup twice the CPUs.

## The setup

Everything ran on one Apple M1 laptop (8 cores, 16 GB RAM), on AC power, in Docker:

- **Elasticsearch 9.5** (free basic license), 2 CPUs and 3 GB of memory
- **Qdrant 1.20**, 2 CPUs and 3 GB
- **Redpanda** (a Kafka-compatible queue) for the freshness test

Both engines used the same vector index settings: float32 HNSW, m=16, ef_construction=100, 200 candidates searched, 100 returned per branch, one shard.

The embedding model was `bge-small-en-v1.5` (33M parameters, 384 dimensions) on CPU, and the reranker was `ms-marco-MiniLM-L-6-v2`, a common off-the-shelf cross-encoder. Documents were split into chunks of 400 tokens with a 64-token overlap, each carrying its document's title.

Two datasets from the BEIR benchmark, both with human relevance labels:

| Dataset | What it is | Documents | Chunks | Test queries |
|---|---|---:|---:|---:|
| SciFact | Scientific claims against research abstracts | 5,183 | 6,367 | 300 |
| FiQA | Financial questions against forum answers | 57,638 | 63,725 | 648 |

Quality is **nDCG@10**: how good the top 10 results are, from 0 to 1, higher is better. Every query was run three times, with the designs interleaved in random order, on warm caches.

The five designs:

1. **Keyword:** Elasticsearch BM25.
2. **Vector:** Qdrant (2a) or Elasticsearch kNN (2b).
3. **Hybrid in Elasticsearch:** either one request that adds the two scores together (3a), or two parallel requests fused in my code with Reciprocal Rank Fusion, RRF (3b).
4. **Two engines:** Elasticsearch BM25 plus Qdrant vectors, fused with RRF in my code.
5. **Hybrid plus reranker:** design 3b, then the cross-encoder rescores the top 50.

Elasticsearch's built-in hybrid (the `rrf` and `linear` retrievers) returned **403: needs a paid license** on the free tier, so it isn't in the results. If you're on the free tier, your hybrid options are adding scores (3a) or fusing in your own code (3b).

## Result 1: hybrid helped on science and hurt on finance

Single client, median latency, with the query already embedded:

**Scientific claims (SciFact)**

| Design | p50 | p95 | nDCG@10 |
|---|---:|---:|---:|
| 1. Keyword (BM25) | 3.6 ms | 7.3 ms | 0.653 |
| 2a. Vector, Qdrant | 6.2 ms | 6.8 ms | 0.708 |
| 2b. Vector, Elasticsearch | 4.4 ms | 8.2 ms | 0.708 |
| 3a. Hybrid, score sum | 5.1 ms | 8.8 ms | 0.664 |
| 3b. Hybrid, RRF in my code | 4.5 ms | 7.8 ms | 0.716 |
| 4. Two engines, RRF | 6.6 ms | 8.0 ms | **0.719** |
| 5. Hybrid + reranker | 1,715 ms | 1,863 ms | 0.695 |

**Financial Q&A (FiQA)**

| Design | p50 | p95 | nDCG@10 |
|---|---:|---:|---:|
| 1. Keyword (BM25) | 4.3 ms | 8.8 ms | 0.248 |
| 2a. Vector, Qdrant | 4.9 ms | 7.7 ms | **0.393** |
| 2b. Vector, Elasticsearch | 4.9 ms | 10.1 ms | 0.388 |
| 3a. Hybrid, score sum | 7.7 ms | 14.5 ms | 0.263 |
| 3b. Hybrid, RRF in my code | 5.1 ms | 10.2 ms | 0.348 |
| 4. Two engines, RRF | 5.4 ms | 9.9 ms | 0.353 |
| 5. Hybrid + reranker | 1,314 ms | 1,464 ms | 0.371 |

The pattern is in the keyword row. On science, keyword search is decent (0.653), so mixing it in adds signal. On finance, keyword search is weak (0.248): questions and answers use different words for the same thing. RRF gives the keyword list and the vector list an equal vote, so on finance the weak list pushes good vector results down.

Adding the raw scores (3a) was the worst hybrid on both datasets. BM25 scores and vector similarities live on different scales, so the sum is dominated by whichever is bigger. Rank-based fusion avoids that.

Latency differences between designs were small: everything except the reranker came back in under 8 ms at the median. The search estimates I'd been given were 2–5x too high. The reranker estimate (50–300 ms) was 4–6x too low.

### Tuning the weights

Equal votes are just the default, so I tried giving the keyword list 0.1 to 1.5 times the vector list's vote:

- **Science:** the best hybrid reached 0.729 (keyword weight 0.3), against 0.708 for vector only.
- **Finance:** the best hybrid reached 0.396 (keyword weight 0.1), against 0.393 for vector only. It barely edged ahead, and only by giving keyword results almost no say.

### The reranker

The reranker flipped the same way. On science it scored 0.695, below plain hybrid. On finance it scored 0.371, above hybrid but still below vector only. And it cost 1.3–1.7 s per query on CPU, against about 5 ms for the search itself.

Reranking fewer candidates helps the cost a lot (first 100 finance queries):

| Candidates reranked | Rerank p50 | nDCG@10 |
|---:|---:|---:|
| 10 | 272 ms | 0.385 |
| 20 | 522 ms | 0.393 |
| 50 | 1,287 ms | 0.393 |
| 100 | 2,069 ms | 0.387 |

Past 20 candidates I paid more for nothing. A general-purpose reranker isn't tuned for financial forum answers; a domain-tuned one might behave differently.

## Result 2: "it's a laptop, with a small model"

That was my first suspicion too, so I tested both.

**Hardware.** A faster machine returns results faster; it doesn't change which results come back, as long as the model and index settings stay the same. To check that the approximate index wasn't hiding good results, I ran exact vector search over every chunk, with no index shortcuts. It scored 0.400 on finance, against 0.393 for the approximate search. The index wasn't the problem.

**Model size.** I re-embedded both datasets with bigger models from the same family (`bge-base`, 110M parameters, and `bge-large`, 335M), and then with a second family (`e5-base-v2` and `e5-large-v2`). Everything else stayed the same: chunks, index settings, BM25 index, and the two-engine pipeline (design 4) for every hybrid.

![Search quality for the small and large embedding model on both datasets](hybrid-not-always-better.png)

**Financial Q&A, nDCG@10**

| Model | Params | Vector only | Hybrid, equal weights | Hybrid, best weight |
|---|---:|---:|---:|---:|
| bge-small | 33M | 0.393 | 0.353 | 0.396 (0.1) |
| bge-base | 110M | 0.396 | 0.355 | 0.400 (0.1) |
| bge-large | 335M | **0.443** | 0.382 | 0.443 (0.1) |
| e5-base | 110M | 0.393 | 0.375 | 0.405 (0.1) |
| e5-large | 335M | 0.411 | 0.400 | 0.423 (0.2) |

**Scientific claims, nDCG@10**

| Model | Params | Vector only | Hybrid, equal weights | Hybrid, best weight |
|---|---:|---:|---:|---:|
| bge-small | 33M | 0.708 | 0.719 | 0.729 (0.3) |
| bge-base | 110M | 0.746 | 0.737 | 0.763 (0.1) |
| bge-large | 335M | 0.740 | 0.742 | 0.762 (0.2) |

Three things stand out:

1. **The biggest jump came from the model, not the architecture.** On finance, bge-large lifted vector search from 0.393 to 0.443. No fusion trick came close to that.
2. **Equal-weight hybrid lost to vector only on finance with every model.** That part of the result held across both families.
3. **Tuned hybrid depends on the model.** With bge it tied vector only at best. With e5 it edged ahead by about 0.01 at both sizes. So "hybrid doesn't help on finance" is too strong; "hybrid needs tuning, and the gain is small and model-dependent" is what the data supports.

## Result 3: the database was the cheapest part

Once I had the stage timings, the bigger story was where the time went.

![Time per stage of the retrieval pipeline on the financial dataset](where-the-time-goes.png)

**Ingestion (finance, 63,725 chunks, small model on CPU):**

| Stage | Time |
|---|---:|
| Chunking | 23 s |
| Embedding | 30 min |
| Elasticsearch bulk load | 20 s |
| Qdrant upsert + HNSW build | 43 s |

Embedding was 95% of ingestion time. With bge-large it took 2 h 16 min, even on the laptop's GPU, while Qdrant still loaded and indexed the larger vectors in under 2 minutes.

**One query (finance, median):**

| Stage | Time |
|---|---:|
| Vector search | 6–9 ms |
| Embed the query, small model, CPU | 12 ms |
| Embed the query, large model, GPU | 54 ms |
| Embed the query, large model, CPU | 107 ms |
| Rerank 50 candidates, CPU | 1,306 ms |

The bigger model's 0.05 gain on finance cost about 8x the query-embedding time on CPU. That might be worth it; the point is that it's a cost decision, and it moved both speed and quality more than any database setting I tried.

## Result 4: two engines gave less capacity than one

My first load test said the two-engine design (Elasticsearch + Qdrant) handled more queries per second than hybrid inside Elasticsearch. Then I noticed why: the two-engine design had 2 CPUs per engine, 4 in total, while the Elasticsearch-only design had 2.

So I reran it with equal budgets. Each design got the same total CPUs, the two-engine design split them half and half, every engine was restarted after the change and warmed up, and load came from 4 client processes at 1, 4 and 16 concurrent clients.

**Peak queries per second, 2 CPUs per design:**

| Design | Science | Finance |
|---|---:|---:|
| 1. Keyword (BM25) | 705 | 617 |
| 2b. Vector, Elasticsearch | 588 | 518 |
| 2a. Vector, Qdrant | 515 | 567 |
| 3a. Hybrid, score sum | 470 | 311 |
| 3b. Hybrid, RRF in my code | **294** | **258** |
| 4. Two engines, RRF (1 CPU each) | 179 | 235 |

With the same budget, hybrid in one engine beat hybrid across two on both datasets. With 4 CPUs the order was the same (484 vs 309 on science, 411 vs 367 on finance), though at that size the engines and the load generator were competing for the laptop's 8 cores, so I treat the 2-CPU numbers as the clean comparison.

I didn't measure why, but the likely reasons are the obvious ones: another network hop, a second set of thread pools and caches, and the same cores split in half. The bigger lesson for me was methodological: **compare architectures at the same hardware budget**, or you're measuring the budget.

## Result 5: freshness

I also measured how long a new document takes to become searchable: publish to Redpanda at 5 documents per second, a worker consumes, chunks, embeds and writes to both engines, and a prober searches both every 20 ms.

With Elasticsearch's default 1-second refresh:

| Published → searchable | p50 | p95 |
|---|---:|---:|
| Qdrant | 78 ms | 121 ms |
| Elasticsearch | 604 ms | 1,071 ms |

Embedding the document (44 ms) was again the largest per-document step; Elasticsearch's refresh interval set the end-to-end time.

Then I tried `refresh=wait_for` on every write, which makes each write wait until the document is searchable. Each write then blocked for about a second, my single worker could no longer keep up with 5 documents per second, and the queue backed up: documents took 65 s at the median to become searchable. A setting meant to make data visible sooner made it visible much later, because it moved the wait into the writer.

## Caveats

- **One laptop.** A production cluster with dedicated nodes and GPUs will be faster, mostly in embedding and reranking, and will scale differently under load.
- **Two datasets.** Both are public benchmarks. Your queries, documents and vocabulary are what matter.
- **General-purpose models.** Two embedding families and one off-the-shelf reranker. A finance-tuned embedding model or reranker could change the finance results.
- **Benchmark queries, not your users'.** The BEIR queries come with human relevance labels, but your users ask differently.

## What I'd take from this

1. **Treat hybrid search as a hypothesis, not a default.** Build a few hundred labelled queries from your own data and measure. If keyword search is weak on your data, hybrid can hurt.
2. **If you use hybrid, tune the weights, and use rank fusion rather than adding scores.**
3. **Profile the whole pipeline before tuning the database.** Shaving a few milliseconds off search is invisible next to 100 ms of query embedding or a second of reranking.
4. **Treat model size as a cost decision.** It was the biggest quality lever I found, and also the biggest cost.
5. **Rerank fewer candidates,** and check whether the reranker helps on your data at all.
6. **Compare architectures at the same hardware budget.** I got this wrong first.
