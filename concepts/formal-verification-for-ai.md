---
title: Formal Verification for AI
created: 2026-11-16
updated: 2026-12-14
type: concept
tags: [ai, research, tooling, trend]
sources: [raw/newsletters/the-neuron-2026-11-09-would-you-trust-ai-math.md, raw/newsletters/the-neuron-2026-11-10-anthropic-released-claude-fable-5-2.md, raw/newsletters/the-neuron-2026-11-11-will-claude-join-your-meeting.md, raw/newsletters/the-neuron-2026-11-12-dna-isn-t-one-recipe-says-google-s-new-ai.md]
confidence: medium
---
# Formal Verification for AI

## December 2026: scale makes statement review more important

Google DeepMind's [[google-deepmind|Formal Papers]] project reportedly translated 27,939 math and computer-science papers into Lean across 42 Apache-2.0 repositories. Lean flagged 1,109 translated key results as refuted, but the source emphasizes that a flag can reflect an omitted assumption or translation mistake rather than a flaw in the original paper. The durable pattern is the same two-stage review: mechanically check the formal artifact, then verify that the formal statement faithfully represents the source. [[ai-benchmarking]] [[ai-for-science]] [raw/newsletters/the-neuron-2026-12-07-how-google-s-ai-could-check-your-work.md]

**Formal verification for AI** uses a proof assistant or mechanically checked specification to test whether a claimed result follows from an explicitly written statement. It supplies a stronger receipt than a fluent explanation, but it does not by itself prove that the statement captures the intended real-world question.

## November 2026 signals

The new newsletter batch contains three related examples:

- Physical Superintelligence reported that an unreleased Anthropic model helped prove the Aaronson–Ambainis conjecture, with Lean checking the formal proof. The claim is still awaiting broader expert scrutiny, and the reported complexity result is not a practical replacement for quantum computing.
- Anthropic reported that Claude Fable 5.2 formalized an existing proof of Fermat's Last Theorem in Lean. This is translation into machine-checkable logic, not discovery of a new theorem.
- Google DeepMind reported AI agents using Lean to verify security properties of Signal's production code.

These reports show a progression from mathematical research to software assurance. In each case, the reusable artifact is the formal statement and proof script, not merely the model's prose summary. [raw/newsletters/the-neuron-2026-11-09-would-you-trust-ai-math.md][raw/newsletters/the-neuron-2026-11-10-anthropic-released-claude-fable-5-2.md][raw/newsletters/the-neuron-2026-11-11-will-claude-join-your-meeting.md]

## The translation boundary

Lean can reject an invalid derivation, but it cannot decide whether the formalized theorem is the one a reader thought they asked about. The batch gives a practical analogy: an AI can calculate revenue using a narrower definition than the user's request and still produce a flawless-looking result. Verification therefore needs two checks:

1. **Proof check:** does the formal artifact compile and follow from its axioms?
2. **Statement check:** does the formal statement faithfully represent the intended problem, assumptions, threat model, and deployment context?

For security code, statement review must include the properties omitted by the specification, the environment in which the code runs, and whether the proof covers the implementation actually deployed. For science, it must include independent reproduction and experiment or observation where the physical world is the ground truth.

## Open questions

- How much human guidance, problem selection, and prompt iteration contributed to a reported proof?
- Can independent teams reproduce the result on unrelated problems rather than only the announced case?
- Which parts of agent-generated software specifications are trustworthy enough to use as security claims?
- How should proof artifacts, model contributions, and human mathematical credit be attributed?

## November 2026: exact matrix exponent claim

OpenAI's November preprint claims the matrix-multiplication exponent is exactly 9/4: an upper-bound construction reaches 2.25 while a new lower bound says no formal arithmetic circuit can do better. The practical consequence is not an immediate chatbot speedup; the newsletter says the result concerns enormous matrices and has not yet received named expert review. Lean files reportedly check only the division-free case, so the machine-checked artifact is narrower than the headline claim. [[openai]] [[ai-benchmarking]] [raw/newsletters/the-neuron-2026-11-27-openai-claims-matrix-math-s-exact-limit.md]

This sharpens the translation boundary already present here: a proof assistant can validate a formal derivation, but readers still need to check the exact theorem, assumptions, covered cases, and whether the result has any practical engineering implication.

## December 2026: proof checking still needs a human statement check

The Neuron reported an Anthropic claim that Claude reused techniques from OpenAI's public math corpus to help produce a Lean-checked result on a decades-old problem. The result was not peer reviewed, and the newsletter notes a prior contrary claim by mathematician Per Enflo. A separate human reviewer accepted an agent's Lean proof for an Erdős problem but caught that its formula merely restated the quantity it was meant to explain. These cases make the boundary concrete: Lean can validate a formal derivation while humans still need to verify that the theorem, assumptions, and conclusion match the intended question. [[ai-for-science]] [[ai-benchmarking]] [raw/newsletters/the-neuron-2026-12-03-8-tech-giants-want-new-encryption.md][raw/newsletters/the-neuron-2026-11-30-your-ai-s-side-gig-treatments-for-rare-diseases.md]

The practical pattern is a two-stage review: mechanically check the artifact, then independently inspect the statement, novelty, attribution, and relevance. [[third-party-ai-evaluation]]

## Links

- Related concepts: [[ai-for-science]], [[ai-benchmarking]], [[third-party-ai-evaluation]]
- Related entities: [[anthropic]], [[google-deepmind]], [[claude-fable-5]]
