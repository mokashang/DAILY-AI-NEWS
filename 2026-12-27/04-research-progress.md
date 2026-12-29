# 04 — Research Progress (2026-12-27)

The December arXiv crop is heavy on **reasoning efficiency, agentic planning, and security**. Five papers — four of them submitted after Dec 13 — compose into a coherent thesis: the top labs are now optimizing when and how much to think, not just whether a model can.

---

## 1. Thompson et al. — "Is AI Becoming an Expert Reasoner? The Evolution of Reasoning Efficiency" (arXiv 2612.35831, Dec 21) {#1-thompson-reasoning-efficiency}

**The ask.** Has the token-efficiency of large reasoning models improved over time, and do the gains look like **expert-like reasoning** (concise, deliberate) rather than brute-force chain-of-thought? [arXiv 2612.35831](https://arxiv.org/abs/2612.35831) `[primary]` · [arxiv PDF](https://arxiv.org/pdf/2612.35831) `[primary]`

**The method.** Introduces a benchmark called **Minimal Human Derivation (MHD)** — the shortest published human solution to each problem, used as the "expert length" reference point. Measures tokens-per-correct-solution across 15 frontier models on **40 problems from the 2026 AIME + HMMT** math-competition sets.

**The results.**

| Family | Tokens-per-correct-solution ratio (new vs old) | Excess-over-MHD trend |
|---|---|---|
| **OpenAI** (o1 → GPT-6-Astra family) | **8.5× reduction** | Excess length falls **22.3–32.6% per quarter** |
| **Anthropic** (Opus 4.5 → Fable 5.1) | **4.8× reduction** | Excess length falls **31.7–45.4% per quarter** |
| **DeepSeek** (open-weight series) | Smaller decline | (Not stated in abstract) |

**What accuracy did while this happened.** Accuracy *rose* across both families — so the efficiency gain isn't buying brevity at the cost of correctness. The trend also **replicates on competition physics**, not just math.

**The deeper claim.** Pre-2026, the thesis "more reasoning tokens = better" fit the data; the Thompson paper argues this is already breaking at the frontier. The newer models spend fewer tokens on correct problems and converge toward a bounded upper limit relative to the MHD. **Whether or not that's "expert-like" is the paper's framing debate.**

**Why it matters — three lenses.**

- **Job.** **"How would you measure reasoning efficiency of a model" is the next-wave FDE-interview question.** The answer-template now has a reference: MHD + per-quarter excess-length deltas. **Knowing one named efficiency benchmark by title in a screen is a non-trivial advantage over applicants only citing MMLU or SWE-Bench.**
- **Startup.** **The efficiency-at-correctness curve is the pricing-at-quality curve by another name.** Opus 5.6 beating Fable 5.2 at 1/10 the cost ([`01` §1](./01-big-lab-moves.md#1-opus-sonnet-56)) is the operational-physics evidence for Thompson et al.'s theoretical observation. For startups: **your "we minimize token spend" pitch has its reference-paper now.** Cite it in slides.
- **Insight.** **The efficiency curve is as steep as the capability curve.** If the ~4-9× per-family reduction continues through 2027, by Q4 2027 you're at **another 4-8× reduction** vs today. **The dollar-cost of a frontier agent run falls ~30× over 24 months at the recent pace.** This is the central argument for "agent-as-a-feature in every SaaS product" becoming economically mandatory by 2028.

---

## 2. BayesReAct — "A Sequential Decision-Making Framework for LLM Agents" (arXiv 2612.38526, Dec 23) {#2-bayesreact}

**The ask.** Can LLM agents make better sequential decisions by maintaining an explicit **belief state** over the environment? [arXiv 2612.38526](https://arxiv.org/abs/2612.38526) `[primary]`

**The method.** Proposes an **implicit Bayesian framework** in which the agent keeps an evolving distribution over hypotheses, and uses that distribution to evaluate candidate actions before commitment. Motivated by **large-scale operational analytics for e-commerce supply chains** — i.e., not a toy benchmark.

**The pitch.** Standard ReAct runs the think-act-observe loop without explicit uncertainty tracking. BayesReAct wires uncertainty in; the hypothesis is that the belief-tracking overhead is more than paid back by action-efficiency.

**Why it matters — three lenses.**

- **Job.** **Agent-eval roles increasingly care about uncertainty calibration.** BayesReAct's framing — "track the agent's confidence, not just its output" — is the direction Mercor / Scale Engineering / Surge are hiring for. If you can articulate BayesReAct's premise in one sentence in a screen, you signal you follow the frontier-agent literature.
- **Startup.** **Vertical-agent companies that touch operations (supply chain, logistics, inventory, scheduling) should read this one.** The paper is grounded in that use-case; the belief-tracking primitive maps directly to real industrial decision-making where uncertainty matters.
- **Insight.** **Implicit-Bayesian agents are the next generation after ReAct.** ReAct was 2023; BayesReAct is 2026. **Pattern:** named-agent-framework → implicit-probabilistic-upgrade → eventual integration into closed-model APIs. OpenAI's Persistent mode and Anthropic's Constitution v2 agent-reporting are the deployed analogues of "the agent tracks what it thinks."

---

## 3. PurpAgent — "Integrating Security Reasoning into Coding Agents" (arXiv 2612.37651, Dec 22) {#3-purpagent}

**The ask.** Can coding agents be trained to reason about **security vulnerabilities while writing code**, not just after? [arXiv 2612.37651](https://arxiv.org/abs/2612.37651) `[primary]`

**The method.** Introduces a 27B-parameter coding-plus-security model trained on **coding and security-review trajectories** (i.e., traces of a reviewer thinking through security as they review PRs). Scaffolded harness on top. Evaluated on a new benchmark called **SusVibes** measuring joint functional and security pass-rate ("SecPass").

**The results.** The PurpAgent harness improves SecPass by **2.15–14.52 percentage points** over mini-SWE-agent across seven LLM backends. The variance band is wide (2–14pp depending on backend); the mean uplift is meaningful but not uniform.

**Why it matters — three lenses.**

- **Job.** **Devin is already 20% security-work per session (per Cognition's Dec 3 disclosure, [`02` §1](./02-new-emerging.md#1-cognition-3b)).** PurpAgent is the public analog of this trend. **If your portfolio has a coding-agent artifact, add a "security-aware mode" variant** — even a simple linter-plus-Claude integration. This is the lane customers are paying for in 2027.
- **Startup.** **The "coding agent that's security-aware" lane is open at seed.** PurpAgent is a research artifact, not a product; Devin is the product but subsumed in a $78B incumbent. **Opportunity: specialized security-focused coding agent for a vertical (fintech, healthcare, govt) where SecPass matters more than vanilla code quality.**
- **Insight.** **Code review and code writing are converging into a single agentic primitive.** PurpAgent trains on review-time trajectories to produce write-time behavior. **Expect this convergence to show up in Claude Code and Devin UI** — the "generate" button and the "review" button becoming the same flow in 2027.

---

## 4. Treating Reasoning as a Cost in Open-World Agentic Planning (arXiv 2612.20708, Dec 13) {#4-reasoning-as-cost}

**The ask.** When does LLM reasoning actually help sequential decision-making, and when should its outputs be **cached vs regenerated**? [arXiv 2612.20708](https://arxiv.org/abs/2612.20708) `[primary]`

**The method.** Treats reasoning as a priced resource (per-token-cost) in the planning objective. The planner decides when a new reasoning call is worth its cost vs reusing a cached result.

**The headline result.** **Selective reasoning + persistent model revision reduces LLM token expenditure by an order of magnitude or more** while maintaining task performance.

**Why it matters — three lenses.**

- **Job.** **This paper is the research anchor for cost-aware agent design** — a specific portfolio-skill called out in [`ME.md`](../ME.md). Cite by title in cover letters for FDE/AI-Integration roles at Anthropic, Decagon, Sierra.
- **Startup.** **Cost-aware agent orchestration is a buildable primitive.** The paper's "treat reasoning as a cost" framing maps to "should the agent call Opus 5.6 here, or Sonnet 5.6, or Haiku 5.5, or just reuse a cache." **This is the micro-decision that enterprise AI-spend-vendors (Vantage, Cloudzero) are trying to make for you today, but the agent-side of it (not the infra-side) is still unclaimed.**
- **Insight.** **Reasoning as a cost is the inversion of "chain-of-thought" as a behavior.** 2024's thesis: "always reason, then output." 2026's thesis: "reason only if the expected utility of the reasoning exceeds its cost." This is a maturity signal — the field is doing operations research now, not just capability-climbing.

---

## 5. Benchmarking and Advancing Physical Reasoning in LLMs Through Agents (arXiv 2612.25837, Dec 16) {#5-physical-reasoning}

**The ask.** How do LLM agents perform on physical-reasoning problems, and does retrieval + staged derivation + code execution help? [arXiv 2612.25837](https://arxiv.org/abs/2612.25837) `[primary]`

**The method.** Builds a 200-case physics benchmark for LLM agents. Compares **vanilla LLM baseline** vs a **hybrid agent** that combines retrieval, staged derivation, and code execution.

**The headline result.** **Hybrid agent: 0.676 composite score. Vanilla LLM baseline: 0.157.** The gap is 4.3× — larger than typical tool-use uplifts on similar benchmarks.

**Why it matters — three lenses.**

- **Job.** **"How much does tool-use matter for this problem class" is a frequent FDE interview question.** This paper gives you a specific physics-domain datapoint: ~4.3× on this benchmark. Memorize it.
- **Startup.** **Vertical-physics-reasoning-agent is a plausible seed-stage lane.** Industries: aerospace design, battery R&D, HVAC engineering, semiconductor process design. Each has F500 buyers; each has a non-trivial physics-reasoning requirement; none currently has a dominant agentic vendor. **Build the hybrid agent (retrieval + staged derivation + code execution) targeted at one vertical** and you have a seed pitch.
- **Insight.** **The gap between "LLM alone" and "LLM + tools" is widest on domains where the LLM wasn't pre-trained on the problem type.** Physics competitions are rare in the training corpus; retrieval + code execution closes 50-60% of that gap. **General pattern: find the long-tail domains where tool-use produces the 4-10× uplift, and there's a seed-stage play underneath.**

---

## Composite — what these five papers imply together

**The implicit thesis of December 2026 research.**

1. **Reasoning efficiency is improving almost as fast as reasoning capability** (Thompson et al., 2612.35831).
2. **Agents benefit from explicit uncertainty tracking**, not just output generation (BayesReAct, 2612.38526).
3. **Security reasoning should be fused into coding agents from the start**, not patched on after (PurpAgent, 2612.37651).
4. **Reasoning should be treated as a priced resource**, cached and reused aggressively (2612.20708).
5. **Tool-use + hybrid agents outperform pure-LLM solutions by ~4×** on domains outside the pretraining distribution (2612.25837).

**Synthesis.** If you believe (1)+(4), you're betting that **cost-per-successful-task falls 30-50% over 2027** even without new scale. If you also believe (2)+(3), you're betting that **the next-gen agents compose uncertainty, security, and tool-use into one harness** — which is where Cognition / Sierra / Decagon / Anthropic / OpenAI are all shipping. **The odd bet out:** (5) — hybrid agents for long-tail domains — remains underpursued relative to coding, support, and sales. **This is where a seed-stage founder has the cleanest open field in Q1 2027.**

---

## Sources this section

- [arXiv 2612.35831 — Is AI Becoming an Expert Reasoner?](https://arxiv.org/abs/2612.35831) `[primary]`
- [arXiv 2612.38526 — BayesReAct](https://arxiv.org/abs/2612.38526) `[primary]`
- [arXiv 2612.37651 — PurpAgent](https://arxiv.org/abs/2612.37651) `[primary]`
- [arXiv 2612.20708 — Treating Reasoning as a Cost](https://arxiv.org/abs/2612.20708) `[primary]`
- [arXiv 2612.25837 — Benchmarking Physical Reasoning](https://arxiv.org/abs/2612.25837v1) `[primary]`
