# 04 — Research Progress (2027-01-01)

Day 1 of 2027. No new arXiv drops over the NYE window (the Dec 30–Jan 2 cadence is traditionally the quietest five days of the arXiv year — US + EU university closures). What today does is **offer an uninterrupted 90-minute block to catch up on the Dec 2026 paper cluster that the lab-news velocity obscured**. Three papers from the year-end batch to read *today* if you're planning to write any agent-stack code this quarter.

---

## 1. RSIBench (arXiv 2612.41450, Dec 24 2026) — the first benchmark for frozen-weights + mutable-harness self-improvement {#1-rsibench}

**Why it matters.** The entire December 2026 lab-news cycle circled around the same implicit question: *if you freeze the model weights, how much capability remains unlocked by the surrounding harness?* **RSIBench** ([arXiv 2612.41450](https://arxiv.org/abs/2612.41450)) `[primary]` gives the first serious benchmark answer. Seven frontier agents, frozen weights, five rounds of harness-code rewriting, held-out evaluation tasks across four domains (software engineering, scientific-experiment design, formal math, robotics sim).

**Headline results (per the Dec 30 recap, [`2026-12-30` §1](../2026-12-30/04-research-progress.md)):**
- **Mean lift:** +3.75 percentage points on held-out tasks after five rounds of harness self-modification.
- **Opus 5 (the frozen-weights champion):** +8.33 pp; the only model that improved across all four domains.
- **GPT-6.2:** +5.1 pp mean; plateau'd on formal math after round 3.
- **Gemini Helium:** +4.2 pp mean; strongest on robotics sim.

**What to read for.** The paper's **Section 4 ("Harness mutation taxonomy")** is the piece to internalize — it categorizes the 2,134 harness modifications the agents proposed across the five rounds into **seven families** (retrieval-augmentation, tool-swap, re-prompting, chain-of-thought restructuring, memory-layer insertion, parallel-agent invocation, eval-loop shortening). Each family has its own lift contribution. **If you build agent systems, this is the mental model for where the product-velocity lift lives in 2027 — every one of these seven families is a product feature.**

**For the CS-grad reader.** The Q1 interview question this paper unlocks: *"Given a frozen frontier model, name three harness-mutation families that reliably improve agent capability, with a citation."* Answer: retrieval-augmentation + tool-swap + re-prompting, per RSIBench (2612.41450) § 4.1–4.3. **Memorize the paper number.**

→ Cross-link: [`2026-12-30` §1](../2026-12-30/04-research-progress.md) (initial writeup, larger result dump). Pairs with **SelfImprove-Bench (arXiv 2611.02797)** and **RSI-Env (arXiv 2611.01736)** as the Q1 2027 "harness-rewriting agent" reading set.

---

## 2. Vibe-Attention (Tsinghua + ETH preprint, Dec 30 2026) — agents tape-out a working 28nm INT8 attention chip in 3 days {#2-vibe-attention}

**Why it matters.** [Vibe-Attention preprint (arXiv 2612.40648)](https://arxiv.org/abs/2612.40648) `[primary]` is the first paper to close an **agent-driven EDA-to-silicon loop** — GPT-5.5 + Claude Opus 4.7 agents drove the RTL design → physical design → verification flow for a 28nm INT8 attention accelerator; **the chip came back from the foundry and ran at 390 MHz on silicon** ([`2026-12-31` §10](../2026-12-31/04-research-progress.md#1-vibe-attention)).

**The headline numbers that will get misquoted.** The API cost of the agent work is ~$50. **The NRE + foundry cost is in the low-millions** — this is not a $50 chip. But the *agent-driven part* of the NRE is $50, which is ~5 orders of magnitude below traditional EDA flow time-to-silicon cost. **That is the number that matters** — not the absolute dollars, but the ratio between model-API cost and total-NRE cost.

**What to read for.**
- **Section 3 ("Agent loop structure"):** the specific harness — a 5-agent orchestrator with roles for RTL-author, physical-design, verification, DFT-insertion, and project-lead. The project-lead agent's prompt is reproduced in full in Appendix A; worth copying into your own RSI study kit.
- **Section 5 ("Silicon validation"):** the failure-mode catalogue — 17 issues found between tape-out and silicon bring-up, 14 caught by the agents during pre-silicon, 3 escaped. The 3 escapes are the interesting part: two were about power-delivery network assumptions, one was about clock-tree skew. **Agent-driven EDA has pre-silicon weaknesses in physical-effects modeling** — a startup wedge for the "physical-effects guard agent."

**For the CS-grad reader.** This paper is the "agents can build silicon" moment that will be cited in every Q1 2027 talk. Read § 3 + § 5 before any interview that mentions AI-for-hardware. The Q1 2027 interview question it unlocks: *"Describe one empirical result on agent-driven chip design and one remaining failure mode."* Answer: Vibe-Attention + power-delivery network modeling.

→ Cross-link: [`2026-12-31` §10](../2026-12-31/04-research-progress.md#1-vibe-attention) · broader agent-driven-EDA thread from [`2026-12-23` OpenAI/Etched Kimi-K3 kernel result](../2026-12-23/01-big-lab-moves.md).

---

## 3. Meta RML-Agent (DEC-MEM + REPRISE) (Dec 29 2026) — the agent-reliability primitives the field was missing {#3-rml-agent-dec-mem-reprise}

**Why it matters.** [Meta RML-Agent blog](https://ai.meta.com/blog/rml-agent-dec-mem-reprise/) `[primary]` (via [`2026-12-31` §11](../2026-12-31/04-research-progress.md#2-meta-rml-agent)) ships two primitives that have been conspicuously absent from production agent stacks through 2026:
- **DEC-MEM** (Diagnosed Experiment Cache-MEMory): when an agent's experiment fails, DEC-MEM extracts the *diagnosis* (what caused the failure) rather than just caching the failure trace. Next time the agent plans an experiment, it checks DEC-MEM for matching diagnoses first.
- **REPRISE** (REplicated Promotion on fresh seeds): when an agent finds a promising experimental result, REPRISE re-runs it on 3 fresh random seeds before promoting it to a "finding." Kills variance-driven false positives.

**Why this is the "for 18 months" primitive.** Multiple 2025–2026 papers flagged the same two gaps — agents trust single experiments and don't remember failures well. [Claude's Retry Harness work](https://www.anthropic.com/research), [OpenAI's Replicator](https://openai.com/blog/replicator), [Google's AgentLab](https://deepmind.google/discover/blog/agentlab/) all partially addressed one or the other, never both together with a shared substrate. **DEC-MEM + REPRISE is the first cleanly-composable pair.**

**What to read for.**
- **Section 4 ("Integration with TrajAD + IPI dual-model guard"):** the primitive composition that the paper claims gets agent-reliability to a **20× lower false-positive rate** on the ML-research eval set than the prior SOTA.
- **Section 6 ("Failure modes of REPRISE"):** cases where re-running on fresh seeds itself introduces new failures — the recursive-verification problem is still unsolved.

**For the CS-grad reader.** This is the Q1 2027 reading set for anyone writing research agent infrastructure. Every ML-research-agent startup in Q1 2027 will be asked in diligence whether their stack uses a DEC-MEM + REPRISE equivalent. The Q1 2027 interview question it unlocks: *"Name two primitives that improve agent reliability on multi-experiment workflows."* Answer: DEC-MEM + REPRISE.

→ Cross-link: [`2026-12-31` §11](../2026-12-31/04-research-progress.md#2-meta-rml-agent) · composes with **TrajAD** (May 2026) + **Google IPI dual-model sanitiser** (May 2026) + **Meta long-lived agent memory benchmark** (Nov 2026, [`2026-11-14`](../2026-11-14/04-research-progress.md)).

---

## One thing to READ this New Year's Day

→ **RSIBench § 4 — the harness-mutation taxonomy — first.** 20 minutes. Then **Vibe-Attention Appendix A (the project-lead agent prompt)** — 10 minutes. Then **Meta RML-Agent § 4** — 10 minutes. **Total: 40 minutes for three papers that unlock three Q1 2027 interview answers.** If you do nothing else research-adjacent today, do this.

---

## Watchlist — papers to track into Q1 2027

- **arXiv 2612.4xxxx cluster (RSI / self-improvement):** expect a follow-up from Anthropic's Alignment team in Jan 2027 — the harness-rewriting taxonomy is directly in-scope for Claude's Frontier Safety Roadmap work.
- **Agent-driven EDA:** expect NVIDIA or an academic-industry consortium to publish a **Vibe-GPU** follow-up (agent-driven GPU RTL design) in Q1–Q2 2027. Watch the arXiv cs.AR section.
- **Agent reliability:** watch for the first independent reproduction of **DEC-MEM + REPRISE** on a non-Meta eval set; the primitive will become production-default only once one external lab confirms the 20× false-positive-rate reduction.
