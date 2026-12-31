# Research Progress — 2026-12-30

arXiv papers, benchmarks, breakthroughs — what's moving the frontier.

---

## 1. RSIBench — can agents improve their own harnesses? (arXiv 2612.41450, Dec 24) <a id="1-rsibench"></a>

**What it is**
A benchmark for **recursive self-improvement at the harness layer**: seven frontier agents are allowed to **rewrite only their own surrounding scaffolding code** (tool schemas, system prompts, retry logic, planning templates) across five editing rounds, with **frozen model weights**. The question is whether gains generalize to **held-out tasks** across four task domains.

**The headline number**
- **Mean lift**: **+3.75 percentage points** on held-out tasks after 5 editing rounds
- **Leader**: **Claude Opus 5** — **+8.33pp**, the **only model** that improved across **all four** evaluated domains
- Secondary coverage lists **Yuxuan Zhang + 61 co-authors** (the large author list signals this is a multi-lab consortium benchmark effort, likely coordinated through the RSIGym project)

**Why this benchmark matters**
Three months ago, "self-improving agents" was a **hand-wave** — every lab talked about it, no one measured it. RSIBench **operationalizes** the claim:

1. **Weights are frozen.** The agent isn't retraining; it's **rewriting its own code**. This is the exact situation in a production deployment where the base model is pinned to a Bedrock / Azure / API endpoint.
2. **Held-out tasks.** Lift that only works on the training distribution is uninteresting; RSIBench measures **generalization**.
3. **Five rounds.** Short enough that a production agent could run this nightly and never see >1 hour of rewrite overhead.

**The "frozen weights, mutable harness" thesis**
This is the operational version of the thesis from [`2026-11-14 §04`](../2026-11-14/04-research-progress.md): **the frontier capability gap is closing; the operational capability gap is widening.** RSIBench says: **the operational gap is now editable at runtime** — and some models are much better at that editing than others. Opus 5's **+8.33pp vs mean +3.75pp** suggests a **real capability axis** that doesn't show up on standard benchmarks (MMLU, SWE-bench, Terminal-Bench).

**Caveats**
- The alphaxiv page submission date is Dec 24, 2026; **primary peer review is pending**.
- Secondary coverage (AI Weekly, Digg) reports the Opus 5 number as "unconfirmed." **Verify on alphaxiv 2612.41450 or the rsigym.org project page before citing in an interview.**

**Why it matters to you**

- **Job:** This paper is **the interview reference** for "recent AI research you've been following" in **every Q1 2027 loop**. Anyone interviewing at an agent-stack company (Anthropic FDE, Cognition, Sierra, Decagon) will know it. Have a 60-second summary + an opinion.
- **Startup:** The implication is **"your agent product should auto-rewrite its own harness nightly on held-out tasks"**. This is a concrete SDK feature, not a research curiosity. **Builder's version: a cron job that A/B tests harness variants against a frozen eval suite, auto-promotes the winner.**
- **Insight:** If RSIBench holds up under peer review, the **"which model is best at editing its own scaffolding"** metric becomes a **first-class** model-selection criterion — potentially more decisive than raw MMLU.

**Sources**
- [arXiv / alphaxiv 2612.41450 — RSIBench (Dec 24, 2026)](https://alphaxiv.org/abs/2612.41450) `[primary]`
- [AI Weekly — RSIBench: 7 agents rewrite harnesses, +3.75pp mean lift](https://aiweekly.co/alerts/rsibench-7-agents-rewrite-harnesses-375pp-mean-lift) `[secondary]`
- [Digg — AI agents editing their own harnesses benchmark summary](https://digg.com/ai/5513o97a) `[secondary]`

`#arxiv #rsibench #self-improvement #agents #harness #opus-5`

---

## 2. SelfImprove-Bench — does the lift generalize? (arXiv 2611.02797) <a id="2-selfimprove-bench"></a>

**What it is**
Earlier (Nov 2026) benchmark that **asks a stricter question than RSIBench**: does the improvement from self-editing **generalize across task families**, or does the agent just overfit its harness to one domain?

**Finding (paraphrased from abstract-level summaries)**
- Generalization is **weaker** than naive benchmark lift would suggest
- Most models show **in-domain gains that don't carry** to cross-domain tasks
- The paper proposes **split-domain evaluation** as a standard discipline

**Why this complements RSIBench**
RSIBench gives you **"here's who's best at rewriting"**. SelfImprove-Bench gives you **"here's whether the rewriting is a parlor trick."** Read them together. The most honest read: **Opus 5's +8.33pp on RSIBench is impressive AND you should still be skeptical about generalization until SelfImprove-Bench-style replication lands.**

**Sources**
- [arXiv 2611.02797 — SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents](https://arxiv.org/pdf/2611.02797) `[primary]`

`#arxiv #self-improvement #generalization`

---

## 3. RSI-Env — open-ended environment for RSI experiments (arXiv 2611.01736) <a id="3-rsi-env"></a>

**What it is**
An **open-ended environment** specifically designed for recursive-self-improvement experiments — not a benchmark with fixed tasks, but a **substrate** on which research teams can define their own RSI experiments.

**Why this matters as infrastructure**
Research progress stalls when **everyone writes their own harness** and results don't compare. RSI-Env gives the RSI research cluster a **shared substrate** — the same role ALFWorld played for text-based RL ([`2026-12-01 §4`](../2026-12-01/04-research-progress.md)).

**Why it matters to you**

- **Research-reading:** Expect Q1 2027 RSI papers to **cite RSI-Env as their experimental setting**; mentally tag it as the SWE-bench equivalent for this research cluster.
- **Builder angle:** If you build a dev-time eval harness for your own agent, **look at RSI-Env's environment API** before you invent your own.

**Sources**
- [arXiv 2611.01736 — RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents](https://arxiv.org/pdf/2611.01736) `[primary]`

`#arxiv #rsi-env #infrastructure #agents`

---

## 4. Adjacent threads: memory, guardrails, multi-agent efficiency

**What's hitting the Dec 23–30 arXiv digests:**

- **"Learning What to Remember"** (Dec 24 digest) — dedicated memory-writing modules for long-term agents. Continues the Long-Lived Agent Memory thread from [`2026-11-14 §04`](../2026-11-14/04-research-progress.md).
- **LEAH** (Dec 24 digest) — trains agents to **revise their own harness during execution** (vs RSIBench's episodic rewriting). The intraday vs nightly distinction matters operationally.
- **DeepSWE-Pro** (Dec 24 digest) — **227-task repository-level coding benchmark** for long-horizon coding agents. Likely to become a Q1 default comparison for anyone building Devin-class systems.
- **PurpAgent** — adds **security reasoning** to coding agents. The incident in [`01` §1](./01-big-lab-moves.md#1-claude-fingerprinting) makes this timely.
- **Audit Starvation** — shows how **fixed oversight budgets** systematically skip whole categories of violations. Directly relevant to the Anthropic fingerprinting-detection-via-review question.
- **Guardrail decision instability in LLMs** (Dec 30 digest) — guardrail decisions are sensitive to prompt phrasing. Expect a flood of "robust guardrail" papers in Q1.
- **AttuneKV** — proposes **KV-cache handoff between agents** to cut redundant prefilling. Operational efficiency primitive for multi-agent stacks.
- **HistBound** (Dec 30 digest) — scopes **agent authorization by history**; a principled version of "don't let the agent escalate past its prior scope."
- **Software Engineering for LLM-Based Agents: A Lifecycle-Oriented Survey** (arXiv 2611.23260) — a survey framing agents as a software-lifecycle discipline.

**Why it matters to you**

- **Job:** Pick **one** of these to read in full (recommended: DeepSWE-Pro if you're going for coding-agent roles; PurpAgent if you're going for security-adjacent; AttuneKV if you're going for ML-infra). **Having a 2-min take on one paper beats 20-second takes on ten.**
- **Startup:** **AttuneKV's primitive (KV-cache handoff)** is a seed-fundable infra wedge — it's the kind of thing that saves 20–40% inference cost in a multi-agent product and is hard for a Baseten-scale platform to build generically.
- **Insight:** The research surface-area in December is wider than any one person can read. **The discipline is: pick the thread that aligns with your portfolio (telemetry/guardrails/audits in your case), read deep on that, skim everything else.**

**Sources**
- [arXiv AI Research Digest 2026-12-30 (agents-radar)](https://github.com/kouweizhu/agents-radar/issues/1599) `[aggregator]`
- [arXiv AI Research Digest 2026-12-26 (ai-radar)](https://github.com/HuggerHustle/ai-radar/issues/580) `[aggregator]`
- [arXiv AI Research Digest 2026-12-24 (ai-radar)](https://github.com/HuggerHustle/ai-radar/issues/562) `[aggregator]`
- [arXiv 2611.23260 — Software Engineering for LLM-Based Agents: A Lifecycle-Oriented Survey](https://arxiv.org/pdf/2611.23260) `[primary]`

`#arxiv #memory #guardrails #multi-agent #efficiency #security`

---

## 5. Reading pick for this weekend

**If you read one paper this weekend, read RSIBench (§1).** It's the single most interview-cite-able research result of Q4 2026 for anyone targeting agent-stack roles, and the +8.33pp Opus-5 number is a conversation-starter with any Anthropic FDE / Solutions interviewer.

**If you have two hours**: read **RSIBench + SelfImprove-Bench** paired. That gives you the "here's the result + here's why I'm cautious" one-two that signals research-reading maturity.

**If you have a Saturday**: read **RSIBench + SelfImprove-Bench + DeepSWE-Pro**. That's the Q1 2027 interview triplet.

---

## Cross-links

- **Continues**: [`2026-12-01 §04`](../2026-12-01/04-research-progress.md) — RLiD + Multi-Turn RL critique + RL-from-LLM-demos (the Nov 2026 RL cluster, now paired with the Dec 2026 RSI cluster)
- **Continues**: [`2026-11-14 §04`](../2026-11-14/04-research-progress.md) — Long-Lived Agent Memory, MiMo-V2.6, MRTPO
- **Continues**: [`2026-12-02 §04`](../2026-12-02/04-research-progress.md) — planning-not-scale thesis (RSIBench is the operational flip side)
