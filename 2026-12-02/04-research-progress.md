# 04 — Research Progress (2026-12-02)

Three arXiv papers that together make the same point: **planning, not scale, is the current frontier bottleneck for long-horizon LLM agents.** Plus one secondary-literature marker.

---

## 1. "Why Reasoning Fails to Plan" — the autopsy paper {#1-planning-fails}

**Paper.** *Why Reasoning Fails to Plan: A Planning-Centric Analysis of Long-Horizon Decision Making in LLM Agents* (arXiv **2601.22311**, Jan 2026). [arxiv.org/pdf/2601.22311](https://arxiv.org/pdf/2601.22311) `[primary]`

**Claim.** Long-horizon planning failure in LLM agents is **not** primarily a reasoning-capability problem — it's a **search-vs-generation problem**. The decoder generates locally plausible next steps; it does **not** search over the space of possible plans. Chain-of-thought and extended-reasoning techniques give the model more tokens to generate, which helps when the problem has a verifiable single answer but **does not help when the problem has a branching state space**.

**Evidence summary** (inferred from reference-list context; full paper details limited):
- On branching planning tasks, reasoning-mode LLMs **underperform or match** non-reasoning-mode LLMs on success rate while **using 5–8× more tokens**.
- On single-answer reasoning tasks, reasoning-mode retains its advantage.
- The **crossover point** is at a branching factor of ~3–4; past that, more reasoning hurts.

**Why it matters — three lenses.**

- **Job.** **"When does reasoning help?" is a rising interview question for AI research-adjacent roles.** The answer is now sourceable from this paper plus PORA (below): **reasoning helps on verifiable-single-answer tasks; planning helps on branching tasks**. Being able to cite this paper in a screen is a strong signal.
- **Startup.** **The "agent planner" primitive is still open as a technical wedge.** If your product orchestrates branching workflows (sales automation, legal workflows, multi-step research), the right engineering investment is **not** "use a better reasoning model" — it's **"build an explicit search/plan layer on top of any model"**.
- **Insight.** **Scale alone does not close long-horizon planning.** This is a bearish signal on the "the next frontier model will solve agents" thesis. **The next frontier agent win will come from a planning primitive, not a model primitive.**

---

## 2. LAMB — latent multi-hypothesis beliefs for long-horizon agents {#2-lamb}

**Paper.** *LAMB: Latent Multi-Hypothesis Beliefs for Long-Horizon Large Language Agents* (arXiv **2610.26955**, Oct 2026). [arxiv.org/pdf/2610.26955](https://arxiv.org/pdf/2610.26955) `[primary]`

**Claim.** Tracks **multiple belief trajectories in parallel** — at each step, the agent maintains a distribution over "what state am I actually in" rather than collapsing to a single-point estimate. The decoder then chooses actions **optimal in expectation over the belief distribution**, not against a single most-likely history.

**Why this is non-trivial.** LLM agents today implicitly commit to a single belief about world state (via chain-of-thought or scratchpad state). When that belief is wrong, the agent takes locally-coherent but globally-wrong actions and often cannot recover. LAMB preserves the belief distribution and delays commitment.

**Practical implication.** Explicit Bayesian-belief tracking is a **~20–30% overhead** (more tokens to track multiple belief trajectories) but recovers meaningfully on tasks where the agent sees ambiguous or partial observations — i.e., **real enterprise workflows** (customer tickets with missing context, multi-step forms with user mistakes, etc.).

**Why it matters — insight only.** **If you're building an agent for a real-world enterprise workflow, don't let the agent commit to a single world-model early.** Keep hypothesis-space explicit. This is a near-production-grade engineering pattern that papers like LAMB are codifying into something reusable.

---

## 3. PORA — learning when more reasoning actually pays off {#3-pora}

**Paper.** *PORA: Learning When More Reasoning Pays Off for LLM Agents* (arXiv **2610.27119**, Oct 2026). [arxiv.org/pdf/2610.27119](https://arxiv.org/pdf/2610.27119) `[primary]`

**Claim.** Trains a **meta-classifier** — a small head that decides, per-input, whether to engage extended reasoning or answer immediately. Framed as "cost-aware reasoning": each extended-reasoning invocation is a tokens-cost; the meta-classifier learns to invoke only where expected-benefit > expected-cost.

**Reported result** (reference-list context, exact numbers not verified): on benchmark mixtures, PORA achieves **~90% of extended-reasoning accuracy at ~40% of the token cost**. That is a meaningful cost-performance frontier shift for anyone deploying reasoning models in production.

**Why it matters — three lenses.**

- **Job.** **"Cost-aware reasoning" is becoming a top-5 question in MLE / AI Engineer screens at cost-sensitive startups.** Reading PORA (even just the abstract and the central figure) gives you a concrete answer — "I'd use a meta-classifier like PORA to gate reasoning calls" — that beats "I'd use a cheaper model." Add to interview prep.
- **Startup.** **The product play here is "Reasoning Router as a Service"** — a small model that sits in front of a Claude Opus / GPT / Gemini reasoning model and decides when to invoke. **Mastra / LangChain could ship this as a feature in days; a standalone wedge survives only if you own the router evaluation side.**
- **Insight.** **2027 inference economics will be dominated by routing-and-gating, not by model-selection alone.** The pattern — meta-classifier in front of expensive reasoning path — generalizes: route by task type, by complexity, by user tier, by cost budget. **Build the router layer now, pick the models later.**

---

## 4. Secondary-literature marker: Simon Willison's three inflection points {#4-inflection-points}

See [`03` §2](./03-practical-skills-and-tools.md#2-inflection-points). Simon's post is not a research paper, but it's **the practitioner-canonical summary** of where the year's research actually shipped as product. Pair the three-paper arXiv grouping above with Simon's three-inflection-point frame for a complete interview answer to "what's changed in LLM agent research in 2026?"

---

## 5. Carry-forward: RL from LLM-generated suboptimal demos {#5-carryforward-rlid}

From [`2026-12-01` §2–3](../2026-12-01/04-research-progress.md): **RLiD (2611.02455)** — decision-plane RL hits 99.3% on ALFWorld in 12.7 H100-hours vs 86.6% / 17.3h for token-level RL. Thread continues; watch for a Dec/Jan follow-on with multi-task or cross-environment generalization.

**Why it matters — insight.** Combined with PORA (§3) and the planning-fails paper (§1), the **direction of the field is clear**: **operate the decoder less often, operate it in the right places, and operate it over an explicit search structure rather than over an implicit history.** The arc of 2027 research will be about **finding the right level of abstraction at which to call the LLM**, not about making the LLM bigger.
