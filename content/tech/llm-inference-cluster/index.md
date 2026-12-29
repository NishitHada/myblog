---
title: "From one LLM server to a cluster"
date: 2026-12-21T01:20:00+05:30
lastmod: 2026-12-29T12:00:00+05:30
weight: 40
draft: false
tags: ["LLM inference", "vLLM", "llm-d", "Kubernetes", "distributed systems"]
summary: "What vLLM looks like in production at Amazon, LinkedIn, Meta and Roblox, why ordinary Kubernetes load balancing wastes its strengths, and how llm-d's 'well-lit paths' (cache-aware routing, prefill/decode split, KV cache tiering, wide expert parallelism) make a cluster of vLLM servers act like one, plus the layers growing around it: flow control, gateways and model routing."
---

This is the last of three posts on how LLMs are served. [The first](../llm-inference-memory/) showed that serving is a memory problem; [the second](../llm-inference-economics/) showed what that does to the cost of speed. Both were about a single server. Real services run hundreds or thousands of them, and that turns inference into a distributed-systems problem.

*Updated 28 December 2026: added what Rob Shaw, one of the llm-d maintainers, said in a June 2026 podcast about agents, flow control, [the gateway layer above the cluster](#above-the-cluster-gateways-and-model-routing) and prefill/decode hardware. Updated 29 December 2026: added how long agent sessions hold KV cache, with a worked example, and what agents leave idle while they wait on tools, and figures from OpenRouter's State of AI 2026 report on agent traffic and cache rates.*

## TL;DR

- **vLLM runs at real scale.** Amazon served its Rufus shopping assistant on tens of thousands of AWS Trainium chips with vLLM for Prime Day. LinkedIn reports thousands of hosts and 50+ GenAI features. Meta runs vLLM with prefill and decode on separate hosts for production traffic. Roblox processes over a billion tokens a week.
- **Ordinary load balancing assumes requests are fast, uniform and cheap.** LLM requests are none of those: a slide in Red Hat's llm-d talk puts them at **6–9 orders of magnitude** more expensive per request than typical web requests.
- **llm-d** is a Kubernetes-native layer that routes requests to the vLLM pod most likely to already hold their context, and packages the patterns big AI labs use into "well-lit paths": four in the talk this post draws on, ten in the current docs.
- **Splitting prefill and decode is a tradeoff, not a free win.** On gpt-oss-20b, it gave ~20% lower latency and ~25% more throughput per GPU in the middle of the range, but lost at the lowest per-user speeds.
- **Agents make cache-aware routing urgent.** Shaw puts the average agentic prompt at about **80,000 tokens**, with over **90%** reusable from cache in theory. OpenRouter's traffic backs him up: in October 2026 the average agentic request carried **86,200 tokens**, and agents read **91%** of their input from cache by November. Above llm-d, companies are adding gateways that route across clusters and between models; inside it, flow control queues requests by priority.

## vLLM in production

Public numbers from companies running vLLM:

| Company | What they run | Scale they've published |
|---|---|---|
| **Amazon** | Rufus shopping assistant | Tens of thousands of AWS Trainium chips for Prime Day; vLLM spread across multiple nodes per model replica |
| **LinkedIn** | 50+ GenAI features, incl. Hiring Assistant | Thousands of hosts; thousands of queries per second at under 600 ms p95 latency (as summarized from LinkedIn's engineering blog) |
| **Meta** | Production LLM traffic | Prefill/decode split on vLLM; beat Meta's internal stack on time to first token and time between tokens |
| **Roblox** | AI Assistant | Over 1 billion tokens a week; vLLM as primary inference engine |

None of them publish requests per second for their whole fleet, or their largest cluster size. What they do publish is how they built it, and the designs have a lot in common.

**Amazon: one model across several machines.** Rufus's model was too big for one Trainium node, so the team built a leader/follower setup in vLLM. The leader runs the scheduler and continuous batching; followers each run part of the model. Inputs go from leader to followers over the CPU network, while tensor traffic between chips uses AWS's high-speed fabric (EFA). Nodes are grouped into cells that are upgraded one at a time, placed by network proximity, and watched by a proxy that routes traffic away from unhealthy nodes.

**Meta: reading and writing on separate machines.** Prefill (reading the prompt) needs compute; decode (writing the answer) needs memory bandwidth. Meta runs them on separate hosts and streams the KV cache between them over parallel TCP connections, because one stream couldn't fill the link. Sticky routing, which sends a session's requests to the same prefill host, reached a **40–50% prefix-cache hit rate** while keeping GPU memory **90% full**.

**DeepSeek-style models: experts across nodes.** Mixture-of-experts models such as DeepSeek V3 have hundreds of experts. With wide expert parallelism, vLLM spreads them across GPUs on many nodes and routes each token to its experts with all-to-all communication. Community benchmarks on an H200 cluster over InfiniBand reached **2,200 tokens per second per GPU**.

If you've built distributed systems, these are familiar ideas: sharding, leader/follower, locality-aware placement, rolling upgrades, health checks, cache affinity. Same fundamentals, new workload.

## Why round-robin doesn't work

Kubernetes already knows how to scale a service: run replicas, put a load balancer in front, spread requests evenly. That works because HTTP requests are, in the words of Robert Shaw's talk ["Distributed inference with llm-d's well-lit paths"](https://www.youtube.com/watch?v=_xAXb70d4-0) (Red Hat AI), **fast, uniform and cheap**. His slide puts numbers on the difference: typical microservices handle **3–4 orders of magnitude more requests per second**, and an LLM request is **6–9 orders of magnitude more expensive**.

LLM requests break all three assumptions:

- **Slow.** A 1,000-token answer takes 1,000 sequential decode steps. One request can run for over a minute.
- **Uneven.** A short question with a long answer and a 50-page RAG prompt with a one-line answer load the GPU completely differently.
- **Stateful.** Chat turns and agent tool calls resend the same growing context again and again. A replica that already holds that context in its KV cache can skip recomputing it; any other replica can't.

Round-robin ignores all three. It sends your next chat turn to a random replica that has never seen the conversation, and it keeps sending work to a replica that just got stuck with a giant prompt.

## llm-d: an LLM-aware layer for Kubernetes

[llm-d](https://llm-d.ai/docs) is an open-source, Kubernetes-native framework for running a cluster of model servers, usually vLLM (its docs say it also runs SGLang). It was founded by Red Hat, Google Cloud, IBM Research, CoreWeave and NVIDIA, and is now a CNCF Sandbox project. It doesn't replace vLLM. vLLM still runs each server; llm-d decides which server gets which request, and how the servers are arranged.

![A client request goes to a Kubernetes gateway, which asks the inference scheduler (EPP) which vLLM pod to use; the scheduler picks the pod that already holds the prompt's prefix; optional prefill and decode pods exchange KV cache over RDMA; evicted KV blocks spill to CPU RAM and shared storage, tracked by a cluster-wide index](llm-d-flow.png)

It plugs into Kubernetes' standard **Gateway API**. A request reaches the gateway (Envoy, for example), which asks llm-d's **inference scheduler**, the endpoint picker (EPP), where to send it. Google's GKE Inference Gateway uses the same scheduler; Google describes it as weighing real-time KV-cache hit rates, in-flight requests and queue depth.

The llm-d team calls its patterns **well-lit paths**: the techniques large labs use to serve models, packaged so others can use them. Robert Shaw's talk covers four, described below. The project has added more since: the [current docs](https://llm-d.ai/docs) (v1.1) list ten, including routing by predicted latency, a tiered prefix cache, peer-to-peer prefix-cache sharing and multimodal serving, plus guides for specific models such as DeepSeek and Qwen. Each comes with a recipe and benchmarks against a baseline setup.

### 1. Intelligent scheduling

- **Prefix-aware routing.** The scheduler keeps track of which pod holds which prompt prefixes, either from KV-cache events that vLLM streams to it or from an approximate prefix tree. A request goes to the pod that can skip the most prefill.
- **Load-aware routing.** It also scrapes each pod's metrics (requests waiting, requests running, KV-cache usage) so that one unlucky long prompt doesn't turn a pod into a hotspot.

The slides promise a "dramatic" increase in prefix-cache hit rate but give no number. For a measured figure, Meta's sticky routing above reached 40–50%.

Agents show why this matters. Each tool call in an agent's loop is a new request that resends the whole conversation. In a June 2026 podcast, Rob Shaw (the same Robert Shaw) put the average agentic prompt at about **80,000 tokens**, with over **90%** of each prompt reusable from cache in theory. Spread those requests round-robin over a hundred pods and nearly every one recomputes a prompt that another pod already holds.

OpenRouter's [State of AI 2026](https://openrouter.ai/state-of-ai/2026) report, which covers 3.13 quadrillion tokens sent through its API between December 2025 and November 2026, shows the same picture from real traffic. It classifies each API key as agentic or human by how it behaves (tool-call rate, turns, gaps between requests). In October, the average agentic request carried **86,200 tokens** against about **3,500** for human keys, agentic conversations averaged **112 turns** against 6, and agents used a tool in **80%** of requests. By November, agentic keys sent **79%** of all tokens. The cache numbers show what providers did about it: the share of agentic input read from cache rose from **55%** to **91%** over the year, while human keys only went from 20% to 27%. Among providers serving open-weight models with meaningful agentic traffic, the median cache rate reached 91%; one vLLM-based provider, Inferact, hit 96%.

Agents also hold memory for longer. A chat request finishes in seconds; an agent session can run for minutes, and its KV cache stays worth keeping the whole time. Little's law from queueing theory sizes the problem: the number of sessions alive at once is roughly how often sessions start times how long each one lasts. As an illustration, ten new agent sessions a second, each running for two minutes, means about **1,200** sessions alive at once, each with tens of thousands of tokens of cache the cluster would rather keep than recompute. Abi Aryan makes the same point in ["The $27k Weekend"](https://modelcraft.substack.com/p/the-27k-weekend-why-your-agent-ooms): plan agents as stateful workflows rather than API calls, and measure cost per completed task, retries included, not per request.

There's a second cost hiding in the same loop. While an agent waits for a web search or a code run, the work has left the GPU for the CPU and the network. On OpenRouter the median gap between an agent's requests was **8.5 seconds** (47 seconds for human keys), so that's how long its cache has to survive to be useful. On a deployment dedicated to that agent, the GPU simply idles: Aryan's [class Q&A](https://modelcraft.substack.com/p/student-questions-from-my-classroom) calls this stranded compute, and notes that agent workloads are often limited by tools and I/O rather than by the GPU. On a shared server, continuous batching hands the slot to other users, and the question becomes whether the agent's cache is still there when it comes back. That's decided by prefix caching and by the cache-aware scheduler above.

- **Flow control.** When every pod is saturated, better routing can't help. llm-d's flow control holds requests at the scheduler instead of piling them onto busy pods, and releases them by priority: premium traffic first, best effort last. That lets several teams share one pool of GPUs instead of each running its own endpoint. Shaw described evicting low-priority requests that are already running as the next step.

### 2. Prefill/decode disaggregation

Prefill is limited by compute and decode by memory bandwidth, so llm-d can run them on separate, differently tuned pods: for example, more tensor parallelism for decode and less for prefill. A request then flows like this:

1. The scheduler decides to use the split and picks a decode pod and a prefill pod.
2. A sidecar on the decode pod coordinates the handoff.
3. The prefill pod processes the prompt and returns metadata describing where its KV cache is.
4. The decode pod pulls the KV cache directly from the prefill GPU's memory using NIXL, NVIDIA's transfer library, over RDMA (InfiniBand, RoCE or TCP), with zero copies and no CPU in the path.
5. The decode pod generates the answer.

Does it pay off? The talk's benchmark, for gpt-oss-20b with 4,000-token prompts and 400-token answers:

![Tokens per GPU against speed per user for one pool vs separate prefill and decode pods: the split is ~25% higher in the middle of the range but lower at the slowest speed](pd-pareto.png)

The slide's headline is "**~20% latency improvement in key concurrency ranges**". Its annotation shows the same thing as throughput: at around 100 tokens per second per user, the split setup produced about **25% more tokens per GPU** while also being faster per user. But at the slowest per-user speed on the chart, the single pool produced more tokens per GPU (about 2,190 vs 1,910). The split setup also used a specific layout, one decode instance with 4-way tensor parallelism and four prefill instances with none, and different layouts will land in different places.

(The speaker said "20 to 40%" aloud. I've used the slide's numbers.)

The split is now reaching the hardware. Because prefill wants compute and decode wants memory bandwidth, vendors are pairing different chips. AWS announced in March 2026 that it would run prefill on Trainium and decode on Cerebras CS-3 systems. NVIDIA goes a step further: in its Vera Rubin racks, the GPUs keep prefill and decode's attention, while Groq LPUs, built on on-chip SRAM, take decode's feed-forward layers.

### 3. KV cache management

By default, vLLM keeps KV caches in GPU memory and throws the least recently used ones away when it runs out. The next request that needed them has to recompute its prompt. But GPU servers usually have far more **CPU RAM** than vLLM uses. So vLLM can spill evicted KV blocks to CPU RAM instead, and load them back when needed, which is much cheaper than recomputing. llm-d adds a cluster-wide index of what lives where, and optionally a shared remote storage tier. The speaker expects the CPU-RAM tier to be on in nearly every deployment; remote storage is for more specialized cases.

### 4. Wide expert parallelism

For mixture-of-experts models, attention runs data-parallel (each GPU handles its own requests) while the experts are spread across GPUs: each token is **dispatched** to the GPUs holding its experts and the results **combined** back. Two optimizations make this work at scale:

- **Expert-parallel load balancing (EPLB):** some experts are far more popular than others, so hot experts are replicated and the placement is periodically rebalanced.
- **Dual-batch overlap:** each batch is split in two so that one half's network transfers overlap with the other half's computation. (The diagram in the talk is DeepSeek's own published profile.)

llm-d deploys these multi-node vLLM instances with Kubernetes' LeaderWorkerSet.

### Which paths do you need?

Not every deployment needs every path. Wide expert parallelism is for DeepSeek-class models across many nodes. Prefill/decode splitting adds complexity in exchange for performance on prefill-heavy workloads. But smart routing and KV-cache management help, in the speaker's words, "even for serving a 0.5 billion parameter model".

Shaw's rule of thumb in the podcast is simpler still: once you run more than one replica, start with prefix- and load-aware routing (the docs call it the "optimized baseline"), and keep prefill/decode splitting and wide expert parallelism for your largest workloads.

## Above the cluster: gateways and model routing

llm-d works inside one Kubernetes cluster. Large companies run models in several data centers and clouds, so another layer is forming in front of it: a gateway that handles authentication, token accounting, rate limits and failover across clusters.

The feature Shaw says comes up in nearly every customer meeting is **semantic routing**: sending easy queries to a small, cheap model and hard ones to a frontier model. It moves the choice of model from each application team to the infrastructure team, much as load balancing once moved the choice of server.

The cache still matters at this level. The podcast's host, Alexa Griffith, described running a model in two Google Cloud clusters with no sticky sessions: requests didn't go back to the cluster that held their cache, and her team found the cache was never being used. Whatever routes across clusters has to be as cache-aware as the scheduler inside one.

## How I checked these numbers

- The production figures are from the companies' own engineering posts, except LinkedIn's, which I could only read through a summary of its blog. Check those against [LinkedIn's post](https://www.linkedin.com/blog/engineering/ai/how-we-leveraged-vllm-to-power-our-genai-applications) before relying on them.
- The llm-d figures are from the talk's slides, not just the audio. The prefill/decode chart in this post is redrawn from points read by eye off the slide, so treat the values as approximate.
- The 2,200 tokens/s per H200 figure is a community benchmark, not production traffic.
- The podcast figures (80,000 tokens, 90%+) are Shaw's spoken estimates, not measurements. I took them from a machine-generated transcript (about 25:19 to 25:24 in the episode). The AWS and NVIDIA hardware plans are from AWS's press release and ServeTheHome's GTC 2026 report.

## Caveats

- **Vendor talks.** The llm-d talk is by a Red Hat engineer about a project Red Hat co-founded. Its benchmark is one model, one workload and one layout.
- **Unpublished scale.** No company publishes its peak requests per second or largest vLLM cluster. The table above is what they chose to share.
- **A moving target.** vLLM changes quickly and llm-d is young. Specific features and numbers will change.
- **The podcast is not independent either.** Shaw works on llm-d, and the host says she now works with him. Their points match the talk, but treat them as the maintainers' view.

## What I'd take from this

1. **Treat the KV cache as cluster state.** Once you run more than one replica, where each conversation's cache lives matters as much as which pod is least busy.
2. **Route on cache and load, not round-robin.** It's the path the llm-d team recommends for every deployment, small models included.
3. **Measure before splitting prefill and decode.** It won in the middle of the range in the one benchmark I have, and lost at the low end.
4. **Use the memory you already have.** Spilling KV cache to idle CPU RAM is cheaper than recomputing prompts.
5. **Keep the cache in mind above the cluster too.** Gateways and model routers that ignore it throw away what the scheduler inside the cluster worked to keep.

## Read next

If you started here, go back to [Serving an LLM is a memory problem](../llm-inference-memory/). It explains the KV cache and batch size that every routing decision above is trying to protect. [What an LLM token costs, and why speed costs more](../llm-inference-economics/) shows what they mean for cost.

## Credits

The architectures, benchmarks and production figures in this post are other teams' work; the explanations and charts are mine, redrawn from their numbers.

- **Robert Shaw** (Red Hat AI), ["Distributed inference with llm-d's well-lit paths"](https://www.youtube.com/watch?v=_xAXb70d4-0) (talk and slides). Source of the llm-d architecture, the four well-lit paths covered here, the 6–9 orders-of-magnitude comparison and the gpt-oss-20b prefill/decode benchmark.
- **The llm-d project and community**: the [llm-d documentation](https://llm-d.ai/docs), source of the current list of well-lit paths. Also [What is llm-d?](https://redhat.com/en/topics/ai/what-is-llm-d) and [What is distributed inference?](https://www.redhat.com/en/topics/ai/what-is-distributed-inference) (Red Hat), and [Kubernetes as AI infrastructure: Google Cloud, llm-d, and the CNCF](https://cloud.google.com/blog/products/containers-kubernetes/llm-d-officially-a-cncf-sandbox-project) (Google Cloud).
- **Rob Shaw** (Red Hat) with host **Alexa Griffith**, ["How vLLM and llm-d Changed AI Inference"](https://www.youtube.com/watch?v=p6R_EeLheA4), Alexa's Input, 1 June 2026. Source of the agent prompt figures, flow control, the rule of thumb, the gateway layer and semantic routing.
- **OpenRouter** (Peter Walker), [State of AI 2026](https://openrouter.ai/state-of-ai/2026), December 2026. Source of the agentic request sizes, turns, tool-call and request-gap figures, and cache rates. OpenRouter is one marketplace, not the whole market, and its agentic/human split comes from its own classifier.
- **Abi Aryan**, ["The $27k Weekend: Why Your Agent OOMs at 62% GPU Utilization"](https://modelcraft.substack.com/p/the-27k-weekend-why-your-agent-ooms), GPU Engineering (Model Craft), February 2026. Source of the stateful-agent framing and the arrival-rate × lifetime rule. Also her AI-voiced [class Q&A episode](https://modelcraft.substack.com/p/student-questions-from-my-classroom), July 2026, source of the stranded-compute point.
- **AWS**: [AWS and Cerebras collaboration](https://press.aboutamazon.com/aws/2026/3/aws-and-cerebras-collaboration-aims-to-set-a-new-standard-for-ai-inference-speed-and-performance-in-the-cloud), 13 March 2026. **ServeTheHome**: [NVIDIA Groq LPUs join the Vera Rubin platform](https://www.servethehome.com/decoding-the-future-of-inference-at-nvidia-groq-lpus-join-vera-rubin-platform-for-low-latency-inference/), 17 March 2026.
- **DeepSeek**, whose published profile is the dual-batch-overlap diagram shown in the llm-d talk.
- **Amazon**: [How Amazon scaled Rufus by building multi-node inference using AWS Trainium chips and vLLM](https://aws.amazon.com/blogs/machine-learning/how-amazon-scaled-rufus-by-building-multi-node-inference-using-aws-trainium-chips-and-vllm) (AWS Machine Learning blog).
- **LinkedIn Engineering**: [How we leveraged vLLM to power our GenAI applications](https://www.linkedin.com/blog/engineering/ai/how-we-leveraged-vllm-to-power-our-genai-applications).
- **Meta**: [Disaggregated inference at scale with PyTorch and vLLM](https://pytorch.org/blog/disaggregated-inference-at-scale/) (PyTorch blog).
- **Roblox**, via Red Hat's [How vLLM accelerates AI inference: 3 enterprise use cases](https://www.redhat.com/en/topics/ai/how-vllm-accelerates-ai-inference-3-enterprise-use-cases).
- **The vLLM team and community benchmarks**: [Large scale serving: DeepSeek at 2.2k tok/s/H200 with wide-EP](https://vllm.ai/blog/large-scale-serving).
