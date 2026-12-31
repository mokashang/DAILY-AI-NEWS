# 04 — Research Progress (2026-12-07)

The week's dominant research story is **Anthropic's four-paper lattice-crypto release (Nov 30)** — not because it breaks ML-KEM, but because an unreleased Claude model produced a cryptographer-grade result the field reviewed on its merits. Three Dec-indexed arXiv papers complete the agent-governance research axis the Greenlight launch targets.

---

## 1. Anthropic × internal Claude: first quasi-polynomial quantum algorithm for module-lattice problems (Nov 30, 2026) {#1-lattice-crypto}

**What happened.** Anthropic published **four theoretical papers (541 pages total)** on structured-lattice cryptography. The lead paper is **"Galactic quasi-polynomial quantum algorithms for integral and module lattices."** The central result: a quantum algorithm that beats existing methods for **module-lattice problems in dimensions above ~2^10,400** — the math underlying **ML-KEM and ML-DSA**, the post-quantum standards NIST finalized in 2024.

**Sources.** [BetaNews — "Claude models find theoretical attack on lattice encryption"](https://betanews.com/article/anthropic-claude-lattice-cryptography-papers/) `[secondary]` · [TheNextWeb — "Anthropic says Claude found theoretical attack on post-quantum encryption"](https://thenextweb.com/news/anthropic-claude-theoretical-attack-post-quantum-encryption) `[secondary]` · [PostQuantum — "Anthropic Lattice Attack: What It Means for ML-KEM"](https://postquantum.com/post-quantum/anthropic-lattice-attack-ml-kem/) `[analysis]` · [CryptoBriefing — "Anthropic finds faster quantum attacks on lattice encryption, but only at galactic sizes"](https://cryptobriefing.com/anthropic-faster-attacks-lattice-encryption/) `[analysis]` · [CBS News — "Anthropic says unreleased Claude models found theoretical way to crack internet encryption"](https://www.cbsnews.com/news/anthropic-claude-theoretical-encryption-crack-internet-security/) `[secondary]` · [TheHackerNews — "Claude AI Finds Quantum Attack on ML-KEM and ML-DSA Math, but It Is Far From Practical"](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html) `[secondary]`

### 1.1 The key numbers

- **Four papers, 541 pages.** With a **Lean 4 formalization** (machine-checked proofs).
- **Dimension threshold: lattices > 2^10,400** (CBS/Hacker News says 2^10,400; CryptoBriefing cites the "galactic" framing) — this is **far above any deployed key size**. For context, ML-KEM uses lattices of dimension ~768.
- **Quasi-polynomial-time** improvement over existing methods, which is asymptotically significant but practically irrelevant at deployed sizes.
- **No improvement** in (a) classical attacks on mainstream lattice cryptosystems (structured or unstructured), (b) quantum attacks on *unstructured* lattices.
- **21-cryptographer CIRG panel.** Cryptography Incident Review Group reviewed the drafts; shared with reviewers **Nov 16** (two weeks before publication).

### 1.2 Why the field is not alarmed

NIST/cryptographer consensus:
- **No immediate threat to deployed systems.** The attack applies only at infeasible lattice sizes.
- **Continue the post-quantum migration** — this result doesn't change the practical recommendation.
- The field now has a new technical tool (the quasi-polynomial quantum algorithm construction) for *further research* on structured lattices, which itself is worth tracking.

### 1.3 Why this matters as a capability milestone

This is the **first time** a model developer has released:
1. A multi-paper formal result (**541 pages**),
2. **Machine-verified in Lean 4** (reviewers don't have to trust the proof — they can replay it),
3. **Reviewed by a 21-cryptographer panel pre-publication**,
4. Where the **key novel idea is attributed to an internal/unreleased frontier model**.

Compare to the prior reference point: **OpenAI's Oct 2026 Lean-verified ETH disproof** ([covered in `2026-11-14`](../2026-11-14/)) was one paper, in a classical problem domain (number theory), with a lighter review process. Anthropic's lattice drop is **both broader (4 papers) and more rigorously gated (CIRG + Lean 4) + cryptographer review**.

**The upshot:** "frontier model as cryptographer-grade collaborator" is a demonstrated, not speculated, capability as of Nov 30, 2026.

### 1.4 Why it matters — three lenses

- **Job.** **If you have a math or formal-methods background** (Lean 4 / Coq / Isabelle, SMT solvers, lattice cryptography), **this is the most-focus-worthy hiring signal of Q4 2026**. Anthropic's job board has shown positions in "Frontier Model Research — Scientific Collaboration" through the fall; the lattice release is its productized form. Even if you don't apply to Anthropic, the *skill set itself* — bridging between LLM reasoning and formal-verification tooling — is now a titled research-engineer lane at every frontier lab.
- **Startup.** **"Lean 4 + Claude + domain X" is the research-collaborator stack.** For CS-grad startup plans: the "AI for formal methods" category (hardware verification, cryptographic protocol verification, security-proof assistants) just got its anchor-result citation. Example wedge pitches: *"Anthropic-grade formal verification for your custom post-quantum protocols,"* or *"Claude + Lean 4 as a compliance-grade verification assistant for SOC 2 / FedRAMP control implementations."*
- **Insight.** **The AGI narrative measurement just shifted from "can it pass benchmarks" to "can it produce field-reviewed primary research the cryptographer community engages with on merit."** This is a meaningfully harder bar than ARC-AGI or SWE-Bench. **For the 2027 "has AI advanced" conversation, this paper is a reference citation** — have a two-sentence version of §1.3 ready for interview-adjacent "are LLMs really doing novel work" questions.

### 1.5 Action for a CS-grad reader this weekend

1. **Read the TheHackerNews article end-to-end** (highest-signal secondary coverage).
2. **If you have 90 minutes, read the first 20 pages of the lead paper** — the setup is accessible to any CS-grad; the proof construction gets dense after that.
3. **Save a 3-sentence summary** to your interview-prep notes: *what was done, how was it reviewed, why doesn't it break deployed crypto.*

---

## 2. "Waiting for Gödel" — making recursive self-improvement empirically measurable {#2-waiting-godel}

**What.** An arXiv paper (date within early Dec 2026 per HuggerHustle ai-radar digest) arguing that **recursive self-improvement is "one of the most consequential and least empirically grounded claims in AI"** and proposing a methodology for *measuring* feedback-loop strength rather than assuming it. [HuggerHustle ai-radar Issue #401 (Dec 5)](https://github.com/HuggerHustle/ai-radar/issues/401) `[aggregator]`

**Why it matters.**
- **Research hygiene:** this is the "show me the numbers" counterweight to AGI-narrative self-improvement rhetoric.
- **Interview framing:** when asked "do you think AGI is close," this paper is a solid *technical* basis for "the honest answer requires measurement, and we have early measurements that show the loop-strength is weaker than headlines imply."
- **Startup framing:** if your pitch relies on "models will soon self-improve into AGI-grade value for free," this paper is the push-back investors will reference.

**Three-lens:**
- **Job.** Empirical-AI-research lanes (MATS, Anthropic residency, OpenAI residency) appreciate this kind of citation.
- **Startup.** If your deck has a "compound AI improvement" slide, add a reference to this paper (and the critique). Honesty > hype.
- **Insight.** **The empirical measurement of self-improvement is a research sub-lane worth tracking** — expect 3–5 follow-up papers by Q2 2027.

---

## 3. "Freehand" — hand-built agent scaffolds may follow hand-crafted features' trajectory {#3-freehand}

**What.** [arXiv:2612.02442 — "Freehand"](https://arxiv.org/abs/2612.02442) `[primary]` (summary via [HuggerHustle ai-radar Issue #390, Dec 4](https://github.com/HuggerHustle/ai-radar/issues/390) `[aggregator]`).

**The thesis.** Hand-engineered agent scaffolds (LangChain workflows, LangGraph DAGs, Mastra pipelines, Vellum templates) are following the trajectory of **hand-crafted features in machine learning** — initially state-of-the-art, eventually displaced by end-to-end learned systems. The argument: once a sufficiently large and well-aligned model emerges, hand-built scaffolds become **the bottleneck**, not the enabler.

**Why it matters.**
- **Framework-startup implication:** every LangChain / LangGraph / Mastra / Vellum is implicitly priced against this timeline. If it's 2 years, these companies have runway; if it's 6 months, they are the next hand-crafted-feature extinction event.
- **Portfolio implication:** if you're deep-skilled on LangChain, **make sure you also ship one project in a framework-free paradigm** (Claude Code's Skills, direct tool-use via Messages API, raw function-calling via Bedrock). Breadth protects career.
- **Research hypothesis:** **Claude Code + Skills is the paradigm the Freehand paper is pointing at.** If Freehand is directionally correct, the agent-as-scaffold era ends and **Claude Code / Codex / Cursor Composer as the harness-of-record wins.**

**Three-lens:**
- **Job.** Breadth across framework vs. framework-free puts you ahead of candidates who are LangChain-specialized only. The Freehand thesis is the reason why.
- **Startup.** If building on top of LangChain / LangGraph, have your "if scaffolds become unnecessary, our moat is X" answer ready.
- **Insight.** **Watch for Claude Code Skills ecosystem growth over the next 6 months as the empirical test of this thesis.**

---

## 4. "AI Agents Can Self-Govern" + "AI Agents Enable Mass Profiling" — the governance-research axis {#4-agent-governance}

**Two papers**, both Dec-indexed, directly relevant to the Greenlight launch:

- [arXiv:2612.07908 — "AI Agents Can Self-Govern"](https://arxiv.org/abs/2612.07908) (submitted Dec 4). `[primary]` Explores whether agents can be made to enforce policies *on themselves* without external guardrails. Timely counterpoint to Greenlight's deterministic-external-brake approach.
- [arXiv:2612.02638 — "AI Agents Enable Mass Profiling"](https://arxiv.org/abs/2612.02638) (submitted Dec 1). `[primary]` Catalog of how multi-agent systems can be used for coordinated large-scale profiling — the safety problem that the Greenlight **Bound** layer is partially addressing.

**Why these two together.** The field is now actively researching both halves of the Greenlight thesis: can agents govern themselves (soft brake), *and* what happens if we don't externally brake them (the failure case). **Read both abstracts** as the research-side background to §1 in [`01` big-lab-moves](./01-big-lab-moves.md#2-reinvent-close).

**Three-lens:**
- **Job.** Agent-governance / AI-safety-adjacent research labs (Anthropic Alignment, OpenAI Preparedness, Redwood, Apollo, MATS) will cite these. Interview prep for those tracks: have a sentence on each.
- **Startup.** If your startup positions on agent governance, cite one or both in your deck as "this is the research consensus we build on." Anchor.
- **Insight.** **"Is AI governance primarily a formal-methods problem (Greenlight-style) or an alignment-training problem (self-governance-style)?"** is the open research question of 2027.

---

## Watchlist additions this week

- 🆕 **Lean 4 × frontier model as the new "capability demonstration" format.** Watch whether OpenAI / Google DeepMind match Anthropic's lattice drop with their own formal-verified multi-paper release in Q1.
- 🆕 **Empirical self-improvement measurement** — track Waiting-for-Gödel follow-ups.
- ➡️ **Agent governance research** — three Dec-indexed papers converging on the same questions Greenlight launches against. The research-and-product cycles are now synchronized at ~2 weeks.
