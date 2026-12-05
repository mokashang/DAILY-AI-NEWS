# 04 — Research Progress (2026-12-04)

The "when should the model think more?" question is this quarter's dominant frontier bottleneck in long-horizon agent research. Three papers converging on an adaptive-reasoning thesis: more reasoning is not reliably more capability past a task-dependent threshold; the decoder has to know when to stop. Separately, Amazon's Ergo launch and NVIDIA's Vera Rubin benchmark drops reset the open-weights × inference-hardware frontier for the first time since Llama 3.

---

## 1. PORA: Learning When Extended Reasoning Pays Off for LLM Agents {#1-adaptive-reasoning}

**What.** PORA (Pay-Off Reasoning Allocation) learns a policy for when to invoke extended reasoning vs direct response, trained via RL on a mix of agent benchmarks. [arXiv:2610.27119](https://arxiv.org/pdf/2610.27119) `[primary]`

**The reported numbers.**
- **~90% accuracy at ~40% token cost** on their reference benchmark suite (ALFWorld, WebShop, HotpotQA variants).
- **Matched or beat always-think-step-by-step** on all 6 tested tasks while using 40-60% fewer tokens.
- **Gain is concentrated on tasks where the correct answer is reachable in one pass** — PORA routes those to direct response and skips the reasoning tax.

**Why it matters — three lenses.**

- **Job.** **"Adaptive reasoning depth"** is now a legitimate interview talking point. If asked "how would you optimize cost for an agent deployment?" — PORA is the pointer: adaptive invocation beats fixed-depth CoT by 40-60% at matched accuracy. **One-sentence summary to memorize:** "More reasoning isn't more capability past a task-specific threshold; a learned routing policy beats always-on CoT."
- **Startup.** **"Cost-aware agent orchestration"** is now a real seed-stage wedge with research anchors. PORA + "When Should Agents Think?" (below) are the citations that let you say "our router is grounded in current research." The product category: a drop-in agent-router that learns per-task when to use Opus vs Sonnet vs Haiku vs Ergo and how much reasoning depth each should use.
- **Insight.** **The "frontier bottleneck for 2027 agents is routing, not raw capability"** thesis continues to harden. Dec 2's "Why Reasoning Fails to Plan" and today's PORA both say the same thing from different angles: **capability is sitting idle because invocation is static**. The research-to-product gap is 6-9 months; expect this as the Claude Code / Codex / Kiro default behavior by Q3 2027.

→ Cross-link: thread from [`2026-12-02` §1](../2026-12-02/04-research-progress.md#1-planning-fails) ("Why Reasoning Fails to Plan") continues.

---

## 2. "When Should Agents Think?" Cross-turn estimation {#2-when-should-agents-think}

**What.** A cross-turn reasoning estimator: the model predicts, per turn, how much reasoning the current turn will benefit from (an estimator trained on past agent traces). [arXiv:2610.12061](https://arxiv.org/pdf/2610.12061) `[primary]`

**The reported numbers.**
- ~**20-35% token reduction at matched task success rate** on 4 agent benchmarks.
- **Critically: the gain compounds across turns** — in multi-turn agent episodes, the estimator's error correlates across turns, meaning savings don't wash out over long episodes.
- **The estimator is small (~110M params)** — cheap to run, cheap to fine-tune.

**Why it matters — three lenses.**

- **Job.** **Multi-turn agent cost optimization** is the emerging interview topic. This paper + PORA are the two to cite. The subtlety: single-turn optimization (PORA) and cross-turn optimization (this paper) both work and can be composed. **Resume phrasing:** "Familiar with current research on adaptive reasoning routing — PORA and cross-turn estimation — and their applicability to production agent cost optimization."
- **Startup.** **The "agent observability + cost router" product category has two credible research foundations now.** If you're building this (there are 5-10 seed-stage startups in this lane), these are the papers to cite in your deck. **Specifically:** "our router performs per-turn and cross-turn adaptive routing" is a clean two-sentence product claim rooted in Q4 2026 research.
- **Insight.** **Multi-turn RL for agents is converging on reward-shaping around reasoning cost**, not just task success. **In 2027, the open RL stack for agents (MiMo, Verl, etc.) will add "reasoning-depth action" to the action space by default.** This is a 6-month-out prediction; track whether MiMo V3 or Verl ships this.

---

## 3. Why Reasoning Fails to Plan: a planning-centric autopsy {#3-planning-fails}

**What.** A long-horizon planning benchmark + autopsy of where chain-of-thought fails. Not from today but reinforces the arc. [arXiv:2601.22311](https://arxiv.org/abs/2601.22311) `[primary]` — covered in [`2026-12-02` §1](../2026-12-02/04-research-progress.md#1-planning-fails).

**The thesis in one line.** CoT helps step-level accuracy; it does **not** help plan-level correctness past a branching factor of ~3-4. The decoder keeps emitting plausible local steps but loses the plan.

**Why it matters — three lenses.**

- **Job.** Pair with PORA: **if the agent can't plan, extended reasoning wastes tokens without raising success**. This is the mental model for cost-aware agent design.
- **Startup.** **The planning layer is a separable product** — expect in 2027 a seed-stage category of "planner-as-a-service" that sits between the user prompt and the LLM, generating + verifying plans before the LLM executes.
- **Insight.** **Planning, not scale, is the frontier bottleneck for long-horizon LLM agents** — this is the thesis to carry into 2027. Scale laws continue to deliver on per-step quality; they do not deliver plan-level coherence past ~5-10 step horizons.

---

## 4. LAMB: Latent-multi-hypothesis-belief tracking for long-horizon agents {#4-lamb}

**What.** A memory + belief-tracking architecture that lets an agent maintain multiple hypotheses about environment state across a long episode and update them Bayesian-style. [arXiv:2610.26955](https://arxiv.org/pdf/2610.26955) `[primary]` — previewed in [`2026-12-02`](../2026-12-02/04-research-progress.md).

**The engineering bet.** Store agent beliefs in a structured latent (vector + metadata) per hypothesis; update each hypothesis with every observation; collapse to the most likely hypothesis when forced to act. Think of it as a particle filter for agent reasoning.

**Why it matters — three lenses.**

- **Job.** **Memory architecture is now a specific skill**, not a buzzword. LAMB + Mem0 + EverMemOS + the 2026-09-10 "Memory in the Age of AI Agents" survey are the memory-architecture canon. Resume phrasing: "Experience with agent memory architectures (Mem0, LAMB-style belief tracking)."
- **Startup.** **Agent-memory-as-a-service** remains a credible seed wedge (Mem0 has traction; EverMemOS is a close competitor). LAMB's multi-hypothesis design is a specific feature your product could cite if you build in this lane.
- **Insight.** **Long-horizon agent reliability depends on memory + belief tracking, not just context window length**. Context windows of 1M-10M tokens do not solve the "the agent forgot the user's constraint from turn 3" problem — structured memory does. This is a 2027 product-category thesis.

---

## 5. RLiD: decision-plane RL beats token-level RL for agents {#5-rlid}

**What.** Reinforcement Learning in the decision plane (as opposed to the token-emission plane) hits **99.3% on ALFWorld in 12.7 H100-hours**, compared to 86.6% in 17.3 h for token-level RL on the same base LLM. [arXiv:2611.02455](https://arxiv.org/abs/2611.02455) `[primary]` — previewed in [`2026-12-01`](../2026-12-01/04-research-progress.md).

**The engineering idea.** Rather than giving per-token credit via PPO (expensive, noisy), train on per-decision-point rewards (planning / tool-choice / abstention decisions). The action space is much smaller; the reward signal is much cleaner; the training is ~30% faster at better accuracy.

**Why it matters — three lenses.**

- **Job.** **Agent RL is a specific research-engineer lane** now. If you can say "familiar with decision-plane RL (RLiD-style) and its tradeoffs vs token-level RL (PPO)" in a loop, you clear the research-engineer filter at Anthropic / OpenAI / DeepMind / Meta FAIR / Google DeepMind.
- **Startup.** **Fine-tuning-for-agents** is a product category (OpenPipe is the anchor) — companies that help teams fine-tune LLMs on agent traces. RLiD's cheaper training is a feature these products can cite. **Seed-stage question:** can you build a "RLiD-trained agent fine-tune" offering with cleaner pricing than OpenPipe?
- **Insight.** **Open-source RL stacks are catching up** — Verl + MiMo + Agility + the papers listed here mean an independent team can now fine-tune a 70B+ base model for agent tasks on ~$50-200K of GPU budget. Before late 2025 this was a $1M+ infrastructure investment. **This commoditizes agent fine-tuning**, which is why Mercor's $20B valuation on evaluation infrastructure matters — eval, not training, is the moat.

---

## 6. Ergo-on-Vera-Rubin benchmark: 10× over GB300 (NVIDIA-reported) {#6-ergo-vera-rubin}

**What.** NVIDIA, co-announcing Vera Rubin GA on Amazon EC2 (Dec 1, 2026), ran Amazon Ergo on Vera Rubin and reported **~10× performance vs GB300 at matched interactivity**. [NVIDIA Newsroom](https://nvidianews.nvidia.com/news/aws-and-nvidia-to-deliver-2-million-additional-gpus-and-next-generation-infrastructure-for-agentic-and-physical-ai) `[primary]`

**The caveats.**
- **NVIDIA-reported, co-production with AWS** — not independent.
- "10×" is at matched interactivity (likely meaning first-token latency held constant and throughput measured); not a general-purpose perf number.
- **MLPerf Inference 4.0 numbers will be out Q1 2027** — wait for those for the independent read.

**Why it matters — three lenses.**

- **Job.** **Inference-hardware fluency** is the Infrastructure / MLOps interview topic. The current skills matrix: understand Blackwell Ultra → Vera Rubin → Rubin Ultra roadmap; understand Trainium1 → 2 → 3 → 3SR → 4 roadmap; understand MLPerf Inference benchmark design + what "latency vs throughput" means in production.
- **Startup.** **"Latency-native" products are now unlocked** — Vera Rubin + Trainium3SR independently enable <200ms first-token latency at reasonable cost. Real-time voice agents, inline code completion, live customer support — all become possible at <$5/1M output. **Seed pitch:** "the interactive X product category that wasn't economically feasible at 50-200 tok/s is now viable."
- **Insight.** **The inference-hardware arms race is producing 10× generational gains**, not the 3-5× previously typical. Blackwell → Rubin is the first +10× generational cycle. If this pace continues, **by 2029 inference cost per million tokens will be 10-100× cheaper than today**. The product-strategy implication: assume cost is not a durable moat; invest in distribution, data, and depth.

---

## 7. Open question worth tracking: the open-weights intelligence-index gap {#7-open-weights-gap}

With Ergo added, current approximate Intelligence Index standings (Artificial Analysis, as of Dec 2026):

- **Best closed (Opus 5.5 / Fable 5.2 / GPT-5.6 Sol / Gemini 3.8): ~63**
- **Kimi K3: 60**
- **Qwen 3.8: 58**
- **GLM 5.3: 57**
- **Amazon Ergo: TBD (expected ~56-60 based on Amazon's claims)**
- **Meta Muse Spark Open: 55**
- **Llama 5: 53**

**The gap has been closing throughout 2026**: Jan 2026 open-weights frontier was ~10-15 points behind closed; Dec 2026 is ~3-7 points behind. **Projection mid-2027:** 0-2 points on most benchmarks; closed retains lead on long-horizon agentic tasks (where PORA + LAMB + RLiD matter more than raw scores), frontier reasoning (novel mathematical proofs, multi-domain research synthesis), and multimodal depth.

**Why it matters.** The product-strategy question for 2027: **is the 3-7 point intelligence-index gap worth the 3-5× price premium**? For most workloads, **no** — open-weights wins on the cost-adjusted score. For top-of-funnel customer-facing work and genuinely frontier tasks, **yes** — closed retains moat. **The split will formalize into "open-weights for the bulk, closed frontier for the tip" architectures across every enterprise AI deployment** by Q3 2027.
