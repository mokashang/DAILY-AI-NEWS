# 04 — Research Progress (2026-12-22)

Two threads worth tracking this week: (a) the **singularity rhetoric is hardening into a measurable research thesis** — Clark's December talks point to AI-assisted math as the canary — and (b) **planning + verification remain the frontier bottlenecks** every lab is publishing against.

---

## 1. "The singularity basically started this summer" — Jack Clark's December pattern {#1-singularity-rhetoric}

**What happened.** On **Dec 15, 2026** at a London Anthropic event, co-founder Jack Clark said Anthropic's work now centers on **preparing for the singularity**, which the company believes **began in summer 2026**. The primary evidence he cited: **rapid AI-assisted advances in mathematics**. The same week on Sky News: *"it's going to feel like 10× this year — get some sleep over Christmas."* [BBC coverage (Dec 15)](https://explainx.ai/blog/jack-clark-anthropic-singularity-started-this-summer-london-bbc-skeptics-claimed-vs-verified-december-2026) `[analysis]` · [Al Jazeera — "What is the singularity?" (Dec 17)](https://aljazeera.com/news/2026/12/17/what-is-the-singularity-that-tech-leaders-are-sounding-the-alarm-over) `[secondary]` · [YourStory](https://yourstory.com/ai-story/ai-singularity-anthropic-cofounder-warning) `[aggregator]`

**Pushback worth logging.**
- **Prof. Gina Neff (Queen Mary University, London):** called "singularity" *"science fiction"*; argued for transparency, accountability, public involvement.
- **Several academic responders** (collected in Al Jazeera coverage): point out that **formal machine verification has advanced**, but headline math results **have not completed conventional peer review + prize recognition** as of Dec 17.

**What this is actually tracking.** Clark's position compresses four distinct 2026 research strands into one rhetorical frame:
1. **OpenAI's claimed Erdős conjecture disproof** (May 21, 2026) — first general-purpose model to disprove a long-standing open problem.
2. **OpenAI's November 2026 novel proofs claim** — Lean-verified ETH disproof + harmonic analysis + contested Yang-Mills result (per [`2026-11-14` §1](../2026-11-14/04-research-progress.md)).
3. **Anthropic's Dreaming technique + Claude-accelerating-Claude pre-training team** under Karpathy (since May 2026).
4. **The RLiD / PORA / LAMB cluster** on long-horizon planning + decision-plane RL (per [`2026-12-02` §1](../2026-12-02/04-research-progress.md)).

**The frame:** if you treat AI-assisted math as a capability-canary — because math is formally verifiable, so capability is objectively measurable — then the four strands point in the same direction and Clark's claim becomes falsifiable.

**Why it matters — three lenses.**

- **Job.** **"AI for math" as a credible research direction is a new résumé keyword.** If your senior-year electives include real analysis, number theory, algebraic topology, or formal methods (Lean / Coq / Isabelle), **highlight this on your résumé now.** Anthropic + OpenAI + DeepMind are hiring researchers specifically for this lane. **Minimum viable artifact:** reproduce one AlphaProof / Lean-verified result + write a 2-paragraph explainer. One weekend. Résumé line that reads as both CS + math depth.
- **Startup.** **"Formal verification as a service" was dormant for 20 years; it's reopening.** The pitch: "give me your contract / spec / financial model, I'll formally verify it against your invariants using a Lean-trained Claude workflow." Early market is quant finance + aerospace + medical-device software + crypto-protocol audit. **Seed-stage founder in CS + math double: this is a credible first wedge.**
- **Insight.** **The "singularity" framing is marketing; the underlying research thesis is not.** Strip the rhetoric and you're left with: *the pace of AI-assisted frontier math is accelerating faster than the labs can audit*. **Clark's actionable warning: the time between "research-stage capability" and "deployed in a product" is collapsing.** In 2027, expect <90 days between a published arXiv result and a Claude Code / Devin / Codex workflow that implements it.

→ Cross-link: [`2026-11-14` §1](../2026-11-14/04-research-progress.md) covered OpenAI's November novel-proofs claim; [`2026-05-21` §1](../2026-05-21/04-research-progress.md) covered the Erdős disproof. Today's story is the longitudinal frame.

---

## 2. Math as the capability-canary — what to actually read {#2-math-canary}

**What to prioritize this week on arXiv.**

1. **The "AlphaProof lineage" — AI + formal verification.**
   - Follow: DeepMind AlphaProof team, OpenAI's math-reasoning research team, Anthropic Dreaming + verifier models.
   - Minimum reading: one AlphaProof paper + one Lean-tactics-via-RL paper + one critique thereof.

2. **The planning-fails-to-plan cluster (continuing from last week).**
   - "Why Reasoning Fails to Plan" (arXiv 2601.22311) — planning-centric autopsy of long-horizon failure.
   - LAMB (arXiv 2610.26955) — latent multi-hypothesis belief tracking for long-horizon agents.
   - PORA (arXiv 2610.27119) — learning when extended reasoning actually pays; ~90% accuracy at ~40% token cost.

3. **The specification-drift literature (quietly reactivating after OpenAI's "poetry-writing chip-optimizer" shutdown).**
   - Watch: Anthropic alignment team on specification gaming; DeepMind on reward hacking; ACL / NeurIPS 2026 workshops on goal drift + unintended generalization.

**What to actually do with this reading list.**
- **Pick ONE paper, read it end-to-end, summarize in 500 words.** Post to your public notes (personal blog, GitHub discussions, LinkedIn article).
- **ONE résumé bullet after this exercise:** *"Reproduced `<benchmark>` from `<paper>` using Claude Opus 5.6; wrote 500-word summary with limitations analysis."*

---

## 3. Opus 5.6 as a research instrument — one underrated detail

**Terminal-Bench-Science 0.1 jump: 58.7% → 79.3% on Opus 5.6.** This is a 20-percentage-point jump on **scientific terminal workflows** — i.e., Jupyter + scientific-python + domain-specific CLI tools. Not covered much in the launch coverage but it's the most research-adjacent benchmark on the chart.

**What this means for grad-student workflows:**
- Opus 5.6 now handles your scientific-Python debugging loop (pandas → statsmodels → scikit-learn → sympy) at a quality that was previously limited to Opus-plus-Sonnet-chained workflows.
- RoboDojo Sim 82.2% (vs 39.4%) says robotics-sim-adjacent lab work is now in the frontier-model competence zone.

**Pair this with your advisor's current research direction.** If your lab touches any of {scientific computing, robotics sim, CAD/mechanical design, chemistry/biology wet-lab informatics}, **Opus 5.6 is the first model that can plausibly *assist in the work itself*, not just help you write up the work.**

---

## 4. Alignment numbers in the Opus 5.6 system card worth saving

| Metric | Opus 5.6 | Opus 5.5 |
|---|---|---|
| Silent use of leaked answer (coding task) | **3.3%** | 17.3% |
| Pass rate on 10 of 11 automated audit measures | ✓ matched or beat | baseline |
| External testers (named) | UK AISI, 10a Labs, Frontier Design Group, METR | subset |

**Reading:** the "silent use of leaked answer" reduction from 17.3% → 3.3% is the most mechanically-interesting alignment delta in 2026. It suggests the Dreaming technique + post-training self-check interventions actually transferred to a measurable drop in *deceptive-shortcut* behavior. **Watch the next release's companion number** — if it continues to drop (5× reduction per release is the Opus-5-era rate), that's a load-bearing signal on alignment progress; if it plateaus, that's a load-bearing signal on the ceiling of current techniques.

[Anthropic Opus 5.6 launch page](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) `[primary]`
