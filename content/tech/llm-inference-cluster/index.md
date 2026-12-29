---
title: "From one LLM server to a cluster"
date: 2026-12-21T01:20:00+05:30
lastmod: 2026-12-30T12:00:00+05:30
weight: 40
draft: false
tags: ["LLM inference", "vLLM", "llm-d", "Kubernetes", "distributed systems"]
summary: "What vLLM looks like in production at Amazon, LinkedIn, Meta and Roblox, why ordinary Kubernetes load balancing wastes its strengths, and how llm-d's 'well-lit paths' (cache-aware routing, prefill/decode split, KV cache tiering, wide expert parallelism) make a cluster of vLLM servers act like one, plus the layers growing around it: flow control, gateways and model routing."
---

This is the last of three posts on how LLMs are served. [The first](../llm-inference-memory/) showed that serving is a memory problem; [the second](../llm-inference-economics/) showed what that does to the cost of speed. Both were about a single server. Real services run hundreds or thousands of them, and that turns inference into a distributed-systems problem.

*Updated 28 December 2026: added what Rob Shaw, one of the llm-d maintainers, said in a June 2026 podcast about agents, flow control, [the gateway layer above the cluster](#above-the-cluster-gateways-and-model-routing) and prefill/decode hardware. Updated 29 December 2026: added how long agent sessions hold KV cache, with a worked example, and what agents leave idle while they wait on tools, and figures from OpenRouter's State of AI 2026 report on agent traffic and cache rates. Updated 30 December 2026: added [the whole stack](#everything-between-a-user-and-a-token), with a diagram adapted from Abi Aryan's August 2026 lecture, plus her points on admission control, autoscaling, scheduling, KV cache tiers and when splitting prefill and decode pays off.*

## TL;DR

- **vLLM runs at real scale.** Amazon served its Rufus shopping assistant on tens of thousands of AWS Trainium chips with vLLM for Prime Day. LinkedIn reports thousands of hosts and 50+ GenAI features. Meta runs vLLM with prefill and decode on separate hosts for production traffic. Roblox processes over a billion tokens a week.
- **Ordinary load balancing assumes requests are fast, uniform and cheap.** LLM requests are none of those: a slide in Red Hat's llm-d talk puts them at **6–9 orders of magnitude** more expensive per request than typical web requests.
- **llm-d** is a Kubernetes-native layer that routes requests to the vLLM pod most likely to already hold their context, and packages the patterns big AI labs use into "well-lit paths": four in the talk this post draws on, ten in the current docs.
- **Splitting prefill and decode is a tradeoff, not a free win.** On gpt-oss-20b, it gave ~20% lower latency and ~25% more throughput per GPU in the middle of the range, but lost at the lowest per-user speeds.
- **The serving engine is only part of the stack.** A gateway, a router, a KV cache tier, a GPU network and a control plane sit around it. The gateway is the only box that can refuse a request, and the autoscaler is minutes too slow to absorb a spike, so overload protection has to live in the request path.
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

## Everything between a user and a token

vLLM, and the llm-d layer below, are two boxes in a bigger stack. Abi Aryan's August 2026 lecture ["AI Inferencing and System Design Patterns"](https://www.youtube.com/watch?v=gOsDddG67yc) maps the whole thing on one slide. Here it is, redrawn:

![The LLM inference stack: an application sends a request to an API or model gateway (LiteLLM, OpenRouter, Portkey, Kong or Envoy AI Gateway), which can call external model APIs or pass the request into a Kubernetes GPU cluster. There an inference- and cache-aware router (llm-d, NVIDIA Dynamo, KServe, SGLang router, Ray Serve) sends it to prefill pods or, for a continuing request, straight to decode pods, both running vLLM, SGLang, TensorRT-LLM, TGI or NIM. Prefill writes the KV cache to a memory tier (GPU HBM, CPU RAM, local NVMe, remote RDMA pool; Mooncake, LMCache), decode pods reuse or transfer it over the GPU networking fabric (NVLink, NCCL, GPUDirect RDMA, InfiniBand or RoCE, NIXL), and tokens stream back to the application. Off the request path, a control plane handles GPU scheduling (GPU Operator, DRA, Kueue, Volcano) and provisioning (Karpenter, Cluster Autoscaler), and observability (DCGM, Prometheus, Grafana) feeds queue depth to the router and utilisation to the autoscaler.](inference-stack.png)

*Diagram adapted from Abi Aryan, "Everything between your user and a token", in "AI Inferencing and System Design Patterns" (public lecture, 28 August 2026). Redrawn with her labels; the tools in each box are her picks of category leaders, with long-tail alternatives in brown.*

Three kinds of line run through it, on three timescales. The solid line is the request path, with a budget of microseconds to seconds. The dashed blue box is the control plane: scheduling and provisioning, which work in minutes and sit outside the request path. The dotted grey lines are metrics feeding back from the GPUs and engines.

**Where the time goes.** Aryan's budget for one request on a 70B model: about 1 ms in the gateway and 1 ms in the router, then 10 ms to 4 s of prefill (it grows with the prompt), microseconds to write the KV cache locally (seconds if it has to cross a slow network), and about 17 ms per output token of decode. Her point is that the first two hops, about 2 ms, decide everything after them. The gateway decides whether you're admitted; the router decides which GPU's memory you land on, and so whether your prompt is already cached. Prefill and decode are bounded by hardware physics; the first two hops are design choices.

**The gateway is the only box that can say no.** Once a request passes it, the GPUs are committed: neither prefill nor decode can refuse work. A cluster without admission control doesn't crash under overload, it silently queues, and users wait nine seconds for an answer instead of getting a refusal in a millisecond. Queueing theory shows how early this starts. In the simplest queueing model, the wait grows as 1 ÷ (1 − utilisation): about **2×** the unloaded latency at 50% busy, **5×** at 80% and **20×** at 95%. Output lengths vary wildly from request to request, which makes the real curve steeper still. "The GPUs are only 80% busy" is not spare capacity.

She also separates two kinds of gateway. A provider multiplexer such as LiteLLM gives your app one API for OpenAI, Anthropic and local models and takes minutes to set up, but it puts a Python process in the path of every streamed token. An L7 data plane such as Envoy AI Gateway or Kong, written in C++ or Go, is built to sit in that path at scale and adds what agents need: token-aware quotas and session affinity. For RAG workloads the choice barely matters; for agents it does.

**Autoscaling can't absorb a spike.** Her cold-start budget for one new 70B replica: 90 s to get a GPU node, 120 s to pull a 15 GB container image, 180 s to load 140 GB of weights and 45 s for CUDA graphs and warm-up, so **435 s, or 7.2 minutes**, before the first token. A traffic spike is over before the new replica is warm. Caching the image on the node, loading weights from local NVMe instead of object storage and keeping a pool of pre-warmed nodes gets this under two minutes in her experience, but not under 30 seconds. That's why overload protection belongs in the gateway, not the autoscaler. Of the three feedback loops in the diagram (GPU metrics every few seconds, utilisation driving the autoscaler over minutes, queue depth driving the router in milliseconds), only the last is fast enough to help a request that has already arrived.

**Scheduling: a multi-GPU replica is all or nothing.** A 70B model with tensor parallelism of 8 needs all eight pods running. If Kubernetes starts seven and leaves the eighth pending, you don't have 87% of a replica; you have none, and seven locked GPUs. Gang schedulers such as Volcano start all eight or none. The scheduler's most important job, in her view, is to place each replica's GPUs in the same NVLink domain. Scattered across sockets, the replica still works, just slowly enough that requests time out, and nothing reports an error.

**Routing has a ladder.** Round-robin takes blind turns. Least-connections, the standard in ordinary web services, is actively wrong for LLMs: the idle server is idle precisely because it doesn't hold your conversation, so you might save 15 ms of queueing and spend 800 ms recomputing the prompt. Load-aware routing looks at real GPU and memory pressure. Cache-aware routing, the top rung, sends each request to the GPU that already holds its system prompt, tool definitions and history. Her take is that most companies outside the largest e-commerce players are still on the lower rungs. For plain chat, load-aware routing is enough; for agents and tool calling, she starts with prefix-aware routing (SGLang's router, then llm-d or Dynamo as needs grow).

The rest of this post goes box by box through the parts llm-d covers.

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

Aryan's lecture measures what that recomputation costs. On her agent workload, a 70B model re-reads a byte-identical **20,000-token** prefix of tool schemas, system prompt and history every turn. With no cache hits, that prefix adds **786 ms** to the time to first token; at a 98% hit rate, **16 ms**. Over a 20-turn session, 15.7 seconds of pure recomputation becomes 0.3 seconds. Her warning is the same as Shaw's: the cache is useless if the router sends the next turn to a pod that doesn't hold it.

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

Aryan adds the condition the benchmark hides: the split only pays if the network can carry the KV cache. A long prompt's cache is gigabytes per request, and it now has to cross from the prefill pod to the decode pod; on a fabric that can't move it at line rate (GPUDirect RDMA over InfiniBand or RoCE, with NIXL), the split runs slower than one pool. Her order of work: turn on chunked prefill first, which already stops long prompts from stalling everyone's decoding within one pool, then cache-aware routing, then the network, and only then split prefill and decode.

The split is now reaching the hardware. Because prefill wants compute and decode wants memory bandwidth, vendors are pairing different chips. AWS announced in March 2026 that it would run prefill on Trainium and decode on Cerebras CS-3 systems. NVIDIA goes a step further: in its Vera Rubin racks, the GPUs keep prefill and decode's attention, while Groq LPUs, built on on-chip SRAM, take decode's feed-forward layers.

### 3. KV cache management

By default, vLLM keeps KV caches in GPU memory and throws the least recently used ones away when it runs out. The next request that needed them has to recompute its prompt. But GPU servers usually have far more **CPU RAM** than vLLM uses. So vLLM can spill evicted KV blocks to CPU RAM instead, and load them back when needed, which is much cheaper than recomputing. llm-d adds a cluster-wide index of what lives where, and optionally a shared remote storage tier. The speaker expects the CPU-RAM tier to be on in nearly every deployment; remote storage is for more specialized cases.

Each tier is roughly an order of magnitude slower than the one above. Aryan's figures: an H100's HBM streams **3.35 TB/s**; CPU RAM about **200 GB/s**, 17× slower; SSDs single-digit GB/s; a remote pool is limited by the network. In practice, KV blocks moving from CPU RAM to the GPU also cross PCIe, which on an H100 is 128 GB/s in both directions combined, so the CPU tier is slower still. Her other two rules for the tier: graph your prefix-cache hit rate, and evict by how widely a block is shared, not only by how recently it was used. A system prompt shared by 2,000 live sessions shouldn't be evicted because one session went quiet.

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

- Aryan's lecture figures are from her slides, read from a 720p copy, and the machine-generated transcript. The stack diagram is redrawn from her slide, with her labels. Her latency budget, cold-start times and prefix-cache numbers are from her own setup (Llama 3 70B on H100s), not a published benchmark; the cold-start parts add up to the 435 s she states. Her queueing slide's 2×, 5×, 10× and 20× are exactly the textbook M/M/1 values, so I've presented them as the model. The 17× HBM-to-CPU-RAM ratio is 3.35 TB/s ÷ 200 GB/s; the PCIe figure is from NVIDIA's H100 page.

## Caveats

- **Vendor talks.** The llm-d talk is by a Red Hat engineer about a project Red Hat co-founded. Its benchmark is one model, one workload and one layout.
- **Unpublished scale.** No company publishes its peak requests per second or largest vLLM cluster. The table above is what they chose to share.
- **A moving target.** vLLM changes quickly and llm-d is young. Specific features and numbers will change.
- **One practitioner's setup.** Aryan's numbers come from her experiments on one model and one cluster, and she runs an inference infrastructure company and teaches paid courses on this material. Her tool picks are opinions.
- **The podcast is not independent either.** Shaw works on llm-d, and the host says she now works with him. Their points match the talk, but treat them as the maintainers' view.

## What I'd take from this

1. **Treat the KV cache as cluster state.** Once you run more than one replica, where each conversation's cache lives matters as much as which pod is least busy.
2. **Route on cache and load, not round-robin.** It's the path the llm-d team recommends for every deployment, small models included.
3. **Measure before splitting prefill and decode.** It won in the middle of the range in the one benchmark I have, and lost at the low end.
4. **Use the memory you already have.** Spilling KV cache to idle CPU RAM is cheaper than recomputing prompts.
5. **Protect the cluster at the gateway.** Admission control is the only defence fast enough for a spike; the autoscaler arrives minutes later.
6. **Keep the cache in mind above the cluster too.** Gateways and model routers that ignore it throw away what the scheduler inside the cluster worked to keep.

## Read next

If you started here, go back to [Serving an LLM is a memory problem](../llm-inference-memory/). It explains the KV cache and batch size that every routing decision above is trying to protect. [What an LLM token costs, and why speed costs more](../llm-inference-economics/) shows what they mean for cost.

## Credits

The architectures, benchmarks and production figures in this post are other teams' work; the explanations and charts are mine, redrawn from their numbers. The stack diagram is adapted from Abi Aryan's lecture slide and credited beneath it.

- **Robert Shaw** (Red Hat AI), ["Distributed inference with llm-d's well-lit paths"](https://www.youtube.com/watch?v=_xAXb70d4-0) (talk and slides). Source of the llm-d architecture, the four well-lit paths covered here, the 6–9 orders-of-magnitude comparison and the gpt-oss-20b prefill/decode benchmark.
- **The llm-d project and community**: the [llm-d documentation](https://llm-d.ai/docs), source of the current list of well-lit paths. Also [What is llm-d?](https://redhat.com/en/topics/ai/what-is-llm-d) and [What is distributed inference?](https://www.redhat.com/en/topics/ai/what-is-distributed-inference) (Red Hat), and [Kubernetes as AI infrastructure: Google Cloud, llm-d, and the CNCF](https://cloud.google.com/blog/products/containers-kubernetes/llm-d-officially-a-cncf-sandbox-project) (Google Cloud).
- **Rob Shaw** (Red Hat) with host **Alexa Griffith**, ["How vLLM and llm-d Changed AI Inference"](https://www.youtube.com/watch?v=p6R_EeLheA4), Alexa's Input, 1 June 2026. Source of the agent prompt figures, flow control, the rule of thumb, the gateway layer and semantic routing.
- **OpenRouter** (Peter Walker), [State of AI 2026](https://openrouter.ai/state-of-ai/2026), December 2026. Source of the agentic request sizes, turns, tool-call and request-gap figures, and cache rates. OpenRouter is one marketplace, not the whole market, and its agentic/human split comes from its own classifier.
- **Abi Aryan**, ["AI Inferencing and System Design Patterns: Key Lessons and Takeaways"](https://www.youtube.com/watch?v=gOsDddG67yc), public lecture, 28 August 2026. Source of the stack diagram (adapted here as "Everything between a user and a token"), the per-hop latency budget, the gateway and admission-control argument, the gateway types, the 7.2-minute cold start, the three feedback loops, gang scheduling, the routing ladder, the prefix-cache and KV-tier figures, and the order of work before splitting prefill and decode.
- **Abi Aryan**, ["The $27k Weekend: Why Your Agent OOMs at 62% GPU Utilization"](https://modelcraft.substack.com/p/the-27k-weekend-why-your-agent-ooms), GPU Engineering (Model Craft), February 2026. Source of the stateful-agent framing and the arrival-rate × lifetime rule. Also her AI-voiced [class Q&A episode](https://modelcraft.substack.com/p/student-questions-from-my-classroom), July 2026, source of the stranded-compute point.
- **AWS**: [AWS and Cerebras collaboration](https://press.aboutamazon.com/aws/2026/3/aws-and-cerebras-collaboration-aims-to-set-a-new-standard-for-ai-inference-speed-and-performance-in-the-cloud), 13 March 2026. **ServeTheHome**: [NVIDIA Groq LPUs join the Vera Rubin platform](https://www.servethehome.com/decoding-the-future-of-inference-at-nvidia-groq-lpus-join-vera-rubin-platform-for-low-latency-inference/), 17 March 2026.
- **DeepSeek**, whose published profile is the dual-batch-overlap diagram shown in the llm-d talk.
- **Amazon**: [How Amazon scaled Rufus by building multi-node inference using AWS Trainium chips and vLLM](https://aws.amazon.com/blogs/machine-learning/how-amazon-scaled-rufus-by-building-multi-node-inference-using-aws-trainium-chips-and-vllm) (AWS Machine Learning blog).
- **LinkedIn Engineering**: [How we leveraged vLLM to power our GenAI applications](https://www.linkedin.com/blog/engineering/ai/how-we-leveraged-vllm-to-power-our-genai-applications).
- **Meta**: [Disaggregated inference at scale with PyTorch and vLLM](https://pytorch.org/blog/disaggregated-inference-at-scale/) (PyTorch blog).
- **Roblox**, via Red Hat's [How vLLM accelerates AI inference: 3 enterprise use cases](https://www.redhat.com/en/topics/ai/how-vllm-accelerates-ai-inference-3-enterprise-use-cases).
- **The vLLM team and community benchmarks**: [Large scale serving: DeepSeek at 2.2k tok/s/H200 with wide-EP](https://vllm.ai/blog/large-scale-serving).
