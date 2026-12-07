---
title: CellGemma
created: 2026-12-07
updated: 2026-12-07
type: entity
tags: [ai, machine-learning, model, research]
sources: [raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md]
confidence: medium
---
# CellGemma

**CellGemma** is Google DeepMind's open model for predicting how human cells respond to drug perturbations. It represents each cell as an ordered sequence of expressed genes and pairs that representation with context such as a drug's molecular structure. The model reports which genes are likely to move up or down relative to an average response, making it a triage tool for choosing experiments rather than a clinical treatment system. [raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md]

The reported release is built on Gemma 4 E4B, is small enough for a single workstation GPU, and was released through Hugging Face, Colab, and Google AI Studio. A collaboration with University of Pennsylvania researchers reportedly used it to identify drug combinations that made resistant thyroid-cancer cell lines more vulnerable to CAR T therapy. The evidence is still preclinical: the source notes a preprint, missing public comparison numbers, and the need for replication outside Google. [raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md]

## Why it matters

CellGemma illustrates [[ai-for-science]] as experiment prioritization: a model can reduce the search space while laboratories remain responsible for validation. Its cell-specific tokenization also connects biological representation to [[multimodal-tokenization]], while its open, single-GPU deployment makes [[local-llms]] relevant to smaller research teams.

## Links

- Related entity: [[google-deepmind]]
- Related concepts: [[ai-for-science]], [[ai-healthcare]], [[ai-benchmarking]], [[local-llms]]
