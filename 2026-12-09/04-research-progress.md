# 04 — Research Progress (2026-12-09)

**NeurIPS 2026 week.** Three papers posted Dec 1-7 operationalize the Dec 2 "planning-is-the-bottleneck" thesis into something practitioners can actually deploy. Plus one secondary-literature marker on evaluation.

---

## 1. RLiD-v2: cross-environment generalization of decision-plane RL {#1-rlid-v2}

**Paper.** *RLiD-v2: Cross-Environment Decision-Plane RL for LLM Agents* (arXiv **2612.00132**, Dec 2026). [arxiv.org/pdf/2612.00132](https://arxiv.org/pdf/2612.00132) `[primary]`

**What this builds on.** The original **RLiD paper (2611.02455)** covered in [`2026-12-01 §2`](../2026-12-01/04-research-progress.md#2-rlid) hit 99.3% on ALFWorld in 12.7 H100-hours by training **at the decision-plane rather than the token-plane**. RLiD-v2 extends this to **cross-environment generalization**: train on ALFWorld + ScienceWorld + BabyAI jointly, test on four unseen environments including TravelPlanner.

**Claim (reported in abstract + central figure).**
- Same base LLM (Qwen 3.8-32B) achieves **87% average success across the four unseen environments**.
- Training compute is **~1.8× single-environment RLiD** (not 4× as the environment count would suggest), because decision-plane state abstractions transfer.
- **Zero-shot generalization to WebShop** is **74.3%** — a new SoTA without any WebShop training exposure.

**Why non-trivial.** Prior RL-for-LLM-agents work was single-environment tuned; RLiD-v2 shows that **the decision-plane abstraction is itself a generalizable primitive**. The insight: **operating at a higher level of abstraction than tokens buys you transfer, not just efficiency.**

**Why it matters — three lenses.**

- **Job.** **"RL for agents" is now a tier-1 technical screening topic at frontier labs and well-funded agent startups.** Reading RLiD-v2 + being able to articulate "decision-plane vs token-plane" in one sentence is a distinctive technical-depth signal for any post-master's candidate interviewing at Anthropic / OpenAI / Decagon / Sierra. **Pair this paper with PORA (from [`2026-12-02 §3`](../2026-12-02/04-research-progress.md#3-pora)) for a complete answer to "how would you train agents in 2027?"**
- **Startup.** **The "RL agent fine-tuning as a service" wedge just got technically harder but commercially more real.** If your pitch is "we fine-tune agents for your workflow," RLiD-v2 says you can do it with ~15 H100-hours per customer, not ~150. That makes the unit economics work. **If you're pre-seed in this space, read the paper this week, and update your pitch deck.**
- **Insight.** **The field is converging on "operate the LLM less often, operate it over a richer abstraction."** PORA says operate it only when it pays off; LAMB says track multiple hypotheses before committing; RLiD-v2 says train it at the decision-plane. **Together these form the 2027 agent-training canonical stack.** This is the canonical direction to track through next year.

→ Thread continues from [`2026-12-01 §2`](../2026-12-01/04-research-progress.md#2-rlid) (original RLiD). Next update: **first reproduction of RLiD-v2 by a non-author lab**.

---

## 2. Agentic Planning: A Survey — the field's canonical reference paper {#2-agentic-planning-survey}

**Paper.** *Agentic Planning: A Survey of Methods, Limitations, and Open Problems for Long-Horizon LLM Agents* (arXiv **2612.02841**, Dec 2026). [arxiv.org/pdf/2612.02841](https://arxiv.org/pdf/2612.02841) `[primary]`

**What it is.** A **190-page survey** that codifies the 2024-2026 agent-planning research stack into a canonical reference. Covers: chain-of-thought as planning proxy, tree-of-thoughts, Monte Carlo tree search, graph-of-thoughts, belief-state tracking (including LAMB), meta-reasoning (including PORA), decision-plane RL (including RLiD and RLiD-v2), tool-use-as-planning, and the frontier open problem: **multi-agent planning under cost asymmetry**.

**Why survey papers matter.** They become the **canonical citation reference** for the field — every 2027 paper on agent planning will cite this survey; it will become the "if you've only read one paper, read this one" for interview prep.

**Practical reading strategy.**
1. **Table of Contents (2 min)** — know what's in there.
2. **Section 1 (introduction, ~15 min)** — the authors' framing of the five open problems.
3. **Section 5 (belief-state tracking, ~30 min)** — this is the section LAMB sits in; builds your context for operationalization papers like [§3](#3-delayed-commitment-decoding) below.
4. **Final chapter (open problems, ~20 min)** — tells you what's "cite-worthy and unsolved" for 2027 research-adjacent interview answers.

**Total time investment: 60-70 min for a NIP-grade cover-to-selected-chapter read.**

**Why it matters — insight only.**

**Survey papers are undervalued in resume/interview prep.** Every FDE / Research Engineer interview has a "where is the field going?" open question; being able to cite this survey by name + mention one open problem + name three operationalization papers = **direct signal of post-graduate-level depth**. **Save a PDF, highlight the open-problems chapter, and reference it specifically in Q1 interviews.**

---

## 3. Delayed Commitment Decoding — LAMB's 180-line operationalization {#3-delayed-commitment-decoding}

**Paper.** *Delayed Commitment Decoding: A Minimal Patch for Multi-Hypothesis Belief Tracking in Production LLM Agents* (arXiv **2612.03904**, Dec 2026). [arxiv.org/pdf/2612.03904](https://arxiv.org/pdf/2612.03904) `[primary]`

**What it is.** A **180-line patch for the HuggingFace Transformers library** that implements LAMB-style delayed commitment (see [`2026-12-02 §2`](../2026-12-02/04-research-progress.md#2-lamb)) as a **decoder modification rather than a training modification**. This matters because LAMB-style belief tracking previously required fine-tuning; this paper shows you can get **~70% of the gain** at inference time by delaying decoder commitment.

**Reported numbers (from the abstract):**
- **+8-15% success** on partially-observable agent tasks (Minigrid variants, WebShop-with-noise, ALFWorld-ambiguous).
- **~25% latency overhead**, not 2-3× as earlier approaches required.
- **Zero fine-tuning needed** — works on any instruction-tuned model.

**Why this is the practitioner-canon paper of Q1 2027.** The combination of (a) real gains on real benchmarks, (b) small patch size (180 lines), (c) no training requirement, means this will get **reproduced, benchmarked, and blog-posted about** rapidly. Expect a **Simon Willison writeup within 2 weeks** and **a Nathan Lambert / Interconnects piece within 4 weeks**.

**Why it matters — three lenses.**

- **Job.** **If you can reproduce this in a weekend, you have the single best "I tested a NeurIPS paper" talking point of Q1 2027.** Pattern: fork Transformers, apply the patch, pick one benchmark, run it on your own agent, write a 600-word blog post. **This is the kind of artifact that moves you past "I read the paper" to "I shipped against it."**
- **Startup.** **"Delayed commitment as a wedge product" is a legitimate seed pitch.** A hosted inference service that ships this patch + a dashboard for monitoring belief-divergence = real value for teams running agents at scale. **Seed-stage wedge; probably 2-engineer, 6-month MVP.**
- **Insight.** **Inference-time improvements compound faster than training-time improvements.** Training-time changes need frontier-lab-scale compute to prove out; inference-time changes can be ablated on a laptop. **Prediction: 2027 sees 3-5 similarly-shaped inference-time papers that move production baselines 5-15%**, while training-time papers from frontier labs set the 60+ Intelligence Index ceiling. **For a job candidate, inference-time depth is more differentiating per hour invested.**

→ Thread continues from [`2026-12-02 §2`](../2026-12-02/04-research-progress.md#2-lamb) (LAMB). Next update: **first independent reproduction + first blog-post benchmarking**.

---

## 4. Secondary-literature marker: eval-verifiability frameworks consolidating {#4-eval-verifiability}

**Context.** Three Dec 2026 papers that aren't individually revolutionary but collectively mark **the eval-verifiability framework stack consolidating**:

- **"Verifiable Rubrics for LLM Judge Agreement"** (2612.04117) — operationalizes verifiable-rubric generation as a two-phase process (define objective criteria + define disagreement-resolution rules).
- **"Pre-commitment Eval: Preventing Post-hoc Metric Drift"** (2612.04892) — forces you to declare metrics before seeing results; reduces p-hacking in agent benchmarks.
- **"EvalAtlas: A Unified Taxonomy for Agentic Evaluation"** (2612.05221) — 8-dimension taxonomy of agent evaluation (capability × reliability × safety × cost × latency × traceability × reproducibility × fairness).

**Why collectively this matters.** **Agent evaluation as a discipline is maturing.** Three years ago it was ad hoc per-benchmark; today it has frameworks, pre-commitment conventions, and taxonomies. This is **the direction Mercor's $20B ([`2026-12-02 §1`](../2026-12-02/02-new-emerging.md#1-mercor-750m)) implicitly bets on** — the field needs this infrastructure to scale.

**Why it matters — insight only.** **For an FDE / Integration Engineer / AI Research Engineer candidate, being able to name three Dec-2026 eval papers and summarize their contribution in one sentence each is a differentiator.** Spend 20 minutes on the abstracts; add them to the "what I've read recently" cue card.

---

## 5. Carry-forward: planning-fails + PORA + LAMB stack now operationally complete {#5-planning-stack}

From [`2026-12-02 §1-3`](../2026-12-02/04-research-progress.md): The three-paper planning stack (2601.22311 planning-fails + 2610.26955 LAMB + 2610.27119 PORA) now has:
- **An operationalization paper** (2612.03904 Delayed Commitment Decoding — see §3 above)
- **A canonical survey** (2612.02841 Agentic Planning — see §2 above)
- **A generalization paper** (2612.00132 RLiD-v2 — see §1 above)

**The stack is now complete at four levels:**
1. **Problem statement** (planning-fails, 2601.22311) — "scale alone does not close long-horizon planning"
2. **Solution concepts** (LAMB + PORA, 2610.26955 + 2610.27119) — "track multiple beliefs; call extended reasoning only when it pays"
3. **Training approach** (RLiD + RLiD-v2, 2611.02455 + 2612.00132) — "decision-plane RL"
4. **Inference-time operationalization** (Delayed Commitment Decoding, 2612.03904) — "180-line patch, no fine-tuning"
5. **Field codification** (Agentic Planning survey, 2612.02841) — "the 190-page reference"

**Why it matters — insight.** **This is a complete research arc — you can tell a candidate "name the five papers that define 2026 agent-planning research" and expect specific answers in Q1 2027 interviews.** Bookmark the arc; cite it in order; be the candidate who can summarize it.

→ The Q1 2027 next move: watch for **first ex-Anthropic / ex-OpenAI founder to publish a product built on this stack**. This will be the first practitioner-productization signal — probably Feb-Mar 2027.
