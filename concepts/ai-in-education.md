---
title: AI in Education
created: 2026-11-09
updated: 2026-11-30
type: concept
tags: [ai, llm, policy, tooling]
sources: [raw/newsletters/the-neuron-2026-11-02-microsoft-s-binding-ai-school-deal.md, raw/newsletters/the-neuron-2026-11-04-google-s-school-search-ultimatum.md]
confidence: medium
---
# AI in Education

**AI in education** is the product, contract, and governance problem of introducing AI into schools while protecting student data, preserving human responsibility, and making classroom access configurable.

## November 2026 signals

Microsoft, the American Federation of Teachers, and the United Federation of Teachers announced an AI Safety & Privacy Standard that took effect on November 1. The reported contract terms prohibit training on student or educator data, selling or advertising against it, student tracking, and AI companions. They require human review for high-risk decisions, annual certification, audit rights, and breach reports within 72 hours, with cancellation, damages, or paused AI use available for violations. Any U.S. school district can add the standard to a Microsoft agreement without renegotiation. The standard governs the terms of use; it does not itself require schools to use AI. [[microsoft]] [[frontier-model-access-controls]] [raw/newsletters/the-neuron-2026-11-02-microsoft-s-binding-ai-school-deal.md]

Google announced controls that reportedly leave Gemini, Gemini Notebook, Gemini in Classroom, and Google Search off by default for K–12 student accounts until administrators enable them. A Guided Learning pilot is intended to walk students through homework step by step, and Google Classroom already lets teachers see chatbot transcripts. The important unresolved detail is whether schools can keep Gemini off while retaining Search, since the source describes the two as deeply integrated. [[google-gemini]] [[ai-chatbot-child-safety]] [raw/newsletters/the-neuron-2026-11-04-google-s-school-search-ultimatum.md]

## November 2026: search, summaries, and learning outcomes

Los Angeles Unified reportedly used a third-party filter to hide Google's AI Overviews while keeping ordinary Search links available. The workaround reflects a product-control gap: Google had announced AI features would be off by default for K–12 accounts unless administrators enable them, but schools that enable Search did not get a separate native switch for AI Overviews. Seattle Public Schools and other districts were reported to be blocking AI summaries or pausing student generative-AI use through defined grade levels. [[google-gemini]] [[frontier-model-access-controls]] [raw/newsletters/the-neuron-2026-11-29-schools-are-hiding-google-s-ai-search-answers.md]

The same source reports that 62% of surveyed teachers used AI in classrooms at least a little during the school year, nearly flat with the prior year. It also cites studies separating orientation from learning: people who learned from AI summaries produced less informative advice than people who searched the web, while high-school students using a general chatbot did better on practice problems but scored 17% lower on an AI-free test; a hint-oriented tutor largely avoided that drop. The useful policy distinction is not AI versus no AI, but whether the tool supplies a hint that preserves practice or an answer that replaces it. [[ai-benchmarking]] [[ai-chatbot-child-safety]] [raw/newsletters/the-neuron-2026-11-29-schools-are-hiding-google-s-ai-search-answers.md]

## Open questions

- Can contractual promises be audited and enforced consistently across products and subcontractors?
- Can schools disable generative features without losing basic search and accessibility tools?
- What data should teachers see for safeguarding, and how long should conversation transcripts remain available?
- How should districts validate learning outcomes rather than measure AI usage alone?

## Links

- Related concepts: [[ai-chatbot-child-safety]], [[frontier-model-access-controls]], [[agent-reliability-and-operations]], [[ai-benchmarking]]
- Related entities: [[microsoft]], [[google-gemini]], [[openai]], [[anthropic]]
