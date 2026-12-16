# 04 — Research Progress (2026-12-16)

The planning-not-scale thesis from [`2026-12-02`](../2026-12-02/04-research-progress.md) keeps producing concrete planner-training methods. Three papers that together form the "learn to plan explicitly" literature, plus a December arXiv pulse on the open-weight frontier gap.

---

## 1. FLARE + Plan-and-Act + EAGLET — the planner-training triad {#1-flare-plan-and-act}

**The triad.** Three papers that together move the "why reasoning fails to plan" diagnosis into **concrete planner-training methods**.

### 1.1 FLARE (paired with the diagnosis paper)

**Paper.** *Why Reasoning Fails to Plan — FLARE (Forward-Looking Advantage with Rollout Evaluation)*. Same paper as the diagnosis ([arXiv 2601.22311](https://arxiv.org/pdf/2601.22311), Jan 2026). `[primary]`

**Claim.** FLARE **separates the plan from the reasoning** — it trains a small forward-rollout evaluator that scores candidate partial plans by expected future return, and the decoder only commits to a plan step when the evaluator's confidence exceeds a threshold. The authors report that FLARE "consistently mitigates the long-horizon failures identified in our diagnosis across benchmarks and agent frameworks."

**What makes this different from plain chain-of-thought.** CoT generates tokens *about* a plan without evaluating future-return consequences. FLARE **evaluates** each candidate branch forward-looking — and backs out if the rollout score is poor. This is the plan-search-vs-plan-generation distinction that the diagnosis paper identified as the root cause of planning failure.

### 1.2 Plan-and-Act — the WebArena-Lite SOTA

**Paper.** *Plan-and-Act: Improving Planning of Agents for Long-Horizon Tasks* ([arXiv 2503.09572](https://arxiv.org/pdf/2503.09572), Mar 2025). `[primary]`

**Claim.** Explicit two-model architecture: a **planner model** that produces a multi-step plan, and an **actor model** that executes each step. Both trained end-to-end on web-navigation tasks. **Reported result: 57.58% success rate on WebArena-Lite** (state-of-the-art at time of writing).

**Why this is the right benchmark to cite.** WebArena-Lite is the **most demanding public long-horizon planning benchmark for LLM agents**; a 57.58% success rate is competitive with human performance on the same task set. **When an interviewer asks "where are agents now on web navigation?", 57.58% on WebArena-Lite from Plan-and-Act is the number to cite.**

### 1.3 EAGLET — planner training without planner demonstrations

**Paper.** *EAGLET: Elevating Agent Global Planning in Executor Agents* ([arXiv 2510.05608](https://arxiv.org/pdf/2510.05608), Oct 2025). `[primary]`

**Claim.** EAGLET addresses a practical problem: **you often don't have ground-truth plans to train a planner on.** EAGLET learns a planner **from execution success signal alone** — the planner's output is scored by whether the executor's trajectory succeeds, with no demonstration-of-correct-planning data required. Reports improvements across **ScienceWorld, ALFWorld, and WebShop** — the three canonical embodied / web-agent benchmarks.

**Why this is practical-engineering-pattern-grade.** For enterprise LLM-agent deployments, **you don't have ground-truth plans either** — you have execution logs and success/failure labels. EAGLET's training recipe maps directly onto what a real agent-eng team can produce. **This is a technique to put on a resume**: "Trained an EAGLET-style planner on {customer-task-execution-logs}, improved task-success rate by X%."

### 1.4 The full picture

Together, the three papers give you the **"planner-centric agent research"** vocabulary for Q1 2027 interviews:

1. **Why planning fails** — the diagnosis (reasoning ≠ search).
2. **How to add explicit planning** — FLARE (forward-looking rollout evaluation), Plan-and-Act (two-model architecture), EAGLET (success-signal-only training).
3. **Where SOTA is now** — 57.58% on WebArena-Lite from Plan-and-Act.

**Why it matters — three lenses.**

- **Job.** **"What's the current frontier of LLM-agent planning research?" is now a specific, named-paper interview question.** Answer with the FLARE / Plan-and-Act / EAGLET triad + the WebArena-Lite 57.58% number. Clears any AI-research-adjacent screen.
- **Startup.** **The planner-as-wedge design pattern is now production-grade.** If your agent product handles branching workflows (sales ops, legal ops, multi-step research), **ship an EAGLET-style planner trained on your own execution logs** and you have a durable technical moat that pure Claude-wrapper products cannot replicate.
- **Insight.** **The planner layer is where 2027 agent investment will concentrate.** Through 2024–2026, R&D dollars went to bigger models + longer context. From Q1 2027 forward, **the marginal return is at the planner / router / meta-controller layer**, not the base model layer. This matches the PORA (meta-classifier-for-reasoning) direction from [`2026-12-02` §3](../2026-12-02/04-research-progress.md#3-pora) — same pattern, different scope.

---

## 2. December arXiv pulse — open-weight vs closed frontier gap {#2-open-weight-pulse}

**What happened.** Open-weight model Intelligence-Index readings held through Dec 14:

- **Kimi K3 (Moonshot):** 60
- **Qwen 3.8 (Alibaba):** 58
- **GLM 5.3 (Zhipu):** 56
- **Meta Muse Spark Open 2:** 54
- **Closed best (Anthropic Fable 5.2 / OpenAI GPT-6.2 Astra):** 63

**The 5-point gap has now held for 4 consecutive monthly readings** (Sep, Oct, Nov, Dec). This is the **longest stable interval since the Artificial Analysis Intelligence Index launched** — prior intervals saw 1–2 points of gap-closure per month.

**Why it matters — insight only.**

**Stability of the gap is the structurally interesting datum.** For 18 months, the open-weight-vs-closed gap narrowed monotonically. A 4-month stable interval is the first concrete evidence that **the US frontier labs have found a lever (post-training recipe, proprietary infra, compute-scale) that the Chinese open-weight community hasn't matched**. The three candidate levers:

1. **Compute scale with proprietary clusters** — Anthropic × AWS (Trainium 3 Ultraservers), xAI × Colossus 2, OpenAI × Stargate. All three brought online in 2026 and are not available to Chinese labs via GPU imports.
2. **Post-training-recipe secrecy** — Anthropic's RLHF / Constitutional AI stack and OpenAI's PRM are not published in sufficient detail to reproduce.
3. **Human-data labeling scale** — Mercor ($20B, [`2026-12-02` §1](../2026-12-02/02-new-emerging.md)) + Scale + Surge provide 10–100× more rated-trajectory training data to US frontier labs than Chinese labs can assemble.

**Prediction.** The gap holds at 5 points through H1 2027. It widens — not narrows — in H2 2027 as US labs deploy Trainium 3-scale training clusters that can't be replicated via Huawei Ascend or equivalent. **The open-weight thesis becomes harder to defend as a frontier bet, but remains strong as a cost / sovereignty bet.** See also [`2026-12-02` §2](../2026-12-02/02-new-emerging.md#2-open-weight-frontier).

---

## 3. Research-agenda signal from the Dec 8 cryptanalysis policy {#3-cryptanalysis-research}

**What happened.** The Dec 8 Anthropic cryptography policy ([`01` §3](./01-big-lab-moves.md#3-cryptanalysis-policy)) was precipitated by **an unreleased Claude variant surfacing theoretical weaknesses in two leading post-quantum encryption standards** (per [PBS NewsHour](https://www.pbs.org/newshour/nation/anthropic-restricts-claudes-cryptography-work-as-concerns-mount-over-ais-rapid-development) `[primary]`).

**Why this is a research signal, not just a policy signal.** For a frontier model to *generate* novel cryptanalytic directions — even theoretical ones — against post-quantum standards is **evidence of a specific capability class that didn't exist 12 months ago**. The models that can do this are necessarily:

1. Sufficient reasoning capacity to track **adversarial search in a mathematical object space** (lattices, codes).
2. Sufficient training data to have internalized **the state-of-the-art attack-generation prior**.
3. Sufficient agentic scaffolding to **iterate on partial attacks** without human direction.

**The research-adjacent implication.** **This is the first concrete evidence of a frontier model generating novel-adjacent cryptanalytic output.** Previous "AI for math" results (AlphaProof, OpenAI IMO solvers) worked in verifiable-single-answer settings. **Cryptanalytic attack search is unverifiable-multi-step** — you don't know the attack works until you try it against real crypto. If Claude's unreleased variant can propose directions that human researchers find plausible, we have crossed into the planner-plus-reasoning regime at a research-adjacent capability threshold.

**Why it matters — insight only.**

For a CS grad student thinking about research-track positioning: **capability-generation at the planner-plus-reasoning threshold is where cross-disciplinary opportunity opens.** Pure NLP / pure ML roles were saturated by 2025. The **AI × domain-science** lane — AI × crypto, AI × materials, AI × biology — is where frontier labs are hiring **cross-trained** candidates for 2027. **If you have any undergraduate background in math, physics, or biology, this is the lane to lead with on applications.** It's a smaller candidate pool with a larger-and-growing req count.

→ Cross-link: thread continues [`2026-12-02` §1–3](../2026-12-02/04-research-progress.md) (planning fails / LAMB / PORA) → today (FLARE + Plan-and-Act + EAGLET as the planner-training complement) → **next: watch arXiv for Jan 2027 benchmark-reset papers.**
