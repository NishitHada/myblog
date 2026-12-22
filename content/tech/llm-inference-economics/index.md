---
title: "LLM inference, part 2: why faster AI costs more"
date: 2026-12-21T01:10:00+05:30
weight: 30
draft: false
tags: ["LLM inference", "vLLM", "GPUs", "economics", "benchmarks"]
summary: "OpenAI now charges 2× for its Fast tier and 6× for Ultrafast. Open vLLM benchmarks show why: making each user faster cuts how many tokens a GPU produces, and below a point no amount of money buys more speed from a GPU."
---

This is part 2 of a three-part series on how LLMs are served. [Part 1](../llm-inference-memory/) explained why generating tokens is a memory problem: every decode step reads all of the model's weights, so the more sequences share that read, the cheaper each token gets. This post puts prices on that.

## TL;DR

- **Speed is now a product tier.** For GPT-6 Astra, OpenAI charges **$50** per million output tokens on Standard, **$100** on Fast and **$300** on Ultrafast, which it says is up to **6×** faster in the API.
- **Open benchmarks show the same curve.** Serving Llama 3.3 70B with vLLM on an H200, raising each user's speed from 30 to 100 tokens per second cut the GPU's total output from **2,581 to 798 tokens per second**, so each token cost **3.2×** more. On a B200 it was **3.6×**.
- **The reason is batch size.** A faster user gets a bigger share of each weight read, so fewer users share the cost.
- **There's a floor.** Even with one user, a GPU can't produce tokens faster than it can stream its weights from memory. Going faster than that takes speculative decoding or different hardware. OpenAI's Ultrafast preview runs on Cerebras chips and reaches up to 750 tokens per second.
- **Price per hour is the wrong number.** In a 2023 test by Mistral's CTO, an H100 cost 3.3× an A10 per hour and served about 3.3× the queries, so the cost per query came out the same.

## Speed as a product

OpenAI sells the same model at different speeds. Fast mode, formerly called priority processing, is "up to 2.5×" faster for GPT-5.6 Sol. Ultrafast, launched at DevDay in September 2026, generates tokens "up to 8× faster (300 tokens per second) in Codex and up to 6× in the API" for GPT-6 Astra. In ChatGPT, Ultrafast is limited to the $500-a-month Pro plan and eligible Enterprise and Edu plans.

![GPT-6 Astra price per million output tokens: $50 Standard, $100 Fast, $300 Ultrafast](openai-tiers.png)

Is this just pricing, or is speed genuinely more expensive to provide? OpenAI doesn't publish how it serves its models. But we can look at the same tradeoff on open models.

## The curve: speed per user vs tokens per GPU

[SemiAnalysis's InferenceX](https://inferencex.semianalysis.com/) benchmarks inference engines on real GPUs at a range of **interactivity** targets: how many tokens per second each user sees. For Llama 3.3 70B served by vLLM (8k-token prompts, 1k-token answers, runs from October 2025):

![Llama 3.3 70B on vLLM: as speed per user rises from 30 to 100 tokens per second, tokens per GPU fall from 2,581 to 798 on H200 and from 8,935 to 2,500 on B200, and cost per million tokens rises](cost-vs-speed.png)

| Speed per user | H200 tokens/s per GPU | H200 $ per 1M | B200 tokens/s per GPU | B200 $ per 1M |
|---:|---:|---:|---:|---:|
| 30 | 2,581 | $0.13 | 8,935 | $0.054 |
| 50 | 2,099 | $0.16 | 6,127 | $0.078 |
| 75 | 1,263 | $0.27 | 3,989 | $0.12 |
| 100 | 798 | $0.42 | 2,500 | $0.19 |

Costs assume a hyperscaler's cost of owning the GPU: $1.22 per hour for an H200 and $1.73 for a B200. The cost per token is simply the GPU's hourly price divided by the tokens it produces in an hour, so it moves exactly opposite to throughput:

- **H200:** 2,581 ÷ 798 = **3.2×** the cost per token, for 3.3× the speed per user.
- **B200:** 8,935 ÷ 2,500 = **3.6×**.

Two cautions about these figures. They're per million **total** tokens, input plus output, so they can't be compared with OpenAI's per-output-token prices. And they're for a 70B open model on vLLM, not for anything OpenAI runs. What carries over is the shape: past a point, every extra token per second for one user costs throughput for everyone.

## Why: amortization

[Part 1](../llm-inference-memory/) has the mechanism. A decode step has a fixed cost, reading every weight from memory, plus a cost that grows with each sequence in the batch.

- **Big batch:** the fixed cost is shared by many users. Cheap per token, but each step takes longer, so each user waits longer per token.
- **Small batch:** each step is quicker, so each user gets tokens sooner. But fewer users share the bill.

It's amortization, the same idea as fixed costs in any business. A fast tier buys a bigger share of the GPU.

## The floor: batch size 1

You can't keep buying speed by shrinking the batch. With a single user, a decode step still has to stream every weight from the GPU's memory (HBM). That sets a hard minimum on the time per token, however much you pay. Past that point there are two ways to go faster:

- **Do more per weight read.** Speculative decoding has a small, fast model guess several tokens ahead and the big model check them all in one pass. Each weight read can then produce more than one token. vLLM supports several variants.
- **Change where the weights live.** Cerebras builds one chip from a whole silicon wafer, with **44 GB** of on-chip SRAM and **21 PB/s** of memory bandwidth, according to Cerebras. Weights sit next to the compute instead of in external HBM. 44 GB is less than a large model needs, so big models are spread across several wafers. OpenAI's Ultrafast preview for GPT-5.6 Sol is "powered by Cerebras" and generates up to **750 output tokens per second**.

That's why the most expensive tier isn't simply a smaller batch on the same GPUs.

## Hardware: price per hour is the wrong number

The second lever is which GPU you buy. Timothée Lacroix's 2023 talk, ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk), includes a test that makes the point well. He served Mistral 7B with vLLM, untuned, on an A10 ($0.60 an hour in his example) and an H100 ($2.00), and measured queries per second against latency. At human reading speed, read from his chart:

![Mistral 7B at reading speed: the H100 costs 3.3× an A10 per hour, serves ~3.3× the queries per second, and comes out at about the same cost per million queries, around $44](a10-vs-h100.png)

- **A10:** ~3.8 queries per second → about **$44** per million queries.
- **H100:** ~12.7 queries per second → about **$44** per million queries.

The H100 cost 3.3× as much per hour and did 3.3× the work. The cost per query was a wash, and the H100 had far more headroom for latency and load. His advice still applies: benchmark the cheapest option first, step up only if it misses your target, and compare cost per query, not per hour. A 20-minute benchmark costs very little.

These are 2023 numbers on 2023 GPUs. In the InferenceX data above, a B200 produced **2.9–3.5×** the tokens of an H200 at the same per-user speed, for about 1.4× the hourly price. Newer hardware usually wins on cost per token, not just speed.

## Better software shifts the whole curve

Lacroix summarized the tradeoff as a plane, throughput against latency, with each serving setup a curve on it:

- **Faster hardware** shifts the whole curve toward more throughput and lower latency, but costs more per GPU-hour.
- **Better software** helps most at low latency and small batches, and less at very high throughput, where large batches already keep the GPU busy.

The InferenceX data shows how fast the software side moves. NVIDIA reported that software updates alone cut the cost per million tokens for gpt-oss-120b on B200 at 100 tokens per second per user by **5×** in two months, from $0.11 to $0.02 (with TensorRT-LLM, NVIDIA's own engine, not vLLM). Benchmarks from a year ago understate what today's software does.

## How I checked these numbers

- The InferenceX figures are from its per-model pages for Llama 3.3 70B on H200 and B200, runs dated 29 October 2025. I recomputed each cost from the throughput and the stated hourly price.
- The A10/H100 figures are read by eye from Lacroix's chart, to about ±0.3 queries per second. The cost per million queries is my arithmetic.
- OpenAI's prices are from its pricing page and service-tier docs as of December 2026.

## Caveats

- **Open models, not OpenAI's stack.** OpenAI doesn't say how it serves its models. The InferenceX curves show the same tradeoff on a 70B open model; they don't reveal OpenAI's costs or margins.
- **Total tokens vs output tokens.** InferenceX prices count input and output together. OpenAI prices output tokens separately and higher.
- **One workload.** 8k-token prompts and 1k-token answers. Shorter prompts or longer answers shift the numbers.
- **Dated.** The Lacroix figures are from 2023; the InferenceX runs from October 2025. Newer engine versions are faster.

## What I'd take from this

1. **Speed per user and cost per token are the same dial,** turned in opposite directions. Decide which speed your users actually need before you optimize for either.
2. **Human reading speed is a useful floor** for chat. Faster than people can read pays off in agents and code generation, where a program, not a person, is waiting on the output.
3. **Compare GPUs by cost per token at your speed target,** not by price per hour.
4. **The fastest tiers need different tricks,** like speculative decoding or wafer-scale chips, because a GPU can't stream its weights any faster.

## Credits

The data in this post comes from these sources; the charts are mine, redrawn from their numbers.

- **SemiAnalysis InferenceX** (formerly InferenceMAX): [Llama 3.3 70B on H200](https://inferencex.semianalysis.com/run/llama-3-3-70b-on-h200) and [on B200](https://inferencex.semianalysis.com/run/llama-3-3-70b-on-b200). Source of every throughput and cost-per-token figure for H200 and B200.
- **OpenAI**: [Fast mode](https://openai.com/api-fast-mode/), [Ultrafast mode guide](https://developers.openai.com/api/docs/guides/ultrafast-mode) and [Previewing Ultrafast](https://openai.com/index/previewing-ultrafast/). Source of the tier prices and speed claims.
- **Cerebras**: [WSE-3 specifications](https://cerebras.net/chip/).
- **NVIDIA**: [Blackwell leads on new SemiAnalysis InferenceMAX benchmarks](https://developer.nvidia.com/blog/nvidia-blackwell-leads-on-new-semianalysis-inferencemax-benchmarks). Source of the 5× software improvement figure.
- **Timothée Lacroix** (Mistral AI), ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk), MLOps Community, October 2023 ([event page](https://home.mlops.community/home/videos/exploring-the-latencythroughput-and-cost-space-for-llm-inference)). Source of the A10 vs H100 test and the throughput–latency plane.
