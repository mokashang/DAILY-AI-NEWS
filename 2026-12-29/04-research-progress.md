# 04 — Research Progress (2026-12-29)

What's moving on arXiv and the labs' research surfaces. Four items, two of which (the GRH proof and the long-horizon-agent failure modes) matter directly for how you pitch yourself in Q1.

---

## 1. Claimed Generalized Riemann Hypothesis proof in 17M lines of Lean — Levent Alpöge {#1-grh-lean}

**What's claimed.** [Levent Alpöge](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence) has posted a claimed proof of the **Generalized Riemann Hypothesis (GRH)**, published as **~17 million lines of Lean code**. The claim is being discussed in the O'Reilly December trends roundup and the Wikipedia list of AI-assisted math discoveries. **Verification is not yet public.**

**Status.** `[rumor]` / `[aggregator]` only. **Do not quote this as settled until** a formal Lean-community verification lands or a paper co-authored by at least one first-tier number theorist is on arXiv with the Lean repo link. Alpöge is a serious number theorist, so the claim is worth tracking; the verification work on a 17M-line Lean proof is by itself a 30–90 day activity.

**Sources.** [O'Reilly — Radar Trends to Watch: December 2026](https://www.oreilly.com/radar/radar-trends-to-watch-december-2026/) `[aggregator]`. [Wikipedia — List of mathematical discoveries made with artificial intelligence](https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence) `[aggregator]`.

**Why it matters — three lenses.**

- **Job.** **Formal methods + Lean + proof-assistant tooling is the lane that just quietly got its biggest signal of the decade.** If you have any Lean / Coq / Isabelle experience, surface it on your resume this week. Expect targeted roles at DeepMind (AlphaProof lineage), OpenAI (Lean-verified disproof lineage from Nov), and small theorem-prover-focused shops.
- **Startup.** **"Lean-tooling for working mathematicians"** is a quietly funded category (ex. Mathstral partners, a handful of ETH-adjacent spinouts). The GRH-proof story — real or not — will produce a measurable uptick in interest at Q1 2027 VC meetings. Don't build it unless you have a math co-founder; the field punishes dilettantes.
- **Insight.** **Even unverified, this is a watershed for "AI-assisted formalization at scale."** The right framing: the 17M-line Lean artifact is interesting independent of whether it formalizes GRH, because **it's a stress test for Lean's own tooling and for the collaboration workflow around million-line proofs.** That stress test is the real contribution for the next 6 months.

`#math #lean #grh #formal-methods`

---

## 2. Long-horizon LLM agents: four papers naming the failure modes {#2-long-horizon-agents}

**What's on arXiv.** The December cycle produced four papers that between them name the current failure modes for long-horizon LLM agents:

1. **"Remembering Is Not Being Right: Long-Horizon Agents Hold State but Do Not Check It" — arXiv [2612.11030](https://arxiv.org/pdf/2612.11030)**. The key claim: **agents retain memory of their state but don't verify it against reality** between steps. Pairs well with the 2026-12-02 "planning fails" cluster.
2. **"Dependable Long-Horizon LLM Agents: A Trajectory-Centered Empirical Study" — arXiv [2611.13254](https://arxiv.org/pdf/2611.13254)**. Classifies where errors enter long trajectories and which controls actually catch them.
3. **"AgentDoG2: An Efficient Alignment Framework for Emergent Risk in Long-Horizon Agent Tasks" — arXiv [2611.41434](https://arxiv.org/pdf/2611.41434)**. An alignment-at-horizon framework; not a universal hit but useful in defense-in-depth stacks.
4. **"ReflectPO: Reflection-Guided Policy Optimization for Long-Horizon LLM Agents" — arXiv [2610.30933](https://arxiv.org/pdf/2610.30933)**. Policy-opt with explicit reflection steps.

Background tracker: [RUC-NLPIR/Awesome-Long-Horizon-Agents](https://github.com/RUC-NLPIR/Awesome-Long-Horizon-Agents) on GitHub — curated roadmap of long-horizon agent papers. The "Towards Long-Horizon Agents" OpenReview survey is the right one-document primer.

**Sources.** arXiv links above `[primary]`. GitHub roadmap `[aggregator]`.

**Why it matters — three lenses.**

- **Job.** **These four papers together are the Q1 2027 equivalent of the May 2026 MCP primers** — the "did you read the papers" screening signal. Skim all four this weekend; be able to summarize each in 3 sentences. The high-leverage one for interviews is **2612.11030 (state vs reality check)** — it names a bug class your interviewer has definitely hit.
- **Startup.** **The clearest startup wedge from this cluster is "state-check-as-a-service" for long-horizon agents** — a lightweight library or sidecar that periodically reconciles the agent's internal state representation against ground truth from tools. ReflectPO (2610.30933) is a smaller but more actionable startup wedge: **a reflection-oriented RL fine-tuning service for long-horizon-agent operators**.
- **Insight.** **"Hold state but don't check it" is this cycle's "hallucinate confidently."** Expect it to become the shorthand critique at every agent demo in Q1. **If you can run a 60-second verification loop in a product, you've already beaten 80% of the demos.**

`#arxiv #agents #long-horizon #reflectpo`

---

## 3. ProgramBench Pro — new open coding-agent benchmark (Dec 23) {#3-programbench-pro}

**What.** **Einsia AI and researchers from 11 universities** released **ProgramBench Pro** on **Dec 23, 2026**, positioned as an open-source **coding-agent** benchmark. Full task set and leaderboard were published alongside the announcement.

**Sources.** Aggregator-only until an official arXiv link lands. [intimetec.com](https://blog.intimetec.com/latest-ai-breakthroughs) `[aggregator]`.

**Why it matters — three lenses.**

- **Job.** **Any AI-agent eng or FDE interview for the next 90 days may reference ProgramBench Pro.** Know the one-line framing: *"ProgramBench Pro is the Dec 23 open coding-agent benchmark from Einsia AI + 11 universities; it extends the SWE-bench family with longer-horizon multi-file tasks."* (Second sentence: say you're waiting for arXiv confirmation.)
- **Startup.** **Benchmarks have 60–90-day attention windows.** If your coding-agent idea can plausibly run ProgramBench Pro, run it this week and post numbers. Even partial numbers beat no numbers. **If you can beat Devin or Claude Code on any single subset of ProgramBench Pro, that's a pitch-deck slide.**
- **Insight.** **Every new coding-agent benchmark is a gift to the valuation-anchor cycle** — see the Cognition $78B (§1 of [`02`](./02-new-emerging.md#1-cognition-78b)). Benchmark leaderboards drive comp pricing in private markets more than revenue multiples do at this stage.

`#arxiv #programbench #coding-agents #benchmarks`

---

## 4. OpenAI publishes two GPT-Ada-assisted physics preprints (Dec 21) {#4-gpt-ada-physics}

**What.** On **Dec 21, 2026**, OpenAI posted about **two physics preprints that used its GPT-Ada model** (the "Voyager" early-access model from §3 of [`01`](./01-big-lab-moves.md#3-openai-astra-live-ada)). Papers are the primary artifacts; the OpenAI post is the index.

**Sources.** [OpenAI](https://openai.com/) `[primary]` (post). **arXiv IDs not independently fetched; treat the specific preprint claims as `[secondary]` until confirmed.**

**Why it matters — three lenses.**

- **Job.** **Research-adjacent roles (AI Residency at OpenAI, DeepMind Early Career, Anthropic Science Fellowship) will favor candidates who can cite two or three of these "AI-assisted science" artifacts credibly.** Add 2 of them to your reading list: the two physics preprints, plus the Nov 2026 OpenAI Lean-verified ETH disproof.
- **Startup.** **"GPT-Ada inside research teams" is a clean pilot narrative for any science-adjacent startup pitch.** The honest wedge: a platform to let working scientists give a frontier model access to their own datasets and lab instruments *without* trusting the model vendor with the raw data. Bedrock/Vertex alone don't solve this; the missing piece is per-lab policy-as-code.
- **Insight.** **"We shipped a model and then we shipped the papers it helped write" is OpenAI's response to Isomorphic + MedGemma** — a positioning claim that generalist frontier models beat vertical open models on real research. Watch whether Anthropic ships an analogous Claude-assisted-science artifact in Q1.

`#openai #gpt-ada #physics #ai-for-science`

---

## Cross-refs

- Prior planning-fails arXiv cluster (Dec 2): [`2026-12-02/04`](../2026-12-02/04-research-progress.md)
- Prior long-horizon agent + memory benchmarks (Nov 14): [`2026-11-14/04`](../2026-11-14/04-research-progress.md)
- Prior OpenAI Lean-verified disproof (Nov 14): [`2026-11-14/04`](../2026-11-14/04-research-progress.md)
