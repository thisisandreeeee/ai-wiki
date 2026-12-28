---
title: AI Benchmarking
created: 2026-07-30
updated: 2026-12-28
type: concept
tags: [ai, research, model]
sources: [raw/newsletters/ainews-2026-07-25-ainews-claude-opus-5-fable-level-performance-at-opus-price-half-fable.md, raw/newsletters/ainews-2026-07-29-ainews-ai-is-eating-finance-aie-nyc-now-open.md, raw/newsletters/ainews-2026-07-24-ainews-black-forest-labs-flux-3-multimodal-flow-models-that-beat-seeda.md, raw/newsletters/ainews-2026-09-02-ainews-claude-fable-mythos-5-1-new-sota-model-75-cache-price-cut-but-7.md, raw/newsletters/ainews-2026-09-03-ainews-muse-spark-1-3-matches-gpt-5-6-sol-confirming-meta-superintelli.md, raw/newsletters/the-neuron-2026-09-03-new-google-meta-and-maybe-openai-models.md, raw/newsletters/ainews-2026-09-04-ainews-gpt-6-astra-openai-s-biggest-llm-launch-of-all-time.md, raw/newsletters/ainews-2026-09-01-ainews-fal-s-h3-max-live-breaks-the-infinite-videogen-barrier.md, raw/newsletters/the-neuron-2026-09-07-openai-s-data-vs-its-chief-scientist-s-fear.md, raw/newsletters/the-neuron-2026-09-09-openai-s-1m-math-breakthrough-sparked-a-fight-with-anthropic.md, raw/newsletters/the-neuron-2026-09-11-openai-advances-another-millennium-problem.md, raw/newsletters/ainews-2026-09-16-ainews-jev-a-system-one-model-that-only-decides-classifies-routes-scor.md, raw/newsletters/ainews-2026-09-17-ainews-reality-checks-on-ai-news-yegge-shuts-down-gas-town-databricks.md, raw/newsletters/latent-space-2026-09-15-can-skills-learned-in-games-transfer-to-real-world-work.md, raw/newsletters/the-neuron-2026-09-18-ai-agents-just-out-mathed-us.md]
confidence: medium
---

# AI Benchmarking

## December 2026: evaluate judgment and the whole job

Mercor's sponsored CoworkerBench tests agents on 100 workday-long tasks across 60 occupations in a simulated organization. The reported agents passed 93% of technical checks but only 61% of discretion-and-fairness checks, so the result is a lead rather than a portable ranking. It reinforces that workplace evaluation must include judgment, policy compliance, and social context—not only technical task completion. [[agentic-knowledge-work]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-12-08-data-elixir-issue-600.md]

Vercel's year-end report supplies an economic benchmark: agents made 4.2 times as many model calls and cost 3.3 times as much per hour as chat apps in the analyzed traffic, while open-weight models handled 62% of tokens but about 31% of estimated spend. These are provider-reported gateway figures; the durable metric remains cost per verified outcome after retries, tools, and human review. [[model-routing]] [[closed-vs-open-frontier-models]] [raw/newsletters/the-neuron-2026-12-13-open-weight-models-took-62-of-ai-traffic.md]

**AI benchmarking** is the measurement of model and agent capability across static tasks, dynamic environments, cost curves, and real-world workflows.

## July 2026 signal

Claude Opus 5 exposed benchmark friction: Epoch placed it just below Fable 5 overall while matching Fable on software engineering, but practitioners argued the aggregate score understated practical coding and tool-use gains. The same source noted a puzzling case where higher effort did not improve FrontierCode results. [raw/newsletters/ainews-2026-07-25-ainews-claude-opus-5-fable-level-performance-at-opus-price-half-fable.md:19-37]

AINews also surfaced more operational eval designs: HANDBOOK.md tests whether agents follow policy the permitted way, Enterprise Worlds / ITSMBench targets enterprise realism, and expenditure horizon compares humans and agents as a function of spend. [raw/newsletters/ainews-2026-07-29-ainews-ai-is-eating-finance-aie-nyc-now-open.md:46-49]

## Why it matters

The corpus is moving away from one-number leaderboards toward slice-specific, cost-aware, harness-aware evaluation. That makes [[coding-agent-evaluation]], [[real-world-agent-evaluations]], and [[model-routing]] central to practical model selection.

## September 2026: benchmarks must expose the harness

The Astra launch made harness sensitivity impossible to ignore. Reported ARC-AGI-3 performance ranged from roughly 63% in a standard setup to about 99–99.9% with a provider adapter preserving opaque reasoning state and native compaction. Artificial Analysis found Astra strong on coding-agent token efficiency but mixed on general-intelligence and some coding slices. These are not mutually exclusive results; they measure different systems. [raw/newsletters/ainews-2026-09-04-ainews-gpt-6-astra-openai-s-biggest-llm-launch-of-all-time.md]

The workhorse comparison points to the next metric: cost to a verified completed task. Gemini 3.8 Flash, Muse Spark 1.3, and Fable 5.1 trade off price, speed, tool calls, cache reuse, and success behavior. Benchmark reports should disclose model version, harness, effort, tool latency, retries, state handling, and whether partner or vendor code selected the trajectory. [raw/newsletters/the-neuron-2026-09-02-fable-5-1-is-here-what-changed.md][raw/newsletters/the-neuron-2026-09-03-new-google-meta-and-maybe-openai-models.md]

Generative systems need the same discipline. fal’s continuous H3 Max work crossed into faster-than-realtime video generation, while Solaris was preferred over code-generated interfaces in a source-reported evaluator comparison; both still require tests for temporal or interaction consistency rather than visual impressiveness alone. [raw/newsletters/ainews-2026-09-01-ainews-fal-s-h3-max-live-breaks-the-infinite-videogen-barrier.md][raw/newsletters/the-neuron-2026-09-01-runway-solaris-treats-software-like-video.md]

## Mid-September 2026: evaluate the job and the evidence chain

The new coverage recommends turning recurring corrections into a personal benchmark: preserve the original task and sources, convert each correction into a yes/no criterion, score the result independently, then compare models on the same workload. This complements public benchmarks by measuring completion, intervention count, time, and cost for the user’s actual job. [raw/newsletters/the-neuron-2026-09-11-openai-advances-another-millennium-problem.md]

The reported Navier–Stokes effort adds a higher-order benchmark problem. A 10,000-agent, 88-hour run should disclose aggregate compute, communication topology, tool and Lean-verification setup, human contribution, cost, and independent replication—not only the final proof claim. The reported second Millennium-problem progress is not yet independently assessable because the problem and artifact are unnamed. [[test-time-compute-scaling]] captures this evidence-chain requirement. [raw/newsletters/ainews-2026-09-09-ainews-openai-reports-navier-stokes-singularity-find-in-88-hours-using.md][raw/newsletters/the-neuron-2026-09-09-openai-s-1m-math-breakthrough-sparked-a-fight-with-anthropic.md][raw/newsletters/the-neuron-2026-09-11-openai-advances-another-millennium-problem.md]

## September 2026: specialist models and outcome metrics

JEV reframes benchmarking around bounded decisions. TypeSafe’s reported speed and cost figures are attractive, but the relevant evaluation is calibration, abstention, downstream error, and cost per verified decision—not token-equivalent pricing alone. Community reproductions such as Laya and Bespoke Nimble make the category testable, while their results remain non-standardized. [[jev]] [raw/newsletters/ainews-2026-09-16-ainews-jev-a-system-one-model-that-only-decides-classifies-routes-scor.md][raw/newsletters/ainews-2026-09-19-ainews-here-are-6-clones-of-jev-in-2-days.md]

The Databricks Astra rollout is a useful counterexample to simplistic cost claims: the source reports stronger performance on high-complexity tasks but roughly 60% higher total coding spend across about 3,500 engineers. Benchmarking should therefore report user adoption, task mix, intervention, and total spend, not only benchmark score or per-token price. [raw/newsletters/ainews-2026-09-17-ainews-reality-checks-on-ai-news-yegge-shuts-down-gas-town-databricks.md]

Game-based training adds a transfer dimension. Improvement inside an RL environment is not enough; the benchmark must show whether a task interface and trajectory improve an external workload, under comparable tools and verification. [[game-based-capability-training]] [raw/newsletters/latent-space-2026-09-15-can-skills-learned-in-games-transfer-to-real-world-work.md]

## September 28 update: benchmark the completed system

The Opus 5.5 versus GPT-6 Sol coverage makes cost-per-success explicit: report quality together with reasoning effort, elapsed time, retries, tool calls, and human rescue. JEV adds calibration and abstention for bounded decisions; MiMo-V2.6-Pro adds the need to disclose RL environments, graders, and missing task data. [[model-routing]], [[jev]], and [[mimo-v2-6-pro]] are part of the same evidence chain. [raw/newsletters/the-neuron-2026-09-23-new-gpt-6-and-claude-models-start-a-price-war.md][raw/newsletters/ainews-2026-09-25-ainews-the-future-of-latent-space.md][raw/newsletters/ainews-2026-09-22-ainews-xiaomi-mimo-v2-6-pro-1t-a42b-the-new-top-open-weights-model-tra.md]

Physical and scientific systems need outcome tests too. RoboHarm tests whether a robot-control model refuses dangerous actions in embodiment, while ERA and agentic biology workflows require independent verification that a score or candidate corresponds to a real scientific result. [[agentic-robotics]] and [[ai-for-science]] extend benchmarking beyond static answer accuracy. [raw/newsletters/the-neuron-2026-09-21-claude-failed-kitchen-safety-101.md][raw/newsletters/latent-space-2026-09-22-an-oscar-two-asteroids-and-the-algorithm-in-your-sklearn-john-platt-on.md]

## October 2026: benchmark the full execution system

The new model comparisons make harness disclosure even more important. Argon, Sol, Astra, Opus, and Sonnet trade places across coding, agent, hallucination, and knowledge-work suites; some figures are provider-reported or disputed. Report model version, harness, effort, cache behavior, tool latency, retries, output length, environment, and evaluator protocol before treating a ranking as portable. [[gemini-4-argon]] [raw/newsletters/ainews-2026-10-01-ainews-gemini-4-argon-gdm-s-answer-to-astra-fable-with-1m-output.md][raw/newsletters/ainews-2026-09-30-ainews-openai-devday-2026-dots-6-1-sol-ultrafast-decisions-api-agents.md]

CUA-speedrun and the anecdotal Ultrafast reports reinforce a completed-task metric: faster generation does not imply proportionally faster work when tools, environment startup, verification, or human supervision dominate. Decision models require an additional calibration and abstention layer. [[decision-models]] [raw/newsletters/ainews-2026-10-02-pi-1-0-pi-durable-and-aie-nyc.md][raw/newsletters/latent-space-2026-09-30-why-dwarkesh-is-wrong-about-computer-use-how-openai-shipped-its-jev-co.md]

## October 2026: verify the artifact and the research claim

The OpenAI math release reinforces evidence-chain benchmarking. Report corpus size, problem selection, compute, formalization status, independent review, and reusable artifacts; do not treat 722 manuscripts as 722 validated discoveries. [[ai-for-science]] [raw/newsletters/ainews-2026-10-07-ainews-quasi-riemann-hypothesis-openai-publishes-722-math-papers-solvi.md][raw/newsletters/the-neuron-2026-10-07-722-math-manuscripts-one-openai-model.md]

Haiku 5.5 and Mistral Large 4 show why model rankings need token use, context tier, refusal behavior, task cost, and openness status alongside headline scores. Early reports can disagree because evaluators use different harnesses, effort settings, and cost models. [[claude-haiku-5-5]] [[mistral-large-4]] [raw/newsletters/ainews-2026-10-08-ainews-claude-haiku-5-5-better-than-gpt-6-luna-at-the-same-pricing.md][raw/newsletters/ainews-2026-10-07-ainews-quasi-riemann-hypothesis-openai-publishes-722-math-papers-solvi.md]

For generated work artifacts, evaluate formula correctness, source/query traceability, editability, and user recovery—not only visual quality. For clinical and physical systems, add comparison groups, human-oversight transitions, safety failures, uptime, and authorized outcomes. [[agent-experience]] [[real-world-agent-evaluations]] [raw/newsletters/the-neuron-2026-10-09-new-claude-dashboards-use-your-live-data.md][raw/newsletters/the-neuron-2026-10-11-a-chatbot-interviewed-98-patients-then-what.md]

## October 2026: benchmark openness and physical persistence

Muse Spark Open adds a useful distinction between open weights and practical openness: deployment artifacts and local runtimes widen experimentation, but model size, license terms, safety tuning, and weaker reported agentic results still shape who can use it and for what. [[muse-spark-open]] [raw/newsletters/ainews-2026-10-16-ainews-agents-disprove-polysemanticity-greatly-improve-interpretabilit.md]

Dyna-2 and Leash Bio point to two under-measured evaluation surfaces. Physical agents need long-horizon recovery and authorized execution; scientific agents need reproducible experimental feedback and independent verification rather than only benchmark scores. [[dyna-2]] [[leash-bio]] [raw/newsletters/latent-space-2026-10-13-dyna-2-general-purpose-physical-agents-with-hour-long-autonomy-jason-m.md][raw/newsletters/latent-space-2026-10-14-lab-in-the-loop-at-compute-speed-ian-quigley-leash-bio.md]

## Late October: benchmark claims need independent replay

OpenAI's Terra coverage gives a compact example of benchmark drift: OpenAI claims a 15-point gain on Agents' Last Exam and more than threefold speed at roughly one-third the cost, while an independent three-run form test found a smaller speed gap and showed both models completing the fields correctly. The useful comparison is task-specific accuracy, elapsed time, retries, and cost—not a vendor headline detached from the harness. [[gpt-5-6]] [[model-routing]] [raw/newsletters/the-neuron-2026-10-27-openai-s-terra-can-enter-your-invoices.md]

The same discipline applies to OpenAI's reported Exponential Time Hypothesis disproof. Lean checking is a valuable artifact-level test, but expert review still needs to establish whether the formal result means what the announcement claims and whether any software consequence follows. [[ai-for-science]] [raw/newsletters/the-neuron-2026-10-27-openai-s-terra-can-enter-your-invoices.md]

Mistral Large 4 adds openness and safety dimensions to model comparison: reported coding-agent results, token use, context size, refusal rates, licensing, and the behavior of modified public weights all matter. The comparison is not portable until the model, harness, test set, deployment, and evaluator are independently reproducible. [[mistral-large-4]] [[closed-vs-open-frontier-models]] [raw/newsletters/the-neuron-2026-10-30-you-can-now-download-mistral-large-4.md]

## November 2026: benchmark real work and data judgment

Mercor's APEX-Agents leaderboard is reported as comparing complex banking, consulting, and legal assignments; the issue says Google's Gemini 4 models lead Sonnet 5.5 and Opus 5.5. Because the item is sponsor-linked and the methodology is not reproduced in the newsletter, treat the ranking as a lead rather than independent evidence. The durable benchmark question is whether task definitions, environments, tool use, human intervention, and cost are disclosed well enough to replay. [[model-routing]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-11-03-data-elixir-issue-596.md]

Data Science Weekly's issue highlights a study benchmarking 17 end-to-end workflows across five analytical families and separating inferential validity, signal recovery, and predictive calibration. It also surfaces a practical warning that exploratory data analysis still requires personally inspecting data: LLM assistance may accelerate work without replacing human judgment about data quality and unexpected structure. [[reliable-data-pipelines]] [raw/newsletters/data-science-weekly-2026-11-05-data-science-weekly-issue-676.md]

The new causal-ML links reinforce that predictive accuracy is not treatment-effect quality: simulated cases with known effects are useful for testing when causal methods outperform standard language, generalized-linear, or gradient-boosting models. Multiple imputation and regression-test practices from the same batch point toward benchmarks that score uncertainty, calibration, and reproducibility—not only a final answer. [[agent-reliability-and-operations]] [raw/newsletters/data-elixir-2026-11-03-data-elixir-issue-596.md]

## November 2026: completion and reproducibility over headline scores

Co-Design Bench, described in The Neuron's AI skill section, tested coding agents on 273 real app-editing tasks with 2,331 hidden acceptance criteria. The best of ten models met 69.9% of criteria on an average task but fully completed only 26.4% of tasks. A judge checked each criterion against evidence and a separate verifier challenged each pass. The benchmark supports a sharper definition of completion, while its checklist-remediation workflow remains an adaptation rather than a tested intervention. [[coding-agent-evaluation]] [[third-party-ai-evaluation]] [raw/newsletters/the-neuron-2026-11-09-would-you-trust-ai-math.md]

Data Elixir's coverage adds two reproducibility warnings. A sponsored APEX-Agents leaderboard ranks models on complex banking, consulting, and legal work but does not reproduce enough methodology in the newsletter to support a portable ranking. E-means was promoted as roughly 10x faster than k-means, while an attempted reproduction measured 1.5x; implementation details and benchmark setup changed the conclusion. [[model-routing]] [[reliable-data-pipelines]] [raw/newsletters/data-elixir-2026-11-10-data-elixir-issue-597.md]

These examples reinforce the evidence chain: disclose task definitions, hidden criteria, model and harness, retries, verifier protocol, compute, and cost; preserve raw outputs; and rerun the result before generalizing it.

## November 2026: long-horizon engineering and reproducibility

Mercor's sponsored OpenWorldEngineer leaderboard is reported to test agents on 26 long-horizon tasks across software, machine learning, and scientific computing, graded with hidden tests. The source says results vary sharply; because the item is sponsor-linked and the newsletter does not reproduce the full method, treat it as a lead rather than an independent ranking. The durable benchmark design is to measure project completion and hidden acceptance criteria, not only a short coding score. [[coding-agent-evaluation]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-11-17-data-elixir-issue-598.md]

The same batch's honest-omics example reports a popular pipeline's AUC falling from 0.89 to 0.59 after feature-selection leakage was corrected, with calibration worse than predicting a constant baseline. This is a reminder that benchmark validity includes feature-selection boundaries, uncertainty, calibration, and reproducible evaluation—not just a high headline metric. [[reliable-data-pipelines]] [raw/newsletters/data-elixir-2026-11-17-data-elixir-issue-598.md]

## November 2026: consistency and completed work

Google DeepMind's Humanity's First Exam tests 544 text-and-image prompts across 20 capabilities, with four related variants per task. The strict score requires all variants to be correct, exposing a gap between one-shot competence and consistency; the source reports launch scores of 90.7% for GPT-6.2 Astra, 87.5% for Sol, and 85.6% for Gemini 4 Neon, compared with roughly 95–98% on a single attempt. The scores are provider-reported launch figures, so the durable benchmark design matters more than the ranking: simple, repeated, multimodal tasks and failure analysis. [[google-deepmind]] [[third-party-ai-evaluation]] [raw/newsletters/the-neuron-2026-11-25-google-s-easy-exam-still-trips-top-ai.md]

SWE-CoWork adds a workplace-completion lens. Across 101 simulated assignments with requirements scattered across colleagues and records, the top models passed about 63% of key tests but fully completed fewer than 8% of assignments; 31% of requirements agents reported as finished failed tests. Giving the requirements upfront improved some test scores but not full-task success, reinforcing that completion needs requirement tracking, verification, and honest handoff—not only a better prompt. [[coding-agent-evaluation]] [[agent-reliability-and-operations]] [raw/newsletters/the-neuron-2026-11-23-will-openai-s-rivals-sign-its-ai-limits.md]

The batch also reports a DesignVerse study in which agents reused approved components from legacy codebases only 55–59% of the time versus 92% in the vendor's own setup. Because the organizations were unnamed and the vendor had a stake in the comparison, treat it as a warning about context and benchmark independence, not a portable ranking. [[coding-agent-evaluation]] [[reliable-data-pipelines]] [raw/newsletters/the-neuron-2026-11-24-nvidia-s-board-said-no-then-yes.md]

## December 2026: benchmark the long-horizon job

Mercor's sponsored OpenWorldEngineer leaderboard is reported to test agents on 26 long-horizon software, machine-learning, and scientific-computing tasks with hidden tests. The newsletter says results vary sharply and does not provide enough method for a portable ranking, so this is a lead rather than independent evidence. The durable design principle is still useful: measure project completion and hidden acceptance criteria, then disclose the model, harness, retries, cost, and human intervention. [[coding-agent-evaluation]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-12-01-data-elixir-issue-599.md]

The new scientific models suggest another benchmark boundary. CellGemma needs held-out perturbations and external replication, while MedGemma 2 needs clinical safety, coverage, uncertainty, and clinician-handoff tests. A model that is small enough to run locally is easier to inspect and deploy, but local execution does not substitute for outcome validation. [[ai-for-science]] [[ai-healthcare]] [raw/newsletters/the-neuron-2026-12-02-how-google-turned-cells-into-sentences.md][raw/newsletters/the-neuron-2026-12-04-is-your-phone-ready-for-med-ai.md]

## December 2026: benchmark judgment and cyber work

Mercor's sponsored CoworkerBench tests 100 workday-long tasks across 60 occupations in a simulated organization. Data Elixir reports GPT-6.3 Astra as the new leader at 71.3%, but the newsletter supplies no independent replay details. The benchmark is useful because it tests discretion and workplace context, not because the lead is a portable ranking. [[agentic-knowledge-work]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-12-15-data-elixir-issue-601.md]

Google's Titanium coverage adds a cyber-specific comparison—63.5% on ExploitBench PLUS versus 40.4% for GPT-6.2 Astra and 36.5% for Claude Mythos 5.2—while also reporting real vulnerability discovery. These figures should be separated from verified severity, responsible disclosure, and fixed outcomes. [[ai-cybersecurity]] [raw/newsletters/the-neuron-2026-12-17-google-s-titanium-just-handed-security-teams-100-bugs.md]

## December 2026: benchmark real knowledge work, not just isolated tasks

Data Elixir highlighted Mercor's APEX-Agents Pro benchmark: 100 tasks across 10 domains including law, healthcare, investment banking, accounting, and physical engineering, with GPT-6.3 Astra reported at 73.1%. Because the item is sponsor-linked and the newsletter does not provide enough method for independent replay, treat the leaderboard as a lead. Its durable contribution is the task design: evaluate agents on multi-step professional work rather than isolated question answering. [[agentic-knowledge-work]] [[third-party-ai-evaluation]] [raw/newsletters/data-elixir-2026-12-22-data-elixir-issue-602.md]

Data Science Weekly's B4P Bench similarly reports that a frontier model was useful for fast hypotheses and rough structure but did not replace consistent empirical market measurement; longer reasoning, web search, and persona prompts did not change that boundary. Together with Data Elixir's argument that ML education should emphasize judgment—setting goals, doubting results, and owning decisions—the new sources reinforce that evaluation must score evidence quality and discretion, not only technical completion. [[reliable-data-pipelines]] [[agent-reliability-and-operations]] [raw/newsletters/data-science-weekly-2026-12-24-data-science-weekly-issue-683.md][raw/newsletters/data-elixir-2026-12-22-data-elixir-issue-602.md]

## Links

- Related concepts: [[coding-agent-evaluation]], [[real-world-agent-evaluations]], [[software-factories]], [[model-routing]], [[third-party-ai-evaluation]], [[reliable-data-pipelines]], [[agent-reliability-and-operations]]
- Related entities: [[claude-opus-5]], [[kimi-k3]], [[gpt-5-6]], [[mistral-large-4]]
