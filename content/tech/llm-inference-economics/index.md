---
title: "What an LLM token costs, and why speed costs more"
date: 2026-12-21T01:10:00+05:30
lastmod: 2026-12-30T12:00:00+05:30
weight: 30
draft: false
tags: ["LLM inference", "vLLM", "GPUs", "economics", "benchmarks"]
summary: "OpenAI now charges 2× for its Fast tier and 6× for Ultrafast. Open vLLM benchmarks show why: making each user faster cuts how many tokens a GPU produces, and below a point no amount of money buys more speed from a GPU. And at today's prices, serving a model is a good business: how good depends on how many tokens each GPU-hour produces."
---

This is the second of three posts on how LLMs are served. [The first](../llm-inference-memory/) explained why generating tokens is a memory problem: every decode step reads all of the model's weights, so the more sequences share that read, the cheaper each token gets. This post puts prices on that.

*Updated 28 December 2026: added [a section on whether serving AI is profitable](#so-is-serving-ai-profitable), and a note on where speculative decoding is heading. Updated 29 December 2026: added [why big batches still hit a memory wall](#the-catch-only-the-weights-are-shared) and [why output tokens cost more than input](#why-output-tokens-cost-more-than-input), plus how to read a GPU spec sheet for your workload, and what OpenRouter's State of AI 2026 report shows about caching and prices. Updated 30 December 2026: added Abi Aryan's [same-hour-of-rent comparison](#why-amortization) and her four workload shapes.*

## TL;DR

- **Speed is now a product tier.** For GPT-6 Astra, OpenAI charges **$50** per million output tokens on Standard, **$100** on Fast and **$300** on Ultrafast, which it says is up to **6×** faster in the API.
- **Open benchmarks show the same curve.** Serving Llama 3.3 70B with vLLM on an H200, raising each user's speed from 30 to 100 tokens per second cut the GPU's total output from **2,581 to 798 tokens per second**, so each token cost **3.2×** more. On a B200 it was **3.6×**.
- **The reason is batch size.** A faster user gets a bigger share of each weight read, so fewer users share the cost. Only the weights are shared, though: each user's KV cache is read separately, so even large batches stay limited by memory bandwidth.
- **Output tokens cost more than input for the same reason.** A prompt is read in one parallel pass; every output token needs its own pass through memory. GPT-5.4 mini charges **6×** more for output than input.
- **There's a floor.** Even with one user, a GPU can't produce tokens faster than it can stream its weights from memory. Going faster than that takes speculative decoding or different hardware. OpenAI's Ultrafast preview runs on Cerebras chips and reaches up to 750 tokens per second.
- **Price per hour is the wrong number.** In a 2023 test by Mistral's CTO, an H100 cost 3.3× an A10 per hour and served about 3.3× the queries, so the cost per query came out the same.
- **Caching moved prices more than price cuts did.** On OpenRouter, the average price per token fell 84% in 2026; prompt caching explains the biggest share of that, cheaper successor models almost none.
- **Serving is profitable; tokens per GPU-hour decide how profitable.** A rough estimate puts a dense 70B model on four A100s at about **$1 per million output tokens**, against list prices of **$4.50** and up. Cache hits, idle hours and the speed tier move that number more than the hardware price does.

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

[The memory post](../llm-inference-memory/) has the mechanism. A decode step has a fixed cost, reading every weight from memory, plus a cost that grows with each sequence in the batch.

- **Big batch:** the fixed cost is shared by many users. Cheap per token, but each step takes longer, so each user waits longer per token.
- **Small batch:** each step is quicker, so each user gets tokens sooner. But fewer users share the bill.

It's amortization, the same idea as fixed costs in any business. A fast tier buys a bigger share of the GPU.

Abi Aryan's August 2026 lecture ["AI Inferencing and System Design Patterns"](https://www.youtube.com/watch?v=gOsDddG67yc) shows the upper bound on that sharing. She takes one hour of an 8×H100 node, about $20, and divides it by how many users were in the batch when your request arrived. At batch 1 the node produced 57 tokens a second, or **$97.22** per million output tokens; at batch 256, 14,680 tokens a second, or **$0.38**. Same model, same hardware, same hour: a 256× difference from occupancy alone. Her numbers assume each user's speed holds as the batch grows, so they're the ideal case. The measured InferenceX data above, which includes the slowdown, shows a 3.2× spread over the speeds people actually buy. Either way, your cheapest hour and your most expensive hour run on the same infrastructure.

### The catch: only the weights are shared

Amortization covers the weights, not the KV cache. Each sequence has its own cache, and every decode step reads all of it. As the batch grows, those reads grow with it, so a big batch doesn't turn decode into a compute problem; it stays a memory-bandwidth problem. Researchers at the Barcelona Supercomputing Center and IBM profiled this at the GPU level in ["Mind the Memory Gap"](https://arxiv.org/abs/2503.08311) (IEEE CLOUD 2025): past a certain batch size, throughput plateaus, especially for smaller models, with DRAM bandwidth saturated and most of the GPU's compute unused. The usual explanation, that large batches become compute-bound, didn't hold in their measurements.

Google DeepMind's ["How to Scale Your Model"](https://jax-ml.github.io/scaling-book/inference/) shows why from first principles. The weight matrices reach good arithmetic intensity because many batch items reuse each weight. Attention during generation doesn't: each sequence brings its own keys and values, so the work done per byte loaded stays at about one, whatever the batch size. In the book's words, attention during generation is "basically always memory bandwidth-bound".

Long contexts make this worse, because each sequence's cache is bigger. It's one more reason the agents in [the cluster post](../llm-inference-cluster/), with prompts in the tens of thousands of tokens, can't simply be batched cheaply.

## Why output tokens cost more than input

Price pages split tokens into input and output, and output costs more. GPT-5.4 mini charges **$0.75** per million input tokens and **$4.50** per million output tokens: **6×**. The gap follows the two phases from [the memory post](../llm-inference-memory/). Prefill reads the whole prompt in one parallel pass, which keeps the GPU's compute busy. Decode makes one pass per output token, and each pass streams the weights and the KV cache from memory.

For a single request, the gap is much wider than 6×. Abi Aryan [measured](https://modelcraft.substack.com/p/the-biggest-mistake-ai-engineers) TinyLlama on an NVIDIA T4: reading a 1,205-token prompt took about 530 ms, roughly 0.44 ms per token, while each output token took 110–170 ms. Her setup looks unoptimized (a T4's memory bandwidth allows far faster decoding of a 1.1B model), so take the direction, not the ratio. What narrows the gap on a busy server is batching: each decode step's weight read is shared by many users. That's how output can be priced at a few times input rather than hundreds of times. Across all traffic on OpenRouter in 2026, an uncached input token cost the user about **8×** a cached one on average, and an output token about **28×**; that puts output at roughly 3.5× uncached input.

The same split tells you where latency comes from. A short prompt with a long answer spends nearly all its time in decode; a long prompt with a short answer, as in RAG, spends a growing share in prefill before the first token appears.

## The floor: batch size 1

You can't keep buying speed by shrinking the batch. With a single user, a decode step still has to stream every weight from the GPU's memory (HBM). That sets a hard minimum on the time per token, however much you pay. The ceiling is simple division: an H100 SXM streams **3.35 TB/s**, and a 70B model at FP8 is about 70 GB, so one user can't get more than about **48 tokens per second** from it, before the KV cache is even counted. Past that point there are two ways to go faster:

- **Do more per weight read.** Speculative decoding has a small, fast model guess several tokens ahead and the big model check them all in one pass. Each weight read can then produce more than one token. vLLM supports several variants. Rob Shaw, a vLLM and llm-d maintainer at Red Hat, said in June 2026 that speculative decoding is "where quantization was like a year and a half ago": used by the leading companies today, and mainstream within about a year.
- **Change where the weights live.** Cerebras builds one chip from a whole silicon wafer, with **44 GB** of on-chip SRAM and **21 PB/s** of memory bandwidth, according to Cerebras. Weights sit next to the compute instead of in external HBM. 44 GB is less than a large model needs, so big models are spread across several wafers. OpenAI's Ultrafast preview for GPT-5.6 Sol is "powered by Cerebras" and generates up to **750 output tokens per second**.

That's why the most expensive tier isn't simply a smaller batch on the same GPUs.

## Hardware: price per hour is the wrong number

The second lever is which GPU you buy. Timothée Lacroix's 2023 talk, ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk), includes a test that makes the point well. He served Mistral 7B with vLLM, untuned, on an A10 ($0.60 an hour in his example) and an H100 ($2.00), and measured queries per second against latency. At human reading speed, read from his chart:

![Mistral 7B at reading speed: the H100 costs 3.3× an A10 per hour, serves ~3.3× the queries per second, and comes out at about the same cost per million queries, around $44](a10-vs-h100.png)

- **A10:** ~3.8 queries per second → about **$44** per million queries.
- **H100:** ~12.7 queries per second → about **$44** per million queries.

The H100 cost 3.3× as much per hour and did 3.3× the work. The cost per query was a wash, and the H100 had far more headroom for latency and load. His advice still applies: benchmark the cheapest option first, step up only if it misses your target, and compare cost per query, not per hour. A 20-minute benchmark costs very little.

The shape of your workload also tells you which line of the spec sheet matters. Prompt-heavy work, like RAG with ten pages of context and a one-paragraph answer, spends most of its time in prefill, which is limited by compute, so look at FLOPS. Answer-heavy work, like chat that streams paragraphs from a short prompt, spends its time in decode, so look at memory bandwidth. Abi Aryan's [class Q&A](https://modelcraft.substack.com/p/student-questions-from-my-classroom) makes this point well.

Aryan's lecture sorts workloads into four shapes, each bounded by something different. High-concurrency chat (short prompts, short answers) is bounded by decode bandwidth and wants the biggest batch it can hold. Long-context RAG (4k–100k-token prompts) is bounded by prefill compute and time to first token. Agentic multi-turn work (10k–100k tokens of shared prefix, many turns) is bounded by prefix-cache hit rate, because it re-sends the same 20k tokens every turn. Batch and offline jobs are bounded by tokens per dollar and nothing else. Her point: nobody runs just one, and a shared cluster usually serves three that want opposite things from every part of the stack.

These are 2023 numbers on 2023 GPUs. In the InferenceX data above, a B200 produced **2.9–3.5×** the tokens of an H200 at the same per-user speed, for about 1.4× the hourly price. Newer hardware usually wins on cost per token, not just speed.

## Better software shifts the whole curve

Lacroix summarized the tradeoff as a plane, throughput against latency, with each serving setup a curve on it:

- **Faster hardware** shifts the whole curve toward more throughput and lower latency, but costs more per GPU-hour.
- **Better software** helps most at low latency and small batches, and less at very high throughput, where large batches already keep the GPU busy.

The InferenceX data shows how fast the software side moves. NVIDIA reported that software updates alone cut the cost per million tokens for gpt-oss-120b on B200 at 100 tokens per second per user by **5×** in two months, from $0.11 to $0.02 (with TensorRT-LLM, NVIDIA's own engine, not vLLM). Benchmarks from a year ago understate what today's software does.

## So is serving AI profitable?

Everything above is about cost. In June 2026, Sean Goedecke put it next to price in ["AI inference is obviously profitable"](https://www.seangoedecke.com/ai-inference-is-obviously-profitable/). His estimate is deliberately rough, but the arithmetic holds up when I redo it:

| Item | Assumption | Cost per hour |
|---|---|---:|
| Hardware | 4 A100s at ~$20k each, used for 5 years | ~$1.83 |
| Power | 4 × 400 W at the 2025 US industrial average, 8.62¢/kWh | ~$0.14 |
| Cooling | Assumed to cost as much as power | ~$0.14 |
| **Total** | | **~$2.10** |

At his figure of about **2 million output tokens an hour** for a dense 70B model on those four GPUs, that's roughly **$1 per million output tokens**. OpenAI's GPT-5.4 mini sells output at **$4.50** per million, and its stronger models cost several times more. The InferenceX costs earlier in this post, on newer GPUs, are lower still, though they count input and output tokens together, so they're a rough check rather than a like-for-like comparison.

The hourly cost is the solid part of that estimate. The fragile part is the number it's divided by, **tokens per GPU-hour**, and that's the part this series is about:

- **Batch size.** One weight read is shared by every sequence in the batch (each sequence's KV cache is not), and batch size is capped by KV-cache memory ([the memory post](../llm-inference-memory/)). Agents that send 80,000-token prompts don't get a chat model's batch size.
- **Input tokens.** The estimate counts output only, but agents send far more tokens in than they get back. What makes them affordable is prefix caching: GPT-5.4 mini bills cached input at **$0.075** per million, a tenth of the normal **$0.75**. A provider's cache hit rate is part of its margin, which is why [the cluster post](../llm-inference-cluster/) spends so long on cache-aware routing.
- **Idle hours.** Traffic has peaks and troughs, and latency targets need headroom, so no GPU runs flat out all day. Providers sell the troughs: OpenAI's Batch API costs **50%** less than its synchronous API, and DeepSeek charges **half price off-peak**.
- **Speed.** A faster tier means smaller batches and fewer tokens per GPU, as the curve above shows.

A year of real traffic shows how big the cache lever is. OpenRouter's [State of AI 2026](https://openrouter.ai/state-of-ai/2026) report found that the average price per million paid tokens on its platform fell **84%** from January to November 2026, from $0.88 to $0.14. List-price cuts weren't the main reason. By its breakdown, **prompt caching** accounted for 33 percentage points of the decline (the cached share of paid input rose from 28% to 85%), traffic moving to cheaper open-weight models for 28, a more input-heavy mix for 16, and cheaper successor models for just 3. Agents drive that input-heavy mix: they sent **94** input tokens per output token by November, against about 8 for human users. The same report shows that serving is not a commodity even for identical weights: 50 providers served one DeepSeek model at prices **17×** apart, and OpenRouter now routes by an effective cost that counts cache hits, speed and reliability, not by sticker price.

What the arithmetic doesn't say is that AI labs are profitable. A margin on serving still has to pay for training, and Goedecke says as much. The best-known margin figure, DeepSeek's **545%** cost-profit ratio from February 2025, was explicitly theoretical: [DeepSeek's own write-up](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) priced every token at R1 rates and said actual revenue is substantially lower, because V3 is cheaper, web and app use is free, and off-peak discounts apply.

## How I checked these numbers

- The InferenceX figures are from its per-model pages for Llama 3.3 70B on H200 and B200, runs dated 29 October 2025. I recomputed each cost from the throughput and the stated hourly price.
- The A10/H100 figures are read by eye from Lacroix's chart, to about ±0.3 queries per second. The cost per million queries is my arithmetic.
- OpenAI's prices are from its pricing page and service-tier docs as of December 2026. GPT-5.4 mini's prices and the Batch API discount are from OpenAI's model, pricing and Batch pages, checked on 28 December 2026.
- In the profitability section, I redid Goedecke's arithmetic: 4 × 0.4 kW × 8.62¢ ≈ 14¢ an hour for power, and $80,000 over 5 years ≈ $1.83 an hour. I couldn't trace his 2 million tokens an hour to a benchmark; it looks conservative next to the InferenceX H100 and H200 figures. DeepSeek's off-peak pricing and its 545% figure are from DeepSeek's own pages, checked on 28 December 2026.

- The "Mind the Memory Gap" findings are from the paper's abstract and results on arXiv, opened on 29 December 2026. DeepMind's attention argument is from the inference chapter of "How to Scale Your Model", opened on 29 December 2026. The H100 SXM's 3.35 TB/s is from NVIDIA's H100 page; 3.35 TB/s ÷ ~70 GB ≈ 48 is my arithmetic. Aryan's TinyLlama figures are from her July 2026 write-up of a talk; I didn't rerun them, and I checked her decode rate against the T4's 320 GB/s bandwidth: a 1.1B model in FP16 is about 2.2 GB, which allows roughly 7 ms per token.
- The OpenRouter figures are from its State of AI 2026 report, read in full on 29 December 2026. The 3.5× output-to-uncached-input ratio is my arithmetic (28 ÷ 8).

- Aryan's same-hour figures are from her lecture slide. They're internally consistent: 57 tokens/s × $97.22 per million and 14,680 tokens/s × $0.38 per million both come to about $20 an hour for the node, and 14,680 ÷ 57 ≈ 256, which is why I call them the ideal case.

## Caveats

- **Open models, not OpenAI's stack.** OpenAI doesn't say how it serves its models. The InferenceX curves show the same tradeoff on a 70B open model; they don't reveal OpenAI's costs or margins.
- **Total tokens vs output tokens.** InferenceX prices count input and output together. OpenAI prices output tokens separately and higher.
- **One workload.** 8k-token prompts and 1k-token answers. Shorter prompts or longer answers shift the numbers.
- **Dated.** The Lacroix figures are from 2023; the InferenceX runs from October 2025. Newer engine versions are faster.
- **The profitability estimate is rough.** It leaves out host servers, networking, data-center space and staff, assumes full utilization and a 5-year GPU life (both debatable), and uses a dense 70B model as a stand-in for frontier models whose sizes aren't public.

## What I'd take from this

1. **Speed per user and cost per token are the same dial,** turned in opposite directions. Decide which speed your users actually need before you optimize for either.
2. **Human reading speed is a useful floor** for chat. Faster than people can read pays off in agents and code generation, where a program, not a person, is waiting on the output.
3. **Compare GPUs by cost per token at your speed target,** not by price per hour.
4. **The fastest tiers need different tricks,** like speculative decoding or wafer-scale chips, because a GPU can't stream its weights any faster.
5. **Track tokens per GPU-hour and cache hit rate like business metrics.** The hardware bill is roughly fixed; those two numbers decide the margin.

## Read next

[From one LLM server to a cluster](../llm-inference-cluster/) moves from one GPU to many: vLLM in production at Amazon, LinkedIn, Meta and Roblox, and how llm-d keeps each request near its KV cache. That's where the cache hit rates in this post's margin come from.

## Credits

The data in this post comes from these sources; the charts are mine, redrawn from their numbers.

- **Abi Aryan**, ["AI Inferencing and System Design Patterns: Key Lessons and Takeaways"](https://www.youtube.com/watch?v=gOsDddG67yc), public lecture, 28 August 2026. Source of the same-hour-of-rent comparison and the four workload shapes.
- **SemiAnalysis InferenceX** (formerly InferenceMAX): [Llama 3.3 70B on H200](https://inferencex.semianalysis.com/run/llama-3-3-70b-on-h200) and [on B200](https://inferencex.semianalysis.com/run/llama-3-3-70b-on-b200). Source of every throughput and cost-per-token figure for H200 and B200.
- **OpenAI**: [Fast mode](https://openai.com/api-fast-mode/), [Ultrafast mode guide](https://developers.openai.com/api/docs/guides/ultrafast-mode) and [Previewing Ultrafast](https://openai.com/index/previewing-ultrafast/). Source of the tier prices and speed claims.
- **Cerebras**: [WSE-3 specifications](https://cerebras.net/chip/).
- **NVIDIA**: [Blackwell leads on new SemiAnalysis InferenceMAX benchmarks](https://developer.nvidia.com/blog/nvidia-blackwell-leads-on-new-semianalysis-inferencemax-benchmarks). Source of the 5× software improvement figure.
- **Timothée Lacroix** (Mistral AI), ["Exploring the Latency/Throughput & Cost Space for LLM Inference"](https://www.youtube.com/watch?v=mYRqvB1_gRk), MLOps Community, October 2023 ([event page](https://home.mlops.community/home/videos/exploring-the-latencythroughput-and-cost-space-for-llm-inference)). Source of the A10 vs H100 test and the throughput–latency plane.
- **Sean Goedecke**, ["AI inference is obviously profitable"](https://www.seangoedecke.com/ai-inference-is-obviously-profitable/), June 2026. Source of the A100 cost estimate.
- **OpenAI**: [GPT-5.4 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini), [API pricing](https://developers.openai.com/api/docs/pricing) and [Batch API](https://developers.openai.com/api/docs/guides/batch). Source of the cached-input price and the 50% batch discount.
- **DeepSeek**: [API pricing](https://api-docs.deepseek.com/quick_start/pricing) (off-peak rates) and the [V3/R1 inference system overview](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md) (the 545% figure).
- **U.S. Energy Information Administration**: [Electricity prices](https://www.eia.gov/energy_in_brief/electricity/prices-and-factors-affecting-prices.php). Source of the 2025 industrial average.
- **Pol G. Recasens, Ferran Agullo and colleagues** (Barcelona Supercomputing Center and IBM), ["Mind the Memory Gap: Unveiling GPU Bottlenecks in Large-Batch LLM Inference"](https://arxiv.org/abs/2503.08311), IEEE CLOUD 2025. Source of the large-batch memory-bound finding.
- **OpenRouter** (Peter Walker), [State of AI 2026](https://openrouter.ai/state-of-ai/2026), December 2026. Source of the cached/uncached/output price ratios, the 84% price decline and its breakdown, the input-to-output ratios and the 17× provider price range. Figures are OpenRouter's own blended effective rates on its platform, not the whole market.
- **Jacob Austin, Sholto Douglas, Roy Frostig and colleagues** (Google DeepMind), ["How to Scale Your Model"](https://jax-ml.github.io/scaling-book/), 2025, chapter ["All About Transformer Inference"](https://jax-ml.github.io/scaling-book/inference/). Source of the attention arithmetic-intensity argument.
- **NVIDIA**: [H100 specifications](https://www.nvidia.com/en-us/data-center/h100/) (3.35 TB/s HBM bandwidth on the SXM part).
- **Abi Aryan**, ["The Biggest Mistake AI Engineers Make About Inference"](https://modelcraft.substack.com/p/the-biggest-mistake-ai-engineers), GPU Engineering (Model Craft), July 2026. Source of the TinyLlama prefill and decode timings. Also her AI-voiced [class Q&A episode](https://modelcraft.substack.com/p/student-questions-from-my-classroom), July 2026, for the spec-sheet framing.
- **Rob Shaw** (Red Hat) with Alexa Griffith, ["How vLLM and llm-d Changed AI Inference"](https://www.youtube.com/watch?v=p6R_EeLheA4), Alexa's Input, 1 June 2026. Source of the speculative-decoding outlook.
