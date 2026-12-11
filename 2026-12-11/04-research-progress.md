# 04 — Research Progress (2026-12-11)

One headline benchmark and three carry-forwards. **FrontierCS 2 (BAIR, Dec 2) is the single most-cite-able research-coding-agent benchmark of the quarter** — the top three frontier agents now score within 2 tasks of each other on 48 research-code-replacement challenges. Pair it with the Dec 2 planning-is-the-bottleneck arXiv trio ([`2026-12-02` §1–3](../2026-12-02/04-research-progress.md)) and you have the complete "state of frontier agent capability as of Q4 2026" one-pager.

---

## 1. FrontierCS 2 (BAIR, Dec 2) — three-way tie at the frontier on research-code replacement {#1-frontiercs-2}

**Paper / benchmark.** *FrontierCS 2* from Berkeley AI Research (BAIR), published around Dec 2, 2026. [Welcome.ai summary — "FrontierCS 2 Reveals AI Agents' Research Code Gains and Reliability Gaps"](https://welcome.ai/content/frontiercs-2-reveals-ai-agents-research-code-gains-and-reliability-gaps) `[analysis]` (the Welcome.ai summary paraphrases the BAIR blog; the direct BAIR link should be sought on the official BAIR blog index, which was not returned by the queried indexes).

**The task.** For each of **48 published research papers**, the agent must:

1. Read the paper.
2. Read the authors' public research code.
3. **Replace the paper's central contribution** with an alternative implementation.
4. **Match or beat the authors' reported benchmark results**.

This is **harder than SWE-bench** (which tests code *patching*, not *contribution replacement*) and **harder than ARC-AGI** (which tests reasoning on isolated problems with closed solution spaces). FrontierCS 2 tests whether the agent can *do research-engineering work at a published-paper level of ambition*.

**The results summary** (per Welcome.ai paraphrase of BAIR):

| Model | Score (out of 48) | Lead/Trailing |
|---|---|---|
| **Claude Opus 5.5** | **28 / 48** | Leader, not durable |
| **Gemini 4 Carbon** | **26 / 48** | Statistical tie |
| **Gemini 4 Argon** | **26 / 48** | Statistical tie |

**Headline reading (Welcome.ai framing).** *Agents can already handle a substantial share of bounded research work, but they remain short of reliably matching expert performance.* The top three are **statistically indistinguishable on FCI** (FrontierCS Index), meaning **there is no durable leader on this benchmark as of Dec 2, 2026**.

**Caveats.**
- The model names (Opus 5.5, Gemini 4 Carbon / Argon) come from one secondary summary. **Verify against the original BAIR blog before citing in formal interview contexts.** Multiple Gemini sub-model names (Carbon, Argon, Neon, Hydrogen) have been reported across different sources with different release dates; the naming is not stable across sources yet.
- The Welcome.ai summary does not report Chinese open-weight scores — Kimi K3 / Qwen 3.8 aren't included in the top-3 narrative. Treat the "frontier" here as US-closed-model-only.
- 48 tasks is small for statistical claims; the 28 vs 26 vs 26 difference is 2 standard errors at best. **Call it a tie.**

**Why it matters — three lenses.**

- **Job.** **"FrontierCS 2 three-way tie" is the single most-portable technical talking point for Q1 frontier-lab interviews.** One sentence of context + one sentence of result + one sentence of implication (model selection is now cost + ergonomics-driven, not capability-driven, at this workload). **Memorize it; see [`03` §3](./03-practical-skills-and-tools.md#3-ship-this-weekend) item 3.** Separately, this is the most compelling argument for an **AI-research-engineer** résumé line: "I can read and reproduce frontier papers" is exactly what FrontierCS 2 measures.
- **Startup.** **The "AI research assistant" category just got priced-up and ceiling'd simultaneously.** Priced-up: all three frontier labs can now do bounded research work. Ceiling'd: none of them reliably match expert performance. **This is the Perfect Seed-Stage Opportunity Shape — the big labs can do 60% of the task, you build the last 40% with specialized tooling and verification.** Target: a vertical research-replication assistant for a specific domain (biology methods, chemistry synthesis, economics replication studies).
- **Insight.** **Research engineering is converging to frontier-plateau faster than consumer applications.** This is unusual — historically, consumer applications of an AI technology plateau first; research uses stay ahead for 2–3 years. In 2026, research-engineering autonomy has reached parity across the US frontier labs while **consumer chatbot differentiation is still measurable** (Astra reception, Nano Banana 3 feature advantages, Claude Code commit-share). **Reading: the next frontier capability improvement is on long-horizon coordination and verification, not on single-task research-engineering.**

---

## 2. ServiceNow coding-agent cost study — per-attempt ≠ per-token {#2-servicenow-cost}

**Study.** ServiceNow Developer Blog published a cost-comparison study drawing on ~34,000 graded attempts between Sept and Oct 2026. [ServiceNow — "Benchmarking Coding Agents on the Now Platform Codebase"](https://www.servicenow.com/community/developer-blog/benchmarking-coding-agents-on-the-now-platform-codebase/ba-p/3617861) `[analysis]`

**The counter-intuitive headline.** Per-token pricing is a **poor cost predictor**. **Sonnet 5 costs $1.19 per attempt; Sonnet 5.5 costs $0.07 per attempt** — a **~17× cost ratio** driven entirely by **how long the agent works per task**, not by per-token price.

**The take.** When frontier models get faster, per-attempt cost drops much more than per-token price. **"Agent efficiency" is a new axis, separate from model price.** Benchmark agents on **$-per-successful-task** not on **$-per-input-token**.

**Why it matters — single lens.** **For your production cost-decomposition audits ([`03` §6](./03-practical-skills-and-tools.md#6-cost-audit)), log `tokens_used`, `wall_clock_duration`, AND `task_success_bool`.** The $-per-success-bool is the real number. Everything else is a proxy that lies.

---

## 3. ByteDance agent-learning study (July 2026, carry-forward) {#3-bytedance-agent-learning}

**Study.** ByteDance report (July 2026 arXiv) noting **agent learning speed roughly doubles every three months** across model generations, based on ~38,000 hours of agent interaction. [Referenced in multiple surveys, e.g. [DeepLearning.AI](https://www.deeplearning.ai/the-batch/agentic-tests-beyond-the-bug-hunt) `[analysis]`]

**The projection.** If the 2x/3-month cadence continues through 2027, agent capability compounds by **~16× in 12 months** — a faster compounding curve than frontier model capability itself. **This is the empirical basis for the "agents will do most of white-collar work by 2028" thesis**, which underwrites both the OpenAI $45B cash burn and Anthropic's frontier-FDE hiring ramp.

**Caveat.** 2x/3-month is a smoothed metric across heterogeneous tasks; it's not a guarantee for any specific capability.

---

## 4. Carry-forward: the planning-not-scale trio from [`2026-12-02`](../2026-12-02/04-research-progress.md) {#4-planning-trio-carry}

Still the most important recent arXiv cluster:

- **"Why Reasoning Fails to Plan"** (arXiv 2601.22311) — reasoning != planning; more reasoning hurts at branching factor >3–4.
- **LAMB** (arXiv 2610.26955) — latent multi-hypothesis belief tracking; delay single-belief commitment.
- **PORA** (arXiv 2610.27119) — cost-aware meta-classifier for reasoning gates; ~90% accuracy at ~40% token cost.

**This week's read of the trio.** FrontierCS 2 (§1 above) **does not resolve the planning question**. Even on research-code replacement — a bounded task — the top-three are stuck at 55–60% success. **Planning primitives are what will close the gap**; the trio is the research agenda.

---

## 5. Field-growth marker (survey literature) {#5-field-growth}

A **late-October 2026 survey** on model-native agentic AI notes that **the field now publishes roughly 1,000 arXiv papers per month**, with cumulative volume **roughly tripled in the year to mid-2026**. [arXiv 2510.16720v1 — "Beyond Pipelines: A Survey of the Paradigm Shift toward Model-Native Agentic AI"](https://arxiv.org/html/2510.16720v1) `[primary]`

**Why this matters as a career signal.** **Agent AI research publication velocity has crossed single-human-synthesis capacity.** No individual researcher can read even 10% of new papers in a given month. **The valuable skill is now "identify the 5–10 papers worth reading this week from the 1000 published" — which is the skill a strong editor + strong researcher + strong reader of taste practices.** Build this as a weekly habit (every Sunday, scan arXiv cs.AI + cs.CL top-20-of-the-week, read 3, summarize 1 publicly on your blog). **By end of Q1, you have 12 summaries — and a portfolio of taste.**
