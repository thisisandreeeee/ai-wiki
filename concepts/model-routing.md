---
title: Model Routing
created: 2026-07-30
updated: 2026-12-14
type: concept
tags: [ai, llm, tooling, trend]
sources: [raw/newsletters/ainews-2026-08-17-ainews-stripe-buys-openrouter-for-7b.md, raw/newsletters/latent-space-2026-08-18-frontier-model-cost-and-open-weights-popularity-is-driving-demand-for.md, raw/newsletters/the-neuron-2026-08-21-claude-allegedly-speedran-a-31k-loss.md, raw/newsletters/ainews-2026-07-21-ainews-not-much-happened-today.md, raw/newsletters/the-neuron-2026-07-23-google-split-gemini-in-three.md, raw/newsletters/ainews-2026-07-29-ainews-ai-is-eating-finance-aie-nyc-now-open.md, raw/newsletters/ainews-2026-08-07-ainews-amd-buys-taalas.md, raw/newsletters/latent-space-2026-08-03-the-inference-engineering-masterclass-philip-kiely-ali-taha-baseten.md, raw/newsletters/latent-space-2026-08-04-unpacking-chatgpt-work-the-agent-for-a-billion-users.md, raw/newsletters/ainews-2026-08-01-ainews-not-much-happened-today.md, raw/newsletters/ainews-2026-08-13-ainews-spacexai-grok-4-6-and-grok-bot.md, raw/newsletters/the-neuron-2026-08-13-elon-releases-grok-4-6-says-grok-4-7-is-weeks-away.md, raw/newsletters/ainews-2026-08-14-ainews-gemini-3-7-flash-brings-gdm-back-to-the-forefront.md, raw/newsletters/the-neuron-2026-08-14-why-gemini-3-7-flash-just-got-half-price.md, raw/newsletters/ainews-2026-09-02-ainews-claude-fable-mythos-5-1-new-sota-model-75-cache-price-cut-but-7.md, raw/newsletters/ainews-2026-09-03-ainews-muse-spark-1-3-matches-gpt-5-6-sol-confirming-meta-superintelli.md, raw/newsletters/the-neuron-2026-09-03-new-google-meta-and-maybe-openai-models.md, raw/newsletters/ainews-2026-09-04-ainews-gpt-6-astra-openai-s-biggest-llm-launch-of-all-time.md, raw/newsletters/latent-space-2026-09-05-openclaw-power-macbook-simplicity-five-days-with-grok-bot.md, raw/newsletters/ainews-2026-09-12-ainews-deepseek-v4-1-flash-763b-p8b-d16b-novel-causal-encoder-decoder.md, raw/newsletters/the-neuron-2026-09-10-anthropic-researcher-sounds-the-alarm.md]
confidence: medium
---

# Model Routing

## December 2026: route by workload and portability

Vercel's production traffic suggests a hybrid stack: cheaper models handle repeatable steps, while stronger models cover harder decisions, and the route changes as successors arrive. DoorDash, Zapier, and Airbnb are cited as examples of smaller or open-weight models handling classification and support work at lower cost. Agents made 4.2 times as many model calls as chat apps in the analyzed traffic, so routing should optimize the verified job—not just the token price—and preserve policies, examples, and regression cases when providers change. [[local-llms]] [[ai-benchmarking]] [raw/newsletters/the-neuron-2026-12-13-open-weight-models-took-62-of-ai-traffic.md]

**Model routing** is choosing among models, effort levels, providers, and harness modes based on task, cost, latency, safety, and context constraints.

## July 2026 signal

AINews described model routing as a first-class systems problem, including OpenAI-compatible routers and broader discussion of open and closed models specializing across cyber, coding, frontend, long-context, and local deployment. [raw/newsletters/ainews-2026-07-21-ainews-not-much-happened-today.md:18-20]

Google's Gemini split gives a product example: Flash for general work, Flash-Lite for speed/high-volume jobs, and Flash Cyber for restricted cyber-defense workflows. [raw/newsletters/the-neuron-2026-07-23-google-split-gemini-in-three.md:20-31]

Kimi K3 harness comparisons add another layer: the same model can show different speed, cost, and success profiles depending on whether it runs through Kimi Code, Hermes, Claude Code-style workflows, or other orchestrators. [raw/newsletters/ainews-2026-07-29-ainews-ai-is-eating-finance-aie-nyc-now-open.md:41-45]

## August 2026 update: routing becomes a learned product layer

Cursor's reported router was trained on millions of weekly in-product interactions and explicitly assigned different models to routine work, planning, execution, and debugging. Baseten's inference account adds cache locality, prefill capacity, traffic shape, and dedicated-vs-shared deployment as routing inputs. [[deepseek-v4-flash]] and [[qwen-3-8-max]] therefore belong in a policy table with quality, quantization, latency, context reuse, availability, and spend—not in a single “best model” slot.

ChatGPT Work adds another routing dimension: plugins, scheduled tasks, browser profiles, and project context determine which tools and memories are available. A model route without a permission and context policy is incomplete. [raw/newsletters/latent-space-2026-08-04-unpacking-chatgpt-work-the-agent-for-a-billion-users.md]

## August 17 update: price, latency, and trajectory shape the route

Grok 4.6 and Gemini 3.7 Flash sharpen the routing table. Grok is positioned around cost per completed long-running task, while Gemini emphasizes high-throughput workhorse traffic, rapid iteration, and low introductory pricing. GPT-5.6 Sol Ultrafast and DeepSeek V4 Pro add hardware and time-of-day dimensions. The route should therefore include expected turns, cache reuse, tool latency, context length, failure recovery, and total task cost—not only input/output token price. [raw/newsletters/ainews-2026-08-13-ainews-spacexai-grok-4-6-and-grok-bot.md][raw/newsletters/ainews-2026-08-14-ainews-gemini-3-7-flash-brings-gdm-back-to-the-forefront.md][raw/newsletters/the-neuron-2026-08-14-why-gemini-3-7-flash-just-got-half-price.md]

## August 24 update: routing becomes the economic control plane

The reported Stripe–[[openrouter]] acquisition, Glean's enterprise router, and AT&T's reported shift toward open models make routing a budget and reliability control plane. Routine work can move to cheaper open models, while difficult or high-stakes tasks escalate; the policy only works when “good enough” is measured on real workloads. [raw/newsletters/ainews-2026-08-17-ainews-stripe-buys-openrouter-for-7b.md][raw/newsletters/latent-space-2026-08-18-frontier-model-cost-and-open-weights-popularity-is-driving-demand-for.md][raw/newsletters/the-neuron-2026-08-21-claude-allegedly-speedran-a-31k-loss.md]

## Late August: route by task cost and state

The new model wave makes routing more heterogeneous. GLM-5.3-Flash and Hy4-preview offer open, large-MoE options; Qwen 3.8 Flash Next adds n-gram memory and heterogeneous offload; and vLLM’s speculative-decoding comparison reports no universal winner across model families and workloads. A useful route therefore includes expected turns, cache reuse, KV-cache policy, tool latency, verification cost, hardware placement, and failure recovery—not merely token price. [raw/newsletters/ainews-2026-08-28-ainews-openai-to-reach-agi-bar-by-end-2026.md][raw/newsletters/ainews-2026-08-29-ainews-openai-shuts-off-cursor.md]

## Why it matters

As capability compresses across frontier and open-weight models, the routing layer becomes part of the product. [[software-factories]] need policies for when to use the strongest model, when to use a cheap executor, when to route to a cyber-specialized model, and when to fall back to [[local-llms]].

## September 2026: route by completed work

The new release cycle supplies a clean routing contrast. Gemini 3.8 Flash is positioned for fast, inexpensive workhorse traffic; Muse Spark 1.3 emphasizes fewer tool calls and tokens; Fable 5.1 reduces repeated-context cost for long jobs; Astra brings higher capability and token efficiency but higher nominal prices and staged access. A source-reported comparison found Gemini’s lower token price did not guarantee lower cost per completed task because it did more work. [raw/newsletters/the-neuron-2026-09-03-new-google-meta-and-maybe-openai-models.md][raw/newsletters/the-neuron-2026-09-02-fable-5-1-is-here-what-changed.md][raw/newsletters/the-neuron-2026-09-04-openai-launched-gpt-6-astra.md]

[[grok-bot]] demonstrates the convenience side of hidden routing: the user delegates to a named Bot and lets the system select among Claude Code, Codex, and Grok Build for different tasks. The tradeoff is reduced visibility into model choice, effort, context, and capacity consumption. Routing policies need an inspectable audit trail even when the product surface stays simple. [raw/newsletters/latent-space-2026-09-05-openclaw-power-macbook-simplicity-five-days-with-grok-bot.md]

The operational objective is cost per verified outcome: expected turns, cache reuse, tool latency, retries, verification, access policy, and failure recovery belong beside token price. [[ai-benchmarking]] and [[agent-reliability-and-operations]] provide the measurement and control loop.

## September 2026: route by servability and evidence

DeepSeek V4.1 Flash adds a route for long-context workloads where cache footprint, active prefill/decode parameters, offload topology, and total task cost matter more than the headline parameter count. Reported benchmarks combine strong cost-adjusted results with unusually verbose outputs, so routing should record output length, effort, cache behavior, and verification cost. [[deepseek-v4-1-flash]] captures the model-specific evidence. [raw/newsletters/ainews-2026-09-12-ainews-deepseek-v4-1-flash-763b-p8b-d16b-novel-causal-encoder-decoder.md]

For high-risk workloads, routing also needs a safety capability profile. Anthropic’s disclosed misuse cases and Astra’s monitorability concerns mean that a nominally capable route may be inappropriate if identity, network, audit, or escalation controls are weaker than the task requires. [raw/newsletters/the-neuron-2026-09-10-anthropic-researcher-sounds-the-alarm.md]

## September 28 update: route by role and distribution

The Opus 5.5, GPT-6 Sol/Luna, and MiMo-V2.6-Pro releases reinforce a two-tier or multi-tier stack: reserve expensive frontier judgment for planning, review, and hard synthesis; route bounded implementation, classification, and high-volume work to cheaper or specialized models. The relevant objective is cost per verified outcome after reasoning effort, retries, tool calls, and human rescue. [raw/newsletters/ainews-2026-09-23-ainews-claude-opus-5-5-the-new-default-model-for-ainews-and-everybody.md][raw/newsletters/the-neuron-2026-09-23-new-gpt-6-and-claude-models-start-a-price-war.md]

OpenRouter's new interview adds the distribution layer: agents are continuous consumers that can change model providers and SKUs, making an inference gateway both a marketplace and a policy surface. Specialist JEV-style models add another route for typed decisions and judging. [[openrouter]], [[jev]], and [[ai-infrastructure-economics]] now belong in the same control-plane discussion. [raw/newsletters/latent-space-2026-09-25-openrouter-from-seed-to-stripe-with-openrouter-s-alex-atallah-amp-s-an.md][raw/newsletters/latent-space-2026-09-21-jev-system-one-models-for-prod-not-god-with-diogo-almeida-ceo-typesafe.md]

## October 2026: route by capability and persistence

The new stack makes routing a visible platform layer. GPT-6.1 Sol, Gemini 4 Argon, and Claude variants differ not only in quality and price but also in cache behavior, output length, tool latency, rollout access, and computer-use harness. Dots and cloud agents add a route across identities, permissions, and persistent projects. [[openai-dots]] [[gemini-4-argon]] [raw/newsletters/ainews-2026-09-30-ainews-openai-devday-2026-dots-6-1-sol-ultrafast-decisions-api-agents.md][raw/newsletters/ainews-2026-10-01-ainews-gemini-4-argon-gdm-s-answer-to-astra-fable-with-1m-output.md]

Decision models add a cheap first-pass route for bounded choices. A practical policy is specialist-first, escalate-on-low-confidence or high-impact, then measure the whole workflow including false decisions, retries, verification, and human rescue. [[decision-models]] [raw/newsletters/latent-space-2026-09-30-why-dwarkesh-is-wrong-about-computer-use-how-openai-shipped-its-jev-co.md]

## Links

- Related concepts: [[agent-experience]], [[software-factories]], [[ai-infrastructure-economics]], [[frontier-model-access-controls]]
- Related entities: [[kimi-k3]], [[google-gemini]], [[openai]]
