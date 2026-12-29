# Research Progress — 2026-12-23 (Wednesday)

Two threads: (a) *Science* names AI's transformation of mathematics its 2026 Breakthrough of the Year, (b) the arXiv "long-horizon agent" cluster converges on planning + memory as the frontier bottleneck heading into Q1.

---

## 1. *Science* 2026 Breakthrough of the Year: AI's transformation of mathematics {#1-science-math-2026}

`[primary]` [EurekAlert / Science AAAS — Breakthrough of the Year: AI's transformation of mathematics](https://www.eurekalert.org/news-releases/1155717) · `[primary]` [Science Table of Contents — Vol 394, Issue 6830](https://www.science.org/toc/science/394/6830) · `[secondary]` [Interesting Engineering — Science picks AI-math as 2026 BOTY](https://interestingengineering.com/ai-robotics/science-breakthrough-ai-mathematics-riemann-hypothesis) · `[secondary]` [China Daily Asia — Chinese AI math gains among runners-up](https://www.chinadailyasia.com/hk/article/644465) · `[analysis]` [People's Daily — Science names AI's revolution in math 2026 BOTY](http://en.people.cn/n3/2026/1218/c90000-20530738.html) · `[primary]` arXiv [2611.16527 — "AI has its own style in mathematical proving"](https://arxiv.org/pdf/2611.16527) · `[primary]` arXiv [2611.26974 — "Calabi-Yau at 50: mathematical discovery in the age of AI"](https://arxiv.org/pdf/2611.26974)

**What *Science* awarded.** The 2026 Breakthrough of the Year is *"AI's transformation of mathematics."* The citation anchors on three families of results:

1. **Riemann hypothesis proof assisted by a Claude model** (per Science's citation). The 167-year-old conjecture; AI-assisted proof reportedly closed by a human-AI collaboration using Anthropic's model line. **Status: proof is extraordinarily complex; independent human-only verification still underway.** Science itself flags this in its own release.
2. **OpenAI and Anthropic independently refute the Exponential Time Hypothesis (ETH).** The 27-year-old pillar of theoretical CS (Impagliazzo, Paturi, Zane, 1999) — that 3-SAT cannot be solved in sub-exponential time. Both labs reported independent refutations this year. **If verified, ETH's collapse re-tiers the hardness hierarchy under which modern cryptographic primitives are reasoned about.**
3. **Earlier-in-year results** on AI-constructed exotic spheres (OpenAI), Calabi-Yau manifold enumeration ([arXiv 2611.26974](https://arxiv.org/pdf/2611.26974)), and the first paper arguing *"AI has its own style in mathematical proving"* ([arXiv 2611.16527](https://arxiv.org/pdf/2611.16527)) — distinctive AI-authored proof patterns vs. human-authored ones.

**Runners-up (per the Science citation).**

- AI materials discovery (several high-profile LLM-guided crystal / catalyst designs).
- Chinese AI math gains (China Daily reports Chinese-institution-affiliated AI-assisted papers were among the runners-up).

**Verification posture (Science's own language).** *"Many AI-generated proofs are extraordinarily complex, difficult for humans to interpret, and have not yet undergone rigorous independent verification."*

**Why this matters (Insight).** Three downstream signals:

- **AI-as-mathematical-collaborator** is now the Science-endorsed *capability canary* for frontier model progress — not benchmark saturation, not MMLU, not even coding agents. If a lab's model advances AI-assisted math in Q1 2027 (new proof, new refutation, new verified result), that's the leading indicator for "this model is a real step up" in the second half of 2027.
- **Verification tooling is suddenly a hot research lane.** If Science is publicly flagging that AI proofs lack independent verification, there is now professional demand for **Lean 4 proof-translation pipelines, AI-assisted proof-checker scaffolding, and formal-verification benchmarks against AI-generated proofs**. This is a wedge for a Berkeley / MIT / Stanford / CMU grad student to specialize into for 2027.
- **The refutation of ETH (if it holds)** has concrete downstream in cryptography — expect a scramble to re-base assumption-tier arguments and check which NIST post-quantum primitives were silently leaning on ETH.

- **Job:** Three concrete open lanes for a CS grad: (a) Anthropic Research Engineer with a math background (Opus 5.6 BenchCAD 91.4% + math anchor), (b) OpenAI Formal Math Residency / contractor roles, (c) Lean/Rocq verification engineer at any of the AI labs or at an academic verification group (CMU, MIT, Imperial).
- **Startup:** Verification-tooling is the richest under-built wedge — an AI-first proof assistant that translates informal AI-authored proofs to Lean 4, with a human-in-the-loop checker UI. Expect $3–10M seed rounds for these in Q1 2027.
- **Insight:** *Science*'s choice signals that the frontier of "capability" has moved **off benchmarks and into mathematics as the primary empirical surface**. This mirrors how physics was the capability-canary for mid-2010s deep-learning (AlphaGo, AlphaFold) — mathematics plays that role for 2026–2027.

---

## 2. arXiv long-horizon-agent cluster: planning + memory are the bottleneck {#2-horizon-gap}

Three papers to read this week; all argue the same point from different angles. **Together they say: reasoning depth ≠ planning competence; the bottleneck for agentic LLMs in 2027 is planning + memory, not raw step-by-step CoT.**

### 2.1 "Why Reasoning Fails to Plan" — FLARE
`[primary]` arXiv [2601.22311](https://arxiv.org/abs/2601.22311v1) (submitted Jan 29, 2026; still propagating through Q4 2026 reading lists)

Argues that chain-of-thought reasoning in LLM agents **doesn't translate** into coherent long-horizon plans. Proposes **FLARE** (a planning-centric method) — the model is trained to decompose explicitly before CoT fires. Measured gains on long-horizon benchmarks.

**Key insight:** *more* reasoning doesn't help past a threshold; the model has to *know when to stop* reasoning and *start planning*.

### 2.2 "DeepPlanning" benchmark
`[primary]` arXiv [2601.18137](https://www.arxiv.org/abs/2601.18137) (Jan 2026)

New benchmark for **long-horizon agentic planning under time + budget constraints**. The first bench to force agents to trade off *time spent planning* against *time spent executing* against *token budget*. Models that are good on plain CoT crater on DeepPlanning when under tight budget — which is the realistic deployment scenario.

### 2.3 "The Horizon Gap" — Survey
`[primary]` arXiv [2608.06663](https://arxiv.org/pdf/2608.06663) (Aug 2026)

Survey covering planning, memory, execution, training, and evaluation for long-horizon LLM agents. A dense reading list; use as a map, not a read-cover-to-cover doc.

### 2.4 "OneDayAgent" — long-horizon harness
`[primary]` arXiv [2608.05013](https://arxiv.org/pdf/2608.05013) (Aug 2026)

A "one-day" benchmark harness for autonomous agents — can the agent execute a human-day's worth of mixed-objective work? Good complement to DeepPlanning.

### 2.5 "Beyond Entangled Planning"
`[primary]` arXiv [2601.07577](https://arxiv.org/abs/2601.07577v1) (Jan 2026)

Task-decoupled planning cuts token use by up to 82% on the benchmarks tested. Early signal that **planning is memory-cost-sensitive**, not just reasoning-cost-sensitive.

### 2.6 "The Long-Horizon Task Mirage?" — HORIZON benchmark
`[primary]` arXiv [2604.11978](https://arxiv.org/abs/2604.11978) (April 2026)

Cross-domain diagnostic — finds that **planning and memory failures dominate as horizons grow**, consistent with the rest of the cluster.

---

**Why this matters (Insight).** Three downstream signals for 2027:

- **Agent-harness design is now a first-class research surface.** If planning + memory beats raw reasoning, then the harness (how the model is scheduled, what context it keeps, when it replans) matters more than the model. This is why Claude Code's success is being written up as a product-R&D breakthrough, not just a wrapper.
- **The "planner-dedicated small model" is a durable startup wedge.** The paper cluster argues implicitly for a cheap planner that invokes an expensive reasoner selectively — the "Mixture of Depth" architecture generalized to agent scheduling. Expect 2–3 seed rounds on this thesis in Q1 2027.
- **Evaluation stack is the moat.** DeepPlanning, HORIZON, and OneDayAgent are early-2026 benches; the *composite* benchmark that combines them for 2027 agent releases is the eval company that wins the Mercor-of-long-horizon slot.

- **Job:** Agent-harness design is a specialty lane that pays FDE comp ($280–350K base) at Anthropic / OpenAI / Google. Candidates who've read the Horizon Gap survey + implemented one reduction of FLARE before interviews stand out in Q1 cycles.
- **Startup:** The planner-first small-model approach (small planner + selective frontier-reasoner invocation) is the "Mixture of Depth for agents" wedge — a 2–3 engineer seed round.
- **Insight:** The research cluster and Constitution v2 §multi-agent (today's §01 §1) are asking the same question from opposite ends: (a) research asks *how should a single long-horizon agent plan?*, (b) Constitution v2 asks *how should a system of many short-horizon agents coordinate?*. The joint answer — an **explicit planner that coordinates multiple behaviorally-constrained executors** — is the architectural pattern every top agent product converges to in Q1 2027.

---

## Cross-links & threads continuing

- **Science 2026 BOTY (math) → Opus 5.6 BenchCAD 91.4% ([2026-12-22 §01 §1](../2026-12-22/01-big-lab-moves.md#1-claude-5-6)):** vision + spatial reasoning + math is the Anthropic triple-canary.
- **Horizon-Gap cluster → Constitution v2 §multi-agent (today's §01 §1):** convergence of research + product on planning + coordination.
- **ETH refutation → Claude crypto notes archive (Dec 22, today's §02 §1):** both are AI-mathematical results published in the same week.
- **"Why Reasoning Fails to Plan" → 2612 "reasoning-as-cost" cluster ([2026-12-20 §4](../2026-12-20/04-research-progress.md)):** both argue reasoning depth has a cost curve.

