---
title: "I benchmarked hybrid search on my laptop. It wasn't always better."
date: 2026-12-13T23:30:00+05:30
weight: 10
draft: false
tags: ["RAG", "search", "Elasticsearch", "Qdrant", "benchmarks"]
summary: "Measured latency, quality and cost for keyword, vector, hybrid and reranked retrieval on two public datasets. Hybrid lost on finance questions but was essential for exact codes, the database was the cheapest part of the pipeline, and adding a second engine reduced capacity. Now with fuzzy matching and Postgres (pgvector) tested too."
---

The standard advice for retrieval in RAG goes like this: vector search alone isn't enough, so add keyword search (hybrid), then put a reranker on top. I had a long conversation with an AI assistant about it, and it gave me confident latency estimates for every design: hybrid adds 20–40 ms, a reranker adds 50–300 ms, a two-engine setup costs 30–60 ms.

I wanted real numbers. So I built a small lab on my laptop and measured latency, quality, ingestion cost, freshness and throughput for five retrieval designs on two public datasets. Some of the results matched the advice. Several didn't.

The code, raw results and reports are on GitHub: [NishitHada/retrieval-latency-lab](https://github.com/NishitHada/retrieval-latency-lab). It all reruns with Docker and uv.

## TL;DR

- **Hybrid search isn't a free win.** On financial Q&A it made results clearly worse than vector search alone, and tuning the weights only brought it back level. On scientific claims it only helped once the weights were tuned, and I tuned them on the same queries I scored, so treat that gain as promising rather than proven.
- **Bigger embedding models didn't change that story much.** A 10x bigger model lifted vector search a lot; tuned hybrid caught up with one model family and edged ahead with another, by about 0.01, a gain measured on the queries the weights were tuned on. Untuned hybrid scored lower with every model.
- **The database was the cheapest part.** Search took 4–9 ms. Embedding the query took 12–107 ms, reranking took 1.3 s, and embedding the documents was 95% of ingestion time. A laptop GPU made reranking and embedding about 8x faster, and search was still the cheapest step.
- **But vector search mostly can't find exact codes.** Searching for an identifier that occurs in one document, vector search found it in the top 10 only 11% (finance) to 41% (science) of the time, against 81–97% for BM25. Hybrid with weights tuned on natural-language questions was nearly as blind.
- **Two engines gave less capacity than one** when I gave both the same CPU budget. My first test said the opposite, because I had accidentally given the two-engine setup twice the CPUs.
- **Fuzzy matching is a trade.** It took mistyped codes from 7% to 44% found on finance, and correctly typed ones from 81% down to 59%.
- **Postgres can be that one engine, with the right extension.** pgvector matched Elasticsearch and Qdrant on finance; Postgres's built-in keyword search didn't, but the `pg_search` extension closed most of the gap. Watch the filters: at default settings, a strict filter returned 0.3 results out of 10.

## The setup

Everything ran on one Apple M1 laptop (8 cores, 16 GB RAM), on AC power, in Docker:

- **Elasticsearch 9.5** (free basic license), 2 CPUs and 3 GB of memory
- **Qdrant 1.20**, 2 CPUs and 3 GB
- **Redpanda** (a Kafka-compatible queue) for the freshness test
- **Postgres 17** with pgvector, added later as a possible single engine (Result 6), 2 CPUs and 3 GB

All the engines used the same vector index settings: float32 HNSW, m=16, ef_construction=100, 200 candidates searched, 100 returned per branch, one shard.

The embedding model was `bge-small-en-v1.5` (33M parameters, 384 dimensions) on CPU, and the reranker was `ms-marco-MiniLM-L-6-v2`, a common off-the-shelf cross-encoder. Documents were split into chunks of 400 tokens with a 64-token overlap, each carrying its document's title. Counting in the model's own tokens matters: the model reads at most 512 tokens, and chunks sized in characters can overrun that on text dense with numbers or codes, where the end of the chunk is silently dropped.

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

![The five retrieval designs and where fusion happens in each](retrieval-designs.png)

Elasticsearch's built-in hybrid (the `rrf` and `linear` retrievers) returned **403: needs a paid license** on the free tier, so it isn't in the results. If you're on the free tier, your hybrid options are adding scores (3a) or fusing in your own code (3b).

## Result 1: hybrid hurt on finance, and barely moved science

Single-client retrieval latency, with the query already embedded:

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

The pattern is in the keyword row. On science, keyword search is decent (0.653), so mixing it in doesn't hurt: hybrid scored a little higher, though that difference turned out to be within the noise (see *How sure are these numbers?* below). On finance, keyword search is weak (0.248): questions and answers use different words for the same thing. RRF gives the keyword list and the vector list an equal vote, so on finance the weak list pushes good vector results down.

Adding the raw scores (3a) was the worst hybrid on both datasets. BM25 scores and vector similarities live on different scales, so the sum is dominated by whichever is bigger. Rank-based fusion avoids that.

Latency differences between designs were small: everything except the reranker came back in under 8 ms at the median. The search estimates I'd been given were 2–5x too high. The reranker estimate (50–300 ms) was 4–6x too low.

Raw results: [REPORT_scifact.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/REPORT_scifact.md), [REPORT_fiqa.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/REPORT_fiqa.md).

### Tuning the weights

Equal votes are just the default, so I tried giving the keyword list 0.1 to 1.5 times the vector list's vote:

- **Science:** the best hybrid reached 0.729 (keyword weight 0.3), against 0.708 for vector only. That's the largest hybrid gain I found, but the weight was picked on these same queries (see *How sure are these numbers?*).
- **Finance:** the best hybrid reached 0.396 (keyword weight 0.1), against 0.393 for vector only. It barely edged ahead, and only by giving keyword results almost no say.

### The reranker

The reranker flipped the same way. On science it scored 0.695, below plain hybrid. On finance it scored 0.371, above hybrid but still below vector only. And it cost 1.3–1.7 s per query on CPU, against about 5 ms for the search itself (on a laptop GPU, 170–200 ms: see Result 3).

The more useful finding is what happens as you rerank more candidates. I varied the number on the first 100 test queries of each dataset:

![Change in quality and rerank time as more candidates are reranked](rerank-depth.png)

| Candidates reranked | Science: rerank p50 | Science: nDCG@10 | Finance: rerank p50 | Finance: nDCG@10 |
|---:|---:|---:|---:|---:|
| 0 (no reranker) | – | 0.771 | – | 0.371 |
| 10 | 348 ms | 0.752 | 272 ms | 0.385 |
| 20 | 690 ms | 0.741 | 522 ms | 0.393 |
| 50 | 1,738 ms | 0.717 | 1,287 ms | 0.393 |
| 100 | 2,988 ms | 0.716 | 2,069 ms | 0.387 |

The cost grows in a straight line with the number of candidates. On a laptop GPU (RTX 3060) every row was about 8x faster, 35, 69 and 166 ms for 10, 20 and 50 candidates on finance, but grew the same way. The quality doesn't:

- **On finance,** reranking helped a little, and all of the gain came from the first 20 candidates. Past that I paid more for nothing.
- **On science,** reranking made results worse at every depth, and worse the more candidates it saw.

A general-purpose reranker trained on web search isn't tuned for scientific claims or financial forum answers; a domain-tuned one might behave differently. Two more limits: I reranked the hybrid results, not vector only, so this doesn't show whether reranking improves the strongest first stage; and the CPU timings are plain PyTorch in full precision, with no ONNX export or INT8 quantization, which is the usual way to make a CPU reranker cheaper without a GPU. And 100 queries is a small sample, so treat these as directions rather than precise numbers. The direction is the lesson: reranking more candidates is not a safe default.

## Result 2: "it's a laptop, with a small model"

That was my first suspicion too, so I tested both.

For everything in this section I used one hybrid pipeline throughout: Elasticsearch for BM25, Qdrant for vectors, and RRF in my code (design 4). Keeping the pipeline fixed means the only thing changing between rows is the embedding model, so these results say how the model changes hybrid, not how one search architecture compares with another. Design 4 also scored the same as or slightly better than design 3b in Result 1.

**Hardware.** With the same model and index configuration, changing hardware affected latency far more than relevance in my experiments. (Different hardware can still change rankings slightly, through numerical precision or different code paths, but not by the margins in Result 1.) To check that the approximate index wasn't hiding good results, I ran exact vector search over every chunk, with no index shortcuts. It scored 0.400 on finance, against 0.393 for the approximate search. The index wasn't the problem.

**Model size.** I re-embedded both datasets with bigger models from the same family (`bge-base`, 110M parameters, and `bge-large`, 335M), and then with a second family (`e5-base-v2` and `e5-large-v2`). Everything else stayed the same: chunks, index settings and BM25 index.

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
2. **Equal-weight hybrid scored below vector only on finance with every model.** For four of the five the gap is clearly bigger than the noise; for e5-large it isn't.
3. **Tuned hybrid depends on the model.** With bge it tied vector only at best. With e5 it edged ahead by about 0.01 at both sizes, a promising gain measured on the same queries the weight was tuned on. So "hybrid doesn't help on finance" is too strong; "hybrid needs tuning, and the gain is small and model-dependent" is what the data supports.

## How sure are these numbers?

Most of the differences above are a few hundredths of nDCG. A score averaged over 300 or 648 queries moves around depending on which queries happen to be in the test set, so I checked which differences are bigger than that noise.

The method is a paired bootstrap: resample the test queries with replacement 10,000 times, recompute each setup's average on the same resample, and take the middle 95% of the differences. If that range doesn't include zero, the difference is unlikely to be luck of the query sample.

**Hybrid minus vector only, nDCG@10, with 95% confidence intervals:**

| Dataset | Model | Equal weights | Best weight |
|---|---|---:|---:|
| Science | bge-small | +0.012 (−0.013 to +0.036) | **+0.021** (+0.005 to +0.038) |
| Science | bge-base | −0.009 (−0.031 to +0.013) | **+0.017** (+0.006 to +0.028) |
| Science | bge-large | +0.002 (−0.021 to +0.027) | **+0.022** (+0.009 to +0.036) |
| Finance | bge-small | **−0.040** (−0.057 to −0.023) | +0.002 (−0.005 to +0.009) |
| Finance | bge-base | **−0.040** (−0.057 to −0.023) | +0.005 (−0.003 to +0.012) |
| Finance | bge-large | **−0.061** (−0.079 to −0.044) | 0.000 (−0.008 to +0.007) |
| Finance | e5-base | **−0.019** (−0.037 to −0.001) | **+0.012** (+0.004 to +0.020) |
| Finance | e5-large | −0.010 (−0.029 to +0.008) | **+0.013** (+0.001 to +0.024) |

Bold means the interval excludes zero. What that changes:

- **Equal-weight hybrid hurting finance is solid** for four of the five models. With e5-large the loss is within the noise.
- **Equal-weight hybrid "helping" science is not.** The gain of about 0.01 in Result 1 is within the noise for every model. Only tuned hybrid beat vector search on science by more than the noise, and only in-sample (next point).
- **On finance, tuned bge hybrid really is a tie,** and the e5 gain of about 0.01 is small and promising, not proven.
- **The tuned numbers are in-sample.** I picked the best weight on the same queries I scored. The bootstrap captures how much the result depends on which queries are in the set, but not the advantage of choosing the winning weight on those same queries, so the bold tuned gains are promising rather than proven. The proper check freezes the weight on a tuning split and reports the interval on held-out queries; I haven't done that yet.

The absolute scores are less certain than the differences: vector-only on finance with bge-small is 0.393, with an interval of 0.365 to 0.422. Comparing setups on the same queries cancels most of that out, which is why the paired intervals above are much narrower.

Raw results: [significance_scifact.json](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/significance_scifact.json), [significance_fiqa.json](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/significance_fiqa.json).

## The queries my benchmark missed: exact identifiers

After publishing the first version of this post, a slide in a RAG course made me realise what both datasets left out. Enterprise search is full of queries where the meaning *is* an exact string: a product code like `SKU-7742X`, an error code like `E_CONN_REFUSED`, a form number, a ticker, a person's name. An embedding model has no idea what `SKU-7742X` means. BM25 just finds the one document that contains it.

SciFact and FiQA are almost all full sentences, the case where embeddings are strongest and keyword search weakest. So I ran two more tests on the same indexes.

**Test 1: searching for a code.** From each corpus I picked 300 tokens that look like identifiers and occur in exactly one document. Finance examples: `1099-S`, `ANET`, `AC20-37E`, `2000/35/EC`. Science examples: `BRCA1`, `Arg158Cys`, `15-PGDH`. Then I searched for each one, and the document containing it is the right answer. Built from tokens unique to one document, this is deliberately the best case for keyword search. By hand, about three quarters of the finance tokens and nine in ten of the science tokens are genuine identifiers; the rest are things like shouted words (`AWFUL`).

![Share of exact-code searches that found the right document in the top 10, by setup](exact-match.png)

| Right document in the top 10 | Science | Finance |
|---|---:|---:|
| BM25 | 97% | 81% |
| Vector only | 41% | 11% |
| Hybrid, equal weights | 94% | 78% |
| Hybrid, tuned weight (0.2 / 0.1) | 46% | 12% |

(With bge-large. The small model scored about the same: vector search found 40% and 11%.)

Vector search mostly couldn't find an exact code, and the 10x bigger model didn't help. BM25 missed a fifth of the finance codes because Elasticsearch splits codes into parts (`1098-E` becomes `1098` and `e`), and the common parts match other documents.

The uncomfortable result is the tuned hybrid. The keyword weight I tuned on natural-language questions, a tenth of a vote on finance, was too small to lift an exact match. **Tuning the weights on one kind of query made hybrid as blind to codes as vector search.** Equal weights kept almost all of BM25's hits.

**Test 2: test queries that mention an identifier.** 132 of the 300 science queries and 146 of the 648 finance queries contain one, such as *"Do I need a new EIN since I am hiring employees for my LLC?"*. Here more keyword weight didn't help at all. On finance with bge-large, equal weights scored 0.070 nDCG below vector only, clearly beyond the noise. The embedding model already knows EIN, LLC, IRA and 401k. What it can't handle is a code it has never seen.

**So one weight can't serve both kinds of query.** I tried two simple routers that give some queries equal weights and the rest the tuned weight:

- **Any query containing an identifier:** made the finance questions slightly but clearly worse (−0.014 nDCG overall with bge-large), because it caught questions like the EIN one.
- **Only short lookups** (an identifier and at most 4 words): no change on the natural-language questions, and back to 94% and 78% on bare codes. But it missed codes wrapped in a sentence: searching *"What does 1099-S refer to?"* found the right document only 9% of the time on finance.

A real system needs a better signal than word count, for example checking whether the query contains a token that's rare in the index, or always running an exact-match search alongside and promoting exact hits. And the labelled queries you tune on have to include lookups in the proportion your users actually type them, or tuning will quietly optimise them away.

Raw results: [EXACT_MATCH.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/EXACT_MATCH.md).

## Typos: what fuzzy matching fixes, and what it breaks

Users also mistype. Elasticsearch has a one-line setting for that, `fuzziness`, which lets a query word match words a letter or two away. I ran the same queries with it off and on (`AUTO`), on clean text, with one artificial typo per query, and on the 300 exact codes. These numbers use the small model.

![Fuzzy matching rescued mistyped codes but lost correctly typed ones, on financial Q&A](fuzzy-tradeoff.png)

| Finance, keyword search (BM25) | Fuzzy off | Fuzzy on |
|---|---:|---:|
| Questions as written, nDCG@10 | 0.248 | 0.195 |
| Questions with one typo, nDCG@10 | 0.210 | 0.193 |
| Code typed correctly, right document in the top 10 | 81% | 59% |
| Correct code inside a question | 68% | 34% |
| Code with a typo | 7% | 44% |

- **Embeddings weren't typo-proof.** One typo per question cost vector search 0.060 nDCG on finance, more than it cost plain BM25 (0.038).
- **With fuzziness on, a typo barely mattered to BM25** (−0.002, within noise), and mistyped codes became findable.
- **But everything typed correctly got worse on finance.** A near miss counts as a match: a search for `1099-S` put a document about `1099-B` first, and `40MPG` returned `30mpg`. The loss on clean questions was so large that fuzzy BM25 scored no better on the mistyped questions than plain BM25 did.
- **Science was gentler.** Clean questions didn't change beyond noise, but bare codes still fell from 97% to 88%.
- **It's slower.** Median BM25 latency went from 4.8 to 9.0 ms on finance and from 4.6 to 15.5 ms on science.
- **Hybrid follows its keyword weight.** With the light tuned weight it barely noticed either way. With equal weights it inherited both the gains and the damage.

So I'd leave fuzziness off by default, search exactly first, and fall back to fuzzy only when the exact search finds little or nothing. That fallback is my reading of the numbers; I haven't benchmarked it.

Raw results: [FUZZY.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/FUZZY.md).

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

In this setup (clean text from a benchmark, CPU embedding, then indexing into both engines), embedding was 95% of ingestion time. Real documents add steps this benchmark skipped: parsing PDFs and slides, OCR on scans, and often an LLM call per document for summaries or context. Those can easily outweigh embedding. On a laptop GPU it took 3.6 minutes instead of 30, and its share fell to 74%: still the step to plan capacity around. With bge-large it took 2 h 16 min on the M1's GPU (34 min on the RTX 3060), while Qdrant still loaded and indexed the larger vectors in under 2 minutes.

**One query (finance, median):**

| Stage | Time |
|---|---:|
| Vector search | 6–9 ms |
| Embed the query, small model, CPU | 12 ms |
| Embed the query, large model, M1 GPU | 54 ms |
| Embed the query, large model, RTX 3060 GPU | 12 ms |
| Embed the query, large model, CPU | 107 ms |
| Rerank 50 candidates, CPU | 1,306 ms |

The bigger model's 0.05 gain on finance cost about 8x the query-embedding time on CPU. On the RTX 3060 it embedded a query in 12 ms, about what the small model took on CPU, so with a GPU the per-query price mostly disappears and the cost becomes the GPU itself. Either way it's a cost decision, and it moved both speed and quality more than any database setting I tried.

### Does a GPU change this?

The obvious objection is that nobody reranks on a laptop CPU. So I reran ingestion, the query benchmark, the freshness tests and the bge-large sweep on a Windows laptop with an RTX 3060 GPU (6 GB, CUDA, under WSL2), with the same code, models and Docker limits. Only the models moved to the GPU; Elasticsearch and Qdrant still ran on 2 CPUs each. Quality matched the M1 to within 0.006 nDCG, so the timings compare directly.

**Finance, median:**

| Stage | M1 (CPU) | RTX 3060 (GPU) |
|---|---:|---:|
| Search (vector or hybrid) | 5–8 ms | 4–8 ms |
| Embed the query, small model | 15 ms | 18 ms |
| Embed the query, large model | 107 ms | 12 ms |
| Rerank 10 candidates | 272 ms | 35 ms |
| Rerank 50 candidates | 1,287 ms | 166 ms |
| Embed all 63,725 chunks | 30 min | 3.6 min |

- **The GPU made reranking and document embedding about 8x faster.**
- **It didn't help embed one short query with the small model** (14–18 ms on the GPU, 15–23 ms on the M1's CPU). For one short input, starting work on the GPU costs about as much as the work. **The large model is different:** 12 ms on the GPU against 83 ms on the same laptop's CPU, and about 4x faster than the M1's GPU.
- **Search was still the cheapest step.** Reranking 50 candidates went from over 100x the search to 25–50x. Even 10 candidates cost about 5x the search.
- **Freshness didn't move.** The delay before a document is searchable is Elasticsearch's refresh, not the embedding model.

So the GPU changes the size of the gap, not its direction. Comparison: [HARDWARE.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/HARDWARE.md).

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

Peak throughput isn't the whole story: a design could handle fewer queries per second and still answer each one faster. So here is latency at each load level for the two hybrid designs, with 2 CPUs each:

| Concurrent clients | Design | Science QPS | Science p50 / p95 | Finance QPS | Finance p50 / p95 |
|---:|---|---:|---:|---:|---:|
| 1 | 3b. One engine | 195 | 5.1 / 5.7 ms | 176 | 5.7 / 6.4 ms |
| 1 | 4. Two engines | 123 | 7.2 / 8.9 ms | 159 | 5.6 / 7.2 ms |
| 4 | 3b. One engine | 276 | 7.7 / 56.7 ms | 246 | 8.8 / 58.1 ms |
| 4 | 4. Two engines | 179 | 11.1 / 70.0 ms | 235 | 9.9 / 53.5 ms |
| 16 | 3b. One engine | 294 | 66.6 / 90.3 ms | 258 | 76.7 / 91.5 ms |
| 16 | 4. Two engines | 177 | 95.0 / 158.0 ms | 200 | 87.7 / 110.6 ms |

The single engine was faster at the median in every case but one (finance, 1 client, where two engines were 0.1 ms faster), and at p95 in every case but one (finance, 4 clients, where two engines were 5 ms better). No design returned errors. Two things this doesn't show: I didn't record CPU utilisation, and the load was closed-loop (each client sends its next query when the last one returns), so these are latencies at a fixed number of clients, not at a fixed request rate.

A fuller load test would hold the request rate fixed and step it up, recording p50 and p95 latency, CPU use and timeouts at each rate, to find where latency starts climbing sharply. That's the next experiment, not something this one shows.

With the same budget, hybrid in one engine beat hybrid across two on both datasets. With 4 CPUs the order was the same (484 vs 309 on science, 411 vs 367 on finance), though at that size the engines and the load generator were competing for the laptop's 8 cores, so I treat the 2-CPU numbers as the clean comparison.

I didn't measure why, but the likely reasons are the obvious ones: another network hop, a second set of thread pools and caches, and the same cores split in half. The bigger lesson for me was methodological: **compare architectures at the same hardware budget**, or you're measuring the budget.

Raw results: [FAIR_LOAD.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/FAIR_LOAD.md).

## Result 5: freshness

I also measured how long a new document takes to become searchable: publish to Redpanda at 5 documents per second, a worker consumes, chunks, embeds and writes to both engines, and a prober searches both every 20 ms.

With Elasticsearch's default 1-second refresh:

| Published → searchable | p50 | p95 |
|---|---:|---:|
| Qdrant | 78 ms | 121 ms |
| Elasticsearch | 604 ms | 1,071 ms |

Embedding the document (44 ms at the median) was again the largest per-document step; Elasticsearch's refresh interval set the end-to-end time.

Then I tried `refresh=wait_for` on every write, which makes each write wait until the document is searchable. Each write then blocked for about a second, my single worker could no longer keep up with 5 documents per second, and the queue backed up: documents took 65 s at the median to become searchable. A setting meant to make data visible sooner made it visible much later, because it moved the wait into the writer.

This measures the first moment a document can be found. A production pipeline usually has more than one moment: a document can be *first searchable* when its first chunk lands, *fully searchable* when the last chunk lands, and *ready* only after later steps such as an LLM summary finish. If users wait on a "ready" flag, measure all three before blaming the database: the remaining wait is often downstream of it.

Raw results: the freshness sections of [REPORT_fiqa.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/REPORT_fiqa.md).

## Result 6: Postgres as the one engine

If one engine beats two, the obvious next question is whether it can be the database you already run. I loaded the same chunks and the same embeddings (small model) into two Postgres 17 containers, each with the same 2 CPUs and 3 GB as Elasticsearch: one with pgvector and Postgres's built-in full-text search, and one (ParadeDB) with pgvector and the `pg_search` extension, which adds BM25 ranking.

![Quality of vector and keyword search in Elasticsearch and Postgres on financial Q&A](postgres-vs-elasticsearch.png)

**Finance, 57K documents:**

| Setup | nDCG@10 | p50 | Peak QPS |
|---|---:|---:|---:|
| Vector, Elasticsearch | 0.388 | 6.1 ms | 554–595 |
| Vector, pgvector | 0.398 | 3.8 ms | 583–587 |
| Keyword, Elasticsearch BM25 | 0.248 | 4.9 ms | 689–691 |
| Keyword, Postgres built-in | 0.184 | 33.0 ms | 47 |
| Keyword, `pg_search` BM25 | 0.243 | 4.0 ms | 600–601 |
| Hybrid, Elasticsearch | 0.348 | 6.8 ms | 262–283 |
| Hybrid, built-in full-text | 0.324 | 36.5 ms | 42 |
| Hybrid, `pg_search` | 0.358 | 7.8 ms | 268–270 |

(Peak QPS is from two runs. Elasticsearch was measured again in the same session, so its numbers differ slightly from Result 4.)

- **pgvector kept up.** Its vector search was at least as good as the other engines' at this size (Qdrant scored 0.393), with similar throughput.
- **Built-in full-text search was the weak part.** Its ranking doesn't account for how rare a word is. Ask *"What does 1099-S refer to?"* and "refer" counts as much as the code: it found the right document for 12% of codes asked that way, against 68% for Elasticsearch.
- **`pg_search` closed most of the gap on finance:** within 0.006 nDCG of Elasticsearch, about 87% of its peak throughput, and 67% on codes inside a question.
- **Science was mixed.** `pg_search` tied Elasticsearch on quality (0.648 vs 0.653) but still trailed on codes inside a question (43% vs 67%). On that small table, Postgres also skipped the vector index and scanned every row: exact results, but a peak of only about 130 QPS.
- **Hybrid still lost to vector only on finance** (0.358 vs 0.398). A better keyword engine didn't change Result 1.
- **Freshness is where Postgres shines.** A committed row was visible to the very next search, with an insert and commit taking 9.4 ms at the median. I wrote directly to Postgres here, without the queue in Result 5, and measured the plain Postgres container only.

Two settings were nearly free on finance: `ef_search` 100 instead of 200 kept almost all the quality (0.397 vs 0.398) and cut the median from 2.9 to 2.1 ms, and storing vectors at half precision (`halfvec`) cut the index from 125 to 71 MB with no measurable loss.

### Filters can silently lose results

Almost every enterprise search is filtered, by tenant, permission or date. I asked for the 10 nearest chunks among a random subset of the finance documents, 300 queries per filter:

![Average results returned when asking for 10, by how much of the corpus the filter keeps](filters-lose-results.png)

| Average results returned, asking for 10 | Filter keeps 50% | 10% | 1% |
|---|---:|---:|---:|
| pgvector, default settings | 10.0 | **3.9** | **0.3** |
| pgvector, `ef_search` 200 | 10.0 | 10.0 | 1.8 |
| pgvector, iterative scans | 10.0 | 10.0 | 10.0 |
| pgvector, one partial index per filter value | 10.0 | 10.0 | 10.0 |
| Qdrant and Elasticsearch | 10.0 | 10.0 | 10.0 |

By default pgvector finds the nearest 40 or so chunks and filters them afterwards, so a strict filter leaves almost nothing, with no error. Qdrant and Elasticsearch filter during the search.

- **Iterative scans** (pgvector 0.8 and later) keep searching until there are enough results. The 1% filter then took about 11 ms instead of 1.
- **A partial index per filter value** was the fastest fix, at 0.5 to 2 ms, but you need one index per value, so it suits a few large tenants rather than thousands of small ones.
- **An ordinary index on the filter column was a trap.** For the 1% filter, Postgres read just the matching rows and returned exact results. But after a prepared statement had run a few times, Postgres switched to a cached generic plan, and at the default `ef_search` that plan went back to the vector index and to 0.3 results. Setting `plan_cache_mode = force_custom_plan` kept the fix working. A quick test would never show this, because the first few queries look fine.

Raw results: [POSTGRES.md](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/POSTGRES.md).

## Caveats

- **Two laptops.** Most results come from an M1; I reran the timing tests on an RTX 3060 laptop (*Does a GPU change this?*). A production cluster with dedicated nodes and server GPUs will be faster again, mostly in embedding and reranking, and will scale differently under load.
- **Two datasets.** Both are public benchmarks. Your queries, documents and vocabulary are what matter.
- **Small-model runs.** The Postgres tests, and the fuzzy numbers quoted here, use the small embedding model only, on the M1.
- **General-purpose models.** Two embedding families and one off-the-shelf reranker. A finance-tuned embedding model or reranker could change the finance results.
- **Benchmark queries, not your users'.** The BEIR queries come with human relevance labels, but your users ask differently. Both sets are mostly full sentences; the exact-identifier tests were built from the corpora, not from real lookup traffic, the typos were artificial, and random groups of documents stood in for tenants in the filter test.
- **Weights tuned on the test set.** The best-weight results are in-sample and slightly optimistic (see *How sure are these numbers?*).
- **Clean text and a lean serving path.** The benchmark started from clean text with models loaded once and kept warm. Production services also parse files, call LLMs during ingestion, and sometimes reload models per request, pad every input to a fixed length or score one pair at a time. Those can cost more than anything measured here.

## What would I actually deploy?

This started as a system-design question, so here's where I'd start for an internal RAG system over company data. It's reasoned from the results above, not a tested deployment, and every dashed box is something I'd add only when an evaluation on real data says it's worth it.

![A starting architecture: one search engine, with a separate vector engine and a reranker added only when measured](starting-architecture.png)

The decisions, and the result each one leans on:

- **One engine to start.** Elasticsearch can do BM25, vector search and metadata filters in one place. At the same CPU budget, one engine beat two (Result 4), and it's one less system to run, secure and keep in sync. I'd add a separate vector engine only for a measured reason: vector search latency or recall you can't get otherwise, a scale where the vector index needs its own hardware, or features the main engine lacks. If you already run Postgres, pgvector is a real candidate (Result 6): it matched the others on vector search, deletes and permissions stay transactional, and a committed row is searchable at once. Pair it with a BM25 extension such as `pg_search`, because the built-in full-text search was clearly weaker, and check that your hosting provider offers one.
- **Hybrid behind a switch, with tuned weights, and a separate path for exact lookups.** Run keyword and vector search in parallel and fuse by rank in the retrieval service, so the weights can change without reindexing. How much keyword search counts is decided by your labelled queries (Result 1), but queries built around a code, ID or name need keyword or exact matching to win, whatever the tuned weight says (the exact-identifier section). Keep fuzzy matching off that path, or use it only as a fallback when the exact search finds nothing.
- **Reranking off by default.** If an evaluation shows it helps, rerank a small number of candidates, and watch its latency budget (the reranker section).
- **Embedding is the capacity plan.** It was the slowest step in both ingestion and freshness (Results 3 and 5), so it gets its own scaling, batching and backpressure, separate from the search cluster.
- **Freshness through refresh intervals, not blocking writes.** Let the engine's refresh make documents visible, and alert on queue lag. Making every write wait for visibility backed the queue up by a minute (Result 5).
- **Deletes and permissions from day one.** Change capture has to carry deletions and permission changes, not just new content, and the retrieval service has to filter by permission on every query. Test with your most selective filter and count what comes back: at pgvector's default settings, a filter keeping 1% of documents returned 0.3 results out of 10 until I enabled iterative scans (Result 6).
- **Reindexing as a routine.** You'll reindex every time you change the embedding model. Keep the raw files and chunking settings so you can, write the new index alongside the old one and switch over at once, so documents don't vanish while they're re-embedded. A schema with a fixed vector size (384 for bge-small, 1,024 for bge-large) needs a new column or index, not just a rerun.
- **No fixed similarity thresholds.** A cutoff like "drop results below 0.4 cosine" only holds for one model's score distribution. Rank fusion produces rank-based scores with no absolute scale, and a new model shifts the distribution, so either change silently breaks the cutoff. Cap results by count, or recalibrate on labelled queries after every change.
- **Evaluation as part of the system.** A set of labelled queries from your own data, including exact lookups in the proportion users type them, scored on every change to models, weights or chunking, plus latency per stage, not just per search.

That's a sketch, not a benchmark. Ingestion design deserves a post of its own: backpressure, reindexing without downtime, consistency between engines, and how deletions and permission changes reach the index.

## What I'd take from this

1. **Treat hybrid search as a hypothesis, not a default.** Build a few hundred labelled queries from your own data and measure. If keyword search is weak on your data, hybrid can hurt.
2. **If you use hybrid, tune the weights, and use rank fusion rather than adding scores.** But tune them on a query mix that includes exact lookups, or give lookups their own path: a weight tuned on questions alone made hybrid miss codes.
3. **Profile the whole pipeline before tuning the database.** Shaving a few milliseconds off search is invisible next to 100 ms of query embedding or a second of reranking, and if the results feed an LLM, next to its answer too. Then check what your serving code actually does: loading a model per request or padding every query to full length can cost more than the model itself.
4. **Treat model size as a cost decision.** It was the biggest quality lever I found, and also the biggest cost on CPU. On a GPU the large model embedded a query in 12 ms, so there the cost is the GPU, not the latency.
5. **Rerank fewer candidates,** and check whether the reranker helps on your data at all.
6. **Compare architectures at the same hardware budget.** I got this wrong first.
7. **Test the settings that look harmless.** Fuzzy matching and default filter settings both lost results without raising an error.

## Reproduce it

Everything in this post can be rerun from the [repository](https://github.com/NishitHada/retrieval-latency-lab).

**You need:**

- Docker, with about 8 GB of memory for the main containers (Elasticsearch and Qdrant get 3 GB each, Redpanda 1.5 GB). The two Postgres containers can use up to 3 GB each on top; if memory is tight, stop them with `docker compose stop postgres paradedb` until you need them
- [uv](https://docs.astral.sh/uv/), which installs Python 3.12 and the pinned dependencies
- About 10 GB of disk for the datasets, models and embeddings
- I ran it on an Apple M1 with 16 GB. PyTorch is pinned below 2.9, because newer builds crashed on the Apple GPU under macOS 14.
- For an NVIDIA GPU, run it under Linux or WSL2 on Windows with `DEVICE=cuda`; the README has the steps.

**Commands:**

```bash
git clone https://github.com/NishitHada/retrieval-latency-lab
cd retrieval-latency-lab
./run.sh            # SciFact: download, ingest, query benchmark, freshness tests, report
./run.sh fiqa       # the same for FiQA

uv run python -m bench.fusion_check --dataset fiqa       # exact vs HNSW, keyword-weight sweep
uv run python -m bench.fair_load --budgets 2,4 --repeats 2 --datasets scifact,fiqa
uv run python -m bench.model_sweep --dataset fiqa --model bge-large-en-v1.5
uv run python -m bench.significance --dataset fiqa --models bge-small-en-v1.5
uv run python -m bench.exact_match --dataset fiqa --models bge-small-en-v1.5,bge-large-en-v1.5
uv run python -m bench.fuzzy --dataset fiqa --models bge-small-en-v1.5,bge-large-en-v1.5

uv run python -m bench.pg load --dataset fiqa            # Postgres; prefix with PG_ENGINE=paradedb for pg_search
uv run python -m bench.pg_query --dataset fiqa --load    # quality, latency and load test
uv run python -m bench.pg_filter --dataset fiqa          # filtered vector search
```

The bigger models need downloading first; the README says how.

**How long each part took on my laptop:**

| Experiment | Time |
|---|---|
| Ingest SciFact / FiQA (small model, CPU) | 5 min / 31 min, almost all embedding |
| Query benchmark, per dataset | about an hour, mostly the reranker (1.3–1.7 s per query, 3 rounds) |
| Equal-CPU load test, both datasets | about 1.5 hours, including engine restarts |
| Model sweep, one large model on FiQA | about 2.5 hours on the M1's GPU, mostly embedding (embedding took 34 min on an RTX 3060) |
| Freshness tests, confidence intervals, weight sweep, exact-identifier tests | a few minutes each |

**Where the raw measurements are:**

| File | What's in it |
|---|---|
| [`results/REPORT_scifact.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/REPORT_scifact.md), [`results/REPORT_fiqa.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/REPORT_fiqa.md) | Results 1, 3 and 5: ingestion, latency, quality, rerank depth, freshness |
| [`results/MODELS.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/MODELS.md) | Result 2: five embedding models |
| [`results/significance_*.json`](https://github.com/NishitHada/retrieval-latency-lab/tree/main/results) | Confidence intervals |
| [`results/EXACT_MATCH.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/EXACT_MATCH.md) | Exact-identifier tests |
| [`results/FUZZY.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/FUZZY.md) | Fuzzy matching on clean, mistyped and exact-code queries |
| [`results/POSTGRES.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/POSTGRES.md) | Result 6: Postgres quality, load, filters, index settings, freshness |
| [`results/HARDWARE.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/HARDWARE.md) | M1 vs RTX 3060 laptop, stage by stage |
| [`results/FAIR_LOAD.md`](https://github.com/NishitHada/retrieval-latency-lab/blob/main/results/FAIR_LOAD.md) | Result 4: equal-CPU load test |
| [`results/*.json`](https://github.com/NishitHada/retrieval-latency-lab/tree/main/results) | Every run's raw numbers and environment |
