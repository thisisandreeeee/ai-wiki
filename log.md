# Wiki Log

> Chronological record of wiki actions. Append-only.  
> Format: `## [YYYY-MM-DD] action | subject`

## [2026-06-21] create | Wiki initialized

- Created repository scaffold for AI/data-science newsletter wiki.
- Added schema, index, log, and operating rules.

## [2026-06-21] synthesize | Last-two-weeks newsletter corpus

- Synthesized The Neuron, Data Science Weekly, AINews/Latent.Space, and Data Elixir items from 2026-06-08 through 2026-06-21.
- Created 17 Obsidian-style wiki pages across entities, concepts, comparisons, and queries.
- Covered Claude Fable/Mythos access controls, OpenAI product/policy strategy, GLM-5.2/open models, coding-agent evaluation, healthcare AI, self-driving labs, agent control, local LLMs, and reliable data workflows.
- Updated `index.md` with all new pages and provenance-linked summaries.

## [2026-06-23] synthesize | Backfill last-30-days newsletter corpus

- Backfilled raw newsletters from 2026-05-24 through 2026-06-07 to complete last-30-days coverage alongside the existing 2026-06-08 through 2026-06-21 ingest.
- Added concise synthesis pages for Anthropic, Claude Opus 4.8, Cognition, Microsoft, GitHub, NVIDIA, real-world agent evals, recursive self-improvement, RL environment quality, and AI infrastructure economics.
- Updated existing pages for coding-agent evaluation, local LLMs, OpenAI, and Google DeepMind.
- Created `queries/two-week-briefing-2026-05-24-to-2026-06-07.md`.

## [2026-07-06] synthesize | Weekly newsletter batch

- Fetched 34 Gmail newsletter items; 30 were new raw newsletter files added to `raw/newsletters/`, with `raw/newsletters/manifest.json` refreshed by the fetch script.
- Created `concepts/software-factories.md` and `queries/weekly-briefing-2026-07-06.md`.
- Updated `entities/anthropic.md`, `entities/claude-fable-5.md`, `entities/openai.md`, `concepts/ai-infrastructure-economics.md`, `concepts/coding-agent-evaluation.md`, `concepts/frontier-model-access-controls.md`, `concepts/local-llms.md`, `concepts/recursive-self-improvement.md`, `concepts/self-driving-labs.md`, and `comparisons/closed-vs-open-frontier-models.md`.
- Updated `index.md`; adjusted `scripts/lint_wiki.py` to validate raw newsletter hashes over raw bytes so CRLF newsletter bodies are checked without false mismatches.
- Ran wiki validation before PR creation.

## [2026-07-13] synthesize | Weekly newsletter batch

- Fetched 33 Gmail newsletter items; 12 were new raw newsletter files added to `raw/newsletters/`, with `raw/newsletters/manifest.json` refreshed by the fetch script.
- Created `entities/gpt-5-6.md`, `entities/grok-4-5.md`, `entities/modal.md`, `concepts/agent-experience.md`, and `queries/weekly-briefing-2026-07-13.md`.
- Updated `entities/openai.md`, `entities/anthropic.md`, `entities/claude-fable-5.md`, `concepts/software-factories.md`, `concepts/ai-infrastructure-economics.md`, `concepts/coding-agent-evaluation.md`, `concepts/recursive-self-improvement.md`, `concepts/ai-control-roadmaps.md`, and `concepts/frontier-model-access-controls.md`.
- Updated `index.md` and preserved previously ingested raw newsletter files unchanged after the fetch script refreshed their `ingested` dates.
- Ran wiki validation before PR creation.

## [2026-07-18] synthesize | Technical-interview learning resources

- Synthesized eight user-provided ChatGPT learning resources and an attached technical-interview question bank into durable notes on LLM training, Transformer architecture, application interfaces, RAG, agent systems, agent operations, GPU inference, and serving optimization.
- Added `queries/technical-interview-study-guide.md` as a coverage map that emphasizes mechanism, trade-offs, failure modes, and production design rather than rote answers.
- Added a source manifest with original share URLs and hashes for the fetched text and attached PDF; preserved the raw newsletter corpus unchanged.
- Updated `index.md` and ran wiki validation before PR creation.

## [2026-07-20] synthesize | Weekly newsletter batch

- Fetched 25 Gmail newsletter items; 13 were new raw newsletter files added to `raw/newsletters/`, with `raw/newsletters/manifest.json` regenerated to include all 120 raw newsletter captures.
- Preserved previously ingested raw newsletter files unchanged after the fetch script refreshed their `ingested` dates.
- Created `entities/kimi-k3.md`, `entities/inkling.md`, and `queries/weekly-briefing-2026-07-20.md`.
- Updated `entities/openai.md`, `entities/gpt-5-6.md`, `concepts/ai-infrastructure-economics.md`, `concepts/software-factories.md`, `concepts/frontier-model-access-controls.md`, `concepts/self-driving-labs.md`, and `comparisons/closed-vs-open-frontier-models.md`.
- Updated `index.md` and ran wiki validation before PR creation.

## [2026-07-30] synthesize | Weekly newsletter batch

- Fetched 28 Gmail newsletter items; 24 were new raw newsletter files added to `raw/newsletters/` after rebasing onto the 2026-07-20 main update, with `raw/newsletters/manifest.json` regenerated to include all 144 raw newsletter captures.
- Created `queries/weekly-briefing-2026-07-30.md` plus new entity/concept pages for Claude Opus 5, Poolside, Black Forest Labs, Meta, Google Gemini, AI cybersecurity, pacing/frontier governance, model routing, agentic knowledge work, ontology/semantic-layer guardrails, agent memory, robotics, health data interfaces, finance, workplace adoption, and related evaluation/open-data topics.
- Updated `entities/kimi-k3.md`, `entities/openai.md`, `entities/nvidia.md`, `concepts/local-llms.md`, and `comparisons/closed-vs-open-frontier-models.md` with late-July open-model, cyber, health, and governance signals.
- Updated `index.md` and ran wiki validation before PR creation.

## [2026-08-10] synthesize | Weekly newsletter batch

- Fetched 27 Gmail newsletter items; 18 were new raw newsletter files added to `raw/newsletters/`. Preserved the 144 historical manifest entries and added metadata for the 18 new captures, for 162 manifest entries total.
- Created `entities/astra.md`, `entities/baseten.md`, `entities/deepseek-v4-flash.md`, `entities/qwen-3-8-max.md`, `concepts/agent-to-agent-coordination.md`, and `queries/weekly-briefing-2026-08-10.md`.
- Updated `concepts/ai-cybersecurity.md`, `concepts/ai-infrastructure-economics.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agentic-systems.md`, `concepts/coding-agent-evaluation.md`, `concepts/llm-inference-on-gpus.md`, `concepts/llm-inference-optimization.md`, `concepts/local-llms.md`, `concepts/model-routing.md`, `concepts/recursive-self-improvement.md`, `entities/google-deepmind.md`, `entities/gpt-5-6.md`, `entities/meta.md`, `entities/openai.md`, and `comparisons/closed-vs-open-frontier-models.md`.
- Updated `index.md`; preserved previously ingested raw newsletter files unchanged after the fetch script refreshed their dates.

## [2026-08-17] synthesize | Weekly newsletter batch

- Ran `python3 scripts/fetch_gmail_newsletters.py`: fetched 27 Gmail newsletter items; 13 were new raw newsletter sources added under `raw/newsletters/`, and `raw/newsletters/manifest.json` was refreshed to 175 total captures.
- Preserved all previously ingested raw newsletter files unchanged after restoring fetch-script rewrites.
- Created `entities/chai-discovery.md`, `entities/gemini-3-7-flash.md`, `entities/grok-4-6.md`, `entities/muse-glimmer.md`, `concepts/reasoning-trace-security.md`, and `queries/weekly-briefing-2026-08-17.md`.
- Updated `entities/google-deepmind.md`, `entities/google-gemini.md`, `entities/meta.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agent-to-agent-coordination.md`, `concepts/ai-cybersecurity.md`, `concepts/ai-infrastructure-economics.md`, `concepts/coding-agent-evaluation.md`, `concepts/local-llms.md`, `concepts/meta-harnesses.md`, `concepts/model-routing.md`, and `concepts/self-driving-labs.md`.
- Updated `index.md`; validation was run with `python3 scripts/lint_wiki.py` and `python3 -m py_compile scripts/*.py` before delivery.

## [2026-08-24] synthesize | Weekly newsletter batch

- Fetched 28 Gmail newsletter items; 15 were new raw newsletter sources added under `raw/newsletters/`, with the manifest refreshed to include the fetched window.
- Preserved all previously ingested raw newsletter files unchanged after restoring fetch-script rewrites.
- Created `entities/glm-5-3.md`, `entities/openrouter.md`, `entities/simile-ai.md`, and `queries/weekly-briefing-2026-08-24.md`.
- Updated `concepts/ai-finance.md`, `concepts/ai-healthcare.md`, `concepts/ai-infrastructure-economics.md`, `concepts/ai-memory-chip-shortage.md`, `concepts/agent-memory.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agentic-robotics.md`, `concepts/frontier-lab-governance.md`, `concepts/meta-harnesses.md`, `concepts/model-routing.md`, `concepts/real-world-agent-evaluations.md`, `concepts/recursive-self-improvement.md`, `concepts/self-driving-labs.md`, `entities/nvidia.md`, `entities/openai.md`, and `entities/poolside.md`.
- Updated `index.md`; validation and Python syntax checks were run before PR creation.

## [2026-08-31] synthesize | Weekly newsletter batch

- Fetched 29 Gmail newsletter items; 14 were new raw newsletter sources added under `raw/newsletters/`.
- Preserved the 15 previously ingested raw newsletter files that the fetch script rewrote, while retaining the refreshed manifest entries for the new captures.
- Created `entities/cursor.md`, `entities/hugging-face.md`, `entities/hy4-preview.md`, `entities/qwen-3-8-flash-next.md`, `entities/microduck.md`, `entities/lovable.md`, `concepts/ai-engineering.md`, `concepts/physics-foundation-models.md`, `concepts/model-hardware-standard.md`, and `queries/weekly-briefing-2026-08-31.md`.
- Updated `entities/anthropic.md`, `entities/nvidia.md`, `entities/openai.md`, `entities/openai-jalapeno-chip.md`, `entities/glm-5-3.md`, `concepts/ai-cybersecurity.md`, `concepts/agentic-robotics.md`, `concepts/meta-harnesses.md`, `concepts/model-routing.md`, `concepts/local-llms.md`, `concepts/ai-infrastructure-economics.md`, `concepts/ai-saas-disruption.md`, `concepts/agent-memory.md`, `concepts/agent-reliability-and-operations.md`, and `concepts/frontier-lab-governance.md`.
- Updated `index.md`; raw newsletter content remains immutable except for the 14 new captures and manifest maintenance.

## [2026-08-31] lint | 0 issues found

- `python3 scripts/lint_wiki.py`: `OK: 101 wiki pages, 204 raw newsletter sources`.
- `python3 -m py_compile scripts/*.py`: passed with no output.

## [2026-09-07] synthesize | Weekly newsletter batch

- Ran `python3 scripts/fetch_gmail_newsletters.py`: fetched 27 Gmail newsletter items; 14 were new raw newsletter sources added under `raw/newsletters/`, and `raw/newsletters/manifest.json` was refreshed.
- Preserved all previously ingested raw newsletter files unchanged after restoring fetch-script rewrites.
- Created `entities/fal-h3-max.md`, `entities/gemini-3-8-flash.md`, `entities/grok-bot.md`, `entities/muse-spark-1-3.md`, `entities/openclaw.md`, `entities/runway-solaris.md`, and `queries/weekly-briefing-2026-09-07.md`.
- Updated `entities/astra.md`, `entities/anthropic.md`, `entities/claude-fable-5.md`, `entities/google-gemini.md`, `entities/meta.md`, `entities/openai.md`, `entities/nvidia.md`, `entities/hugging-face.md`, `concepts/agent-reliability-and-operations.md`, `concepts/ai-cybersecurity.md`, `concepts/agent-memory.md`, `concepts/software-factories.md`, `concepts/agent-experience.md`, `concepts/model-routing.md`, `concepts/ai-benchmarking.md`, `concepts/local-llms.md`, `concepts/ai-infrastructure-economics.md`, `concepts/frontier-model-access-controls.md`, `concepts/reasoning-trace-security.md`, and `concepts/agent-to-agent-coordination.md`.
- Updated `index.md`; raw newsletter content remains immutable except for the 14 new captures and manifest maintenance.

## [2026-09-14] synthesize | Weekly newsletter batch

- Ran `python3 scripts/fetch_gmail_newsletters.py`: fetched 26 Gmail newsletter items; 12 were new raw newsletter sources added under `raw/newsletters/`, with `raw/newsletters/manifest.json` refreshed.
- Preserved all previously ingested raw newsletter files unchanged after restoring fetch-script rewrites.
- Created `entities/deepseek-v4-1-flash.md`, `concepts/forward-deployed-engineering.md`, `concepts/test-time-compute-scaling.md`, and `queries/weekly-briefing-2026-09-14.md`.
- Updated `entities/astra.md`, `entities/openai.md`, `entities/anthropic.md`, `entities/cognition.md`, `entities/google-deepmind.md`, `concepts/recursive-self-improvement.md`, `concepts/frontier-lab-governance.md`, `concepts/ai-healthcare.md`, `concepts/ai-benchmarking.md`, `concepts/agent-memory.md`, `concepts/agent-reliability-and-operations.md`, `concepts/ai-cybersecurity.md`, `concepts/reasoning-trace-security.md`, `concepts/model-routing.md`, `concepts/local-llms.md`, `concepts/ai-infrastructure-economics.md`, `concepts/software-factories.md`, `concepts/agentic-systems.md`, and `index.md`.
- New raw captures: `raw/newsletters/ainews-2026-09-09-ainews-openai-reports-navier-stokes-singularity-find-in-88-hours-using.md`, `raw/newsletters/ainews-2026-09-12-ainews-deepseek-v4-1-flash-763b-p8b-d16b-novel-causal-encoder-decoder.md`, `raw/newsletters/data-science-weekly-2026-09-10-data-science-weekly-issue-668.md`, `raw/newsletters/latent-space-2026-09-07-the-frontier-aeo-tracker-what-astra-chooses-and-every-other-frontier-m.md`, `raw/newsletters/latent-space-2026-09-12-the-rise-of-the-forward-deployed-engineer-and-how-to-do-the-job-right.md`, `raw/newsletters/the-neuron-2026-09-07-openai-s-data-vs-its-chief-scientist-s-fear.md`, `raw/newsletters/the-neuron-2026-09-08-ai-drug-reversed-aging-markers.md`, `raw/newsletters/the-neuron-2026-09-09-openai-s-1m-math-breakthrough-sparked-a-fight-with-anthropic.md`, `raw/newsletters/the-neuron-2026-09-10-anthropic-researcher-sounds-the-alarm.md`, `raw/newsletters/the-neuron-2026-09-11-openai-advances-another-millennium-problem.md`, `raw/newsletters/the-neuron-2026-09-11-we-re-not-being-clingy-but-we-miss-you.md`, and `raw/newsletters/the-neuron-2026-09-13-openai-asked-congress-if-ai-can-slow-down.md`.

## [2026-09-15] synthesize | User-provided multimodal tokenization diagram

- Ingested user-provided diagram "How Different Modalities Become Tokens".
- Added `raw/learning-resources/multimodal-tokenization-image.md` manifest; the image stays in the user's Hermes image cache, referenced by sha256 `f8797f61a5b36d542409423a112cfe63a62f9f3c4d1c5096712a9455e389393f`.
- Created `concepts/multimodal-tokenization.md` covering text/image/audio/video/3D/robotics preprocessing, the `[N × D]` encoder interface, and fusion into a unified token sequence.
- Updated `concepts/attention-and-transformer-architecture.md` with a cross-link to the new page.
- Updated `index.md` and ran wiki validation before PR creation.

## [2026-09-21] synthesize | Weekly newsletter batch

- Ran `python3 scripts/fetch_gmail_newsletters.py`: fetched 26 Gmail newsletter items; 14 were new raw newsletter sources added under `raw/newsletters/`, with `raw/newsletters/manifest.json` refreshed.
- Preserved previously ingested raw newsletter files unchanged after restoring fetch-script rewrites; retained the refreshed manifest and the 14 new captures.
- Created `entities/aiuc.md`, `entities/jev.md`, `entities/recursive.md`, `concepts/game-based-capability-training.md`, `concepts/third-party-ai-evaluation.md`, and `queries/weekly-briefing-2026-09-21.md`.
- Updated `entities/anthropic.md`, `entities/astra.md`, `entities/openai.md`, `concepts/ai-benchmarking.md`, `concepts/ai-control-roadmaps.md`, `concepts/ai-cybersecurity.md`, `concepts/agent-reliability-and-operations.md`, `concepts/frontier-lab-governance.md`, `concepts/real-world-agent-evaluations.md`, `concepts/recursive-self-improvement.md`, and `concepts/software-factories.md`.
- Updated `index.md`; raw newsletter content remains immutable except for the 14 new captures and manifest maintenance.

## [2026-09-28] synthesize | Weekly newsletter batch

- Ran `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/fetch_gmail_newsletters.py`: fetched 28 Gmail newsletter items; 18 were new raw newsletter sources added under `raw/newsletters/`, and `raw/newsletters/manifest.json` was refreshed.
- Created `entities/claude-opus-5-5.md`, `entities/mimo-v2-6-pro.md`, `entities/muse-charm.md`, `entities/runway-worldprompt.md`, `concepts/ai-for-science.md`, and `queries/weekly-briefing-2026-09-28.md`.
- Updated `entities/anthropic.md`, `entities/jev.md`, `entities/meta.md`, `entities/openai.md`, `entities/openrouter.md`, `concepts/agent-reliability-and-operations.md`, `concepts/ai-benchmarking.md`, `concepts/ai-cybersecurity.md`, `concepts/model-routing.md`, `concepts/recursive-self-improvement.md`, `concepts/self-driving-labs.md`, and `index.md`.
- Preserved previously ingested raw newsletter files unchanged; retained the 18 new captures and refreshed manifest.

## [2026-09-28] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 125 wiki pages, 262 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-10-05] synthesize | Weekly newsletter batch

- Ran `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/fetch_gmail_newsletters.py`: fetched 15 new raw newsletter sources dated 2026-09-28 through 2026-10-04; `raw/newsletters/manifest.json` was refreshed.
- Created `entities/openai-dots.md`, `entities/gemini-4-argon.md`, `concepts/decision-models.md`, `concepts/mutable-software.md`, and `queries/weekly-briefing-2026-10-05.md`.
- Updated `entities/openai.md`, `entities/anthropic.md`, `entities/google-gemini.md`, `entities/jev.md`, `concepts/agentic-systems.md`, `concepts/agent-reliability-and-operations.md`, `concepts/ai-benchmarking.md`, `concepts/model-routing.md`, `concepts/frontier-lab-governance.md`, `concepts/ai-infrastructure-economics.md`, `concepts/software-factories.md`, `concepts/agentic-knowledge-work.md`, `concepts/agent-experience.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 15 new captures and refreshed manifest.

## [2026-10-05] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 130 wiki pages, 277 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-10-12] synthesize | Weekly newsletter batch

- Ran `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/fetch_gmail_newsletters.py`: fetched 19 new raw newsletter sources dated 2026-10-05 through 2026-10-11; `raw/newsletters/manifest.json` was refreshed.
- Created `entities/claude-haiku-5-5.md`, `entities/mistral-large-4.md`, `entities/periodic-labs.md`, `entities/reflection-beam.md`, `entities/stacklok.md`, `entities/standard-bots.md`, and `queries/weekly-briefing-2026-10-12.md`.
- Updated `entities/anthropic.md`, `entities/jev.md`, `entities/openai.md`, `concepts/agent-experience.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agentic-robotics.md`, `concepts/ai-benchmarking.md`, `concepts/ai-for-science.md`, `concepts/ai-infrastructure-economics.md`, `concepts/self-driving-labs.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 19 new captures and refreshed manifest.

## [2026-10-12] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 137 wiki pages, 296 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-10-19] synthesize | Weekly newsletter batch

- Fetched 18 new raw newsletter sources dated 2026-10-12 through 2026-10-18; `raw/newsletters/manifest.json` was refreshed.
- Created `entities/dyna-2.md`, `entities/leash-bio.md`, `entities/muse-spark-open.md`, `entities/muse-wonder.md`, and `queries/weekly-briefing-2026-10-19.md`.
- Updated `concepts/agentic-robotics.md`, `concepts/ai-benchmarking.md`, `concepts/agent-reliability-and-operations.md`, `concepts/workplace-ai-adoption.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 18 new captures and refreshed manifest.

## [2026-10-19] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 142 wiki pages, 314 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-10-26] synthesize | Weekly newsletter batch

- Fetched 15 new raw newsletter sources dated 2026-10-19 through 2026-10-25; `raw/newsletters/manifest.json` was refreshed.
- Created `entities/claude-duet.md`, `entities/deepinfer.md`, `entities/mai-dxo.md`, `entities/moshi.md`, `entities/tenex.md`, and `queries/weekly-briefing-2026-10-26.md`.
- Updated `entities/anthropic.md`, `entities/deepseek-v4-1-flash.md`, `entities/microsoft.md`, `entities/modal.md`, `entities/openai.md`, `concepts/agent-experience.md`, `concepts/agent-reliability-and-operations.md`, `concepts/ai-cybersecurity.md`, `concepts/ai-healthcare.md`, `concepts/ai-in-finance.md`, `concepts/ai-infrastructure-economics.md`, `concepts/mutable-software.md`, `concepts/software-factories.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 15 new captures and refreshed manifest.

## [2026-10-26] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 148 wiki pages, 329 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-11-02] synthesize | Weekly newsletter batch

- Fetched 24 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-10-26 through 2026-11-01. `raw/newsletters/manifest.json` was refreshed.
- Created `concepts/agent-mediated-advertising.md`, `concepts/ai-chatbot-child-safety.md`, and `queries/weekly-briefing-2026-11-02.md`.
- Updated `entities/google-gemini.md`, `entities/gpt-5-6.md`, `entities/mistral-large-4.md`, `entities/openai.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agentic-robotics.md`, `concepts/ai-benchmarking.md`, `concepts/ai-cybersecurity.md`, `concepts/frontier-model-access-controls.md`, `concepts/semantic-layer-for-ai.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 9 new captures and refreshed manifest.

## [2026-11-02] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 151 wiki pages, 338 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-11-09] synthesize | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 8 were new raw newsletter sources dated 2026-11-02 through 2026-11-08. `raw/newsletters/manifest.json` was refreshed.
- Created `concepts/ai-in-education.md` and `queries/weekly-briefing-2026-11-09.md`.
- Updated `entities/microsoft.md`, `entities/openai.md`, `entities/gpt-5-6.md`, `concepts/ai-cybersecurity.md`, `concepts/frontier-model-access-controls.md`, `concepts/ai-infrastructure-economics.md`, `concepts/ai-benchmarking.md`, `concepts/agent-reliability-and-operations.md`, `concepts/reliable-data-pipelines.md`, and `index.md`.
- Preserved existing raw newsletter files unchanged; retained the 8 new captures and refreshed manifest.

## [2026-11-09] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 153 wiki pages, 346 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-11-16] synthesize | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-11-09 through 2026-11-15. `raw/newsletters/manifest.json` was refreshed.
- New raw sources: `raw/newsletters/data-elixir-2026-11-10-data-elixir-issue-597.md`, `raw/newsletters/data-science-weekly-2026-11-13-data-science-weekly-issue-677.md`, `raw/newsletters/the-neuron-2026-11-09-would-you-trust-ai-math.md`, `raw/newsletters/the-neuron-2026-11-10-anthropic-released-claude-fable-5-2.md`, `raw/newsletters/the-neuron-2026-11-11-will-claude-join-your-meeting.md`, `raw/newsletters/the-neuron-2026-11-12-dna-isn-t-one-recipe-says-google-s-new-ai.md`, `raw/newsletters/the-neuron-2026-11-13-jensen-huang-resigned-as-nvidia-ceo.md`, `raw/newsletters/the-neuron-2026-11-14-deep-dive-the-future-of-work-is-multiplayer.md`, and `raw/newsletters/the-neuron-2026-11-15-what-happens-when-ai-takes-a-city-job.md`.
- Created `concepts/formal-verification-for-ai.md` and `queries/weekly-briefing-2026-11-16.md`.
- Updated `entities/anthropic.md`, `entities/claude-fable-5.md`, `entities/google-deepmind.md`, `entities/google-gemini.md`, `entities/nvidia.md`, `entities/openai.md`, `concepts/ai-for-science.md`, `concepts/ai-benchmarking.md`, `concepts/ai-cybersecurity.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agent-to-agent-coordination.md`, `concepts/agentic-knowledge-work.md`, `concepts/frontier-model-access-controls.md`, and `concepts/workplace-ai-adoption.md`.
- Updated `index.md`; existing raw newsletter captures were preserved unchanged except for the newly fetched files and refreshed manifest.

## [2026-11-23] synthesize | Weekly newsletter batch

- Fetched 18 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-11-16 through 2026-11-22. `raw/newsletters/manifest.json` was refreshed.
- Created `queries/weekly-briefing-2026-11-23.md`.
- Updated `entities/anthropic.md`, `entities/astra.md`, `entities/meta.md`, `entities/nvidia.md`, `entities/openai.md`, `concepts/agent-memory.md`, `concepts/agent-reliability-and-operations.md`, `concepts/agentic-knowledge-work.md`, `concepts/ai-benchmarking.md`, `concepts/ai-cybersecurity.md`, `concepts/ai-for-science.md`, `concepts/reliable-data-pipelines.md`, and `index.md`.
- Preserved existing raw newsletter captures unchanged; retained the 9 new captures and refreshed manifest.

## [2026-11-30] ingest | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 8 were new raw newsletter sources dated 2026-11-23 through 2026-11-29. `raw/newsletters/manifest.json` was refreshed.
- New raw sources: `raw/newsletters/data-science-weekly-2026-11-26-data-science-weekly-issue-679.md`, `raw/newsletters/the-neuron-2026-11-23-will-openai-s-rivals-sign-its-ai-limits.md`, `raw/newsletters/the-neuron-2026-11-24-nvidia-s-board-said-no-then-yes.md`, `raw/newsletters/the-neuron-2026-11-25-google-s-easy-exam-still-trips-top-ai.md`, `raw/newsletters/the-neuron-2026-11-26-claude-for-mayor-amodei-says-no.md`, `raw/newsletters/the-neuron-2026-11-27-openai-claims-matrix-math-s-exact-limit.md`, `raw/newsletters/the-neuron-2026-11-28-what-could-you-hand-off-to-ai-this-week.md`, and `raw/newsletters/the-neuron-2026-11-29-schools-are-hiding-google-s-ai-search-answers.md`.
- Created `queries/weekly-briefing-2026-11-30.md`.
- Updated `entities/openai.md`, `entities/nvidia.md`, `entities/google-deepmind.md`, `entities/anthropic.md`, `concepts/ai-in-education.md`, `concepts/formal-verification-for-ai.md`, `concepts/ai-benchmarking.md`, `concepts/frontier-lab-governance.md`, `concepts/agent-reliability-and-operations.md`, `concepts/reliable-data-pipelines.md`, and `index.md`.
- Existing raw newsletter captures were restored unchanged; only the 8 new captures and refreshed manifest were retained.

## [2026-12-07] ingest | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-11-30 through 2026-12-06. `raw/newsletters/manifest.json` was refreshed.
- New raw sources: `raw/newsletters/data-elixir-2026-12-01-data-elixir-issue-599.md`, `raw/newsletters/data-science-weekly-2026-12-04-data-science-weekly-issue-680.md`, `raw/newsletters/the-neuron-2026-11-30-your-ai-s-side-gig-treatments-for-rare-diseases.md`, `raw/newsletters/the-neuron-2026-12-01-anthropic-and-openai-want-ai-speed-limits.md`, `raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md`, `raw/newsletters/the-neuron-2026-12-03-8-tech-giants-want-new-encryption.md`, `raw/newsletters/the-neuron-2026-12-04-is-your-phone-ready-for-med-ai.md`, `raw/newsletters/the-neuron-2026-12-05-are-you-the-person-who-shows-everyone-what-ai-can-actually-do.md`, and `raw/newsletters/the-neuron-2026-12-06-what-100m-buys-nonprofits-beyond-ai-tools.md`.
- Created `entities/cellgemma.md`, `entities/medgemma-2.md`, and `queries/weekly-briefing-2026-12-07.md`.
- Updated `entities/anthropic.md`, `entities/google-deepmind.md`, `entities/nvidia.md`, `entities/openai.md`, `concepts/ai-benchmarking.md`, `concepts/ai-for-science.md`, `concepts/ai-health-data-interfaces.md`, `concepts/ai-healthcare.md`, `concepts/formal-verification-for-ai.md`, `concepts/forward-deployed-engineering.md`, `concepts/frontier-lab-governance.md`, `concepts/reliable-data-pipelines.md`, and `index.md`.
- Existing raw newsletter captures were restored unchanged; only the 9 new captures and refreshed manifest were retained.

## [2026-11-30] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 157 wiki pages, 372 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-12-14] synthesize | Weekly newsletter batch

- Fetched 18 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-12-07 through 2026-12-13. Preserved previously ingested raw newsletter captures unchanged and retained the refreshed manifest.
- Created `queries/weekly-briefing-2026-12-14.md`.
- Updated entity pages for Anthropic, Google DeepMind, Meta, NVIDIA, and OpenAI.
- Updated concept/comparison pages for agent experience, agent reliability and operations, agentic knowledge work, AI benchmarking, AI healthcare, formal verification for AI, frontier lab governance, the LLM application interface, local LLMs, model routing, reliable data pipelines, and closed vs open frontier models.
- Sources include The Neuron, Data Elixir, and Data Science Weekly captures from the 2026-12-07 through 2026-12-13 window.

## [2026-12-21] ingest | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 8 were new raw newsletter sources dated 2026-12-14 through 2026-12-20. Preserved existing raw newsletter captures unchanged and retained the refreshed manifest.
- New raw sources: `raw/newsletters/data-elixir-2026-12-15-data-elixir-issue-601.md`, `raw/newsletters/data-science-weekly-2026-12-17-data-science-weekly-issue-682.md`, `raw/newsletters/the-neuron-2026-12-14-claude-s-top-ask-is-safer-ai.md`, `raw/newsletters/the-neuron-2026-12-15-openai-launches-skydive-for-mac-control.md`, `raw/newsletters/the-neuron-2026-12-16-anthropic-now-runs-eight-ai-agents-per-employee.md`, `raw/newsletters/the-neuron-2026-12-17-google-s-titanium-just-handed-security-teams-100-bugs.md`, `raw/newsletters/the-neuron-2026-12-18-anthropic-s-100m-science-experiment.md`, and `raw/newsletters/the-neuron-2026-12-20-chatgpt-live-can-now-watch-and-respond.md`.
- Created `entities/gemini-titanium.md` and `queries/weekly-briefing-2026-12-21.md`.
- Updated `entities/anthropic.md`, `entities/google-deepmind.md`, `entities/inkling.md`, `entities/openai.md`, `concepts/ai-for-science.md`, `concepts/ai-cybersecurity.md`, `concepts/ai-benchmarking.md`, `concepts/agentic-knowledge-work.md`, and `index.md`.

## [2026-12-21] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 163 wiki pages, 398 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

## [2026-12-28] synthesize | Weekly newsletter batch

- Fetched 17 Gmail newsletter items; 9 were new raw newsletter sources dated 2026-12-21 through 2026-12-27. Existing raw newsletter captures were restored unchanged; only the 9 new captures and refreshed manifest were retained.
- New raw sources: `raw/newsletters/data-elixir-2026-12-22-data-elixir-issue-602.md`, `raw/newsletters/data-science-weekly-2026-12-24-data-science-weekly-issue-683.md`, `raw/newsletters/the-neuron-2026-12-21-claude-opus-will-block-ai-pretraining-research.md`, `raw/newsletters/the-neuron-2026-12-22-anthropic-dropped-two-new-claude-models.md`, `raw/newsletters/the-neuron-2026-12-23-how-gpt-ada-built-an-ai-in-73-hours.md`, `raw/newsletters/the-neuron-2026-12-24-want-50-off-3-months-of-neuron-academy.md`, `raw/newsletters/the-neuron-2026-12-24-your-laptop-may-match-fable-next-year.md`, `raw/newsletters/the-neuron-2026-12-25-merry-christmas-humans.md`, and `raw/newsletters/the-neuron-2026-12-27-ai-just-got-promoted-to-middle-management.md`.
- Created `queries/weekly-briefing-2026-12-28.md`.
- Updated `entities/anthropic.md`, `entities/openai.md`, `concepts/agentic-knowledge-work.md`, `concepts/ai-benchmarking.md`, `concepts/agent-reliability-and-operations.md`, `concepts/frontier-model-access-controls.md`, `concepts/recursive-self-improvement.md`, `concepts/local-llms.md`, and `index.md`.

## [2026-12-28] lint | 0 issues found

- `/home/janet/.hermes/venvs/ai-wiki/bin/python scripts/lint_wiki.py`: `OK: 164 wiki pages, 407 raw newsletter sources`.
- `/home/janet/.hermes/venvs/ai-wiki/bin/python -m py_compile scripts/*.py`: passed with no output.

