# Research Progress — 2026-12-15

## 1. NeurIPS 2026 best papers (Dec 8) — reasoning + biodiversity + distillation <a id="1-neurips-best-papers"></a>

**TL;DR.** NeurIPS 2026 named **5 Best Papers + 4 Runners-Up** across two tracks on **Dec 8**. The headline: a **14B model distilled from a 671B teacher outperforms the teacher on 5 of 14 benchmarks**. The thesis is distillation + staged RL, not scale.

### Main-track winners

- **Scale-Sensitive Shattering: Learnability and Evaluability at Optimal Scale** — theory-side best paper; formalizes when test-set contamination becomes undetectable as model size grows.
- **NVIDIA Nemotron-Cascade** — *the* paper getting the most coverage. **14B model** distilled from a **671B DeepSeek teacher** using staged distillation + verifier-RL; beats the teacher on **5 of 14 benchmarks** including 3 LiveCodeBench evals. Authors say the key is **sequencing** of the distillation phases, not just the losses.
- **Geometry-Aware Similarity Metrics for Neural Representations on Riemannian and Statistical Manifolds** — proper CKA-replacement; works across architectures that CKA doesn't.
- **Targeted Review for AI-Assisted Biodiversity Surveys** — applied: active-learning loop where ecologists review the model's uncertain classifications; cuts annotation cost ~60%.

### Datasets & Evaluations Best Paper

- **MoveBench** — 31-author paper; global wildlife movement forecasting benchmark. First Earth-scale animal-movement eval dataset; targets both scientific utility and a new agent-eval domain (forecasting-over-trajectory-data).

**The Nemotron-Cascade thesis, in one line:** *you don't need bigger teachers, you need better-sequenced distillation of the teachers you already have.* If true, it reframes the next 18 months of "we need H200 clusters to pretrain" into "we need a staged RL stack."

**Sources**

- [HPCwire — NeurIPS 2026 names 5 Best Papers and 4 Runners-Up](https://www.hpcwire.com/off-the-wire/neurips-2026-names-5-best-papers-and-4-runners-up/) `[primary]`
- [AI.info — NeurIPS names five best papers across two tracks](https://ai.info/news/neurips-2026-best-paper-awards) `[secondary]`
- [TuringPost — 16 outstanding research papers from NeurIPS 2026](https://www.turingpost.com/p/16-outstanding-research-papers-from-neurips-2026) `[analysis]`
- [TechTimes — Nemotron-Cascade 14B beats 671B teacher](https://www.techtimes.com/articles/332337/20261208/neurips-2026-best-paper-report-nvidia-14b-model-beats-its-671b-teacher-5-14-benchmarks.htm) `[secondary]`
- [ThreeRouter — NVIDIA Nemotron-Cascade wins NeurIPS 2026](https://www.threerouter.com/blog/637) `[analysis]`
- [36Kr — 8 Chinese researchers win NeurIPS best paper](https://eu.36kr.com/en/p/4103331444328201) `[secondary]`

### What this means for me

**Job lens.** The question for any ML interview from now through 2027: **"Walk me through how you'd distill a 500B teacher into a 14B student today."** You need a defensible answer referencing Nemotron-Cascade's staged approach + contrast with vanilla distillation. **Read the paper PDF this week** (2–3 hours), take 1-page notes, keep in your interview-prep folder.

**Startup lens.** Nemotron-Cascade validates **"distillation-as-a-product"** — give me your 500B teacher, I'll ship you a 14B production model with 92% of the capability at 10% of inference cost. **Three unclaimed company-shaped versions:** (1) **vertical-SFT-distillation-as-a-service** (medical, legal, finance — bring your own teacher weights or let us license them); (2) **multi-teacher distillation** (combine Opus + GPT + Gemini signals into one student); (3) **continuous distillation pipelines** (nightly re-distill against the latest teacher checkpoint). (2) is the most technical and the most defensible.

**Insight.** The 2025–2026 arc of frontier training was **"bigger is better."** The 2027 arc might be **"staged is better."** If capability is now a function of training *recipe* more than model *size*, then the moat shifts from GPU hoards to **training-engineer talent** — and the hiring market just got tighter for ex-DeepMind/ex-Mistral RL researchers, and looser for anyone whose pitch is "we have access to compute."

---

## 2. arXiv planning-week papers — continuing Dec 2's "why reasoning fails to plan" thesis <a id="2-planning-week"></a>

**TL;DR.** The Dec 2 edition flagged three January-2026-indexed arXiv papers (*Why Reasoning Fails to Plan*, *LAMB*, *PORA*) that collectively argued **"more reasoning ≠ more capability past a threshold."** The December arXiv listings (cs.AI, cs.CL, cs.LG) added two reinforcements:

### A. LLM + classical-solver hybrids as the near-term planning recipe

A March-2026 benchmark (arXiv 2603.06064; cited heavily in subsequent December arXiv submissions) tested direct LLM planning (Claude Haiku 4.5 among the baselines) against **classical planners like Fast Downward**. The classical baseline hit **85.3% success** on the benchmark. Step-wise feedback **did** improve the LLM but didn't close the gap.

**Interpretation:** for planning problems where the environment can be modeled symbolically, hybrid architectures (LLM proposes, classical planner verifies/completes) are the current frontier — not pure-LLM Agent + ReAct.

### B. Learned reasoning-budget allocation (PORA lineage)

The PORA thread (knowing *when* to stop reasoning) is picking up momentum; December arXiv listings show at least 4 follow-up submissions in cs.CL extending the "learned stop criterion" idea. The near-term practical: **expect Claude / GPT-6.3 to ship an explicit `effort="min|low|med|high|max"` API parameter** across all models, not just the small ones (Haiku 5.5 already has it; 2026-10-14 edition §3).

### C. Survey landmark

- [Large Language Models for Planning — comprehensive survey (2505.19683)](https://arxiv.org/html/2505.19683v1) — first-pass map of the LLM-planning literature; use the taxonomy to anchor your own reading.
- [Agentic Reasoning for LLMs survey (2601.12538)](https://arxiv.org/pdf/2601.12538) — categorizes planning methods into 6 styles across in-context vs post-training.

**Sources**

- [arXiv 2601.22311 — Why Reasoning Fails to Plan](https://arxiv.org/abs/2601.22311v1) `[primary]`
- [arXiv 2603.06064 — LLM + classical planners comparison](https://arxiv.org/pdf/2603.06064) `[primary]`
- [arXiv 2601.12538 — Agentic reasoning for LLMs survey](https://arxiv.org/pdf/2601.12538) `[primary]`
- [arXiv 2505.19683 — LLMs for planning: comprehensive survey](https://arxiv.org/html/2505.19683v1) `[primary]`

### What this means for me

**Job lens.** **"Why doesn't chain-of-thought solve long-horizon planning?"** is the Q1 2027 whiteboard question at any lab-FDE / agent-shop interview. Three bullets to have ready: (a) **LLM = step-wise greedy, not backtracking** (so it can't recover from a committed wrong state); (b) **no explicit search in token space** (reasoning is *surface*, not *search*); (c) **budget-unaware** (model doesn't know when to stop; wastes tokens or terminates early). If you can also name a solver hybrid (LLM + Fast Downward) you're already in the top 20% of candidates for this question.

**Startup lens.** Unclaimed layer: **agentic-task-specific solver libraries.** Fast Downward exists for symbolic planning; nothing *specific* exists for LLM-agent workflows (Workflow DSL + Fast-Downward-like engine). A "plan-lint" tool that analyzes a proposed agent workflow before execution for structural failure modes (cycles, non-terminating phases, context overflow risk) is a 1-weekend prototype → year-one $500K ARR product.

**Insight.** The cleanest explanation of the AWS-AI-Factories-on-prem thesis + the planning-fails-at-scale thesis together is: **model intelligence plateaued circa 2026Q4 at a level that solves 90% of white-collar cognition but still can't do real planning.** The 2027 progress story therefore isn't "smarter model" — it's **"better scaffolding around a plateaued model."** Dynamic Workflows + Managed Agents + Bedrock Gateway + Bedrock sign-in are all exactly that. Build to the plateau, not past it.

---

## 3. Anthropic's "26% R&D automated" claim — read with care <a id="3-anthropic-rd-26"></a>

**TL;DR.** The widely-aggregated secondary-source claim: **Claude leads ~26% of Anthropic's internal AI R&D work with ~30,000 concurrent agents** at peak (Aug 2026, per internal metrics disclosed at a Q3 all-hands). The number has not been formally published in a primary artifact; it's downstream of a reporter briefing.

**Why to treat it carefully:** "Leads" is doing a lot of work. 26% doesn't mean 26% of code is written by Claude (which would be lower-bound trivially obvious); it means Claude is **the primary driver on 26% of the R&D projects** by project-count. Those project definitions, their progress metrics, and the counterfactual (would the project have shipped without Claude?) are not disclosed.

**Why to trust it as a trajectory indicator:** the growth curve (<1% Feb → 26% Aug) is too steep to be noise. Even if the absolute number is +/- 10pp, the arc is real. Anthropic is the first lab to publish *any* self-measured number for internal AI-automation share, and the next 12 months of comparable numbers from OpenAI / Google DeepMind will trail by months.

**Sources**

- [Digg aggregation of Anthropic internal metrics](https://digg.com/tech/578ef484-5060-47f5-bb87-f1eda3a5544d) `[aggregator]`
- [Anthropic Research — Claude Code expertise study (closest primary-adjacent artifact)](https://www.anthropic.com/research/claude-code-expertise) `[primary]`
- [ValueAddVC — Anthropic Claude 26% AI R&D automation 2026](https://valueaddvc.com/pulse/anthropic-claude-26-percent-ai-rd-automation-2026) `[analysis]`
- [Zenml LLMops database — asynchronous agents + long-horizon task execution at scale](https://www.zenml.io/llmops-database/asynchronous-agents-and-long-horizon-task-execution-at-scale) `[analysis]`

### What this means for me

**Job lens.** The secondary question to this stat — *"if Claude leads 26% of R&D, what's left for a 2027 new-grad research engineer to do?"* — is likely to appear in interviews. **The correct answer: "the 26% that Claude leads are the projects with clear verifier signals; the uncaptured 74% are projects where the loss function isn't defined, which is where new-grad judgment matters most."** That's defensible and not depressing.

**Startup lens.** If 26% is the Anthropic-internal share and Claude's capability is roughly matched by Opus-on-API, **the applicable-to-external-companies share is probably 10–15% as a 2027 Q1 ceiling**. Any VC deck that quotes "AI will replace 50% of engineering work by 2027" is anchoring to the wrong number — 10–15% is the real one. Price your SaaS accordingly: **replace 10–15% of engineering headcount cost, not 50%**.

**Insight.** Anthropic publishing a self-measured automation share is mostly a **recruiting message** — "we are the lab where AI automates the real work, so come work on that." It's not primarily a product-marketing claim. Read it as culture-signal, not benchmark.
