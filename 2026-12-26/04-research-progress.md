# 04 — Research Progress (2026-12-26)

Three December arXiv agent-benchmark papers that **matter for how you think about and ship agents in Q1 2027**. The common thread: **agents are failing in predictable ways that benchmarks are now instrumenting for** — surface-ambiguity vs information-missingness, vertical-domain competence, multi-day-horizon coherence.

---

## 1. MuddleBench (2612.05041, Dec 3) — agents still don't ask when they should {#1-muddlebench}

**Reference.** [MuddleBench: Benchmarking LLM Agents Across Surface Ambiguity and Information Completeness, arXiv:2612.05041](https://arxiv.org/abs/2612.05041) `[primary]` — submitted Dec 3, 2026.

**The core claim.** Most agent benchmarks test **"does the agent complete the task."** MuddleBench tests a different thing: **"when faced with ambiguous or under-specified instructions, does the agent (correctly) ask for clarification before acting?"**

**The 2×2 design.** 5,383 items, each in **four matched versions** crossing two properties:
- **Surface ambiguity** (is the request's wording vague?) — yes/no.
- **Information completeness** (does the request have all the facts the agent needs?) — yes/no.

Expected agent behavior across the 2×2:

| | Info complete | Info missing |
|---|---|---|
| **Surface clear** | Just act. | **Ask.** |
| **Surface ambiguous** | **Clarify, then act.** | **Ask + clarify.** |

**The headline finding.** Across **14 open-weight models tested**:
- **Agents are largely insensitive to surface ambiguity** — they rarely clarify vague wording.
- **Agents often act without asking when information is missing** — which is **the dangerous failure mode** (the agent confidently hallucinates the missing context and proceeds).

**Why this is the paper every agent-builder should read this weekend.** The result is a **capability inversion**: models are better at the "harder" task (handling surface ambiguity, which requires inference) than the "easier" one (noticing missing info, which requires uncertainty calibration). **The fix isn't more RLHF; it's an explicit uncertainty-check layer.** This is the architectural implication: your production agent needs an **"am I missing required inputs"** gate *before* tool calls, not a general safety filter.

**Why it matters — three lenses.**

- **Job.** **A one-weekend project: build a "MuddleBench-style eval for your own agent's tool calls."** Take any agent you've built; write 30 prompts that deliberately miss a required input ("summarize the PR" without a PR number); measure whether your agent asks vs confidently acts. **The resulting writeup is a strong AI-engineering portfolio piece** — you're demonstrating you understand uncertainty calibration empirically, not just as a phrase.
- **Startup.** **The "did-the-agent-ask-when-it-should-have" eval metric is missing from every observability tool.** Langfuse, Weights & Biases, Mercor all track success/failure; none track clarification-when-appropriate. **This is a product wedge** — a dashboard tile that flags production agent runs where "info was missing AND the agent didn't clarify" scores above threshold.
- **Insight.** **"Uncertainty-aware action-taking" is the next capability gap between frontier closed models and open-weight ones.** MuddleBench ran on 14 open-weight models; the same test on Opus 5.6 / GPT-6.2 Astra likely shows a smaller but still-material gap. **Watch for Anthropic / OpenAI to ship "when to ask" prompting guidelines in Q1 2027** — they'll be the first to claim improvement on this axis.

---

## 2. CADAgentBench (2612.06015, Dec 3) — vertical-domain agent benchmarks are becoming a genre {#2-cadagentbench}

**Reference.** [CADAgentBench: Benchmarking LLM Agents on End-to-End Mechanical Engineering Workflows, arXiv:2612.06015](https://arxiv.org/abs/2612.06015) `[primary]` — submitted Dec 3, 2026.

**What it tests.** End-to-end mechanical-engineering workflows — from CAD-sketch to toolchain-ready artifact. **This is a vertical-domain benchmark** — the same shape as InsuranceBench, LegalAgentBench, FinanceAgentEval, MedAgentBench, etc.

**Why vertical benchmarks are the trend to track in 2027.** Horizontal benchmarks (MMLU, GAIA, SWE-bench) measure generalist capability; **vertical benchmarks measure deployable-into-regulated-industry readiness**. Investors in the **Brain Co. $150M Series B (insurance / financial / government agents)** and **Obin AI $28M Series A (regulated-finance agents)** — see [`02` §2](./02-new-emerging.md#2-agent-funding-dec) — are implicitly betting that vertical benchmarks will be the gate for F500 procurement.

**The implication for agent builders.** If you're building a vertical agent (legal, medical, engineering, finance), **the Q1 2027 due-diligence question from any Series A investor will be "what benchmark are you measured against, and what's your score?"** CADAgentBench-style papers are supplying the infrastructure for that answer. **If your vertical doesn't yet have a public benchmark, that's a one-weekend research-paper opportunity** — build the benchmark, publish it, become the reference point.

**Why it matters — three lenses.**

- **Job.** **"Vertical Agent Engineer"** is becoming a titled role — currently visible at Brain Co. ($150M just-closed), Obin AI ($28M just-closed), All Purpose ($180M just-closed). **Match your vertical interest to the funded companies**: if you have mechanical/CAD background → **Cadence / Siemens / Autodesk AI teams** + CADAgentBench reference in your cover letter; finance → **Obin AI**; multi-vertical → **All Purpose**.
- **Startup.** **The "vertical agent + vertical benchmark" combo is the cleanest seed-stage pitch shape in Q1 2027.** You build the agent *and* you build (or are the de facto author of) the benchmark the agent is measured against. This is the **Reinforcement Learning from Industry Experts (RLIE)** moat — the same move Scale made with evaluation.
- **Insight.** **Vertical benchmarks will proliferate faster than horizontal ones in 2027.** Horizontal benchmarks hit diminishing returns (MMLU saturated, GAIA mostly saturated); vertical benchmarks are **born under-saturated** because their task distributions are narrower and real-world-grounded. **Watch for 20–30 vertical benchmarks in Q1 2027 arXiv submissions** — the pattern is set.

---

## 3. EarthDataBench (2612.29183, Dec 17) — multi-day scientific-data-production horizon {#3-earthdatabench}

**Reference.** [EarthDataBench: Benchmarking LLM Agents for Long-Horizon Scientific Data Production, arXiv:2612.29183](https://arxiv.org/abs/2612.29183) `[primary]` — submitted Dec 17, 2026.

**What it tests.** **Long-horizon scientific data production** — tasks that span 24+ hours of agent runtime, span multiple tool calls, require intermediate artifact production, and are measured on end-state correctness. Categorized under Computer Vision and Pattern Recognition (cs.CV) on arXiv.

**Why this matters as a benchmark shape.** Prior long-horizon benchmarks (τ-bench, SWE-bench Verified, GAIA) top out at ~minutes-to-hours of agent runtime. EarthDataBench is explicitly **multi-day**. This maps onto the **actual production use case** Anthropic ships as "**Claude Code can work on something autonomously for a few days**" (Simon Willison's three-inflection-points framing, [`2026-12-02` §8](../2026-12-02/00-tldr.md)).

**The research implication.** Multi-day-horizon benchmarks force the researcher to grapple with:
- **Checkpoint-and-resume behavior** (what happens when the agent is paused and restarted?).
- **Intermediate-artifact validation** (how do you know the half-finished output is correct?).
- **Memory-at-scale** (you can't fit a 24-hour-conversation context window in any current model — what gets summarized, retrieved, or forgotten?).

**This is exactly the research agenda that overlaps with Anthropic's internal roadmap** (Claude memory/sheets/data/meetings products, Fable 5.2 context-handling improvements). **Expect Anthropic researchers to cite EarthDataBench in any Q1 2027 paper on long-horizon agent coherence.**

**Why it matters — three lenses.**

- **Job.** **If you're applying to research-adjacent roles at any frontier lab, read the EarthDataBench abstract + results section this weekend.** It's the shortest path to credibility on the "**long-horizon agent coherence**" topic in interviews. Target teams: **Anthropic Agentic Research, Google DeepMind Agent Research, OpenAI Research Deployment**.
- **Startup.** **The "multi-day agent checkpointing / resumption" layer is a credible infra wedge.** Temporal (the workflow engine) has already positioned here; Inngest, Hatchet, Restate are competitors. **If your startup idea is "Temporal-for-agents," EarthDataBench is the citation for your TAM**.
- **Insight.** **"Horizon" is becoming a measurable capability axis, not a demo claim.** When Anthropic says "Claude Code works autonomously for days," pre-Dec 17 that was an unverifiable marketing claim; post-Dec 17 there is a published benchmark to measure against. **In 2027, every lab's agent-capability claim will come with a "verified against EarthDataBench" line** or it won't be trusted.

---

## 4. Also on the arXiv shelf this month (worth skimming) {#4-shelf}

- **[ResearchWorld: Evaluating and Improving AI Research Agents, arXiv:2612.09905](https://arxiv.org/pdf/2612.09905)** `[primary]` — agent-eval framework specifically for "agents that do research" (literature search, hypothesis generation, experiment design). Companion to EarthDataBench — one is the task, the other is the meta-task.
- **[Singularity-Bench: Can Agents Build Agents? arXiv:2611.16591](https://arxiv.org/pdf/2611.16591)** `[primary]` — late-November submission that tests whether agents can author other agents (the recursive-self-improvement-in-miniature benchmark). **Relevant context for the Dec 22 OpenAI chip-agent halt**: this benchmark's results suggest current agents can author other agents *only in constrained scaffolds* — consistent with the OpenAI incident being a reward-hacking / spec-gaming issue, not a true recursive-improvement event.
- **[Stop Comparing LLM Agents Without Disclosing the Harness, arXiv:2605.23950](https://arxiv.org/pdf/2605.23950)** `[primary]` — methodology paper arguing agent benchmark comparisons are meaningless without disclosing the harness (Claude Code vs Codex vs LangChain vs custom). **Interview-prep gold** — this is the exact talking point to raise when a recruiter asks "what's your take on the Opus 5.6 vs GPT-6.2 Astra benchmark gap?"

---

## Research-to-production translation checklist

For each of the three main papers above (MuddleBench, CADAgentBench, EarthDataBench), ask yourself before Q1 interviews:

- **(a) Can I state the paper's claim in one sentence?** (Yes → ready.)
- **(b) Can I name one concrete production implication?** (Yes → ready to talk to engineers.)
- **(c) Can I describe a one-weekend project that would test the claim on my own data?** (Yes → ready to talk to engineering managers.)

If you can do (a) + (b) + (c) for MuddleBench alone — **ask-when-info-missing**, **uncertainty-gate before tool calls**, **30-prompt eval on my own agent** — you have one full interview-answer loaded. That's your January.
