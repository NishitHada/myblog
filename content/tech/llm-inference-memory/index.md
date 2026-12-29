---
title: "Serving an LLM is a memory problem"
date: 2026-12-21T01:00:00+05:30
lastmod: 2026-12-29T12:00:00+05:30
weight: 20
draft: false
tags: ["LLM inference", "vLLM", "GPUs", "PagedAttention", "systems"]
summary: "Why generating tokens is limited by GPU memory, not compute: the KV cache math, why batch size sets the cost, and how vLLM's PagedAttention borrowed virtual memory from operating systems to fix it."
---

This is the first of three posts on how large language models are served in production. It grew out of a series of LinkedIn posts I wrote on [vLLM](https://github.com/vllm-project/vllm), the open-source inference engine behind a surprising share of real AI products. LinkedIn is too short for the details, so they live here.

1. **This post:** why serving is a memory problem.
2. [What an LLM token costs, and why speed costs more](../llm-inference-economics/): the economics of speed, and whether serving AI is profitable.
3. [From one LLM server to a cluster](../llm-inference-cluster/): vLLM in production, llm-d, and the layers above it.

*Updated 29 December 2026: added a second grouped-query attention example, GPT-2 against TinyLlama.*

> **A note on dates.** Much of this post leans on two excellent 2023 talks: ["Fast LLM Serving with vLLM and PagedAttention"](https://www.youtube.com/watch?v=5ZlavKF_98U) by Woosuk Kwon and Zhuohan Li of UC Berkeley at Ray Summit 2023, and ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk) by Timothée Lacroix, CTO of Mistral AI, at an MLOps Community event. Two years is a long time in AI. The GPUs (A10, A100), the models (Llama 2 7B, Mistral 7B) and every speed and price in those talks are out of date. I use them because they explain the mechanics clearly, and the mechanics haven't changed. Read the numbers as history and the reasoning as current.

## TL;DR

- **Generating tokens is mostly waiting for memory.** Every new token requires reading all of the model's weights from GPU memory. The math is cheap by comparison; on 2023 GPUs it took a batch of about **400** sequences before the math became the bottleneck.
- **But GPU memory runs out long before that.** Each sequence keeps a KV cache. For Llama 2 7B with a 4,096-token context, that's **~2 GB per sequence**, so an 80 GB A100 fit only **~33** sequences.
- **So batch size sets the cost, and memory sets the batch size.** Anything that saves memory lets more requests share one read of the weights.
- **Before vLLM, only 20–40% of KV-cache memory held real data.** PagedAttention borrowed paging from operating systems and cut the waste to **under 4%**. In the vLLM team's 13B example, the batch went from 8 to 40 requests and throughput from 0.8 to 3.2 requests per second.

## How a model writes a reply

An LLM produces text one token at a time. Serving a request has two phases:

1. **Prefill:** the model reads your whole prompt in one pass and produces the first token.
2. **Decode:** it generates every following token, one step per token, each step feeding the previous token back in.

To avoid recomputing the whole conversation at every step, the model keeps the attention **keys and values** for every token it has already seen. That's the **KV cache**. It grows by one entry per token, for every layer, for every request, until the request finishes.

How big is it? For each token, each layer stores a key and a value vector:

> KV bytes per token = 2 (key and value) × layers × hidden size × bytes per number

For Llama 2 7B (32 layers, hidden size 4,096) in 16-bit precision:

> 2 × 32 × 4,096 × 2 bytes = 524,288 bytes ≈ **0.5 MB per token**

A 4,096-token conversation therefore needs about **2.1 GB** of KV cache. That matches the "2 GB per sequence" on Lacroix's slides, and it's for a small model. The model's own weights are 14 GB.

## Why decoding waits on memory

Lacroix's talk has the clearest explanation I've seen. One decode step for a model with P parameters and a batch of B sequences needs:

- about **2 × P × B** floating-point operations, which grows with the batch, and
- about **P** worth of memory reads, because every weight must be loaded from the GPU's memory (HBM) into its compute units once per step, **whatever the batch size**.

The step takes as long as the slower of the two. With small batches, the GPU spends its time streaming weights and its compute units sit idle. The batch size where the two are equal is set purely by the hardware's ratio of compute to memory bandwidth. On his slides it was **B\* ≈ 400** for both the A10G and the A100.

![Decode step time against batch size: flat while memory-bound, rising after B* ≈ 400; max batch from memory is ~5 on an A10G and ~33 on an A100](memory-vs-compute.png)

Below B\*, adding requests to the batch is almost free: the step takes the same time, and the extra tokens ride along on the same weight read. That's the whole economics of LLM serving in one sentence. **Batch size decides cost.**

So why not run a batch of 400? Because each sequence needs its own KV cache. With Llama 2 7B, 14 GB of weights and ~2 GB per sequence:

| GPU | Memory | Left after weights | Max batch (4k context) |
|---|---:|---:|---:|
| A10G | 24 GB | ~10 GB | **~5** |
| A100 | 80 GB | ~66 GB | **~33** |

Both are far below 400. As Lacroix put it on his slide, memory usage is "critical to allow larger batch sizes and get closer to compute bound regime". Decoding a 7B model on 2023 hardware was memory-bound in practically every real setting.

The vLLM team showed the same thing from another angle, with a 13B model on a 40 GB A100:

![A 13B model on a 40 GB A100: 26 GB of weights, 12 GB of KV cache; batch of 8 before vLLM vs 40 with it, and 0.8 vs 3.2 requests per second](gpu-memory-13b.png)

Two-thirds of the GPU holds the model. The batch lives in the remaining 12 GB, and how well that space is managed decided whether the GPU served 0.8 or 3.2 requests per second. (The throughput panel on their slide is a schematic curve, not a benchmark table, but it matches the "less than one request per second for a 13 billion model" they describe in the talk.)

## The problem: reserving memory you never use

Before vLLM, serving systems stored each request's KV cache in one **contiguous** chunk of memory, the way a tensor library likes it. But nobody knows how long a reply will be. So systems reserved space for the maximum length up front, and wasted memory three ways:

- **Internal fragmentation:** reserved for the maximum length, never used. Their slide example has 2,040 of 2,048 reserved slots never touched.
- **Reservation:** slots that will be used later in the reply, but sit empty now.
- **External fragmentation:** gaps between requests of different lengths.

The vLLM team measured how much of the KV cache actually held token data:

![Systems before vLLM used 20–40% of KV-cache memory for real data; vLLM uses 96% or more](kv-cache-utilization.png)

Only **20–40%**. Most of the memory that limited the batch size held nothing.

## The fix: paging, from operating systems

Operating systems solved this problem decades ago. A process sees one contiguous address space, but its pages can live anywhere in physical memory, and a page table maps one to the other. Memory is allocated a page at a time, when it's needed.

vLLM's **PagedAttention** does the same for the KV cache:

- The cache is split into fixed-size **blocks** of 16 or 32 tokens.
- Each request sees a run of **logical blocks**; a **block table** maps them to **physical blocks** anywhere in GPU memory.
- A new physical block is allocated only when the last one fills up.
- The attention kernel was rewritten to read keys and values from non-contiguous blocks.

![Request A's logical blocks map through a block table to physical blocks 7, 1 and 3, scattered among blocks used by another request and free blocks](paged-attention.png)

Waste now happens only in each request's last, partly filled block, so it's bounded by the block size: a handful of tokens against sequences of hundreds or thousands. There's no external fragmentation, because all blocks are the same size. The vLLM team's slide: **under 4% of the KV cache wasted on average, a 3–5× improvement in memory utilization.**

Paging also makes **sharing** cheap. When several outputs are generated from one prompt (parallel sampling, or beam search), their block tables point at the same physical blocks for the prompt. Each block keeps a reference count, and is copied only when one sequence writes to it. That's copy-on-write, the same trick `fork()` uses, and the talk draws the comparison to a process tree directly.

What did it buy? The SOSP 2023 paper reports **2–4× higher throughput** than the best systems of the time at the same latency, with no change to model outputs ([arXiv 2309.06180](https://arxiv.org/abs/2309.06180)). Against more common setups, their June 2023 benchmarks were larger: up to **24×** the throughput of Hugging Face `generate` (LLaMA-13B on an A100-40GB, 154.2 vs 6.4 requests per minute), and up to **3.5×** Hugging Face TGI (LLaMA-7B on an A10G with three outputs per request, 52.8 vs 15.0). Note that the two "up to" figures come from different setups.

vLLM's first big deployment, before it was even open-sourced, was LMSYS's Chatbot Arena and Vicuna demo: about **40,000 conversations a day**, served with **50% fewer GPUs** while handling **2–3× more requests per second**. Within months, Fireworks, Hugging Face TGI and NVIDIA's TensorRT-LLM all cited PagedAttention in their own docs.

## Other ways to buy batch size

Once you see serving as a memory problem, the other big optimizations of that era fall into place. Every one of them is a way to fit more sequences into the same GPU:

- **Grouped-query attention (GQA)** shares one key/value head between several query heads. Mistral 7B used one per four, cutting the KV cache to a quarter: by my arithmetic, ~0.5 GB per 4k-token sequence instead of ~2 GB. On Lacroix's H100 chart, Mistral 7B served about **1.3× the queries per second** of Llama 2 7B at human reading speed, and about 1.45× at maximum load. He credited GQA, though Mistral 7B also differs in other ways, such as sliding-window attention. A starker example: GPT-2 (124M parameters) uses one key/value head per query head and stores about **36 KB** of KV cache per token in FP16, while TinyLlama (1.1B parameters, 32 query heads sharing 4 key/value heads) stores about **22 KB**. The model with 9× fewer parameters needs 1.6× more cache per token. Parameter count tells you how much memory the weights take; the attention design tells you how fast users fill the rest.
- **Quantization.** INT8 halves the bytes per weight, so a memory-bound step reads half as much. His slide is candid that the theoretical 2× is "hard to reach": expect **about 1.5×** for INT8, with almost no loss of quality. INT4 halves it again, with some quality loss.
- **Sliding-window attention** limits how far back the model looks, so the KV cache becomes a fixed-size rotating buffer instead of growing forever.
- **Continuous batching** adds new requests to the batch at every step instead of waiting for a batch to finish, so the batch stays full.

## What changed since 2023

Lacroix flagged two gaps in the open-source servers of the time: long prompts processed in one go stalled everyone else's decoding, and Python overhead was large for small models. Both have since been addressed in vLLM, with **chunked prefill** and **CUDA graphs**. GPUs now have far more memory and bandwidth, and models increasingly use mixture-of-experts designs that read only part of their weights per token.

The core relationship is the same: a decode step reads the weights, more sequences per read means cheaper tokens, and memory limits how many sequences you can fit. [The next post](../llm-inference-economics/) puts prices on that.

## How I checked these numbers

The 2023 numbers come from the slides of the two talks, not just what was said. I transcribed both talks and then read the slides frame by frame, and in a few places they disagreed:

- The speaker said INT8 gives about 2×; his slide says about 1.5×, with 2× "hard to reach". I used the slide.
- He said Mistral 7B was ~1.5× faster than Llama 2 7B; his chart shows ~1.3× at reading speed and ~1.45× at maximum. I used the chart.
- His conclusion slide says Mistral 7B on an A10 served 12 queries per second, a million queries a day for $15. His own chart shows the A10 topping out around 4.6 queries per second; 12 matches his H100 curve instead. I left the $15 figure out. ([The economics post](../llm-inference-economics/) has what his charts do support.)

Values read from charts are approximate, to about one gridline.

The GPT-2 and TinyLlama cache sizes are my arithmetic from each model's `config.json` on Hugging Face (GPT-2: 12 layers × 768 dimensions; TinyLlama: 22 layers × 4 key/value heads × 64 dimensions), as 2 (keys and values) × layers × key/value width × 2 bytes. The comparison comes from Abi Aryan's [class Q&A](https://modelcraft.substack.com/p/student-questions-from-my-classroom).

## Caveats

- **Dated hardware and models.** Every absolute number above is from 2023. Use the ratios and the reasoning, not the figures.
- **Dense models.** The "read every weight on every step" argument is exact for dense models like Llama 2. Mixture-of-experts models read only the experts each token uses, which changes the arithmetic (see [the cluster post](../llm-inference-cluster/)).
- **Schematic charts.** The vLLM team's 13B throughput panel is a schematic, and I've drawn Lacroix's decode-step curves from his formula rather than from measurements.

## What I'd take from this

1. **Think of a GPU serving an LLM as a memory budget.** The weights are a fixed cost; everything left is batch capacity.
2. **Batch size is the cost lever.** Below the compute limit, more sequences per step are close to free.
3. **Every serving trick is a memory trick.** Paging, GQA, quantization, sliding windows and prefix sharing all buy batch size.
4. **Read the chart, not just the summary.** In two of the talks I used, the spoken numbers and the conclusion slide overstated what the data on the slides showed.

## Read next

[What an LLM token costs, and why speed costs more](../llm-inference-economics/) puts prices on all of this: why a faster tier costs more, and whether serving AI is profitable at today's prices.

## Credits

The ideas and numbers in this post are other people's work; the explanations and charts are mine. Every chart is redrawn from the numbers in these sources, and its footer says which.

- **Woosuk Kwon and Zhuohan Li** (UC Berkeley), ["Fast LLM Serving with vLLM and PagedAttention"](https://www.youtube.com/watch?v=5ZlavKF_98U), Ray Summit 2023 ([session page](https://raysummit23.anyscale.com/agenda/sessions/338)). Source of the 13B memory breakdown, the 20–40% and under-4% utilization figures, the June 2023 benchmarks and the Chatbot Arena deployment.
- **Woosuk Kwon, Zhuohan Li, Siyuan Zhuang, Ying Sheng, Lianmin Zheng, Cody Hao Yu, Joseph E. Gonzalez, Hao Zhang and Ion Stoica**, ["Efficient Memory Management for Large Language Model Serving with PagedAttention"](https://arxiv.org/abs/2309.06180), SOSP 2023. Source of PagedAttention itself, the 2–4× result, and the Alan Turing example my paging diagram is based on.
- **The vLLM team**, ["vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention"](https://vllm.ai/blog/2023-06-20-vllm), June 2023 launch post.
- **Timothée Lacroix** (Mistral AI), ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk), MLOps Community, October 2023 ([event page](https://home.mlops.community/home/videos/exploring-the-latencythroughput-and-cost-space-for-llm-inference)). Source of the decode-step arithmetic, B\* ≈ 400, the KV-cache sizing for Llama 7B, and the GQA, quantization and H100 results.
- **kipply**, [Transformer Inference Arithmetic](https://kipp.ly/transformer-inference-arithmetic/), which Lacroix credits as the basis for much of his arithmetic.
- **vLLM project**: [vllm-project/vllm](https://github.com/vllm-project/vllm).
- **Abi Aryan**, [class Q&A episode](https://modelcraft.substack.com/p/student-questions-from-my-classroom), GPU Engineering (Model Craft), July 2026, for the GPT-2 vs TinyLlama comparison; model configs from Hugging Face ([GPT-2](https://huggingface.co/openai-community/gpt2), [TinyLlama 1.1B](https://huggingface.co/TinyLlama/TinyLlama-1.1B-Chat-v1.0)).
