---
title: Google DeepMind
created: 2026-06-21
updated: 2026-12-21
type: entity
tags: [ai, company, research, policy]
sources: [raw/newsletters/the-neuron-2026-06-21-how-deepmind-would-stop-rogue-agents.md, raw/newsletters/ainews-2026-06-11-ainews-open-models-model-labs-vs-agent-labs-and-what-s-untrainable-sar.md, raw/newsletters/latent-space-2026-06-18-the-professor-of-outputmaxxing-anjney-midha-amp.md, raw/newsletters/the-neuron-2026-06-25-chatgpt-s-secret-advantage.md, raw/newsletters/ainews-2026-06-26-ainews-openai-reports-median-internal-codex-output-tokens-grew-56x-in.md, raw/newsletters/the-neuron-2026-06-26-ai-is-making-your-next-apple-device-cost-more.md, raw/newsletters/the-neuron-2026-06-28-openai-vs-washington-over-gpt-5-6.md, raw/newsletters/ainews-2026-08-06-ainews-jeff-sanjay-oriol-and-quoc-depart-deepmind-demis-to-chair-koray.md, raw/newsletters/ainews-2026-08-14-ainews-gemini-3-7-flash-brings-gdm-back-to-the-forefront.md, raw/newsletters/the-neuron-2026-09-13-openai-asked-congress-if-ai-can-slow-down.md, raw/newsletters/the-neuron-2026-09-08-ai-drug-reversed-aging-markers.md]
confidence: high
---

# Google DeepMind

## December 2026: checkable science at scale

Google DeepMind's Formal Papers project reportedly translated 27,939 math and computer-science papers into Lean across 42 open repositories. It listed 1,109 translated results as refuted, but the source stresses that omitted assumptions and translation mistakes can produce such flags. The project is therefore a large triage and formalization corpus, not evidence that 1,109 original papers were disproved. [[formal-verification-for-ai]] [[ai-benchmarking]] [raw/newsletters/the-neuron-2026-12-07-how-google-s-ai-could-check-your-work.md]

The same week's medical coverage reports AlphaFold Kinome producing more than 150 million predictions of kinase–protein relationships. The model narrows experimental search, while live-cell evidence remains limited and most predictions still need laboratory confirmation. [[ai-for-science]] [[ai-healthcare]] [raw/newsletters/the-neuron-2026-12-11-three-ai-medical-wins-you-missed.md]

**Google DeepMind** appeared in the corpus as both a safety roadmap author and a research lab whose unpublished work is increasingly viewed as strategically consequential.

## Agent safety roadmap

The Neuron covered DeepMind's AI Control Roadmap for powerful internal agents. The roadmap treats advanced agents as potential insider threats and layers security controls on top of alignment.

Core ideas:

- Monitor agent reasoning, plans, and actions.
- Scale controls by risk, from delayed review to real-time blocking.
- Track operational metrics such as coverage, recall, and time-to-response.

This connects directly to [[ai-control-roadmaps]].

## Model and research context

AINews also covered Google/DeepMind's DiffusionGemma release, a non-autoregressive diffusion text model that revived interest in iterative refinement and fast text generation.

Latent.Space's AMP interview raised a separate concern: much high-value DeepMind research may be delayed, embargoed, or never productionized. That made research hoarding and compute allocation part of the broader frontier-lab debate.

## Backfill: May 24–June 7

The earlier corpus adds broader Google signals around Gemini, Gemma, and agent security:

- Gemini notification ingestion created an indirect prompt-injection risk via third-party app messages.
- Gemma 4 coverage strengthened the local/open model thread connected to [[local-llms]].
- Gemini Omni and AI Search coverage show Google pushing multimodal generation and search-as-agent-infrastructure while also creating user-trust backlash.

## June 24–28: Computer use launch, talent loss, Gemini 3.5 Pro rumors

### Gemini 3.5 Flash computer use

Google baked computer use directly into Gemini 3.5 Flash — a first-class built-in capability across browser, desktop, and mobile. Developers can build agents that see, click, and control software without separate model calls. Safety controls include explicit user confirmation for sensitive actions and automated task stopping. This is a meaningful product shift: not just model APIs, but a standardized action interface with human-in-the-loop affordances.

### Noam Shazeer leaves for OpenAI

Noam Shazeer, co-lead of Gemini development, left Google to join [[openai]] — the second time he's quit Google for a competitor, less than two years after Google paid $2.7B to bring him back from Character.AI.

### Gemini 3.5 Pro rumors

Unverified rumors of a "Gemini 3.5 Pro" release circulated, claiming stronger vision, multimodal reasoning, better memory, agent workflows, and a 2.5M context window. Commenters were skeptical, noting the lack of coding benchmark claims and the implausible context-window number.

### BioNeMo Agent Toolkit

NVIDIA released its BioNeMo Agent Toolkit for life sciences: a framework for building AI agents that read papers, generate hypotheses, write code, and iterate on results — functioning as a junior scientist.

## August 2026: Discovery Loop transition

The new batch reports Demis Hassabis moving to Chair and Chief Scientist of Alphabet while Koray Kavukcuoglu takes day-to-day control of Google DeepMind. Jeff Dean, Sanjay Ghemawat, Oriol Vinyals, and Quoc Le were reported as departing to build Discovery Loop around automated science. The durable signal is organizational: frontier research talent and infrastructure may increasingly move into specialized, automation-first labs rather than a single vertically integrated research group. [raw/newsletters/ainews-2026-08-06-ainews-jeff-sanjay-oriol-and-quoc-depart-deepmind-demis-to-chair-koray.md]

The August Gemini 3.7 Flash launch is the product-side counterpoint: Google is using a rapidly iterated, broadly deployed Flash workhorse to regain momentum while DeepMind's organizational structure changes. The batch also highlights DeepMind's SL2T sign-language system, with on-device pose tracking and server-side translation as an example of research reaching constrained real-world interfaces. [raw/newsletters/ainews-2026-08-14-ainews-gemini-3-7-flash-brings-gdm-back-to-the-forefront.md]

## September 2026: biological maps as AI substrates

The new captures report Google DeepMind’s AlphaGenome Atlas predicting the molecular effects of all 9 billion possible single-letter changes in the human genome. They also describe the complete male fruit-fly connectome—more than 166,000 neurons—being wired into experimental game, trading, and robotics environments. A connectome is a wiring diagram, not a digital mind; the downstream behavior still depends on chosen inputs, outputs, rewards, and training. [raw/newsletters/the-neuron-2026-09-13-openai-asked-congress-if-ai-can-slow-down.md]

These projects extend the lab’s existing science-and-control identity: biological structure becomes a predictive substrate, while agent behavior still needs careful evaluation and safety boundaries. [[self-driving-labs]] and [[agentic-robotics]] are the closest conceptual links.

## November 2026: AlphaGenome 2 and proof-producing agents

DeepMind's AlphaGenome 2 predicts how a DNA variant affects different cell types rather than treating a tissue as one undifferentiated signal. The Neuron reports a 1-million-letter input window, training on more than 100 million cell profiles across 68 human and mouse tissues, and improved variant-detection and effect-direction results on DeepMind's evaluations. It is research-only and not clinically validated; outside-lab replication on unseen cells and regions remains the important test. [[ai-for-science]] [[ai-healthcare]] [raw/newsletters/the-neuron-2026-11-12-dna-isn-t-one-recipe-says-google-s-new-ai.md]

The same batch reports AI agents proving security properties of Signal's production code in Lean. This is a second example of models producing a checkable artifact, but formal verification still depends on whether the formal statement faithfully captures the intended real-world claim. [[formal-verification-for-ai]] [raw/newsletters/the-neuron-2026-11-11-will-claude-join-your-meeting.md]

## November 2026: consistency evaluation and agentic compute

Google DeepMind launched Humanity's First Exam, a benchmark of 544 text-and-image questions across 20 foundational capabilities. Each task has four related variants, and a model must answer all of them correctly; the reported launch scores were 90.7% for GPT-6.2 Astra, 87.5% for Sol, and 85.6% for Gemini 4 Neon, versus roughly 95–98% on a single attempt. The benchmark is designed to expose inconsistency on apparently easy tasks, with the newsletter reporting visual perception as the main source of errors in the technical report. These are launch figures, not an independent ranking. [[ai-benchmarking]] [[third-party-ai-evaluation]] [raw/newsletters/the-neuron-2026-11-25-google-s-easy-exam-still-trips-top-ai.md]

The same batch reports that AI agents now control part of the compute used for Gemini experiments, while DeepMind's VP said full recursive self-improvement remains distant. The signal is operational rather than a claim of autonomous research: agents can participate in experiment infrastructure before they can reliably redesign the entire research loop. [[recursive-self-improvement]] [[ai-control-roadmaps]] [raw/newsletters/the-neuron-2026-11-26-claude-for-mayor-amodei-says-no.md]

## December 2026: open biological triage

Google DeepMind released [[cellgemma]], an open model that represents cells as ordered gene-expression sequences and predicts which genes may change under a drug perturbation. The reported model is built on Gemma 4 E4B, fits on a single workstation GPU, and was used with University of Pennsylvania researchers to nominate drug combinations for resistant thyroid-cancer cell lines. The evidence remains preclinical and the source calls for external replication; a model that prioritizes experiments is not a validated treatment. [[ai-for-science]] [[ai-healthcare]] [raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md]

This release extends DeepMind's pattern of turning biological structure into a predictive substrate while leaving the physical experiment as the ground truth. It also makes open, modest-hardware scientific models part of the [[local-llms]] and [[ai-benchmarking]] conversation.

## December 2026: restricted cyber defense

Google introduced [[gemini-titanium]], a dedicated frontier cybersecurity model available through the vetted Fairwind Beacon program. Google reports a 63.5% ExploitBench PLUS score versus 40.4% for GPT-6.2 Astra and 36.5% for Claude Mythos 5.2, 140 previously unknown Chrome vulnerabilities found by its security team, and more than 100 externally reported zero-days within 48 hours. These are company-reported launch figures; responsible disclosure, severity, patch completion, and independent replay matter more than the raw count. [[ai-cybersecurity]] [[ai-benchmarking]] [raw/newsletters/the-neuron-2026-12-17-google-s-titanium-just-handed-security-teams-100-bugs.md]

## Links

- Related concepts: [[ai-control-roadmaps]], [[frontier-model-access-controls]], [[coding-agent-evaluation]]
- Related entities: [[openai]], [[claude-fable-5]], [[amp]]
- See also: [[weekly-briefing-2026-06-24-to-2026-06-28]]
