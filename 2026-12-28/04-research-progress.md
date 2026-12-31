# 04 — Research Progress (2026-12-28)

December's arXiv convergence: **planning + multi-agent coordination are the explicit bottleneck**, and self-improving agent harnesses are the response. The thesis from Dec 2 ("more reasoning ≠ more capability past threshold") is now backed by three fresh papers.

---

## 1. "From Myopic to Foresighted" (FLARE) — long-horizon planning for LLM agents {#1-foresighted-planning}

**Paper.** [arXiv 2601.22311 — "From Myopic to Foresighted: FLARE" (replaced version)](https://arxiv.org/abs/2601.22311) `[primary]`

**Problem framing.** LLM-based agents show strong step-by-step reasoning over short horizons but fail to sustain coherent behavior over long planning horizons. The decoder tends to greedy / locally-rational choices that are globally suboptimal.

**The FLARE method (abstract).** Combines a forward-looking planning head with trajectory-level value estimation. Reports consistent improvements over baselines on both task-performance AND planning-level behavior metrics across multiple benchmarks (specific benchmark set in the paper; verify before citing).

**Why it matters — three lenses.**

- **Job.** **Planning-primitive familiarity is now the differentiating signal** for anyone interviewing at Anthropic (Dreaming team), Cognition (Devin planner), OpenAI (deep-research planner), Google DeepMind (Gemini Spark planner). Read the paper's method section + implement a toy FLARE-style planner in 100 lines of Python + publish it. One-weekend project, big signal lift.
- **Startup.** **Any agent product that gets confused past 15-20 turns is leaking money.** FLARE-style planning is a 2-week implementation project that can measurably extend coherent-work-horizon. **Measure first: how many turns does your agent go before the user has to manually re-direct it?** If under 15, you have a planning bottleneck.
- **Insight.** **The "scale will fix it" era for agent-planning is explicitly over.** Dec 2's three papers said this hypothetically; FLARE operationalizes the fix. **The next 12 months of agent capability gains will come from planning architecture (FLARE-like), not from model scaling** — this is now the mainstream research narrative.

---

## 2. Multi-city travel planning with decision contracts {#2-decision-contracts}

**Paper.** [arXiv 2612.39379 — "Coordinating Domain-Specialized LLM Agents for Multi-City Travel Planning"](https://arxiv.org/abs/2612.39379) (submitted Dec 23, 2026) `[primary]`

**Key primitive: decision contracts.** The paper separates **semantic reasoning** from **deterministic execution** by having each agent record its choices + open dependencies in a shared "decision contract" structure. Cross-domain coordination (flights × hotels × activities × car × weather) is demonstrated as critical for coupled multi-city decisions; agents that don't share a contract diverge on coupled constraints.

**Why this matters as a primitive.** The "decision contract" is a **shared append-only structured-write artifact** that every agent in a team reads before each step. Think of it as: Git commit log + Google-Docs-suggestion-mode + planner state, all in one. It's what Anthropic's Managed Agents, Google's Antigravity, and OpenAI's Deployment Company have been circling without naming.

**Why it matters — three lenses.**

- **Job.** **"I implemented a decision-contract primitive in my agent"** is a Q1 2027 differentiator at any multi-agent-shop (Cognition, Harvey, Sierra, Decagon, Glean). The primitive is simple enough to ship as a 150-line Python module. Publish it, document it, link to this paper.
- **Startup.** **If you're building a multi-agent system without a shared-state primitive, you're going to lose to anyone who adds one.** This week, audit your agent stack: is there a single append-only write log every agent reads before each step? If not, add one before January. It's the cheapest coherence win available.
- **Insight.** **Multi-agent is converging on a shared-memory primitive.** Dec 2026 is when the primitive got a name ("decision contract") and a verifiable implementation. Expect to see this pattern re-named 4–5 times across different frameworks in 2027 — track them all back to this paper + the Managed Agents trace primitive from Nov.

---

## 3. "Diagnosing Coordination Failures in Multi-Agent LLM Systems" {#3-coordination-failures}

**Paper.** [arXiv 2612.06884 — "Diagnosing Coordination Failures in Multi-Agent LLM Systems"](https://arxiv.org/abs/2612.06884) `[primary]`

**Abstract framing (from title + digest).** Taxonomy of coordination failure modes in multi-agent LLM systems. The paper examines **plan visibility + revision timing** as the two primary failure axes — i.e., when does one agent see another's plan? When does an agent revise a shared plan? The short version: **synchronous shared-plan updates fail silently; asynchronous updates fail loudly but recoverably.**

**Why it matters — three lenses.**

- **Job.** **Agent-system debugging is an under-staffed skill.** Any team building multi-agent products (Cognition, Sierra, Glean, Harvey, Anthropic Dreaming) has a shortage of people who can look at a trace and say "coordination failure here, plan-revision-timing failure there." Read this paper + practice on logs from your own agent harness. **Interviewer bait**: "walk me through a coordination failure trace you diagnosed" — have a canned story.
- **Startup.** **Your multi-agent product has coordination failures you haven't instrumented yet.** Add 2 metrics this week: (1) plan-revision timestamp drift between agents, (2) per-agent "saw-latest-plan?" boolean. Log both. You'll find your worst failure modes within a week.
- **Insight.** **The field is converging on "coordination" as the frontier bottleneck above the single-agent layer** (which is now reasonably solved past the Opus 5.6 + GPT-6.3 Astra + Gemini Helium threshold). **Expect coordination-specific benchmarks + leaderboards in H1 2027** — likely from Scale AI, METR, or Anthropic's internal eval team going public.

---

## 4. Self-improving agent harnesses (RSIBench + RSI-Galaxy) and the Ramulus pattern {#4-self-improving}

**Signal.** A Dec 26, 2026 arXiv digest flags **strong convergence on self-improving agent harnesses** as a December cluster theme. Named benchmarks: **RSIBench** + **RSI-Galaxy**. Named system: **Ramulus** — multi-agent system for long-horizon research problems where partial results accumulate over years before closure. [GitHub — "ArXiv AI Research Digest 2026-12-26"](https://github.com/HuggerHustle/ai-radar/issues/580) `[aggregator]`

**Why "self-improving agent harness" matters as a term.** A harness is **self-improving** if, at each run, it (a) measures its own trajectory against a goal, (b) updates its planning / prompting / tool-use strategy for the next run, and (c) retains the update as persistent memory. **Compare to Anthropic's "Dreaming" (shipped May 2026) — same pattern, different name.**

**Why it matters — three lenses.**

- **Job.** **Self-improvement-loop implementation is an Anthropic Dreaming team / OpenAI Codex team / Cognition Devin team differentiator.** If you can describe the loop in 2 sentences + sketch its state machine on a whiteboard, you clear a key screening question.
- **Startup.** **A self-improving harness is the first product moat that grows passively** — every customer run improves the next. **For agent startups, this is a stronger moat than the model-under-the-hood** because switching models is cheap (per §3 above); switching away from an N-month-old self-improved harness means losing N months of improvement. **If you're building a vertical agent product, log everything from day one so you can bootstrap a self-improvement loop later.**
- **Insight.** **"Self-improving agent harness" is going to be the 2027 buzzphrase the way "agentic AI" was the 2024 one and "deep research" was 2025's.** Pre-adopt the vocabulary. Write a 500-word "what is a self-improving agent harness" post on your own blog (or GitHub README) this week — being indexed as the explainer-of-a-term before it mainstreams is a 1-year head start on a thought-leadership positioning.

---

## 5. Research-watch summary matrix

| Theme | Papers | Startup implication | Résumé line |
|---|---|---|---|
| **Long-horizon planning** | 2601.22311 (FLARE) | Measure your agent's coherent-work-horizon in turns | "Implemented FLARE-style forward-looking planner" |
| **Decision contracts** | 2612.39379 | Add shared append-only plan log | "Shipped decision-contract primitive for multi-agent coordination" |
| **Coordination failures** | 2612.06884 | Instrument plan-revision timing | "Diagnosed + fixed coordination failures in production multi-agent system" |
| **Self-improving harnesses** | RSIBench, RSI-Galaxy, Ramulus | Log everything to bootstrap self-improvement | "Built self-improving agent harness with retained-trajectory memory" |

**Each line is a 1–2-week project** — pick one and ship it before Jan 5 for maximum Q1 recruiting ROI.
