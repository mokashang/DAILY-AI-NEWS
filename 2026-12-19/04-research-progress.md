# 04 — Research Progress (2026-12-19)

Thin direct-research day — no major arXiv drop surfaced in our Dec 15–18 scan for cs.AI / cs.LG / cs.CL that meets the "would change what a CS grad student works on" bar. The research-relevant news today is **meta**: **Anthropic's Dec 18 safeguards post is itself a research-direction signal**. Reading the blocked list tells you what research is moving the frontier internally.

---

## 1. What the Anthropic Dec 18 blocked-categories list reveals about internal research velocity {#1-what-the-list-reveals}

**Sources:**
- [Anthropic — "Expanding our safeguards on AI research"](https://www.anthropic.com/news/expanding-safeguards-ai-research) `[primary]`
- [Yahoo Tech — "Anthropic Announced Expanded Safeguards On Its Next Opus Model"](https://tech.yahoo.com/ai/claude/articles/anthropic-announced-expanded-safeguards-next-123905666.html) `[secondary]`
- [Analytics India Mag — "Anthropic Wants to Stop Claude From Building Better AI Models"](https://analyticsindiamag.com/ai-news/anthropic-wants-to-stop-claude-from-building-better-ai-models) `[aggregator]`

### The blocked list, re-read as a research-direction map

| Blocked category | What it implies about internal use | External research-direction corollary |
|---|---|---|
| **Training data** (curation, filtering, synthetic generation) | Internal Claude agents are *actively generating* synthetic data pipelines + curriculum. | External: *the public research literature is lagging the labs by 12–24 months on data recipes.* |
| **Tokenizers** | Someone at Anthropic is iterating BPE / subword schemes with Claude's help. | External: *tokenizer research for multilingual + code domains is still tractable from the outside.* |
| **Model architectures** | Variant design is actively iterating — MoE routing, attention variants, state-space hybrids. | External: *architecture benchmarks are moving fast; publish incremental architecture papers before Q2 2027 or they date fast.* |
| **Optimizers** | Someone is tuning schedules + second-order methods with Claude's help. | External: *optimizer-theory research is still tractable; empirical optimizer sweeps are not.* |
| **Scaling (any size)** | Claude is being used to *predict* scaling curves, probably to inform next-run compute allocation. | External: *scaling-law papers are now less competitive as external contributions; the inside labs have better data.* |

### The inverse list — what Anthropic is NOT blocking

**Interpretability research is *not* blocked.** Neither are:
- **Evaluation / benchmarking** research
- **Scalable oversight** research (process supervision, debate, AI safety via market etc.)
- **Alignment / RLHF+ / RLAIF** research
- **Mechanistic analysis** of model behavior
- **Applications**: fraud detection, recommender systems, applied CV / NLP

**This is the career-aligned research surface for 2027.** Four reasons:
1. **Not blocked by the Dec 18 policy.** Claude will help you with these.
2. **Internal labs *want* external help.** Interpretability is famously undersubscribed relative to its importance; Anthropic / OpenAI / DeepMind safety teams all actively recruit from the external community.
3. **The research is still open — the field has not consolidated behind a leading paradigm**. Unlike pretraining-architecture research where the labs are 2 years ahead.
4. **The commercial wedge is clear.** F500 deployment of frontier models requires interpretability + eval tooling; the market is funded (Mercor $20B Nov 10, Irregular $200M Dec 15).

### Three specific undersubscribed research questions

**(a) Scalable interpretability for MoE architectures.** Mixture-of-Experts models (DeepSeek-V3 Jan 2025, Qwen 3.8 Nov 2026, likely next-gen Claude Opus) break most sparse-probing interpretability techniques. **One good paper on "circuit-level interpretability of MoE routing" by Q2 2027 is a PhD-admission-grade artifact.**

**(b) Behavioral evaluation harness for long-horizon agents.** Long-horizon-agent evaluation is the subfield Anthropic has publicly said matters most ([Anthropic blog, "The long-horizon problem" Nov 2026](https://www.anthropic.com/research)). **Benchmarks like AgentBench and WebArena are saturating. The research question: what *new* evaluation primitive measures capability growth past current benchmarks?**

**(c) Scalable oversight for science-domain agents.** With Claude Conjectures (Dec 17) shipping ~hundreds of biology hypotheses, the open question is: **how do you scale the human-verification bottleneck?** A paper on "AI-assisted peer review of AI-generated hypotheses" is directly commercially aligned with the Conjectures program.

### Lenses

**→ Job.** **PhD-admission applications are due Jan–Feb 2027.** If your research-statement currently emphasizes pretraining-efficiency or architecture-design, **rewrite before Jan 15.** Switch the top research-interest paragraph to one of: **interpretability, eval, scalable oversight, mechanistic analysis.** This aligns with: (a) what Anthropic has said is strategically important, (b) what the hiring pipeline at frontier-lab safety teams actively recruits for, (c) what academic advisors will see as more tractable in 2027 vs. the pretraining-saturated landscape.

**→ Startup.** **Interpretability tooling for frontier-model buyers is the single strongest seed-stage research-aligned wedge for 2027.** Pitch: "every F500 deploying Claude / GPT / Gemini needs external interpretability tooling to satisfy their internal audit teams; we build the Datadog-for-model-behavior." **Combines with: (a) the Anthropic Dec 18 safety-as-product thesis, (b) the Irregular $200M red-team funding of Dec 15, (c) the eventual F500 mandate for AI-audit-evidence that is almost certain to follow a Q1 2027 incident. Build one open-source POC this quarter.**

**→ Insight.** **The lab-policy-as-research-signal pattern is a repeatable analytical primitive.** When OpenAI shut down GPT-5 / GPT-5-mini / o3 reasoning APIs on Dec 11 ([2026-12-14 §1](../2026-12-14/01-big-lab-moves.md)), that was *also* a research-direction signal (what they want external researchers to publish on is what they *don't* deprecate). Combined with Anthropic Dec 18, **the research-direction read-through now says: "safety, evaluation, interpretability, alignment is the 2027 tractable surface. Pretraining-efficiency is the frontier-lab-internal surface — don't build a dissertation on it."**

---

## 2. No major arXiv paper surfaced for Dec 15–18, 2026 {#2-no-arxiv}

Our `arXiv cs.AI + cs.LG + cs.CL` scan for Dec 15–18 did not surface a paper that meets the "would change what a CS grad student works on tomorrow" bar. The ACL 2026 Workshop for Research on Agent Language Models ([aclanthology.org/events/realm-2026](https://aclanthology.org/events/realm-2026/)) is in review and may produce one or two high-signal papers in Q1 2027, but nothing is published yet.

**What this means:** the field is on **holiday-cycle rhythm**. Most research groups have turned in NeurIPS camera-readies (Dec 8) and are on winter break. **The next major arXiv rhythm is Jan 15 (ICML submission deadline) — expect a surge of papers in the week Jan 10–17.**

### Lenses

**→ Job.** **Use the quiet weekend to re-read 2 high-signal papers from Dec 2026 that haven't been assimilated widely yet.** Candidates: (a) **NVIDIA Nemotron-Cascade** (NeurIPS 2026 Best Paper, 14B Cascade-RL beats DeepSeek-R1 671B on LiveCodeBench — covered in [`2026-12-14 §1`](../2026-12-14/04-research-progress.md)), (b) **Model-First Reasoning** thesis (long-horizon failure is *representational* not budgetary — covered in [`2026-12-17 §2`](../2026-12-17/04-research-progress.md)). **Write a 3-paragraph pitch deck on either, submit as a weekly reading-summary to your research advisor.**

**→ Startup.** **Weekend reading pays interview dividends.** If you can't name three papers from Q4 2026 and summarize them in 90 seconds, you fail the technical-fluency screen at every frontier-lab-adjacent startup. Build this muscle on quiet weekends.

**→ Insight.** **Research-cadence matters for timing strategic moves.** NeurIPS (Dec 8) → Christmas break → ICML (Jan 15) → ICLR (May) is the four-beat research-publication rhythm. **The seeds of 2027's commercial breakthroughs are being planted in the ICML Jan submissions right now.** If you want to be ahead of the next cycle, **read widely across cs.AI Jan 10–17 arXiv listings.**

---

## 3. Weekend reading list (research-direction edition)

If the Anthropic Dec 18 post convinced you to pivot research direction, here are the five highest-signal papers to read this weekend:

1. **"A Mathematical Framework for Transformer Circuits"** (Anthropic, Dec 2021) — the canonical interpretability starting point. [transformer-circuits.pub](https://transformer-circuits.pub/). **Still the right first read.**
2. **"Toy Models of Superposition"** (Anthropic, 2022) — explains why interpretability is *hard*. [transformer-circuits.pub/2022/toy_model](https://transformer-circuits.pub/2022/toy_model/index.html).
3. **"Scaling Monosemanticity"** (Anthropic, May 2024) — the state-of-the-art dictionary-learning approach for feature extraction. [transformer-circuits.pub/2024/scaling-monosemanticity](https://transformer-circuits.pub/2024/scaling-monosemanticity/).
4. **"Weak-to-Strong Generalization"** (OpenAI, Dec 2023) — scalable-oversight baseline. [cdn.openai.com/papers/weak-to-strong-generalization.pdf](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf).
5. **"Debate Up to Human Scale"** / **"AI Safety via Debate"** family — Geoffrey Irving + collaborators on scalable oversight. Multiple papers; start with Irving/Christiano/Amodei (2018, OpenAI).

Target: **read 2 of 5, take 1 page of notes on each, write 500-word synthesis**. **90 minutes total.** Attach to your PhD application or job research-statement.

---

## Pairs with prior editions

- [`2026-12-17 §2` — Model-First Reasoning](../2026-12-17/04-research-progress.md) — the thesis that long-horizon-agent failure is representational-not-budgetary pairs with the Dec 18 policy's implicit message.
- [`2026-12-14 §1` — NVIDIA Nemotron-Cascade](../2026-12-14/04-research-progress.md) — still the single highest-signal small-model-beats-big-model result of 2026; good weekend reading.
- [`2026-12-18 §2` — Conjectures as benchmark paradigm](../2026-12-18/04-research-progress.md#2-conjectures-as-benchmark) — the "production-artifact > leaderboard" research-direction read.
